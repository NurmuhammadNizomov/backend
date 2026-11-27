# Advanced Backend Guide

Ushbu qo'llanma **Backend Engineering** sohasini **Junior dan Senior** darajagacha chuqur va mukammal o'rganish uchun mo'ljallangan. Bu yerda siz shunchaki sintaksis yoki oddiy CRUD emas, balki runtime, framework, ma'lumotlar bazasi, message broker, konteynerizatsiya va CI/CD tizimlarining **ichki ishlash mexanizmlari (Under the Hood)**, arxitektura qarorlari va production muammolarini hal qilish usullari bilan tanishasiz.

> Struktura: har bir bo'limda **Darslik (Tutorial)**, **Mustaqil O'rganish Rejasi (Research Plan)** va **[Junior+] dan [Senior] gacha Suhbat Savollari (Interview)** mavjud.

---

## 1. Runtime & Backend Frameworks

### Node.js

Node.js runtime'ning ichki mexanizmlari (V8, libuv, Event Loop, Streams, Worker Threads, Memory/GC):

- 📚 Darslik (Tutorial): [Kirish va Mundarija](nodejs/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](nodejs/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](nodejs/interview/00-index.md) — Junior+ dan Senior darajagacha texnik suhbat savollari.

### Express.js

Express.js arxitekturasi, middleware pipeline, xavfsizlik va production hardening:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](express/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](express/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](express/interview/00-index.md) — Texnik suhbat savollari.

### Fastify

Fastify'ning yuqori unumdorlik sirlari, encapsulation, schema serialization va plugin arxitekturasi:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](fastify/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](fastify/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](fastify/interview/00-index.md) — Texnik suhbat savollari.

### NestJS

NestJS enterprise arxitekturasi, IoC/DI container, request lifecycle, CQRS va mikroservislar:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](nestjs/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](nestjs/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](nestjs/interview/00-index.md) — Texnik suhbat savollari.

---

## 2. Database & Testing

### PostgreSQL (psql)

PostgreSQL ichki tuzilishi: MVCC, WAL, B-Tree/GIN/GiST indekslar, Query Planner, Locking, Partitioning va Replication:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](postgresql/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](postgresql/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](postgresql/interview/00-index.md) — Texnik suhbat savollari.

### Redis

Redis ichki tuzilishi, data structures, RDB/AOF persistence, caching patternlar, distributed locks va Redis Cluster:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](redis/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](redis/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](redis/interview/00-index.md) — Texnik suhbat savollari.

### Testing (Unit, Integration, E2E, Load)

Backend testlash strategiyasi: Unit, Integration, Testcontainers, Contract Testing va Load Testing:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](testing/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](testing/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](testing/interview/00-index.md) — Texnik suhbat savollari.

---

## 3. System Design & Architecture (Senior Level)

### System Design, Clean Architecture & Highload

Distributed systems (CAP/PACELC), Clean Architecture/DDD, Saga & Outbox, Circuit Breaker va real case study'lar:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](system-design/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](system-design/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](system-design/interview/00-index.md) — Texnik suhbat savollari.

---

## 4. Infrastructure, CI/CD & Message Brokers

### Docker

Linux namespaces, cgroups, OverlayFS, multi-stage build, networking, volumes va container security:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](docker/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](docker/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](docker/interview/00-index.md) — Texnik suhbat savollari.

### CI/CD

GitHub Actions, GitLab CI, artifact caching, secrets boshqaruvi, Blue-Green/Canary deploy va observability:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](cicd/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](cicd/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](cicd/interview/00-index.md) — Texnik suhbat savollari.

### RabbitMQ

AMQP 0-9-1 protokoli, Exchange turlari, Prefetch/QoS, Dead Letter Exchange (DLX), Quorum Queues va Outbox pattern:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](rabbitmq/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](rabbitmq/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](rabbitmq/interview/00-index.md) — Texnik suhbat savollari.

### Apache Kafka

Distributed commit log, Partitions, Consumer Groups & Rebalancing, ISR, Exactly-Once Semantics va Kafka Streams:

- 📚 Darslik (Tutorial): [Kirish va Mundarija](kafka/00-index.md) — Nazariy va amaliy bilimlarni o'z ichiga olgan to'liq kurs.
- 🗺️ Research Plan: [Mustaqil O'rganish Rejasi](kafka/plan.md) — Mavzularni mustaqil tadqiq qilib o'rganish rejasi.
- 💼 Interview: [Suhbat Savollari](kafka/interview/00-index.md) — Texnik suhbat savollari.
