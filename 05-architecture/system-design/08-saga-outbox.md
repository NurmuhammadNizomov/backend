# Bo'lim 8: Distributed Transactions — Saga Pattern & Outbox

Mikroservislarda har bir servisning o'z ma'lumotlar bazasi (Database per Service) bo'ladi. Endi bitta `BEGIN ... COMMIT` ichida ham Order DB, ham Payment DB ni yangilab bo'lmaydi.

---

## 1. Nega 2PC (Two-Phase Commit) ishlatilmaydi?

2PC da Coordinator barcha servislardan "tayyormisiz?" (`Prepare`) deb so'raydi va hamma "Ha" desa `Commit` buyrug'ini beradi.
Kamchiliklari:
- **Blocking protocol**: `Prepare` va `Commit` orasida barcha DB qatorlari qulflangan (locked) holda turadi — highloadda unumdorlikni o'ldiradi.
- **Single Point of Failure**: Coordinator qulasa, barcha servislar qulflangan holatda kutib qoladi.
- **Texnologik cheklov**: Kafka yoki tashqi REST API (masalan, Payme/Click) 2PC protokolini qo'llab-quvvatlamaydi.

---

## 2. Saga Pattern (Choreography vs Orchestration)

Saga — bitta katta biznes tranzaksiyani har bir servisda bajariladigan **lokal tranzaksiyalar zanjiriga** bo'lish. Agar zanjirning o'rtasida xato chiqsa, oldingi bajarilgan qadamlar uchun **Compensating Transaction** (bekor qiluvchi amal, masalan `RefundPayment`, `ReleaseInventory`) ishga tushiriladi.

### 1. Choreography (Event-driven)
Markaziy boshqaruvchi yo'q. Har bir servis o'z ishini qilib event chiqaradi, keyingi servis uni tinglab ish boshlaydi (`OrderCreated` -> Payment Service `PaymentSucceeded` -> Inventory Service `StockReserved`).
- **Afzalligi**: Oddiy, kam qadamli (2-3 ta) jarayonlar uchun oson, bitta boshqaruvchi nuqta yo'q.
- **Kamchiligi**: Qadamlar 5+ ta bo'lsa, kim nimani chaqirayotganini tushunish va siklik bog'liqliklarni boshqarish qiyinlashadi.

### 2. Orchestration (State Machine)
Markaziy **Orchestrator** (masalan, **Temporal** workflow yoki maxsus Saga Orchestrator servisi) barcha qadamlarni ketma-ket boshqaradi va xato bo'lsa compensating amallarni o'zi chaqiradi.
- **Afzalligi**: Butun jarayon holati bitta joyda aniq ko'rinadi, murakkab shartlar va retry/timeoutlarni boshqarish oson.

---

## 3. Dual-Write Muammosi va Transactional Outbox

**Dual-Write muammosi:**
```ts
await db.orders.insert(order);       // 1. PostgreSQL ga yozildi
await kafka.publish('OrderCreated'); // 2. Kafka ga yuborishda tarmoq uzildi!
```
Agar 1-qadam muvaffaqiyatli o'tib, 2-qadamda server o'chsa, buyurtma bazada bor, lekin boshqa servislar bundan bexabar qoladi. Agar avval Kafkaga yozib keyin DB roll back bo'lsa, "arvoh" event ketib qoladi.

**Yechim: Transactional Outbox Pattern**
1. Bitta PostgreSQL lokal tranzaksiyasi ichida ham `orders` jadvaliga, ham `outbox_events` jadvaliga yoziladi (`COMMIT` ikkalasini atomik kafolatlaydi).
2. Alohida jarayon (Message Relay) `outbox_events` dan o'qib, Kafka/RabbitMQ ga yuboradi va `sent = true` qilib belgilaydi.
3. **Polling vs CDC (Change Data Capture)**:
   - *Polling*: Har 100ms da `SELECT ... FOR UPDATE SKIP LOCKED` bilan o'qish (oddiy, lekin DB ga qo'shimcha yuk).
   - *CDC (**Debezium**)*: PostgreSQL ning **WAL** (Write-Ahead Log) faylidan to'g'ridan-to'g'ri o'zgarishlarni o'qib Kafkaga uzatadi (DB ga deyarli yuk tushirmaydi, near real-time).

Muhim: Outbox **At-Least-Once** yetkazishni kafolatlaydi, shuning uchun consumerlar **Idempotent** bo'lishi shart.

---

**Keyingi bo'lim:** [09-resilience.md](09-resilience.md) — Cascading Failures, Retry with Jitter, Circuit Breaker va Bulkhead.
