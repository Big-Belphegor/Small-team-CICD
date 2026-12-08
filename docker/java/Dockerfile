FROM harbor.dev.local:8090/dev/baseimage:v1.0.0
ARG JAR_PATH
ARG SERVICE_NAME
WORKDIR /app
COPY ${JAR_PATH}/${SERVICE_NAME}.jar /app/
ENV SPRING_APPLICATION_JSON='{"server":{"shutdown":"graceful"},"spring":{"lifecycle":{"timeout-per-shutdown-phase":"25s"}}}'