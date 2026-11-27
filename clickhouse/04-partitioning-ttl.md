# Bo'lim 4: Partitioning, TTL va Disk Boshqaruvi

ClickHouse'da `PARTITION BY` ko'pincha noto'g'ri tushuniladi. Ba'zi dasturchilar so'rovlarni tezlashtirish uchun `PARTITION BY user_id` yoki `PARTITION BY toStartOfHour(created_at)` yozib qo'yishadi va tizimni ishdan chiqarishadi.

---

## 1. `PARTITION BY` Aslida Nima Uchun Kerak?

`PARTITION BY` birinchi navbatda **so'rov tezligi uchun emas, ma'lumotlarni boshqarish (data lifecycle) uchun** xizmat qiladi:
- Eski ma'lumotlarni bir soniyada o'chirish (`ALTER TABLE ... DROP PARTITION '202501'`).
- Ma'lumotni sovuq diskka (S3 / HDD) ko'chirish.
- Ma'lum bir oy yoki kunni backup qilish / boshqa serverga ko'chirish (`ATTACH/DETACH PARTITION`).

So'rov tezligi uchun asosiy vosita `ORDER BY` hisoblanadi.

### "Too many parts" xatosi

Har bir `INSERT` har bir partitsiya uchun alohida **part** yaratadi. Agar jadvalda `PARTITION BY toYYYYMMDDhhmmss(created_at)` yoki `PARTITION BY user_id` qilingan bo'lsa, bitta batch insert minglab partitsiyaga bo'linib ketadi va minglab partlar hosil bo'ladi.

ClickHouse background merge ulgurmay qoladi va har bir partitsiyadagi aktiv partlar soni `parts_to_throw_insert` (default 3000) dan oshganda insertlarni to'xtatib qo'yadi:

```text
DB::Exception: Too many parts (3001). Merges are processing significantly slower than inserts.
```

**Production qoidasi:**
- Partitsiyalar soni ko'p bo'lmasligi kerak (oylik `toYYYYMM(created_at)` yoki katta hajmda kunlik `toYYYYMMDD(created_at)`).
- Bitta partitsiya hajmi kamida bir necha gigabayt bo'lishi maqsadga muvofiq.
- Bitta jadvaldagi aktiv partitsiyalar sonini 100–1000 oralig'ida ushlash tavsiya etiladi.

```sql
CREATE TABLE metrics (
    ts DateTime,
    service LowCardinality(String),
    latency_ms UInt32
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(ts)
ORDER BY (service, ts);
```

---

## 2. TTL (Time-To-Live) bilan Avtomatik Tozalash

ClickHouse'da eski ma'lumotlarni `DELETE` qilish o'rniga **TTL** qo'yiladi. TTL background merge paytida ishlaydi va muddati o'tgan qatorlarni (yoki butun partlarni) o'chiradi.

### Jadval darajasida TTL (o'chirish)

```sql
CREATE TABLE app_logs (
    ts DateTime,
    level LowCardinality(String),
    message String
) ENGINE = MergeTree()
PARTITION BY toYYYYMMDD(ts)
ORDER BY (level, ts)
TTL ts + INTERVAL 30 DAY;
```

30 kundan eski yozuvlar merge paytida o'chiriladi. Agar butun partitsiyadagi barcha qatorlarning muddati o'tgan bo'lsa, ClickHouse butun partni fayl tizimidan `unlink` qilib tashlaydi (juda tez).

### Ustun darajasida TTL

Ba'zan qatorni qoldirib, faqat og'ir ustunni (masalan, `request_body`) 7 kundan keyin tozalash mumkin:

```sql
CREATE TABLE api_audit (
    ts DateTime,
    user_id UInt64,
    endpoint LowCardinality(String),
    request_body String TTL ts + INTERVAL 7 DAY
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(ts)
ORDER BY (endpoint, ts)
TTL ts + INTERVAL 180 DAY;
```

7 kundan keyin `request_body` bo'sh string (`''`) ga aylanadi, lekin metrikalar 180 kun saqlanadi.

---

## 3. Hot / Cold Tiering (Disk Boshqaruvi)

Yangi ma'lumotlarni tezkor NVMe SSD da saqlab, 1 oydan eski ma'lumotlarni arzon HDD yoki S3 ga ko'chirish mumkin.

`config.xml` ichida storage policy e'lon qilinadi:

```xml
<storage_configuration>
    <disks>
        <nvme_disk>
            <path>/var/lib/clickhouse/hot/</path>
        </nvme_disk>
        <s3_disk>
            <type>s3</type>
            <endpoint>https://s3.example.com/ch-cold/</endpoint>
            <access_key_id>...</access_key_id>
            <secret_access_key>...</secret_access_key>
        </s3_disk>
    </disks>
    <policies>
        <hot_to_cold>
            <volumes>
                <hot>
                    <disk>nvme_disk</disk>
                </hot>
                <cold>
                    <disk>s3_disk</disk>
                </cold>
            </volumes>
        </hot_to_cold>
    </policies>
</storage_configuration>
```

Jadvalda TTL orqali ko'chirish:

```sql
CREATE TABLE events (
    ts DateTime,
    user_id UInt64,
    event_type LowCardinality(String)
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(ts)
ORDER BY (event_type, ts)
TTL ts + INTERVAL 30 DAY TO VOLUME 'cold',
    ts + INTERVAL 365 DAY DELETE
SETTINGS storage_policy = 'hot_to_cold';
```

### TTL bilan bog'liq muhim sozlama

Default holatda `ttl_only_drop_parts = 0` bo'ladi. Agar jadvalda TTL tufayli bir qator o'chirilsa, butun part qayta yoziladi. Agar sizda `PARTITION BY toYYYYMMDD(ts)` bo'lsa va `ttl_only_drop_parts = 1` qo'ysangiz, ClickHouse faqat **butun part** muddati o'tgandagina uni o'chiradi va ortiqcha qayta yozish (re-merge) qilmaydi.

---

Oldingi bo'lim: [Bo'lim 3: Primary Key (ORDER BY), Granules va Sparse Index](03-primary-key-granules.md)  
Keyingi bo'lim: [Bo'lim 5: Materialized Views va AggregatingMergeTree](05-materialized-views.md)
