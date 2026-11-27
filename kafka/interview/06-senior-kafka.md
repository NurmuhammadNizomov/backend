# Kafka Interview: Schema Registry, DLT, Debezium CDC & Hot Partitions

---

### 1. `[Middle+]` Schema Registry da `BACKWARD` va `FORWARD` compatibility farqi nimada? Yangi maydon qo'shishda qaysi qoidaga amal qilinadi?

**Javob:**
- **`BACKWARD`** (standart): Yangi sxemali Consumer eski sxemali xabarlarni o'qiy oladi. Deploy tartibi: avval Consumer, keyin Producer.
- **`FORWARD`**: Eski sxemali Consumer yangi sxemali xabarlarni o'qiy oladi. Deploy tartibi: avval Producer, keyin Consumer.
- **`FULL`**: Ikkalasi ham mos (istalgan tartibda deploy qilish mumkin).

`BACKWARD` moslikni buzmasdan yangi maydon qo'shish uchun unga har doim **default qiymat** (`"default": null`) berish shart. Mavjud maydonning tipini yoki nomini o'zgartirish taqiqlanadi.

---

### 2. `[Senior]` Kafka da bitta buzilgan xabar (Poison Pill) tufayli butun partition to'xtab qolmasligi uchun nima qilinadi?

**Javob:**
**Non-blocking Retry Topics + Dead Letter Topic (DLT)** arxitekturasi qo'llaniladi:
1. Asosiy consumer xabarni qayta ishlashda xato ko'rsa, asosiy partitionni bloklamaslik uchun **offsetni commit qiladi** va xabarni `topic.retry.5s` topigiga yuboradi.
2. Retry consumer xabarning timestampini tekshirib, kerakli vaqt o'tmaguncha partitionni `pause()` qilib turadi (`sleep()` emas, aks holda `max.poll.interval.ms` buzilib rebalance bo'ladi).
3. Maksimal urinishlardan keyin ham xato bersa, xabar `topic.dlt` ga asl xato headerlari bilan tashlanadi.

---

### 3. `[Senior]` Debezium CDC qanday ishlaydi va u Transactional Outbox dagi pollerdan nimasi bilan ustun?

**Javob:**
Oddiy Outbox poller har bir necha yuz millisekundda DB ga `SELECT ... FOR UPDATE SKIP LOCKED` so'rovi yuborib bazaga qo'shimcha yuklama tushiradi.

**Debezium** esa PostgreSQL ning **WAL (Write-Ahead Log)** jurnalini **Logical Decoding** orqali to'g'ridan-to'g'ri o'qiydi va o'zgarishlarni Kafka ga yuboradi.
Ustunliklari:
- Asosiy bazaga `SELECT` yuklamasi tushmaydi.
- Kechikish (latency) minimal (millisekundlar).
- Ilova kodi faqat DB tranzaksiyasi haqida qayg'uradi, Kafka bilan bevosita ishlamaydi (Dual-Write muammosi yo'q).

---

### 4. `[Senior]` Hot Partition muammosi nima va uni qanday hal qilasiz?

**Javob:**
Agar xabarlar `key` (masalan, `merchant_id`) bo'yicha partitionlarga taqsimlansa va bitta yirik merchant barcha trafikning 80% ini tashkil qilsa, uning hamma xabarlari **bitta partitionga** tushadi. Natijada bitta partition va bitta consumer bo'g'ilib Lag yig'iladi, qolgan partitionlar va consumerlar esa bo'sh turadi.

**Yechimlar:**
- Agar qat'iy tartib shart bo'lmasa: **Key Salting** — kalitga tasodifiy suffix (`merchant_123#0..7`) qo'shib yuklamani bir nechta partitionga tarqatish.
- Agar qat'iy tartib kerak bo'lsa: Consumer tomonida xabarlarni o'qib, keyin ichki worker poolga bo'lish yoki o'sha yirik merchant uchun alohida ajratilgan topic/cluster ochish.
