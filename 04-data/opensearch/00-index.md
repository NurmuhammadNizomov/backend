# OpenSearch Kursi

> Full-text qidiruv, loglar tahlili va PostgreSQL ma'lumotlarini tezkor indekslash bo'yicha qo'llanma.

---


## Avval shu yerdan boshlang

Oldindan kerak: SQL database, index va qidiruv talabini tushunish. OpenSearch qidiruv/indexlash qatlami; asosiy transaction bazasini almashtirishi shart emas.

## Mundarija

### QISM 1: INDEKSLASH VA QIDIRUV ASOSLARI
- [Bo'lim 1: Inverted Index, Shardlar va Replikalar](01-inverted-index-shards.md)
- [Bo'lim 2: Mapping, Analyzers va Tokenizers (Lotin/Kirill/Autocomplete)](02-mapping-analyzers.md)
- [Bo'lim 3: Query DSL — match, term, bool, fuzzy va Pagination](03-query-dsl.md)

### QISM 2: PRODUCTION VA SINXRONIZATSIYA
- [Bo'lim 4: Aggregations, Highlighting va Relevance Tuning](04-aggregations-relevance.md)
- [Bo'lim 5: PostgreSQL → OpenSearch Sinxronizatsiyasi (Outbox & Bulk API)](05-sync-bulk.md)
- [Bo'lim 6: Index Alias, Zero-Downtime Reindex va ILM/ISM](06-reindex-ism.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
