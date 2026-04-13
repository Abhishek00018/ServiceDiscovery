# ServiceDiscovery (Eureka Server)

This project runs a **Spring Cloud Netflix Eureka Server** that acts as a central service registry for a microservice ecosystem.

## Purpose

In a distributed system, service instances can scale up/down and change host/port frequently. This app provides a single discovery point so clients can resolve services dynamically instead of hardcoding network locations.

## What this project can do

- Start a Eureka server (`@EnableEurekaServer`)
- Maintain a service registry of instances that register themselves
- Provide discovery metadata so client services can find each other
- Expose Eureka dashboard/API endpoints provided by Spring Cloud Netflix

## Current behavior in this repository

Based on `src/main/resources/application.properties`:

- App name: `ServiceDiscovery`
- Port: `server.port=${SERVER_PORT}` (requires `SERVER_PORT` env var unless overridden)
- `eureka.client.register-with-eureka=false`
- `eureka.client.fetch-registry=false`

These settings are correct for a standalone registry server: it does not register to another Eureka server and does not fetch remote registries.

## Tech stack

- Java 17
- Spring Boot 3.3.3
- Spring Cloud 2023.0.3
- Maven wrapper (`./mvnw`)

## How to use

### 1) Prerequisites

- JDK 17 available on your machine
- Maven is optional (wrapper is included)

### 2) Run locally

```bash
cd /Users/abhisheksharma/IdeaProjects/ServiceDiscovery
export SERVER_PORT=8761
./mvnw spring-boot:run
```

### 3) Verify it started

Open in browser:

- `http://localhost:8761/`

You should see the Eureka server UI when startup is successful.

### 4) Package and run jar

```bash
cd /Users/abhisheksharma/IdeaProjects/ServiceDiscovery
./mvnw clean package
export SERVER_PORT=8761
java -jar target/ServiceDiscovery-0.0.1-SNAPSHOT.jar
```

## How other services use this registry

A client microservice typically:

1. Includes Eureka client dependency.
2. Sets `eureka.client.service-url.defaultZone=http://localhost:8761/eureka/`.
3. Registers itself on startup.
4. Uses logical service names to call peers through discovery.

## Configuration tips

- To avoid env var dependency for local dev, you can change to:
  - `server.port=${SERVER_PORT:8761}`
- For non-local environments, supply `SERVER_PORT` via shell, container env, or deployment config.

## Testing

This project currently includes a basic Spring context-load test:

- `src/test/java/com/clipboard/servicediscovery/ServiceDiscoveryApplicationTests.java`

Run tests:

```bash
cd /Users/abhisheksharma/IdeaProjects/ServiceDiscovery
./mvnw test
```

## Troubleshooting

- **App fails on startup with port placeholder error**:
  - Ensure `SERVER_PORT` is set before running.
- **Port already in use**:
  - Set a different `SERVER_PORT`.
- **Services not appearing in dashboard**:
  - Verify each client points to `http://<host>:<port>/eureka/`.

## Reference

- Existing template docs: `HELP.md`
- Eureka reference: https://docs.spring.io/spring-cloud-netflix/docs/current/reference/html/#spring-cloud-eureka-server

