# Bo'lim 5: Materialized Views va AggregatingMergeTree

PostgreSQL'dagi Materialized View'dan farqli o'laroq, ClickHouse'dagi Materialized View bu — **`INSERT` trigger**idir. U so'rov paytida emas, ma'lumot kiritilayotgan paytda ishlaydi va natijani alohida maqsadli jadvalga (target table) yozib boradi.

---

## 1. Materialized View Qanday Ishlaydi?

ClickHouse'da Materialized View yaratilganda:
1. Manba jadvalga (`source_table`) `INSERT` keladi.
2. Materialized View faqat **yangi kelgan blok** ustida o'zining `SELECT` so'rovini bajaradi (butun manba jadvalni qayta o'qimaydi!).
3. Natija maqsadli jadvalga (`target_table`) yoziladi.

```text
INSERT ---> [events (Source)]
                  |
                  +---> [mv_hourly_stats (Trigger)] ---> [hourly_stats (Target)]
```

**Muhim:** Agar manba jadvaldagi eski ma'lumot o'chirilsa (`DELETE` yoki `TTL`), Materialized View bunga reaksiya qilmaydi. U faqat `INSERT`ni ushlaydi.

---

## 2. `AggregatingMergeTree` va `-State` / `-Merge` Funksiyalari

Oddiy `SummingMergeTree` faqat oddiy yig'indi (`sum`) uchun ishlaydi. Lekin `uniqExact` (unikal foydalanuvchilar soni), `quantile(0.95)` (p95 latency) yoki `avg` kabi ko'rsatkichlarni ikki bosqichda qo'shib bo'lmaydi: kechagi va bugungi `avg` ning o'rtachasi umumiy `avg` ga teng emas!

Buning uchun ClickHouse **oraliq agregatsiya holati (AggregateFunction)** ni saqlaydi:
- Yozishda (`MV` ichida): `uniqState(user_id)`, `quantileState(0.95)(latency)`
- O'qishda (`SELECT` da): `uniqMerge(users_state)`, `quantileMerge(0.95)(latency_state)`

### To'liq misol: Soatlik Real-Time Metrikalar

1. Manba jadval (xom eventlar):
```sql
CREATE TABLE raw_requests (
    ts DateTime,
    endpoint LowCardinality(String),
    user_id UInt64,
    duration_ms UInt32
) ENGINE = MergeTree()
PARTITION BY toYYYYMMDD(ts)
ORDER BY (endpoint, ts)
TTL ts + INTERVAL 7 DAY;
```

2. Maqsadli jadval (`AggregatingMergeTree`):
```sql
CREATE TABLE hourly_endpoint_metrics (
    hour DateTime,
    endpoint LowCardinality(String),
    total_requests UInt64,
    unique_users AggregateFunction(uniq, UInt64),
    p95_duration AggregateFunction(quantile(0.95), UInt32)
) ENGINE = AggregatingMergeTree()
PARTITION BY toYYYYMM(hour)
ORDER BY (endpoint, hour);
```

3. Materialized View (alohida `TO hourly_endpoint_metrics` bilan yaratish eng to'g'ri amaliyot):
```sql
CREATE MATERIALIZED VIEW mv_hourly_endpoint_metrics
TO hourly_endpoint_metrics
AS SELECT
    toStartOfHour(ts) AS hour,
    endpoint,
    count() AS total_requests,
    uniqState(user_id) AS unique_users,
    quantileState(0.95)(duration_ms) AS p95_duration
FROM raw_requests
GROUP BY hour, endpoint;
```

4. Dashboarddan o'qish:
```sql
SELECT
    hour,
    endpoint,
    sum(total_requests) AS requests,
    uniqMerge(unique_users) AS dau,
    quantileMerge(0.95)(p95_duration) AS p95_ms
FROM hourly_endpoint_metrics
WHERE hour >= now() - INTERVAL 24 HOUR
GROUP BY hour, endpoint
ORDER BY hour DESC;
```

### Natija
Xom jadvalda milliardlab qator bo'lsa ham (hatto 7 kundan keyin TTL bilan o'chib ketsa ham), `hourly_endpoint_metrics` jadvalida har bir soat va endpoint uchun bitta ixcham qator qoladi. Dashboard so'rovlari millisekundlarda javob qaytaradi.

---

## 3. Production Maslahatlar

- **Har doim `TO target_table` sintaksisini ishlating.** Aks holda ClickHouse yashirin `.inner_id` jadval yaratadi, uni keyinchalik boshqarish (ALTER, TTL, schema o'zgartirish) noqulay bo'ladi.
- **Xom jadvalga `Null` engine qo'yish mumkin:** Agar sizga xom eventlarni saqlash umuman kerak bo'lmasa (faqat agregat kerak bo'lsa), `raw_requests` ni `ENGINE = Null` qiling. Ma'lumot diskka yozilmaydi, lekin `MV` darhol ishlab agregatni `target_table` ga saqlaydi.
- **MV ichida `JOIN` qilmang.** `INSERT` paytida MV sekinlashsa, butun `INSERT` operatsiyasi sekinlashadi.

---

Oldingi bo'lim: [Bo'lim 4: Partitioning, TTL va Disk Boshqaruvi](04-partitioning-ttl.md)  
Keyingi bo'lim: [Bo'lim 6: Kafka → ClickHouse Batch Ingest va Query Optimizatsiyasi](06-kafka-ingest.md)
