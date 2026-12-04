# Redis Course — Mavzular Ro'yxati

---

### QISM 1: REDIS ARXITEKTURASI VA DATA STRUCTURES (Bo'lim 1-3)

### `01-architecture.md` — Redis Ichidan
**Sub-sectionlar:**
- Single-threaded Event Loop + I/O Multiplexing (`epoll`) + Threaded I/O (Redis 6+)
- `KEYS *` nega production'da taqiqlangan (`SCAN` alternativasi)
- Pipelining (RTT kamaytirish)

**Keyingi bo'limga ilova:** → `02-data-structures.md` — Redis ma'lumot turlari va Time Complexity.

### `02-data-structures.md` — Data Structures
**Sub-sectionlar:**
- String (SDS), Hash (ziplist/listpack), List, Set, ZSET (Skip List — `O(log N)`)
- HyperLogLog (unique visitors `O(1)` 12KB), Bitmap, Geospatial (`GEOADD`)
- Redis Streams (`XADD`, `XREADGROUP`, Consumer Groups)

**Keyingi bo'limga ilova:** → `03-persistence-eviction.md` — RDB, AOF va LRU/LFU.

### `03-persistence-eviction.md` — Persistence va Eviction
**Sub-sectionlar:**
- RDB (`BGSAVE` — `fork()` + Copy-on-Write) vs AOF (`appendfsync`: `always`, `everysec`, `no`)
- `maxmemory-policy`: `allkeys-lru`, `allkeys-lfu`, `volatile-lru`, `noeviction`

**Keyingi bo'limga ilova:** → `04-caching-patterns.md` — Caching muammolari va yechimlari.

---

### QISM 2: CACHING, CONCURRENCY VA DISTRIBUTED PATTERNS (Bo'lim 4-6)

### `04-caching-patterns.md` — Caching Patterns
**Sub-sectionlar:**
- Cache-Aside (Lazy Loading), Read-Through, Write-Through, Write-Behind
- **Cache Stampede (Thundering Herd)** — mutex lock / probabilistic early expiration
- **Cache Penetration** (Bloom Filter / null caching) va **Cache Avalanche** (TTL jitter)

**Keyingi bo'limga ilova:** → `05-lua-rate-limiting.md` — Lua va Rate Limiting.

### `05-lua-rate-limiting.md` — Lua Scripting va Rate Limiting
**Sub-sectionlar:**
- `MULTI/EXEC` + `WATCH` (Optimistic locking) vs Lua Scripts (atomik bajarilish)
- Sliding Window Log / Token Bucket Rate Limiter Lua'da

**Keyingi bo'limga ilova:** → `06-locks-streams.md` — Distributed Locks.

### `06-locks-streams.md` — Distributed Locks va Pub/Sub
**Sub-sectionlar:**
- `SET key val NX PX 30000` + Lua bilan xavfsiz unlock (token tekshirish)
- Redlock algoritmi va Martin Kleppmann tanqidi (fencing tokens!)
- Pub/Sub (fire-and-forget) vs Redis Streams (persistent + consumer groups)

**Keyingi bo'limga ilova:** → `07-sentinel-cluster.md` — Sentinel va Cluster.

---

### QISM 3: HIGH AVAILABILITY VA SCALING (Bo'lim 7)

### `07-sentinel-cluster.md` — Sentinel va Redis Cluster
**Sub-sectionlar:**
- Master-Replica async replication
- Redis Sentinel (Quorum, Automatic Failover)
- Redis Cluster (16384 hash slots, `CRC16(key) % 16384`, Hash Tags `{user:1}`)
