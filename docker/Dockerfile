## 多阶段构建：Java Spring Boot 应用镜像
## 仅由 Jenkinsfile-dev 调用；Std/Prod/Rollback 只做 Retag 或直接部署，不重新构建
## 构建参数 BUILD_VERSION 由 Pipeline 传入完整 tag（如 v1.0.0-20261202143000-a1b2c3d）

## ===== Build Stage =====
FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /build

# 先复制 pom.xml，利用缓存层加速依赖下载
COPY pom.xml ./
RUN mvn -B -q dependency:go-offline

COPY src ./src
RUN mvn -B -q clean package -DskipTests

## ===== Runtime Stage =====
FROM eclipse-temurin:17-jre

ARG BUILD_VERSION=unknown
LABEL org.opencontainers.image.title="myapp" \
      org.opencontainers.image.version="${BUILD_VERSION}" \
      org.opencontainers.image.description="Java Spring Boot application"

# 健康检查需要 curl（Dockerfile HEALTHCHECK 与 Swarm healthcheck 共用同一命令）
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app
COPY --from=builder /build/target/*.jar /app/app.jar
RUN chown -R appuser:appuser /app
USER appuser

EXPOSE 8080

ENV TZ=Asia/Shanghai \
    JAVA_OPTS="-Xms512m -Xmx1024m"

HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
    CMD curl -fsS http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
