# Small-team-devops Jenkins CI/CD 需求文档（精简版）

> 版本 v2｜基于需求变更重写
> 核心变更：取消 Shared Library；镜像名改为 `v{版本}-{日期}-{短哈希}`；VERSION 手动输入；分支参数化。

## 1. 目标与交付范围

为 Java Spring Boot 应用提供 Jenkins CI/CD 流水线：Dev 构建镜像 → Std/Prod 通过 Retag 晋升 → Docker Swarm 双节点部署，Harbor 按 dev/std/prod 命名空间隔离。

交付物（变更后）：
- **4 个独立、自包含的 Jenkinsfile**（Declarative Pipeline），直接在当前目录下生成。
- **不生成任何 Shared Library 代码**：无 `vars/`、`src/`、`resources/`，不依赖 Global Pipeline Libraries。
- 辅助文件：`docker/Dockerfile`、`docker-compose/docker-compose-{dev,std,prod}.yml`、`README.md`。

## 2. Job 清单

| Job | 触发方式 | 输入参数 | 主要动作 |
|---|---|---|---|
| dev-job | develop 推送自动 / 手动 | `BRANCH`（默认 develop）、`VERSION`（手输，如 1.0.0） | Checkout → Maven 打包 → docker build → push dev → 部署 dev-stack → 触发 std-job 并传 `IMAGE_REF` |
| std-job | dev-job 自动触发 / 手动 | `IMAGE_REF` | 解析镜像 → Retag dev→std → 部署 std-stack |
| prod-job | 手动 | `IMAGE_REF` | 解析镜像 → Retag std→prod → 记录 PREVIOUS_PROD_TAG → 部署 prod-stack |
| prod-rollback-job | 手动 | `IMAGE_REF`（可从历史 Tag 选择） | 拉取镜像 → 部署 prod-stack，**无构建、无 Retag** |

## 3. 镜像命名规范（变更）

**格式**：`{registry}/{namespace}/{repo}:v{version}-{yyyyMMddHHmmss}-{shortHash}`

**示例**：`harbor.example.com/dev/myapp:v1.0.0-20261202143000-a1b2c3d`

| 字段 | 取值 |
|---|---|
| registry | `harbor.example.com` |
| namespace | `dev` / `std` / `prod` |
| repo | `myapp` |
| version | 用户手动输入字符串（示例输入 `1.0.0`），流水线自动补 `v` 前缀 → `v1.0.0` |
| time | 构建时刻 `yyyyMMddHHmmss`（如 `20261202143000`） |
| shortHash | git 短哈希 7 位（如 `a1b2c3d`） |

- **拼接规则**：`TAG="v${VERSION}-$(date +%Y%m%d%H%M%S)-$(git rev-parse --short=7 HEAD)"`；用户只需输入 `1.0.0`，`v` 由流水线拼接。
- **VERSION 校验**：非空，格式 `x.y.z`；误输入 `v1.0.0` 时自动去除 `v` 前缀并告警；为空直接 `error()` 终止，不使用默认值。
- **晋升后 tag 不变**，仅 namespace 变化：`harbor.example.com/std/myapp:v1.0.0-20261202143000-a1b2c3d`。

## 4. 分支参数（变更）

- `BRANCH` 为字符串参数，**默认 `develop`**。
- 用户在参数化构建时输入其他分支（如 `release/1.0.0`、`feature/xxx`）即**自动覆盖**默认值，用于 `checkout`。
- 输入为空时回退 `develop`。
- 仅 dev-job 需要该参数；Std/Prod/Rollback 不重新拉业务代码，如需 compose 文件统一从 `develop` 拉取。

## 5. 关键约束

1. 仅 dev-job 构建镜像；Std/Prod/Rollback 只做 Retag 或直接部署。
2. 镜像 tag 不可变，**禁止 latest**，每个阶段部署前校验 tag 非空且不为 `latest`。
3. Retag = `pull → tag → push`，不物理复制镜像；本地镜像在 `finally` 块清理。
4. prod-job 部署前将当前 prod 镜像全称追加写入 `$JENKINS_HOME/data/xycy-prod-tag-history.txt`（Master 节点，保留最近 20 条），供回滚选择。
5. Swarm 部署配置：`replicas: 2`、`max_replicas_per_node: 1`、`failure_action: rollback`、`parallelism: 1`、`delay: 10s`、健康检查 `/actuator/health`。
6. 三环境物理隔离：Agent 为 `dev-swarm-agent` / `std-swarm-agent` / `prod-swarm-agent`，Harbor 凭据为 `harbor-dev-cred` / `harbor-std-cred` / `harbor-prod-cred`（最小权限，用后 logout）。

## 6. 目录结构

```
devops/
├── Jenkinsfile-dev               # Dev Job：构建 + 推送 + 部署 + 触发 Std
├── Jenkinsfile-std               # Std Job：Retag dev→std + 部署
├── Jenkinsfile-prod              # Prod Job：Retag std→prod + 记录 Tag + 部署
├── Jenkinsfile-prod-rollback     # 回滚 Job：直接部署历史镜像
├── docker/Dockerfile             # 多阶段构建：Maven 编译 → JRE 运行
├── docker-compose/               # 三环境 Swarm compose（image 由参数注入）
│   ├── docker-compose-dev.yml
│   ├── docker-compose-std.yml
│   └── docker-compose-prod.yml
└── README.md
```

## 7. Jenkins 配置要求

- **Agent**：上述 3 个 Swarm Manager Agent + `master`（Tag 历史文件读写）。
- **凭据**：`git-cred`、`harbor-dev-cred`、`harbor-std-cred`、`harbor-prod-cred`。
- **Job**：4 个 Pipeline Job，Script Path 分别指向当前目录下 4 个 Jenkinsfile。
- **Shared Library**：无需配置（本次变更取消）。

## 8. 注意事项

- 时间戳精确到秒（`yyyyMMddHHmmss`）：同日、同 VERSION、同 commit 的重复构建也得到不同 tag；dev-job 已 `disableConcurrentBuilds()` 串行化，同秒并发撞 tag 的概率可忽略。
- dev-job 触发 std-job 时通过 `IMAGE_REF` 字符串参数传递镜像全称，Std/Prod 均依赖该参数解析出 namespace 与 tag。
- VERSION 与分支相互独立：切换 branch 不改变 VERSION 的拼接规则。
