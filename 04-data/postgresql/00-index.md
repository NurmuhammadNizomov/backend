# PostgreSQL Kursi — Under the Hood

> PostgreSQL ichki mexanizmlarini — MVCC, WAL, B-Tree/GIN/GiST indekslar, Query Planner, Locking va Replication darajasida o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Boshlashdan oldin [SQL poydevori](../sql/00-index.md)ni o‘qing. Bu kurs PostgreSQL’ning chuqur ishlashiga bag‘ishlangan; yangi o‘rganuvchi avval CRUD, join, transaction va oddiy index bilan mashq qilsin.

## Mundarija

### QISM 1: STORAGE VA TRANSACTIONS ICHIDAN
- [Bo'lim 1: PostgreSQL Arxitekturasi — Process Model, Shared Buffers va Pages](01-architecture.md)
- [Bo'lim 2: MVCC (Multi-Version Concurrency Control), Tuple Visibility va Vacuum](02-mvcc-vacuum.md)
- [Bo'lim 3: WAL (Write-Ahead Logging), Checkpoints va Crash Recovery](03-wal-recovery.md)
- [Bo'lim 4: Transactions, Isolation Levels va Anomalies (Phantom, Skew)](04-isolation-levels.md)
- [Bo'lim 5: Locks, Deadlocks va `SELECT FOR UPDATE SKIP LOCKED`](05-locking.md)

### QISM 2: INDEXING VA QUERY OPTIMIZATION
- [Bo'lim 6: Index Turlari — B-Tree, Hash, GIN, GiST, BRIN](06-indexes.md)
- [Bo'lim 7: Composite, Partial, Covering (INCLUDE) va Expression Indexes](07-advanced-indexes.md)
- [Bo'lim 8: Query Planner, Statistics va `EXPLAIN (ANALYZE, BUFFERS)`](08-query-planner.md)
- [Bo'lim 9: Join Algoritmlari — Nested Loop, Hash Join, Merge Join](09-joins-cte.md)

### QISM 3: SCALING, PARTITIONING VA PRODUCTION
- [Bo'lim 10: Table Partitioning (Range, List, Hash) va Archiving](10-partitioning.md)
- [Bo'lim 11: Connection Pooling — PgBouncer (Session vs Transaction Mode)](11-connection-pooling.md)
- [Bo'lim 12: Replication (Streaming, Logical), Failover va Sharding](12-replication-sharding.md)
- [Bo'lim 13: Schema Design, Migrations (Zero-Downtime) va `psql` Mastery](13-migrations-psql.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
