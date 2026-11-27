# Bo'lim 10: Real System Design Case Studies

Suhbatlarda nazariy bilimlarni real tizim loyihalashda qo'llash talab qilinadi. Quyida eng ko'p uchraydigan 3 ta arxitektura masalasi tahlil qilingan.

---

## Case 1: High-Throughput URL Shortener (bit.ly)

**Talablar:**
- Oyiga 100M yangi URL, o'qish/yozish nisbati 100:1 (~4,000 RPS read, ~40 RPS write).
- Qisqa URL uzunligi 7 belgi, redirect latency < 20ms.

**Arxitektura:**
1. **Qisqa kod generatsiyasi**: Base62 (`a-z`, `A-Z`, `0-9`: `62^7 = 3.5 trillion` kombinatsiya).
   - *Usul*: Har bir API serverga Redis yoki Zookeeper/Snowflake dan ID diapazoni (masalan, 1,000,000 dan 2,000,000 gacha) beriladi. Server xotirada counter oshirib Base62 ga o'giradi — DB bilan to'qnashuv (collision) bo'lmaydi.
2. **Saqlash va Keshlash**:
   - Yozish: PostgreSQL (yoki Cassandra/DynamoDB) ga `short_code` bo'yicha sharding qilib saqlanadi.
   - O'qish: `GET /:code` avval **Redis** dan qidiradi (LRU cache, issiq havolalarning 80% i shu yerdan <2ms da qaytadi). Topilmasa DB dan olib Redisga yozadi.
3. **Redirect turi**: `301 Moved Permanently` (brauzer keshlaydi, serverga yuk kamayadi, lekin klik statistikasini sanab bo'lmaydi) vs `302 Found` (har safar serverga keladi, analitika yig'ish mumkin). Analitika uchun `302` ishlatilib, klik hodisasi Kafka ga asinxron yoziladi.

---

## Case 2: Real-Time Taxi Dispatch / Driver Tracking (Yandex Go / Uber)

**Talablar:**
- 500,000 faol haydovchi har 4 soniyada GPS koordinata yuboradi (~125,000 write/sec).
- Yo'lovchi 3 km radiusdagi eng yaqin bo'sh haydovchilarni ko'rishi va buyurtma yuborishi kerak.

**Arxitektura:**
1. **Location Ingestion**: Haydovchi ilovasi WebSocket (yoki gRPC stream) orqali Location Service ga koordinata yuboradi.
2. **Geospatial Indexing**: Har 4 soniyada PostgreSQL ga `UPDATE` qilish disk I/O ni o'ldiradi. Buning o'rniga:
   - Operativ joylashuv **Redis Geo (`GEOADD` / `GEOSEARCH`)** da yoki **Geohash / H3 (Uber hexagon)** shardingi bilan in-memory da saqlanadi (TTL: 30 sek, haydovchi aloqadan chiqsa avtomatik o'chadi).
   - Tarixiy marshrut (audit/treking) uchun esa koordinatalar batch qilinib **Kafka -> ClickHouse** ga yoziladi.
3. **Dispatch Matching**:
   - Yo'lovchi buyurtma berganda Dispatch Service Redis/PostGIS dan radiusdagi bo'sh haydovchilarni topadi.
   - Eng yaqin haydovchiga 15 soniyalik taklif (WebSocket + Push Notification) yuboriladi va haydovchi vaqtincha `RESERVED` (Redis lock) qilinadi. Rad etsa yoki timeout bo'lsa, kaskad tarzda keyingi haydovchiga o'tiladi.

---

## Case 3: Financial Payment & Ledger System

**Talablar:**
- Pul hech qachon yo'qolmasligi va manfiy balansga tushib qolmasligi kerak (Strong Consistency, Auditability).

**Arxitektura:**
1. **Double-Entry Bookkeeping (Ikki yoqlama yozuv)**:
   - Balansni to'g'ridan-to'g'ri `UPDATE users SET balance = balance - 100` qilish xato (tarix yo'qoladi).
   - Har bir o'tkazma uchun `ledger_entries` jadvaliga **ikkita o'zgarmas (append-only)** qator yoziladi: User A dan `-100` (DEBIT) va User B ga `+100` (CREDIT). Har bir tranzaksiya summasi har doim `0` ga teng bo'lishi shart.
2. **Concurrency Control (Race Condition oldini olish)**:
   - Bir foydalanuvchi bir millisekundda 2 ta pul yechish so'rovi yuborsa, ikkalasi ham `balance = 100` ni ko'rib `80` yechishi mumkin (Double Spend).
   - **Yechim**: PostgreSQL tranzaksiyasi ichida hisob qatorini **`SELECT ... FOR UPDATE`** (Pessimistic Lock) bilan qulflash. Agar ikkita hisob orasida o'tkazma bo'lsa, **Deadlock** bo'lmasligi uchun hisoblarni har doim `id` o'sish tartibida (`ORDER BY id ASC`) qulflash shart.
3. **Idempotency & Outbox**:
   - Har bir to'lov so'rovi `Idempotency-Key` bilan himoyalanadi.
   - To'lov tasdiqlanganda xabar yuborish (SMS, Push) Transactional Outbox orqali amalga oshiriladi.

---

**Keyingi bo'lim:** [Interview Savollari](interview/00-index.md) — System Design bo'yicha Middle dan Senior darajagacha suhbat savollari.
