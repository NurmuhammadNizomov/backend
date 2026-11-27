# Backend Engineering Guide

Junior+ dan Senior darajagacha backend tizimlarining ishlash prinsiplari, arxitektura qarorlari va production muammolarini tahlil qiluvchi qo'llanma.

Mavzular o'rganish ketma-ketligi bo'yicha 7 bosqichga ajratilgan. Har bir bo'limda nazariy kurs (`00-index.md`), o'rganish rejasi (`plan.md`) va suhbat savollari (`interview/00-index.md`) bor.

---

## 0. Til Asoslari (JavaScript va TypeScript)

| # | Mavzu | Qamrov | Bo'limlar |
|---|---|---|---|
| 0.1 | **JavaScript** | Execution Context, Closures, Prototypes, Event Loop, Async/Await, Memory | [Kurs](js/00-index.md) · [Reja](js/plan.md) · [Interview](js/interview/00-index.md) |
| 0.2 | **TypeScript** | Type System, Generics, Utility Types, Conditional Types, Narrowing | [Kurs](ts/00-index.md) · [Reja](ts/plan.md) · [Interview](ts/interview/00-index.md) |

## 1. Runtime va Backend Frameworklar

| # | Mavzu | Qamrov | Bo'limlar |
|---|---|---|---|
| 1.1 | **Node.js** | V8, libuv, Event Loop, Streams, Worker Threads, Memory/GC | [Kurs](nodejs/00-index.md) · [Reja](nodejs/plan.md) · [Interview](nodejs/interview/00-index.md) |
| 1.2 | **Express.js** | Middleware pipeline, Express 4/5, xavfsizlik, production sozlamalari | [Kurs](express/00-index.md) · [Reja](express/plan.md) · [Interview](express/interview/00-index.md) |
| 1.3 | **Fastify** | `find-my-way`, `fast-json-stringify`, encapsulation, TypeBox | [Kurs](fastify/00-index.md) · [Reja](fastify/plan.md) · [Interview](fastify/interview/00-index.md) |
| 1.4 | **NestJS** | IoC/DI container, request lifecycle, CQRS, mikroservislar | [Kurs](nestjs/00-index.md) · [Reja](nestjs/plan.md) · [Interview](nestjs/interview/00-index.md) |

## 2. API Protokollari va Hujjatlashtirish

| # | Mavzu | Qamrov | Bo'limlar |
|---|---|---|---|
| 2.1 | **API Protokollari** | REST, OpenAPI/Swagger, WebSockets, SSE, gRPC, GraphQL | [Kurs](api-protocols/00-index.md) · [Reja](api-protocols/plan.md) · [Interview](api-protocols/interview/00-index.md) |

## 3. Ma'lumotlar Bazasi, Kesh va Qidiruv

| # | Mavzu | Qamrov | Bo'limlar |
|---|---|---|---|
| 3.1 | **PostgreSQL (SQL)** | MVCC, WAL, B-Tree/GIN/GiST, EXPLAIN, Locking, Partitioning, PgBouncer | [Kurs](postgresql/00-index.md) · [Reja](postgresql/plan.md) · [Interview](postgresql/interview/00-index.md) |
| 3.2 | **NoSQL** | MongoDB, DynamoDB, Cassandra, data modeling, sharding, CAP | [Kurs](nosql/00-index.md) · [Reja](nosql/plan.md) · [Interview](nosql/interview/00-index.md) |
| 3.3 | **Redis** | Data structures, RDB/AOF, caching patternlar, Redlock, Cluster | [Kurs](redis/00-index.md) · [Reja](redis/plan.md) · [Interview](redis/interview/00-index.md) |
| 3.4 | **ClickHouse** | MergeTree oilasi, ORDER BY/PARTITION BY, Materialized Views, Kafka ingest | [Kurs](clickhouse/00-index.md) · [Reja](clickhouse/plan.md) · [Interview](clickhouse/interview/00-index.md) |
| 3.5 | **OpenSearch** | Inverted index, mappings, analyzers, Query DSL, Bulk sync | [Kurs](opensearch/00-index.md) · [Reja](opensearch/plan.md) · [Interview](opensearch/interview/00-index.md) |

## 4. Testlash va Sifat Nazorati

| # | Mavzu | Qamrov | Bo'limlar |
|---|---|---|---|
| 4.1 | **Testing** | Unit, Integration, Testcontainers, Contract va Load testing | [Kurs](testing/00-index.md) · [Reja](testing/plan.md) · [Interview](testing/interview/00-index.md) |

## 5. Messaging, Workflow va System Design

| # | Mavzu | Qamrov | Bo'limlar |
|---|---|---|---|
| 5.1 | **RabbitMQ** | AMQP 0-9-1, Exchange turlari, Prefetch/QoS, DLX, Quorum Queues | [Kurs](rabbitmq/00-index.md) · [Reja](rabbitmq/plan.md) · [Interview](rabbitmq/interview/00-index.md) |
| 5.2 | **Apache Kafka** | Commit log, Partitions, Consumer Groups, Rebalancing, ISR, Exactly-Once | [Kurs](kafka/00-index.md) · [Reja](kafka/plan.md) · [Interview](kafka/interview/00-index.md) |
| 5.3 | **Temporal** | Durable execution, Workflows, Activities, Signals, Saga pattern | [Kurs](temporal/00-index.md) · [Reja](temporal/plan.md) · [Interview](temporal/interview/00-index.md) |
| 5.4 | **System Design** | CAP/PACELC, Clean Architecture/DDD, Saga, Outbox, Circuit Breaker | [Kurs](system-design/00-index.md) · [Reja](system-design/plan.md) · [Interview](system-design/interview/00-index.md) |

## 6. DevOps va Infratuzilma

| # | Mavzu | Qamrov | Bo'limlar |
|---|---|---|---|
| 6.1 | **Git** | Blob/Tree/Commit, Merge vs Rebase, Reflog, Bisect, Worktree, Hooks | [Kurs](git/00-index.md) · [Reja](git/plan.md) · [Interview](git/interview/00-index.md) |
| 6.2 | **Docker** | Namespaces, cgroups, OverlayFS, multi-stage build, networking, security | [Kurs](docker/00-index.md) · [Reja](docker/plan.md) · [Interview](docker/interview/00-index.md) |
| 6.3 | **Kubernetes** | Pod, Deployment, Service, Ingress, ConfigMap/Secret, Probes, HPA | [Kurs](kubernetes/00-index.md) · [Reja](kubernetes/plan.md) · [Interview](kubernetes/interview/00-index.md) |
| 6.4 | **CI/CD** | GitHub Actions, GitLab CI, caching, secrets, Blue-Green/Canary, Prometheus/Loki | [Kurs](cicd/00-index.md) · [Reja](cicd/plan.md) · [Interview](cicd/interview/00-index.md) |
| 6.5 | **AWS** | EC2, S3, EBS vs Instance Store, VPC, Route 53, CloudFront, IAM, CloudWatch | [Kurs](aws/00-index.md) · [Reja](aws/plan.md) · [Interview](aws/interview/00-index.md) |
