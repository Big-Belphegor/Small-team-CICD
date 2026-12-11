# small-team-devops

Jenkins CI/CD for Java Spring Boot（v2）。
Dev 构建镜像 → Std/Prod 通过 Retag 晋升 → Docker Swarm 双节点部署，Harbor 按命名空间隔离。

- 无 Shared Library：4 个 `Jenkinsfile` 自包含，不依赖 Global Pipeline Libraries
- 镜像 tag 不可变，禁止 `latest`
- 仅 dev-job 构建镜像；std/prod 只做 Retag，回滚只做部署

## 目录结构

```
xycy-devops/
├── Jenkinsfile-dev              # Dev Job：构建 + 推送 dev + 部署 dev-stack + 触发 std-job
├── Jenkinsfile-std              # Std Job：Retag dev→std + 部署 std-stack
├── Jenkinsfile-prod             # Prod Job：Retag std→prod + 记录上一版本 + 部署 prod-stack
├── Jenkinsfile-prod-rollback    # 回滚 Job：拉取历史镜像 + 部署 prod-stack
├── docker/Dockerfile            # 多阶段构建：Maven 编译 → JRE 运行
├── docker-compose/              # 三环境 Swarm 部署文件（镜像由 IMAGE_REF 注入）
│   ├── docker-compose-dev.yml
│   ├── docker-compose-std.yml
│   └── docker-compose-prod.yml
├── REQUIREMENTS.md              # 精简需求文档
└── README.md
```

## 镜像命名规范

格式：`{registry}/{namespace}/{repo}:v{version}-{yyyyMMddHHmmss}-{git短哈希7位}`

```
harbor.example.com/dev/myapp:v1.0.0-20261202143000-a1b2c3d
harbor.example.com/std/myapp:v1.0.0-20261202143000-a1b2c3d   # 晋升后：namespace 变，tag 不变
harbor.example.com/prod/myapp:v1.0.0-20261202143000-a1b2c3d
```

| 字段 | 来源 |
|---|---|
| registry | `harbor.example.com` |
| namespace | `dev` / `std` / `prod` |
| repo | `myapp` |
| version | 手动输入 `1.0.0`，流水线自动补 `v` 前缀 |
| time | 构建时刻 `yyyyMMddHHmmss`（精确到秒） |
| shortHash | `git rev-parse --short=7 HEAD` |

拼接：`TAG="v${VERSION}-$(date +%Y%m%d%H%M%S)-$(git rev-parse --short=7 HEAD)"`

> 时间戳精确到秒：同日、同 VERSION、同 commit 重复构建也会得到不同 tag。dev-job 已启用 `disableConcurrentBuilds()`，同秒撞 tag 的概率可忽略；若需绝对唯一，可再拼 `BUILD_NUMBER`。

## Job 参数与流程

### dev-job（`Jenkinsfile-dev`）

| 参数 | 默认值 | 说明 |
|---|---|---|
| `BRANCH` | `develop` | 代码分支；输入其他分支（如 `release/1.0.0`）自动覆盖默认值；留空回退 `develop` |
| `VERSION` | 空 | 必填，手动输入 `1.0.0` 形式；误带 `v` 前缀会自动去除；为空或格式非法直接失败 |

流程：Checkout（按 `BRANCH`）→ 校验 VERSION → 解析 tag → Maven 打包 → Docker 构建 → 推送 dev 命名空间 → 部署 dev-stack → 等待副本全部就绪 → 触发 `std-job` 并传 `IMAGE_REF`。

### std-job（`Jenkinsfile-std`）

参数：`IMAGE_REF`（dev-job 自动传入，或手动填写 dev 命名空间镜像全称）。
流程：解析校验 → Retag `dev→std`（pull → tag → push）→ 部署 std-stack → 清理本地镜像。若入参已在 std 命名空间则跳过 Retag。

### prod-job（`Jenkinsfile-prod`）

参数：`IMAGE_REF`（std 命名空间镜像全称，手动触发）。
流程：解析校验 → 读取当前 prod 运行镜像 → 记录上一版本到历史文件 → Retag `std→prod` → 部署 prod-stack。

### prod-rollback-job（`Jenkinsfile-prod-rollback`）

参数：`IMAGE_REF`（prod 命名空间历史镜像，建议从历史记录中挑选）。
流程：展示最近 10 条部署记录 → 校验命名空间 → `docker pull` → 部署 prod-stack。**无构建、无 Retag。**

## Jenkins 配置

### Agent

| Label | 用途 |
|---|---|
| `dev-swarm-agent` | Dev Swarm Manager |
| `std-swarm-agent` | Std Swarm Manager |
| `prod-swarm-agent` | Prod Swarm Manager |
| `master` | 读写 `$JENKINS_HOME/data/xycy-prod-tag-history.txt`（prod-job、prod-rollback-job 使用），需有 `sh` 与可用 executor |

### Credential

| ID | 权限 |
|---|---|
| `git-cred` | Git 仓库读 |
| `harbor-dev-cred` | dev 命名空间 push |
| `harbor-std-cred` | std 命名空间 push + dev 命名空间 pull |
| `harbor-prod-cred` | prod 命名空间 push + std 命名空间 pull |

最小权限：每个 Job 只用本环境凭据，`docker login` 后于 `finally` 中 `logout`。

### Job 创建

4 个 Pipeline Job，Pipeline script from SCM，Script Path 分别填写：

```
Jenkinsfile-dev
Jenkinsfile-std
Jenkinsfile-prod
Jenkinsfile-prod-rollback
```

无需任何 Shared Library 配置。

## Swarm 部署配置

三份 compose 文件统一包含：

- `replicas: 2` + `max_replicas_per_node: 1`：双节点各 1 副本
- `update_config`：`parallelism: 1`、`delay: 10s`、`failure_action: rollback`
- `order: stop-first`：与 `max_replicas_per_node: 1` 配套，避免 `start-first` 因无空位长期 Pending
- `healthcheck`：`/actuator/health`，`start_period` 60s（prod 90s）
- 日志轮转：json-file，含 `max-size` / `max-file`
- 资源限制与预留

镜像通过 `IMAGE_REF` 环境变量注入，`docker stack deploy` 读取进程环境完成替换；配合 `--with-registry-auth` 让 worker 节点可拉取私有仓库镜像。

## 上一版本记录与回滚

`prod-job` 在部署前把「当前运行镜像」与「本次上线镜像」追加写入：

```
$JENKINS_HOME/data/xycy-prod-tag-history.txt
```

格式：`时间 \t 上一版本 \t 本次上线`，仅保留最近 20 条。`prod-rollback-job` 会打印最近 10 条供选择。

## 自定义

各 Jenkinsfile 的 `environment` 块中可调整：

- `IMAGE_REGISTRY`（默认 `harbor.example.com`）
- `IMAGE_REPO`（默认 `myapp`）
- `GIT_REPO_URL`
- `COMPOSE_FILE` / `STACK_NAME`
- Agent label 与 Credential ID

Dockerfile 的 `BUILD_VERSION` 由 dev-job 传入完整 tag，便于镜像内追溯版本。
