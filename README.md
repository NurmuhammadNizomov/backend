# Backend Engineering Guide

Junior+ dan Senior darajagacha backend tizimlarining ishlash prinsiplari, arxitektura qarorlari va production muammolarini tahlil qiluvchi qo'llanma.

Har bir bo'limda uchta qism bor: nazariy kurs (`00-index.md`), mustaqil o'rganish rejasi (`plan.md`) va suhbat savollari (`interview/00-index.md`).

---

## 1. Runtime va Frameworklar

| Mavzu | Qamrov | Bo'limlar |
|---|---|---|
| **Node.js** | V8, libuv, Event Loop, Streams, Worker Threads, Memory/GC | [Kurs](nodejs/00-index.md) · [Reja](nodejs/plan.md) · [Interview](nodejs/interview/00-index.md) |
| **Express.js** | Middleware pipeline, xavfsizlik, production sozlamalari | [Kurs](express/00-index.md) · [Reja](express/plan.md) · [Interview](express/interview/00-index.md) |
| **Fastify** | Encapsulation, schema serialization, plugin arxitekturasi | [Kurs](fastify/00-index.md) · [Reja](fastify/plan.md) · [Interview](fastify/interview/00-index.md) |
| **NestJS** | IoC/DI container, request lifecycle, CQRS, mikroservislar | [Kurs](nestjs/00-index.md) · [Reja](nestjs/plan.md) · [Interview](nestjs/interview/00-index.md) |

## 2. Ma'lumotlar Bazasi, Qidiruv va Testlash

| Mavzu | Qamrov | Bo'limlar |
|---|---|---|
| **PostgreSQL** | MVCC, WAL, B-Tree/GIN/GiST indekslar, Query Planner, Locking, Partitioning | [Kurs](postgresql/00-index.md) · [Reja](postgresql/plan.md) · [Interview](postgresql/interview/00-index.md) |
| **NoSQL** | MongoDB, DynamoDB, Cassandra, data modeling, sharding va CAP tanlovlari | [Kurs](nosql/00-index.md) · [Reja](nosql/plan.md) · [Interview](nosql/interview/00-index.md) |
| **Redis** | Data structures, RDB/AOF, caching patternlar, distributed lock, Cluster | [Kurs](redis/00-index.md) · [Reja](redis/plan.md) · [Interview](redis/interview/00-index.md) |
| **ClickHouse** | MergeTree oilasi, ORDER BY/PARTITION BY, Materialized Views, Kafka ingest | [Kurs](clickhouse/00-index.md) · [Reja](clickhouse/plan.md) · [Interview](clickhouse/interview/00-index.md) |
| **OpenSearch** | Index mappings, analyzer/tokenizer, Query DSL, PostgreSQL sinxronizatsiyasi | [Kurs](opensearch/00-index.md) · [Reja](opensearch/plan.md) · [Interview](opensearch/interview/00-index.md) |
| **Testing** | Unit, Integration, Testcontainers, Contract va Load testing | [Kurs](testing/00-index.md) · [Reja](testing/plan.md) · [Interview](testing/interview/00-index.md) |

## 3. Arxitektura, Messaging va Workflow

| Mavzu | Qamrov | Bo'limlar |
|---|---|---|
| **System Design** | CAP/PACELC, Clean Architecture/DDD, Saga, Outbox, Circuit Breaker | [Kurs](system-design/00-index.md) · [Reja](system-design/plan.md) · [Interview](system-design/interview/00-index.md) |
| **API Protokollari** | OpenAPI/Swagger, WebSockets, SSE, gRPC, GraphQL | [Kurs](api-protocols/00-index.md) · [Reja](api-protocols/plan.md) · [Interview](api-protocols/interview/00-index.md) |
| **RabbitMQ** | AMQP 0-9-1, Exchange turlari, Prefetch/QoS, DLX, Quorum Queues | [Kurs](rabbitmq/00-index.md) · [Reja](rabbitmq/plan.md) · [Interview](rabbitmq/interview/00-index.md) |
| **Apache Kafka** | Commit log, Partitions, Consumer Groups, Rebalancing, ISR, Exactly-Once | [Kurs](kafka/00-index.md) · [Reja](kafka/plan.md) · [Interview](kafka/interview/00-index.md) |
| **Temporal** | Durable execution, Workflows, Activities, Signals, Saga pattern | [Kurs](temporal/00-index.md) · [Reja](temporal/plan.md) · [Interview](temporal/interview/00-index.md) |

## 4. Infratuzilma va Deploy

| Mavzu | Qamrov | Bo'limlar |
|---|---|---|
| **Docker** | Namespaces, cgroups, OverlayFS, multi-stage build, networking, security | [Kurs](docker/00-index.md) · [Reja](docker/plan.md) · [Interview](docker/interview/00-index.md) |
| **Kubernetes** | Pod, Deployment, Service, Ingress, ConfigMap/Secret, Probes, HPA | [Kurs](kubernetes/00-index.md) · [Reja](kubernetes/plan.md) · [Interview](kubernetes/interview/00-index.md) |
| **CI/CD** | GitHub Actions, GitLab CI, caching, secrets, Blue-Green/Canary deploy | [Kurs](cicd/00-index.md) · [Reja](cicd/plan.md) · [Interview](cicd/interview/00-index.md) |
