# Redis To'liq Kurs — Under the Hood

> Redis'ni ichidan — Single-Threaded Event Loop, Data Structures, Persistence (RDB/AOF), Caching Strategies, Distributed Locks va Cluster darajasida o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Talab: avval bitta asosiy database va API qurib ko‘ring. Redis’ni har narsaga cache sifatida emas, o‘lchanadigan latency yoki boshqa mos ehtiyoj uchun tanlang.

## Mundarija

### QISM 1: REDIS ARXITEKTURASI VA DATA STRUCTURES
- [Bo'lim 1: Redis Ichidan — Single-Threaded Model, Resp Protocol va Memory Encoding](01-architecture.md)
- [Bo'lim 2: Data Structures — String, Hash, List, Set, Sorted Set (ZSET), HyperLogLog, Streams](02-data-structures.md)
- [Bo'lim 3: Persistence (RDB vs AOF), Eviction Policies va Memory Optimizatsiya](03-persistence-eviction.md)

### QISM 2: CACHING, CONCURRENCY VA DISTRIBUTED PATTERNS
- [Bo'lim 4: Caching Patterns — Cache-Aside, Write-Through, Stampede, Penetration & Avalanche](04-caching-patterns.md)
- [Bo'lim 5: Atomicity — Transactions (`MULTI/EXEC`), Lua Scripting va Rate Limiting](05-lua-rate-limiting.md)
- [Bo'lim 6: Distributed Locks (`SET NX PX`, Redlock) va Pub/Sub vs Redis Streams](06-locks-streams.md)

### QISM 3: HIGH AVAILABILITY VA SCALING
- [Bo'lim 7: Replication, Redis Sentinel va Redis Cluster (Hash Slots 16384)](07-sentinel-cluster.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
