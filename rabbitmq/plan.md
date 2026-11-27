# RabbitMQ Course — Mavzular Ro'yxati

---

### QISM 1: AMQP PROTOKOLI VA ASOSIY ARXITEKTURA (Bo'lim 1-3)

### `01-architecture-amqp.md` — RabbitMQ Arxitekturasi
**Sub-sectionlar:**
- Erlang/BEAM VM asosidagi broker arxitekturasi
- TCP Connection vs Channel (multiplexing) — nega har bir so'rovga yangi Connection ochmaslik kerak
- Virtual Hosts (`vhost`), Users va Permissions

**Keyingi bo'limga ilova:** → `02-exchanges-bindings.md` — Routing va Exchange turlari.

### `02-exchanges-bindings.md` — Exchange Turlari va Bindings
**Sub-sectionlar:**
- Producer → Exchange → Binding → Queue oqimi (producer hech qachon queue'ga to'g'ridan-to'g'ri yozmaydi)
- `direct`, `fanout`, `topic` (`*` vs `#`), `headers`, `consistent-hash` va Alternate Exchange (`AE`)

**Keyingi bo'limga ilova:** → `03-queues-persistence.md` — Xabarlarni diskda saqlash.

### `03-queues-persistence.md` — Queues va Persistence
**Sub-sectionlar:**
- `durable: true` (queue metadata) vs `persistent: true` (`deliveryMode: 2` message)
- Queue memory vs disk paging, Lazy Queues va Classic vs Quorum

**Keyingi bo'limga ilova:** → `04-publisher-reliability.md` — Xabar yo'qolmasligini kafolatlash.

---

### QISM 2: ISHONCHLILIK VA FLOW CONTROL (Bo'lim 4-6)

### `04-publisher-reliability.md` — Publisher Confirms
**Sub-sectionlar:**
- Confirm mode (`ConfirmChannel`) vs AMQP Transactions (nega Confirm tezroq)
- `mandatory: true` va `basic.return` — unroutable xabarlarni ushlash

**Keyingi bo'limga ilova:** → `05-consumer-ack-qos.md` — Consumer tomonida ishonchlilik.

### `05-consumer-ack-qos.md` — Consumer Ack va Prefetch (QoS)
**Sub-sectionlar:**
- `noAck: true` (auto-ack) xavfi vs manual `ack` / `nack` / `reject`
- `requeue: true` poison pill (infinite loop) muammosi
- `channel.prefetch(N)` — fair dispatch va consumer memory protection

**Keyingi bo'limga ilova:** → `06-dlx-retry.md` — Xato xabarlarni qayta ishlash.

### `06-dlx-retry.md` — DLX, TTL va Retry Patternlar
**Sub-sectionlar:**
- Dead Letter Exchange (`x-dead-letter-exchange`) qachon ishga tushadi (reject, TTL, max-length)
- Per-queue TTL vs Per-message TTL (Head-of-Line Blocking muammosi!)
- Delayed Message Plugin vs Multi-tier Retry Queues (10s → 1m → 10m → Parking Lot)

**Keyingi bo'limga ilova:** → `07-clustering-quorum.md` — Cluster va Quorum Queues.

---

### QISM 3: HIGH AVAILABILITY VA SENIOR PATTERNS (Bo'lim 7-9)

### `07-clustering-quorum.md` — Clustering va Quorum Queues
**Sub-sectionlar:**
- RabbitMQ Cluster (metadata sync vs queue data)
- Quorum Queues (Raft consensus) — split-brain himoyasi va `x-delivery-limit`
- Streams in RabbitMQ (append-only log, non-destructive reads)

**Keyingi bo'limga ilova:** → `08-senior-patterns.md` — Distributed patterns.

### `08-senior-patterns.md` — Senior Patterns
**Sub-sectionlar:**
- At-least-once delivery va Idempotent Consumer (deduplication table / Redis)
- Transactional Outbox Pattern (DB + RabbitMQ atomikligi)
- Request-Reply (RPC) over RabbitMQ (`replyTo`, `correlationId`)

**Keyingi bo'limga ilova:** → `09-operations.md` — Production operations.

### `09-operations.md` — Monitoring va RabbitMQ vs Kafka
**Sub-sectionlar:**
- Memory/Disk Watermarks (`vm_memory_high_watermark`) va Flow Control (publisher block)
- RabbitMQ (Smart Broker / Dumb Consumer) vs Kafka (Dumb Broker / Smart Consumer)
