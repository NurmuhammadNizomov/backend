# RabbitMQ Interview: AMQP, Exchanges, Channels & Persistence

---

### 1. `[Junior+]` Nega har bir xabar yuborishda yangi `amqp.connect()` ochmaslik kerak? `Connection` va `Channel` farqi nimada?

**Javob:**
`Connection` bu haqiqiy TCP ulanish (va TLS yoqilgan bo'lsa TLS sessiyasi). Uni ochish TCP handshake, TLS handshake va AMQP autentifikatsiya bosqichlaridan o'tadi, shuningdek serverda OS socket (file descriptor) va Erlang processlarini band qiladi. Har bir HTTP so'rovda yangi connection ochish brokerni ham, ilovani ham tezda socket limitiga uradi.

`Channel` esa bitta TCP Connection ichidagi mantiqiy (multiplexed) virtual kanaldir. Yangi TCP socket ochmaydi, mavjud ulanish ustidan AMQP freymlarini `channel_id` bilan ajratib uzatadi.
**Qoida:** Ilovada 1 ta (yoki publisher/consumer uchun 2 ta) uzoq yashaydigan TCP Connection ochiladi, har bir parallel oqim/worker uchun esa alohida `Channel` ishlatiladi (`Channel` thread-safe emas).

---

### 2. `[Middle]` RabbitMQ da producer to'g'ridan-to'g'ri queue'ga xabar yozadimi? `sendToQueue` qanday ishlaydi?

**Javob:**
Yo'q, AMQP 0-9-1 modelida producer hech qachon queue'ga to'g'ridan-to'g'ri yozmaydi. Har bir xabar avval **Exchange** ga boradi, Exchange esa **Binding** qoidalari asosida xabarni queue'larga yo'naltiradi.

Kodda `channel.sendToQueue('orders', buf)` chaqirilganda, mijoz kutubxonasi aslida xabarni nomi bo'sh string (`""`) bo'lgan **Default Exchange** ga `routingKey = 'orders'` bilan yuboradi. RabbitMQ da har bir queue avtomatik ravishda Default Exchange'ga o'zining nomi bilan teng binding key orqali bog'langan bo'ladi.

---

### 3. `[Middle]` `Topic` exchange'da `*` va `#` wildcardlari qanday farqlanadi?

**Javob:**
`Topic` exchange'da routing key nuqta (`.`) bilan ajratilgan so'zlardan iborat bo'ladi (masalan, `payment.uzcard.success`):
- `*` (yulduzcha) — **aynan bitta** so'zni almashtiradi. Masalan, `payment.*.success` faqat `payment.uzcard.success` ga mos keladi, `payment.success` ga ham, `payment.uzcard.v2.success` ga ham mos kelmaydi.
- `#` (panjara) — **nol yoki undan ko'p** so'zni almashtiradi. Masalan, `payment.#` `payment`, `payment.success` va `payment.uzcard.v2.success` barchasiga mos keladi.

---

### 4. `[Middle]` Queue `durable: true` qilib yaratilgan, lekin RabbitMQ restart bo'lganda ichidagi xabarlar yo'qolib qoldi. Sababi nima?

**Javob:**
`durable: true` faqat **queue'ning metadatasini** (nomi va ta'rifini) diskda saqlaydi, uning ichidagi xabarlarni emas. Xabarlar ham restartdan omon qolishi uchun xabar yuborilayotganda **`persistent: true`** (`deliveryMode: 2`) berilishi shart. Agar xabar transient (`deliveryMode: 1`) bo'lsa, queue durable bo'lsa ham xabar RAM da turadi va broker o'chganda yo'qoladi.

---

### 5. `[Middle+]` Lazy Queue nima va u qachon kerak bo'ladi?

**Javob:**
Standart Classic queue xabarlarni tez uzatish uchun RAM da saqlashga harakat qiladi. Agar consumer to'xtab qolib, queue'da millionlab xabar yig'ilsa, RAM to'ladi va RabbitMQ xabarlarni ommaviy ravishda diskka ko'chirishni (**paging out**) boshlaydi — bu CPU va Disk I/O ni keskin oshirib, brokerni sekinlashtiradi.

**Lazy Queue (`x-queue-mode: lazy`)** esa xabarni qabul qilgan zahoti to'g'ridan-to'g'ri diskka yozadi, RAM da faqat kichik indeks saqlaydi. Millionlab xabar to'planishi kutiladigan queue'larda (batch jobs, kechki hisobotlar) RAM sarfini barqaror ushlab turish uchun ishlatiladi. (RabbitMQ 3.12+ da Classic Queue v2 sukut bo'yicha shunga o'xshash xotira modeliga o'tgan).

---

### 6. `[Middle]` Unroutable (hech qaysi queue'ga tushmagan) xabarlarni qanday ushlab qolish mumkin?

**Javob:**
Ikki xil yo'l bor:
1. **Alternate Exchange (`alternate-exchange`)**: Asosiy exchange yaratilayotganda unga zaxira fanout exchange ulanadi. Mos binding topilmagan barcha xabarlar avtomatik o'sha AE ga (va uning queue'siga) yo'naltiriladi.
2. **`mandatory: true` + `basic.return`**: Producer xabarni `mandatory: true` bilan yuboradi. Agar routing qilinmasa, broker xabarni `'return'` eventi orqali producerga qaytarib beradi.
