# ClickHouse — Mavzular Rejasi

---

### `01-columnar-storage.md` — Ustunli Saqlash
- Row-oriented (PostgreSQL) va Column-oriented (ClickHouse) disk I/O farqi
- Siqish (LZ4, ZSTD) va vektorli (SIMD) hisoblash
- Nima uchun ClickHouse'da `UPDATE`/`DELETE` qimmat va kam ishlatiladi

### `02-mergetree-engines.md` — MergeTree Oilasi
- Background parts merge jarayoni va `OPTIMIZE TABLE`
- `ReplacingMergeTree` (deduplikatsiya va `FINAL` narxi)
- `SummingMergeTree` va `CollapsingMergeTree`

### `03-primary-key-granules.md` — Primary Key va Sparse Index
- 8192 qatorli granule tuzilishi
- `ORDER BY` ustunlari tartibini to'g'ri tanlash (past kardinaldan yuqoriga)
- Data skipping indexes (`minmax`, `set`, `bloom_filter`)

### `04-partitioning-ttl.md` — Partitioning va TTL
- `PARTITION BY toYYYYMM(created_at)` — partlar sonini nazorat qilish ("Too many parts" xatosi)
- TTL orqali eski ma'lumotlarni o'chirish yoki sovuq diskka ko'chirish

### `05-materialized-views.md` — Materialized Views
- Insert paytida ishlaydigan trigger-view mantig'i
- `AggregatingMergeTree` (`uniqState` / `uniqMerge`) bilan real-time metrikalar

### `06-kafka-ingest.md` — Kafka Ingest va Optimizatsiya
- Batch insert (10k–100k qator) vs kichik insertlar
- Kafka Engine + Materialized View orqali event pipeline qurish
- `system.query_log` bilan sekin so'rovlarni tahlil qilish
