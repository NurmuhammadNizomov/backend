# System Design Course — Mavzular Ro'yxati

---

### QISM 1: DISTRIBUTED SYSTEMS ASOSLARI (Bo'lim 1-3)

### `01-distributed-fundamentals.md` — Scalability, CAP & PACELC
**Sub-sectionlar:**
- Vertical vs Horizontal scaling, Stateless vs Stateful services
- Latency (p50, p95, p99 — Tail Latency) vs Throughput (RPS)
- CAP teoremasi (CP vs AP) va PACELC (tarmoq uzilmaganda Latency vs Consistency)

**Keyingi bo'limga ilova:** → `02-load-balancing-hashing.md` — Trafikni taqsimlash.

### `02-load-balancing-hashing.md` — Load Balancing va Consistent Hashing
**Sub-sectionlar:**
- L4 (TCP/UDP) vs L7 (HTTP/gRPC) Load Balancing
- Round Robin, Least Connections, IP Hash, Consistent Hashing (Virtual Nodes)

**Keyingi bo'limga ilova:** → `03-consistency-consensus.md` — Consistency modellari.

### `03-consistency-consensus.md` — Consistency Models
**Sub-sectionlar:**
- Strong, Sequential, Causal, Eventual Consistency
- Read-your-own-writes, Monotonic reads
- Clock skew (NTP), Lamport timestamps, UUIDv7 / ULID / Snowflake ID

**Keyingi bo'limga ilova:** → `04-clean-architecture-ddd.md` — Kod arxitekturasi.

---

### QISM 2: API VA APPLICATION ARXITEKTURASI (Bo'lim 4-6)

### `04-clean-architecture-ddd.md` — Clean Architecture va DDD
**Sub-sectionlar:**
- Domain, Application, Infrastructure, Presentation qatlamlari (Dependency Rule)
- Entity, Value Object, Aggregate, Repository, Domain Events
- Anemic Domain Model vs Rich Domain Model

**Keyingi bo'limga ilova:** → `05-api-protocols.md` — API protokollari.

### `05-api-protocols.md` — REST, GraphQL, gRPC, WebSockets & SSE
**Sub-sectionlar:**
- REST (HTTP semantics, HATEOAS, versioning)
- GraphQL (N+1 muammosi va DataLoader)
- gRPC (HTTP/2 + Protobuf — ichki servislar orasida)
- Short/Long Polling vs SSE vs WebSockets (horizontal scaling bilan Redis Pub/Sub)

**Keyingi bo'limga ilova:** → `06-api-patterns.md` — Idempotency va Pagination.

### `06-api-patterns.md` — API Patterns
**Sub-sectionlar:**
- Idempotency-Key header (to'lov va buyurtmalarda ikki marta yechib olishni oldini olish)
- Offset pagination (`OFFSET/LIMIT` muammolari) vs Keyset/Cursor pagination

**Keyingi bo'limga ilova:** → `07-monolith-microservices.md` — Monolith vs Microservices.

---

### QISM 3: MICROSERVICES VA HIGHLOAD PATTERNS (Bo'lim 7-10)

### `07-monolith-microservices.md` — Modular Monolith vs Microservices
**Sub-sectionlar:**
- Qachon Modular Monolith yaxshiroq (Conway's Law, network latency, distributed debugging)
- API Gateway, BFF (Backend for Frontend), Service Mesh

**Keyingi bo'limga ilova:** → `08-saga-outbox.md` — Distributed transactions.

### `08-saga-outbox.md` — Saga va Transactional Outbox
**Sub-sectionlar:**
- Nega 2PC (Two-Phase Commit) zamonaviy mikroservislarda ishlatilmaydi
- Saga: Choreography (Event-driven) vs Orchestration (State machine) va Compensating transactions
- Dual-Write muammosi va Transactional Outbox + Debezium CDC

**Keyingi bo'limga ilova:** → `09-resilience.md` — Xatolarga chidamlilik.

### `09-resilience.md` — Resilience Patterns
**Sub-sectionlar:**
- Cascading failures va Thundering Herd
- Timeout, Exponential Backoff + Full Jitter, Circuit Breaker (Closed/Open/Half-Open), Bulkhead

**Keyingi bo'limga ilova:** → `10-case-studies.md` — Amaliy System Design.

### `10-case-studies.md` — System Design Case Studies
**Sub-sectionlar:**
- Case 1: High-Throughput URL Shortener (Base62, Redis, Sharding)
- Case 2: Real-Time Taxi Dispatch / Driver Tracking (Geohash/PostGIS, WebSockets, Kafka)
- Case 3: Financial Payment & Ledger System (Double-entry bookkeeping, Idempotency, Serializable/Locks)
