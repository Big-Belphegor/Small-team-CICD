# Oracle JDK 17 + SkyWalking Agent 基础镜像
# 构建方式：在 skywalking_docker_compose 目录下执行
#   cp ../playwith_docker_compose/jdk-17.0.18_linux-x64_bin.rpm .
#   docker build -f Dockerfile_jdk17_skywalking -t oracle-jdk17-skywalking:17.0.18 .
FROM rockylinux:8

# 设置时区为北京时间
RUN ln -sf /usr/share/zoneinfo/Asia/Shanghai /etc/localtime && \
    echo "Asia/Shanghai" > /etc/timezone

# 启用 Devel 仓库（google-noto-sans-sc-fonts 在该仓库中）
RUN yum install -y dnf-plugins-core && \
    dnf config-manager --set-enabled devel

# 安装必要的系统依赖（包括字体库）
RUN yum install -y \
    fontconfig \
    freetype \
    dejavu-sans-fonts \
    dejavu-serif-fonts \
    google-noto-cjk-fonts-common \
    google-noto-sans-cjk-ttc-fonts.noarch \
    google-noto-sans-sc-fonts \
    google-noto-serif-cjk-ttc-fonts.noarch \
    google-noto-emoji-color-fonts.noarch \
    google-noto-emoji-fonts.noarch \
    && yum clean all \
    && rm -rf /var/cache/yum

# 用 rpm -ql 定位字体文件，建立小写文件名软链接（无需 find）
RUN FONT=$(rpm -ql google-noto-sans-sc-fonts | grep -m1 'NotoSansSC-Thin.otf') && \
    test -n "$FONT" && \
    ln -s "$FONT" "$(dirname "$FONT")/noto-sans-sc-thin.otf" && \
    fc-cache -fv

# 复制 JDK RPM 包
COPY jdk-17.0.18_linux-x64_bin.rpm /tmp/

# 安装 JDK
RUN rpm -ivh --nodeps /tmp/jdk-17.0.18_linux-x64_bin.rpm && \
    rm -f /tmp/jdk-17.0.18_linux-x64_bin.rpm

# 配置环境变量
ENV JAVA_HOME=/usr/lib/jvm/jdk-17.0.18-oracle-x64
ENV PATH=$JAVA_HOME/bin:$PATH
ENV CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar

# 设置 Java headless 模式（可选，有助于减少字体问题）
ENV JAVA_OPTS="-Djava.awt.headless=true"

# 复制 SkyWalking Java Agent（agent 目录在 skywalking_docker_compose/agent/ 下）
COPY agent/skywalking-agent /app/skywalking-agent

# 验证安装
RUN java -version && \
    javac -version && \
    ls -l /app/skywalking-agent/skywalking-agent.jar && \
    rpm -ql google-noto-sans-sc-fonts | grep 'Thin.otf'

# 创建应用目录
WORKDIR /app

# 启动命令（修改为你的实际启动命令，示例已带 -javaagent）
# CMD ["java", "-javaagent:/app/skywalking-agent/skywalking-agent.jar", "-jar", "app.jar"]
CMD ["java", "-Djava.awt.headless=true", "-jar", "app.jar"]