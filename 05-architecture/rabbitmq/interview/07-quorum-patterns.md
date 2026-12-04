# RabbitMQ Interview: Quorum Queues, Outbox & RabbitMQ vs Kafka

---

### 1. `[Middle+]` Oddiy RabbitMQ klasterida queue'lar avtomatik replikatsiya qilinadimi? Quorum Queues qanday ishlaydi?

**Javob:**
Yo'q. Oddiy RabbitMQ klasterida faqat **metadata** (vhost, exchange, binding, queue ta'rifi) barcha nodelarga sinxronlashtiriladi. Queue ichidagi xabarlar esa faqat o'sha queue yaratilgan bitta node'da saqlanadi.

High Availability uchun **Quorum Queues (`x-queue-type: quorum`)** ishlatiladi. U **Raft consensus** algoritmiga asoslangan:
- Klasterda (masalan, 3 ta node) 1 ta Leader va 2 ta Follower bo'ladi.
- Xabar **quorum** (ko'pchilik, ya'ni `N/2 + 1 = 2` ta node) diskiga yozilgandan keyingina `confirm ack` beriladi.
- Leader o'chsa, Followerlar yangi Leader saylaydi.
- Split-brain paytida ozchilikda qolgan node yozishni to'xtatadi va ma'lumot buzilishining oldini oladi. (Eski Classic Mirrored Queues RabbitMQ 4.0 da olib tashlangan).

---

### 2. `[Senior]` Ma'lumotlar bazasiga yozish va RabbitMQ ga event yuborishni qanday qilib atomik (yo'qotishsiz) qilish mumkin?

**Javob:**
To'g'ridan-to'g'ri ikkalasiga yozish (Dual-Write) xavfli: DB ga yozilib, RabbitMQ ga yuborishda tarmoq uzilsa, tizimda nomuvofiqlik (inconsistency) qoladi.

Yechim — **Transactional Outbox Pattern**:
1. Biznes ma'lumot (masalan, `orders`) va yuborilishi kerak bo'lgan event (`outbox_events`) **bitta mahalliy DB tranzaksiyasi** ichida yoziladi.
2. Alohida Relay worker (poller yoki Debezium CDC) `outbox_events` jadvalidan yuborilmagan eventlarni olib, **Publisher Confirm** bilan RabbitMQ ga jo'natadi va `published` deb belgilaydi.
3. Consumer tomonida esa **Idempotency** (masalan, `processed_messages` jadvali) bo'lishi kerak, chunki Relay worker crash bo'lsa bir xil eventni 2 marta yuborishi mumkin.

---

### 3. `[Senior]` RabbitMQ da `Memory Alarm` yoqilganda nima sodir bo'ladi va bu nega deadlock'ka olib kelishi mumkin?

**Javob:**
RabbitMQ xotirasi `vm_memory_high_watermark` (standart 40% RAM) dan oshganda, broker **barcha publisher connectionlarni bloklaydi** (`connection.blocked` freymi yuboradi), lekin consumerlar queue'ni bo'shatishi uchun ularni ishlatib turadi.

**Deadlock xavfi:** Agar ilova publisher va consumer uchun **bitta umumiy TCP Connection** dan foydalansa (ikkita alohida channel bo'lsa ham), broker o'sha TCP connectionni bloklaganda consumer ham socketdan yangi xabar o'qiy olmay qoladi va ack yubora olmaydi. Natijada queue hech qachon bo'shamaydi.
Shuning uchun productionda publisher va consumer har doim **alohida TCP Connection** ochishi shart.

---

### 4. `[Middle+]` Qachon RabbitMQ o'rniga Apache Kafka tanlanadi?

**Javob:**
- **RabbitMQ tanlanadi**, agar vazifalarni workerlarga taqsimlash (task queue), murakkab routing (`topic`/`headers`), xabar bajarilgach o'chib ketishi va har bir xabar uchun alohida ack/nack/DLQ boshqaruvi kerak bo'lsa.
- **Kafka tanlanadi**, agar katta hajmdagi event stream (100k - 1M+ msg/sec), xabarlarni bir necha kun/hafta saqlab turish va keyin qayta o'qish (**replay**), bir nechta mustaqil servislar bitta oqimni o'z tezligida o'qishi hamda partition darajasida qat'iy tartib (strict ordering) kerak bo'lsa.
