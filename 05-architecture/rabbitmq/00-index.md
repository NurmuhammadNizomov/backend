# RabbitMQ To'liq Kurs — Under the Hood

> RabbitMQ message brokerini AMQP 0-9-1 protokoli, Exchange turlari, Prefetch/QoS, Dead Letter Exchange, Quorum Queues va Outbox Pattern darajasida o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Oldindan kerak: API, database transaction va asinxron task ehtiyojini tushunish. Avval event, queue, retry va idempotency’ni sodda misolda ishlating.

## Mundarija

### QISM 1: AMQP PROTOKOLI VA ASOSIY ARXITEKTURA
- [Bo'lim 1: RabbitMQ Arxitekturasi — Connection, Channel va AMQP 0-9-1](01-architecture-amqp.md)
- [Bo'lim 2: Exchange Turlari — Direct, Fanout, Topic, Headers va Default](02-exchanges-bindings.md)
- [Bo'lim 3: Queues, Durability, Persistence va Lazy Queues](03-queues-persistence.md)

### QISM 2: ISHONCHLILIK VA FLOW CONTROL
- [Bo'lim 4: Publisher Confirms, Mandatory Flag va Returns](04-publisher-reliability.md)
- [Bo'lim 5: Consumer Ack, Nack, Reject va Prefetch (QoS) Tuning](05-consumer-ack-qos.md)
- [Bo'lim 6: Dead Letter Exchange (DLX), TTL va Exponential Backoff Retry](06-dlx-retry.md)

### QISM 3: HIGH AVAILABILITY VA SENIOR PATTERNS
- [Bo'lim 7: Clustering, Quorum Queues (Raft) vs Classic Mirrored Queues](07-clustering-quorum.md)
- [Bo'lim 8: Idempotency, Transactional Outbox Pattern va RPC over RabbitMQ](08-senior-patterns.md)
- [Bo'lim 9: Monitoring, Memory Alarms, Backpressure va RabbitMQ vs Kafka](09-operations.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
