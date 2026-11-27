# Bo'lim 6: Kafka → ClickHouse Batch Ingest va Query Optimizatsiyasi

ClickHouse ga ma'lumot yozishda eng ko'p uchraydigan xato — har bir HTTP so'rov yoki har bir event kelganda alohida `INSERT` yuborish. Bu tizimni tezda ishdan chiqaradi.

---

## 1. Batch Insert (10k–100k qator) vs Kichik Insertlar

Har bir `INSERT` ClickHouse'da:
- Yangi part papkasini yaratadi.
- Ustun fayllarini ochadi, siqadi va yozadi.
- `primary.idx` va mark fayllarini yozadi.
- `fsync` qiladi.

Agar sekundiga 1000 ta bitta qatorli `INSERT` yuborsangiz, sekundiga 1000 ta part hosil bo'ladi va darhol **"Too many parts"** xatosi chiqadi.

**To'g'ri yondashuv:**
- Bir marta `INSERT` da kamida **10,000 – 100,000 qator** yuborish (yoki har 1–5 sekundda buferni flush qilish).
- Agar ilova tarafda batching qilish qiyin bo'lsa, ClickHouse'ning **Async Inserts** (`async_insert = 1`, `wait_for_async_insert = 1`) rejimini yoqish mumkin: ClickHouse kichik insertlarni xotirada yig'ib, bitta part qilib diskka yozadi.

---

## 2. Kafka Engine + Materialized View Pipeline

Kafka'dan ma'lumot olish uchun alohida consumer yozish shart emas (yoki ClickHouse'ning o'zidagi `Kafka` engine'dan foydalanish mumkin).

Bu arxitektura 3 ta qismdan iborat:
1. **Kafka Engine jadvali** — faqat Kafka topic'dan o'qish uchun oqim (ma'lumot saqlamaydi).
2. **MergeTree jadvali** — doimiy saqlash uchun.
3. **Materialized View** — Kafka jadvalidan o'qib, MergeTree jadvaliga yozib turuvchi ko'prik.

```sql
-- 1. Kafka stream jadvali
CREATE TABLE kafka_events_queue (
    user_id UInt64,
    event_name String,
    ts DateTime64(3)
) ENGINE = Kafka
SETTINGS
    kafka_broker_list = 'kafka-1:9092,kafka-2:9092',
    kafka_topic_list = 'user_events',
    kafka_group_name = 'ch_events_consumer',
    kafka_format = 'JSONEachRow',
    kafka_num_consumers = 4,
    kafka_max_block_size = 65536;

-- 2. Doimiy saqlash jadvali
CREATE TABLE events (
    user_id UInt64,
    event_name LowCardinality(String),
    ts DateTime64(3)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(ts)
ORDER BY (event_name, ts);

-- 3. Ko'prik (Materialized View)
CREATE MATERIALIZED VIEW mv_kafka_to_events
TO events
AS SELECT
    user_id,
    event_name,
    ts
FROM kafka_events_queue;
```

### Muhim jihatlar
- `kafka_num_consumers` topicdagi partitionlar sonidan oshmasligi kerak.
- ClickHouse `kafka_max_block_size` (65,536 qator) yoki `stream_flush_interval_ms` (default 7.5 sekund) bo'yicha katta batchlar bilan o'qiydi va offsetni commit qiladi.
- Agar JSON ichida noto'g'ri formatdagi bitta xabar kelsa, butun batch to'xtab qolishi mumkin. Buni oldini olish uchun `kafka_handle_error_mode = 'stream'` (yoki `'dead_letter_queue'`) sozlamasini yoqib, xato xabarlarni alohida jadvalga yo'naltirish kerak.
- **Alternativa:** Juda murakkab transformatsiyalar yoki bir nechta topicni boyitish kerak bo'lsa, Go/Rust consumer yoki Vector/Kafka Connect orqali batchlab HTTP/Native protokol bilan yozish nazoratni osonlashtiradi.

---

## 3. `system.query_log` bilan Sekin So'rovlarni Tahlil Qilish

ClickHouse bajarilgan har bir so'rov statistikasini `system.query_log` jadvaliga yozib boradi. Sekin yoki ko'p xotira yeydigan so'rovlarni topish uchun:

```sql
SELECT
    query_duration_ms,
    read_rows,
    formatReadableSize(read_bytes) AS read_size,
    formatReadableSize(memory_usage) AS peak_ram,
    query
FROM system.query_log
WHERE type = 'QueryFinish'
  AND event_time >= now() - INTERVAL 1 HOUR
  AND is_initial_query = 1
ORDER BY query_duration_ms DESC
LIMIT 10;
```

### Optimizatsiya chek-listi

1. **`PREWHERE` tekshiruvi:** ClickHouse ko'pincha `WHERE` shartini avtomatik `PREWHERE` ga o'tkazadi (avval faqat filtr ustunini o'qiydi, shartga mos kelmagan granulelar uchun boshqa ustunlarni umuman o'qimaydi). Katta ustunlar (`payload String`) bilan ishlaganda `PREWHERE` ishlayotganini `EXPLAIN` orqali tekshiring.
2. **JOIN tartibi:** `FROM big_table JOIN small_table` tartibida yozing. ClickHouse o'ng tarafdagi (`small_table`) jadvalni to'liq RAM'ga yuklaydi. Agar o'ng tarafga milliard qatorli jadval tushib qolsa, `Memory limit exceeded` xatosi chiqadi.
3. **`SELECT *` dan qoching:** Ustunli bazada har bir ortiqcha ustun — alohida fayl o'qish va dekompressiya degani. Faqat kerakli ustunlarni so'rang.
4. **Katta `GROUP BY`:** Agar `GROUP BY` da millionlab unikal kalitlar bo'lsa va RAM yetmasa, `max_bytes_before_external_group_by` sozlamasi hisoblashni vaqtincha diskka tushirishga yordam beradi.

---

Oldingi bo'lim: [Bo'lim 5: Materialized Views va AggregatingMergeTree](05-materialized-views.md)  
Keyingi qadam: [Interview Savollari](interview/00-index.md)
