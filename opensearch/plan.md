# OpenSearch — Mavzular Rejasi

---

### `01-inverted-index-shards.md` — Inverted Index va Shardlar
- B-Tree (`LIKE '%...%'`) muammosi vs Inverted Index
- Primary Shard va Replica Shard (nima uchun primary shardlar sonini keyin o'zgartirib bo'lmaydi)
- Near Real-Time (NRT) qidiruv va `refresh_interval`

### `02-mapping-analyzers.md` — Mapping va Analyzers
- `text` vs `keyword` maydonlari (exact filter vs full-text search)
- Character filter → Tokenizer → Token filter zanjiri
- Edge N-gram bilan tezkor autocomplete qurish

### `03-query-dsl.md` — Query DSL
- Query Context (score hisoblanadi) vs Filter Context (cache qilinadi)
- `bool` (`must`, `filter`, `should`, `must_not`), `fuzziness: "AUTO"`
- `from/size` vs `search_after` (chuqur pagination muammosi)

### `04-aggregations-relevance.md` — Aggregations va Relevance
- BM25 scoring formulasi va `boost` berish
- Bucket (`terms`, `date_histogram`) va Metric agregatsiyalar

### `05-sync-bulk.md` — Sinxronizatsiya va Bulk API
- PostgreSQL o'zgarishlarini Outbox / Kafka worker orqali OpenSearch'ga uzatish
- `_bulk` API bilan batch yozish va partial failure qayta ishlash

### `06-reindex-ism.md` — Reindex va ISM
- Index Alias orqali zero-downtime mapping yangilash
- Index State Management (ISM): eski log indekslarini aylantirish va o'chirish
