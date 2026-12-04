# ClickHouse Kursi

> Katta hajmdagi analitik ma'lumotlarni ustunli (columnar) saqlash va tezkor agregatsiya qilish bo'yicha qo'llanma.

---


## Avval shu yerdan boshlang

Oldindan kerak: SQL, aggregation va data modeling. ClickHouse analitik yuklama uchun mo‘ljallangan; uni transaction ishlatadigan asosiy OLTP bazasining to‘g‘ridan-to‘g‘ri o‘rniga qo‘ymang.

## Mundarija

### QISM 1: ASOSLAR VA SAQLASH MEXANIZMI
- [Bo'lim 1: Ustunli (Columnar) vs Qatorli (OLTP) Baza Farqi](01-columnar-storage.md)
- [Bo'lim 2: MergeTree Oilasi — MergeTree, ReplacingMergeTree, SummingMergeTree](02-mergetree-engines.md)
- [Bo'lim 3: Primary Key (ORDER BY), Granules va Sparse Index](03-primary-key-granules.md)

### QISM 2: PRODUCTION VA INTEGRATSIYA
- [Bo'lim 4: Partitioning, TTL va Disk Boshqaruvi](04-partitioning-ttl.md)
- [Bo'lim 5: Materialized Views va AggregatingMergeTree](05-materialized-views.md)
- [Bo'lim 6: Kafka → ClickHouse Batch Ingest va Query Optimizatsiyasi](06-kafka-ingest.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
