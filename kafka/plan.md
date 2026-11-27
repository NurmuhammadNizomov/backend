# Apache Kafka Course — Mavzular Ro'yxati

---

### QISM 1: DISTRIBUTED COMMIT LOG VA ASOSLAR (Bo'lim 1-2)

### `01-architecture-storage.md` — Kafka Arxitekturasi va Storage
**Sub-sectionlar:**
- Append-only Commit Log tuzilishi (Topic → Partition → Segment `.log`, `.index`, `.timeindex`)
- Kafka nega juda tez: Sequential Disk I/O, OS Page Cache, `sendfile()` Zero-Copy
- Log Retention (time/size) vs Log Compaction (`cleanup.policy=compact`, tombstone)

**Keyingi bo'limga ilova:** → `02-replication-kraft.md` — Replication, ISR va KRaft.

### `02-replication-kraft.md` — Replication va KRaft
**Sub-sectionlar:**
- Leader & Follower replicas, In-Sync Replicas (ISR) va High Watermark (HW)
- `min.insync.replicas` + `acks=all` formulasi
- `unclean.leader.election.enable=false` — ma'lumot yo'qolishini oldini olish
- ZooKeeper → KRaft (Raft-based metadata quorum) o'tishi

**Keyingi bo'limga ilova:** → `03-producer-internals.md` — Producer ichki mexanizmi.

---

### QISM 2: PRODUCER VA CONSUMER ICHIDAN (Bo'lim 3-5)

### `03-producer-internals.md` — Producer Ichidan
**Sub-sectionlar:**
- Keyed vs Keyless partitioning (Murmur2 hash, Sticky Partitioner)
- `batch.size`, `linger.ms`, `compression.type` (`lz4`, `zstd`, `snappy`)
- `acks=0`, `acks=1`, `acks=all`
- `enable.idempotence=true` (PID + Sequence Number) va `max.in.flight.requests.per.connection`

**Keyingi bo'limga ilova:** → `04-consumer-rebalancing.md` — Consumer Groups va Rebalancing.

### `04-consumer-rebalancing.md` — Consumer Groups va Rebalancing
**Sub-sectionlar:**
- Partition-to-Consumer mapping (nega Consumer soni > Partition soni bo'lsa ortiqcha consumerlar bekor turadi)
- `__consumer_offsets` ichki topigi, Auto-commit vs Manual commit
- `session.timeout.ms`, `heartbeat.interval.ms`, `max.poll.interval.ms` (rebalance bo'roni!)
- Eager (Stop-the-world) vs CooperativeStickyAssignor (Incremental rebalancing)

**Keyingi bo'limga ilova:** → `05-delivery-semantics.md` — Exactly-Once Semantics.

### `05-delivery-semantics.md` — Delivery Semantics
**Sub-sectionlar:**
- At-Most-Once, At-Least-Once, Exactly-Once (EOS)
- Kafka Transactions (`transactional.id`, `isolation.level=read_committed`) — Read-Process-Write uchun
- Kafka'dan tashqaridagi DB bilan EOS qiyinligi (Idempotency + Outbox)

**Keyingi bo'limga ilova:** → `06-schema-registry.md` — Schema Registry.

---

### QISM 3: SENIOR STREAMING, CONNECT VA OPERATIONS (Bo'lim 6-9)

### `06-schema-registry.md` — Schema Registry
**Sub-sectionlar:**
- Avro / Protobuf / JSON Schema — nega xabar ichiga schema ID yoziladi
- Compatibility turlari: `BACKWARD`, `FORWARD`, `FULL`, `NONE`

**Keyingi bo'limga ilova:** → `07-error-handling-dlt.md` — DLT va Retry.

### `07-error-handling-dlt.md` — Error Handling va DLT
**Sub-sectionlar:**
- Poison pill xabar — consumer partitionni bloklab qo'yishi
- Non-blocking Retry Topics (`retry-5s`, `retry-1m`, `dlt`) va `pause()`/`resume()`

**Keyingi bo'limga ilova:** → `08-connect-streams.md` — Debezium CDC va Streams.

### `08-connect-streams.md` — Kafka Connect (CDC) va Streams
**Sub-sectionlar:**
- Debezium (PostgreSQL WAL logical decoding → Kafka) — Dual-write muammosini yechish
- Kafka Streams: `KStream` vs `KTable`, Stateful aggregations (RocksDB)

**Keyingi bo'limga ilova:** → `09-operations-tuning.md` — Consumer Lag va Tuning.

### `09-operations-tuning.md` — Performance Tuning va Monitoring
**Sub-sectionlar:**
- Consumer Lag (`kafka-consumer-groups`, Burrow) va Backpressure
- Hot Partition muammosi (skewed keys) va partition sonini tanlash
- Node.js (`kafkajs` vs `confluent-kafka-javascript` / `node-rdkafka`)
