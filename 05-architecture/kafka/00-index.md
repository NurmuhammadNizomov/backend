# Apache Kafka To'liq Kurs — Under the Hood

> Apache Kafka'ni ichidan — Distributed Commit Log, Partitions, Consumer Groups & Rebalancing, ISR, Exactly-Once Semantics va Kafka Streams darajasida o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Oldindan kerak: messaging, partition/order va distributed system asoslari. Oddiy notification yuborish uchun Kafka tanlamang; katta event oqimiga haqiqiy ehtiyoj borligini tekshiring.

## Mundarija

### QISM 1: DISTRIBUTED COMMIT LOG VA ASOSLAR
- [Bo'lim 1: Kafka Arxitekturasi — Topics, Partitions, Segments va Zero-Copy](01-architecture-storage.md)
- [Bo'lim 2: Brokers, KRaft (ZooKeeper'siz) va Replication (Leader, Follower, ISR)](02-replication-kraft.md)

### QISM 2: PRODUCER VA CONSUMER ICHIDAN
- [Bo'lim 3: Producer Ichidan — Partitioner, Batching, Compression, `acks` va Idempotence](03-producer-internals.md)
- [Bo'lim 4: Consumer Groups, Offsets, Heartbeats va Rebalancing (CooperativeSticky)](04-consumer-rebalancing.md)
- [Bo'lim 5: Delivery Semantics — At-Most-Once, At-Least-Once va Exactly-Once (EOS)](05-delivery-semantics.md)

### QISM 3: SENIOR STREAMING, CONNECT VA OPERATIONS
- [Bo'lim 6: Schema Registry (Avro/Protobuf) va Schema Evolution](06-schema-registry.md)
- [Bo'lim 7: Dead Letter Topics (DLT), Error Handling va Retry Strategies](07-error-handling-dlt.md)
- [Bo'lim 8: Kafka Connect (CDC / Debezium) va Kafka Streams Asoslari](08-connect-streams.md)
- [Bo'lim 9: Performance Tuning, Lag Monitoring va Production Pitfalls](09-operations-tuning.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
