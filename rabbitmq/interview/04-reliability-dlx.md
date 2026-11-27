# RabbitMQ Interview: Confirms, Ack/Prefetch & DLX Retry

---

### 1. `[Middle]` `channel.publish()` `true` qaytarsa, xabar RabbitMQ ga yetib bordi deganimi? Publisher Confirms qanday ishlaydi?

**Javob:**
Yo'q. `channel.publish()` qaytargan `true` faqat xabar ilovaning lokal TCP socket buferiga muvaffaqiyatli yozilganini bildiradi (`false` esa TCP bufer to'lganini, ya'ni `drain` eventini kutish kerakligini bildiradi).

Xabar brokerga yetib borganini va diskka/quorumga yozilganini kafolatlash uchun **Publisher Confirms (`createConfirmChannel`)** ishlatiladi. Broker xabarni qabul qilib saqlagach, mijozga asinxron `basic.ack` (yoki ichki xato bo'lsa `basic.nack`) qaytaradi. AMQP Transactions (`tx.commit`) dan farqli o'laroq, Publisher Confirms asinxron bo'lgani uchun throughputni keskin tushirmaydi.

---

### 2. `[Junior+]` `noAck: true` (auto-ack) rejimining xavfi nimada?

**Javob:**
`noAck: true` bo'lganda RabbitMQ xabarni TCP socketga jo'natishi bilan uni queue'dan o'chiradi. Agar consumer xabarni qayta ishlash jarayonida xatoga uchrasa, OOMKill bo'lsa yoki server o'chsa, xabar butunlay yo'qoladi. Ishonchli tizimlarda faqat **Manual Ack (`noAck: false`)** ishlatilib, biznes mantiq va DB yozish tugagandan keyingina `channel.ack(msg)` chaqiriladi.

---

### 3. `[Middle]` Consumer xatoga uchraganda `nack(msg, false, true)` (`requeue: true`) qilish nima uchun xavfli?

**Javob:**
Agar xabarning o'zi buzilgan bo'lsa (masalan, noto'g'ri JSON yoki koddagi bug — **Poison Pill**), `requeue: true` xabarni darhol queue boshiga qaytaradi. Consumer uni yana oladi, yana xato beradi va yana qaytaradi. Bu cheksiz sikl (infinite loop) yaratib, CPU ni 100% ga chiqaradi va loglarni to'ldirib tashlaydi.

To'g'ri yechim: `requeue: false` bilan xabarni **Dead Letter Exchange (DLX)** ga yuborish va retry sonini cheklash (yoki Quorum Queue'da `x-delivery-limit` ishlatish).

---

### 4. `[Middle+]` `channel.prefetch(N)` nima vazifa bajaradi? `prefetch = 0` yoki `prefetch = 1` qo'yishning oqibati qanday?

**Javob:**
`prefetch(N)` (QoS) brokerga bitta consumerga bir vaqtda ko'pi bilan `N` ta `ack` qilinmagan xabar yuborishni buyuradi.
- **`prefetch = 0` (cheksiz)**: Broker queue'dagi hamma xabarlarni birdaniga consumerlarga push qiladi. Natijada consumer xotirasi to'lib OOM bo'lishi mumkin va ishlar adolatsiz taqsimlanadi (bitta consumer og'ir xabarlar bilan band bo'lib, bo'shagan ikkinchi consumer ishsiz qoladi).
- **`prefetch = 1`**: Fair dispatch uchun zo'r, lekin agar xabarlar juda tez (masalan, 2 ms da) bajarilsa, har bir xabarda tarmoq round-trip kutilishi sababli throughput tushib ketadi.
- **Amaliyot**: Og'ir vazifalarda `1-5`, tezkor vazifalarda `20-100` qo'yiladi.

---

### 5. `[Senior]` Per-message TTL (`expiration`) bilan bitta queue ichida har xil vaqtli retry qilishda qanday muammo bor?

**Javob:**
**Head-of-Line Blocking** muammosi bor. RabbitMQ queue'dagi xabarlarning TTL muddatini faqat **queue'ning eng boshidagi (head)** xabar uchun tekshiradi. Agar boshida `60s` TTL li xabar turgan bo'lsa, uning orqasidagi `5s` TTL li xabar 5 soniyadan keyin DLX ga o'tmaydi — u boshidagi 60 soniyalik xabar chiqib ketishini kutib qoladi.

Shuning uchun exponential backoff retry uchun har bir kechikish darajasiga alohida **Per-Queue TTL (`x-message-ttl`)** li queue'lar (`retry.10s`, `retry.1m`, `retry.10m`) yaratiladi.
