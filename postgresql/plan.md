# PostgreSQL Course — Mavzular Ro'yxati

---

### QISM 1: STORAGE VA TRANSACTIONS ICHIDAN (Bo'lim 1-5)

### `01-architecture.md` — PostgreSQL Arxitekturasi
**Sub-sectionlar:**
- Process-per-connection modeli (Postmaster, Backend process, Background workers)
- Memory arxitekturasi: `shared_buffers`, `work_mem`, `maintenance_work_mem`, OS Page Cache
- 8KB Heap Page tuzilishi (PageHeader, Line Pointers, Tuple, TOAST)

**Keyingi bo'limga ilova:** → `02-mvcc-vacuum.md` — `xmin`, `xmax` va Dead Tuples.

### `02-mvcc-vacuum.md` — MVCC va Vacuum
**Sub-sectionlar:**
- `xmin`, `xmax`, `ctid` — qator versiyalari qanday saqlanadi
- Readers never block writers, writers never block readers
- Dead tuples, Table Bloat va `VACUUM` vs `VACUUM FULL`
- Autovacuum tuning va Transaction ID (XID) Wraparound muammosi

**Keyingi bo'limga ilova:** → `03-wal-recovery.md` — WAL va crash recovery.

### `03-wal-recovery.md` — WAL va Checkpoints
**Sub-sectionlar:**
- Write-Ahead Log (`pg_wal`) nima uchun kerak (Sequential I/O vs Random I/O)
- LSN (Log Sequence Number), `wal_buffers`, `synchronous_commit`
- Checkpoints (`checkpoint_timeout`, `max_wal_size`) va Full Page Writes (FPW)

**Keyingi bo'limga ilova:** → `04-isolation-levels.md` — Isolation darajalari.

### `04-isolation-levels.md` — Transactions va Isolation Levels
**Sub-sectionlar:**
- Read Uncommitted, Read Committed, Repeatable Read, Serializable (SSI)
- Anomalies: Dirty Read, Non-Repeatable Read, Phantom Read, Write Skew
- Optimistic vs Pessimistic locking

**Keyingi bo'limga ilova:** → `05-locking.md` — Row-level, Table-level va Advisory locks.

### `05-locking.md` — Locks va Deadlocks
**Sub-sectionlar:**
- Table locks (`ACCESS SHARE` dan `ACCESS EXCLUSIVE` gacha) — `ALTER TABLE` nega jadvalni bloklaydi
- Row locks (`FOR UPDATE`, `FOR NO KEY UPDATE`, `FOR SHARE`, `SKIP LOCKED`, `NOWAIT`)
- Advisory locks (`pg_advisory_lock`) — distributed lock sifatida
- Deadlock detection va lock queue (`pg_stat_activity`, `pg_locks`)

**Keyingi bo'limga ilova:** → `06-indexes.md` — Indekslar dunyosi.

---

### QISM 2: INDEXING VA QUERY OPTIMIZATION (Bo'lim 6-9)

### `06-indexes.md` — Index Turlari
**Sub-sectionlar:**
- B-Tree ichki tuzilishi (Root, Branch, Leaf pages, `O(log N)`)
- GIN (Inverted Index — JSONB, Array, Full-Text Search `tsvector`)
- GiST (Geospatial PostGIS, Range types, Exclusion constraints)
- BRIN (Block Range Index — append-only katta jadvallar uchun)

**Keyingi bo'limga ilova:** → `07-advanced-indexes.md` — Murakkab indekslar.

### `07-advanced-indexes.md` — Advanced Indexes
**Sub-sectionlar:**
- Composite index ustunlar tartibi (Selectivity va Equality-before-Range qoidasi)
- Partial index (`WHERE deleted_at IS NULL`), Expression index (`LOWER(email)`)
- Covering index (`INCLUDE (...)`) va Index-Only Scan (Visibility Map)

**Keyingi bo'limga ilova:** → `08-query-planner.md` — Query Planner va EXPLAIN.

### `08-query-planner.md` — Query Planner va EXPLAIN
**Sub-sectionlar:**
- Parser → Analyzer → Rewriter → Planner/Optimizer → Executor
- `pg_statistic` va `ANALYZE` — Planner qanday qilib Seq Scan vs Index Scan tanlaydi
- `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` o'qish: `actual time`, `rows`, `loops`, `shared hit/read`

**Keyingi bo'limga ilova:** → `09-joins-cte.md` — Joinlar va CTE.

### `09-joins-cte.md` — Join Algoritmlari va CTE
**Sub-sectionlar:**
- Nested Loop Join vs Hash Join vs Merge Join
- `CTE` (`WITH`) materialized vs inlined (PG 12+), Recursive CTE
- Window Functions (`ROW_NUMBER`, `RANK`, `LAG/LEAD`, `OVER (PARTITION BY ...)`)

**Keyingi bo'limga ilova:** → `10-partitioning.md` — Katta jadvallarni bo'lish.

---

### QISM 3: SCALING, PARTITIONING VA PRODUCTION (Bo'lim 10-13)

### `10-partitioning.md` — Table Partitioning
**Sub-sectionlar:**
- Declarative Partitioning: Range (vaqt bo'yicha), List, Hash
- Partition Pruning (Static va Dynamic) va `ATTACH`/`DETACH PARTITION CONCURRENTLY`

**Keyingi bo'limga ilova:** → `11-connection-pooling.md` — Connection pooling.

### `11-connection-pooling.md` — PgBouncer va Connection Pooling
**Sub-sectionlar:**
- Nega har bir PostgreSQL connection ~5-10MB RAM yeydi va context switching muammosi
- PgBouncer: Session vs Transaction vs Statement pooling mode
- Prepared statements muammosi Transaction pooling'da

**Keyingi bo'limga ilova:** → `12-replication-sharding.md` — Replication va Sharding.

### `12-replication-sharding.md` — Replication va Sharding
**Sub-sectionlar:**
- Physical Streaming Replication (Primary → Standby, Sync vs Async)
- Logical Replication (Publication/Subscription, Zero-downtime major upgrade)
- Read/Write splitting va Sharding (Citus / application-level)

**Keyingi bo'limga ilova:** → `13-migrations-psql.md` — Zero-downtime migratsiyalar.

### `13-migrations-psql.md` — Zero-Downtime Migrations va `psql`
**Sub-sectionlar:**
- `CREATE INDEX CONCURRENTLY`, `NOT VALID` + `VALIDATE CONSTRAINT`
- Expand & Contract pattern (ustun nomini o'zgartirish / o'chirish)
- `lock_timeout` va `statement_timeout` qo'yish qoidasi
- `psql` pro buyruqlari (`\dx`, `\d+`, `\watch`, `\timing`, `\copy`)
