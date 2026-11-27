# NoSQL Course — Mavzular Ro'yxati

---

### `01-document-mongodb.md` — Document Databases (MongoDB)
**Sub-sectionlar:**
- BSON formati (JSON dan farqi, tiplar, size overhead)
- WiredTiger storage engine (Document-level locking, Cache, Checkpoints, Compression)
- Indekslar (B-Tree, Compound, Multikey, TTL, Partial, ESR qoidasi)
- Aggregation Pipeline (`$match`, `$group`, `$lookup`, `$unwind`) va optimizatsiya

### `02-modeling-transactions.md` — Modeling va Transactions
**Sub-sectionlar:**
- Embedding (Denormalization) vs Referencing (Normalization)
- 16 MB hujjat limiti, Unbounded Arrays muammosi, Bucket / Outlier pattern
- Multi-Document ACID Transactions (MongoDB 4.0+ Replica Set talabi, WriteConflict)

### `03-key-value-dynamodb.md` — DynamoDB
**Sub-sectionlar:**
- Partition Key (PK) va Sort Key (SK), Hash-based partitioning, Hot Partition muammosi
- LSI vs GSI (Eventual consistency, Projection)
- Single-Table Design va Access Patterns (RCU/WCU hisoblash)

### `04-wide-column-cassandra.md` — Wide-Column (Cassandra)
**Sub-sectionlar:**
- Masterless Peer-to-Peer arxitektura va Consistent Hashing (Token Ring)
- LSM-Tree write path (CommitLog -> Memtable -> SSTable) va Compaction
- Tunable Consistency (`ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL`) va `R + W > N`
- Tombstones va Anti-patterns (queue sifatida ishlatish)

### `05-sql-vs-nosql.md` — SQL vs NoSQL Trade-offs
**Sub-sectionlar:**
- Schema-on-Write vs Schema-on-Read
- Joins, ACID, Sharding, Scaling xarajatlari
- Qachon PostgreSQL, qachon MongoDB/DynamoDB/Cassandra tanlanadi
