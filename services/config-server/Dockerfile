# syntax=docker/dockerfile:1
# Build context: repository root. All reactor POMs are needed even with -pl.
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /workspace
COPY mvnw pom.xml ./
COPY .mvn .mvn
COPY services/common/pom.xml services/common/pom.xml
COPY services/discovery/pom.xml services/discovery/pom.xml
COPY services/config-server/pom.xml services/config-server/pom.xml
COPY services/auth/pom.xml services/auth/pom.xml
COPY services/user/pom.xml services/user/pom.xml
COPY services/api-gateway/pom.xml services/api-gateway/pom.xml
COPY services/catalog/pom.xml services/catalog/pom.xml
COPY services/booking/pom.xml services/booking/pom.xml
COPY services/payment/pom.xml services/payment/pom.xml
COPY services/queue/pom.xml services/queue/pom.xml
COPY services/notification/pom.xml services/notification/pom.xml
COPY services/common/src services/common/src
COPY services/config-server/src services/config-server/src
# CI tests on the runner (including Testcontainers) before publishing.
RUN --mount=type=cache,target=/root/.m2 \
    sed -i 's/\r$//' mvnw && chmod +x mvnw && \
    ./mvnw -B -ntp -pl services/config-server -am package -DskipTests && \
    cp services/config-server/target/*.jar /workspace/app.jar

FROM eclipse-temurin:21-jre-alpine AS runtime
WORKDIR /app
RUN addgroup -S -g 10001 appgroup && \
    adduser -S -u 10001 -G appgroup appuser && chown appuser:appgroup /app
COPY --from=builder --chown=10001:10001 /workspace/app.jar /app/app.jar
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError"
USER 10001:10001
EXPOSE 8888
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
