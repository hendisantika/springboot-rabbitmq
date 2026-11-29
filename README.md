# springboot-rabbitmq

[![Java CI with Maven](https://github.com/hendisantika/springboot-rabbitmq/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/springboot-rabbitmq/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-6DB33F?logo=springboot)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3-FF6600?logo=rabbitmq)

Simple demo of messaging with **Spring Boot** and **RabbitMQ**:

* **Producer** will send messages to **RabbitMQ Exchanges** with a *routingKey*.
  **RabbitMQ** uses routingKey to determine which queues for routing messages.
* **Consumer** listens on a **RabbitMQ Queue** to receive messages.

```
HTTP GET /send?msg=..  ┌──────────┐  exchange: hendi.direct   ┌──────────┐  queue: hendi.queue  ┌──────────┐
──────────────────────▶│ Producer │──────────────────────────▶│ RabbitMQ │─────────────────────▶│ Consumer │
      (port 8080)      └──────────┘  key: hendi.routingkey    └──────────┘                      └──────────┘
                                                                                                  (port 8081)
```

## Tech Stack

| Component    | Version                                    |
|--------------|--------------------------------------------|
| Java         | 25 (Temurin)                               |
| Spring Boot  | 4.2.x (`spring-boot-starter-rabbitmq`, `spring-boot-starter-webmvc`) |
| Build tool   | Maven                                      |
| Test         | JUnit 5 (Jupiter)                          |
| Broker       | RabbitMQ 3 (management, via Docker Compose)|

## Project Structure

```
.
├── docker-compose.yml               # RabbitMQ broker + management UI
├── springboot-rabbitmq-producer     # REST endpoint that publishes messages
└── springboot-rabbitmq-consumer     # @RabbitListener that consumes messages
```

## Prerequisites

* JDK 25
* Maven 3.9+
* Docker & Docker Compose

## How to Run

1. Clone the repository

   ```shell
   git clone https://github.com/hendisantika/springboot-rabbitmq.git
   cd springboot-rabbitmq
   ```

2. Start RabbitMQ

   ```shell
   docker compose up -d
   ```

   Management UI: http://localhost:15672 (user: `guest`, password: `guest`)

3. Create the binding in RabbitMQ (via Management UI → *Exchanges* / *Queues*):
    * Exchange `hendi.direct` (type `direct`)
    * Queue `hendi.queue`
    * Bind `hendi.queue` to `hendi.direct` with routing key `hendi.routingkey`

4. Run the consumer (port `8081`)

   ```shell
   mvn spring-boot:run -f springboot-rabbitmq-consumer/pom.xml
   ```

5. Run the producer (port `8080`)

   ```shell
   mvn spring-boot:run -f springboot-rabbitmq-producer/pom.xml
   ```

6. Send a message

   ```shell
   curl "http://localhost:8080/send?msg=Hello-RabbitMQ"
   ```

   The consumer console prints:

   ```
   Received Message: Hello-RabbitMQ
   ```

## Configuration

| Module   | Property                   | Default            |
|----------|----------------------------|--------------------|
| both     | `spring.rabbitmq.host`     | `localhost`        |
| both     | `spring.rabbitmq.port`     | `5672`             |
| producer | `hendi.rabbitmq.exchange`  | `hendi.direct`     |
| producer | `hendi.rabbitmq.routingkey`| `hendi.routingkey` |
| consumer | `hendi.rabbitmq.queue`     | `hendi.queue`      |

## Build & Test

```shell
mvn -B verify -f springboot-rabbitmq-producer/pom.xml
mvn -B verify -f springboot-rabbitmq-consumer/pom.xml
```

Tests do not require a running RabbitMQ broker.

## CI/CD & Dependency Updates

* **GitHub Actions** (`.github/workflows/maven.yml`) builds and tests both modules on JDK 25 for every push / pull request
  to `master`, and submits the dependency graph to GitHub.
* **Dependabot** (`.github/dependabot.yml`) checks weekly for Maven, GitHub Actions and Docker Compose updates, with
  grouped pull requests and labels.

## Author

**Hendi Santika** — [s.id/hendisantika](https://s.id/hendisantika) · Telegram [@hendisantika34](https://t.me/hendisantika34)
