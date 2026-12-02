# Stage 1: Build JAR with Gradle + JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /workspace

COPY settings.gradle build.gradle ./
COPY gradle ./gradle
COPY src ./src
RUN gradle bootJar --no-daemon -x test

# Stage 2: Minimal JRE 17 runtime image (< 300 MB) running as non-root user "shop"
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

RUN addgroup -S shop && adduser -S shop -G shop
COPY --from=build --chown=shop:shop /workspace/build/libs/shoplite.jar /app/shoplite.jar

USER shop
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
