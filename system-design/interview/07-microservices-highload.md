# Interview: Bo'lim 7-10 — Microservices, Saga, Circuit Breaker & Case Studies

---

### 1. Nima uchun mikroservislarda 2PC (Two-Phase Commit) o'rniga Saga Pattern ishlatiladi? `[Senior]`

**Javob:**
2PC blocking protokol: `Prepare` va `Commit` orasida barcha servislar DB qatorlarini qulflab (lock) turadi, Coordinator qulasa hamma osilib qoladi, qolaversa Kafka yoki tashqi HTTP API lar 2PC ni qo'llab-quvvatlamaydi. **Saga** esa har bir servisda lokal tranzaksiya bajaradi; o'rtada xato chiqsa oldingi qadamlar uchun **Compensating Transaction** (masalan, `RefundPayment`) chaqiradi.

---

### 2. Dual-Write muammosi nima va Transactional Outbox uni qanday hal qiladi? `[Senior]`

**Javob:**
Bitta request ichida ham DB ga yozish, ham Kafkaga event yuborish atomik emas — DB commit bo'lib Kafka uzilsa, event yo'qoladi. **Transactional Outbox** da biznes yozuvi va `outbox_events` qatori bitta mahalliy SQL tranzaksiya ichida saqlanadi. Keyin alohida worker (yoki **Debezium CDC** PostgreSQL WAL dan o'qib) eventlarni Kafkaga yetkazadi.

---

### 3. Circuit Breaker qanday holatlarda ishlaydi? `[Middle+]`

**Javob:**
3 ta holat:
- **Closed**: Normal holat, so'rovlar o'tadi. Xatolar ulushi chegaradan oshsa `Open` ga o'tadi.
- **Open**: Tashqi servisga so'rov yuborilmaydi, darhol xato yoki fallback javob qaytadi (servisga tiklanish imkonini beradi).
- **Half-Open**: Timeout tugagach bir nechta sinov so'rovi yuboradi; muvaffaqiyatli bo'lsa `Closed` ga, aks holda `Open` ga qaytadi.

---

### 4. Retry mexanizmida nega Exponential Backoff bilan birga Jitter ishlatiladi? `[Middle+]`

**Javob:**
Agar 10,000 ta klient bir vaqtda xato olib, hammasi aniq `200ms`, `400ms`, `800ms` da qayta urinsa, serverga yana bir vaqtda to'lqin uriladi (**Thundering Herd**). **Full Jitter** kutish vaqtiga tasodifiy kechikish qo'shib, retry so'rovlarini vaqt bo'yicha yoyib yuboradi.

---

### 5. Real-time taksi ilovasida haydovchilar koordinatasini saqlash uchun nega har 4 soniyada PostgreSQL ga `UPDATE` qilinmaydi? `[Senior]`

**Javob:**
500,000 haydovchi har 4 soniyada yozsa, bu soniyasiga 125,000 `UPDATE` (va MVCC dead tuples + WAL + indeks yangilanishi) degani — PostgreSQL disk I/O bunga dosh bermaydi. Buning o'rniga operativ koordinatalar in-memory **Redis Geo (`GEOADD`)** yoki Geohash shardingida (TTL bilan) saqlanadi, tarixiy trek esa batch qilinib **Kafka -> ClickHouse** ga yoziladi.
