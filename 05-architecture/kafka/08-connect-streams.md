# Bo'lim 8: Kafka Connect (CDC / Debezium) va Kafka Streams Asoslari

Kafka ekotizimining ikkita kuchli vositasi — **Kafka Connect** (tizimlar orasida ma'lumot ko'chirish) va **Kafka Streams** (oqimni real vaqtda qayta ishlash).

---

## 8.1. Kafka Connect va Debezium CDC (Dual-Write muammosini yechish)

RabbitMQ bo'limida ko'rganimizdek, API da ham PostgreSQL ga, ham Kafka ga to'g'ridan-to'g'ri yozish (**Dual-Write**) xavfli. Transactional Outbox da esa polling worker har 500ms da bazani so'rab turishi kerak.

**Debezium (Change Data Capture — CDC)** buni yanada toza hal qiladi:
1. API faqat PostgreSQL ga yozadi (`orders` yoki `outbox` jadvaliga).
2. PostgreSQL har bir `INSERT`, `UPDATE`, `DELETE` ni o'zining **WAL (Write-Ahead Log)** jurnaliga yozadi.
3. **Debezium PostgreSQL Connector** (Kafka Connect ichida ishlaydi) PostgreSQL ning **Logical Decoding (`pgoutput`)** mexanizmiga ulanib, WAL dan o'zgarishlarni real vaqtda o'qiydi va avtomatik ravishda Kafka topiclariga yuboradi.

**Afzalliklari:**
- Ilova kodida Kafka producer yoki polling worker yozish shart emas.
- Bazaga qilingan hech bir o'zgarish yo'qolmaydi (millisekundlik kechikish bilan Kafka ga tushadi).
- Asosiy bazaga ortiqcha `SELECT` yuklamasi tushmaydi.

---

## 8.2. Kafka Streams: `KStream` vs `KTable`

Kafka Streams bu alohida Spark/Flink klasteri talab qilmaydigan, oddiy ilova (JVM kutubxonasi) ichida ishlaydigan stream processing framework. Unda ikkita asosiy tushuncha bor:

1. **`KStream` (Event Stream)**:
   - Har bir xabar mustaqil hodisa (`INSERT` kabi).
   - Masalan, to'lovlar oqimi: `(user_1, +100)`, `(user_1, +50)`. Ikkalasi ham alohida saqlanadi, jami 150.

2. **`KTable` (Changelog Stream / Materialized View)**:
   - Har bir xabar `key` bo'yicha oxirgi holatni yangilaydi (`UPSERT` kabi).
   - Masalan, foydalanuvchi balansi: `(user_1, 100)`, keyin `(user_1, 150)` kelsa, `KTable` da `user_1` ning qiymati `150` bo'ladi. Agar `value = null` (tombstone) kelsa, `user_1` o'chiriladi.

### Stateful Aggregations va RocksDB
`count()`, `reduce()`, `aggregate()`, yoki `windowed join` kabi amallarni bajarish uchun Kafka Streams lokal holatni (state) saqlashi kerak. Buning uchun u har bir ilova nusxasi ichida o'rnatilgan **RocksDB** (tezkor disk-based key-value store) ishlatadi.
Agar ilova podi o'chsa, RocksDB dagi holat yo'qolmasligi uchun Kafka Streams barcha o'zgarishlarni Kafka dagi maxsus **changelog topic** ga ham replikatsiya qilib boradi. Yangi pod yonganda RocksDB ni o'sha changelog topicdan qayta tiklaydi.

---

## Keyingi bo'lim
→ [Bo'lim 9: Performance Tuning, Lag Monitoring va Production Pitfalls](09-operations-tuning.md) — Consumer lag, hot partition va Node.js kutubxonalarini ko'ramiz.
