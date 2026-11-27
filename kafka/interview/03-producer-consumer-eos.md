# Kafka Interview: Producer, Rebalancing & Exactly-Once

---

### 1. `[Middle]` `enable.idempotence=true` qanday ishlaydi va u barcha dublikatlarni yo'qotadimi?

**Javob:**
Producer xabar yuborganda tarmoq uzilishi sababli `ack` javobini ololmasa, xabarni qayta yuboradi (`retries`). Lekin broker xabarni yozib bo'lgan bo'lishi mumkin — natijada dublikat yuzaga keladi.

`enable.idempotence=true` yoqilganda:
1. Producer ishga tushganda unikal **PID (Producer ID)** oladi.
2. Har bir partitionga ketma-ket **Sequence Number** (`0, 1, 2...`) yuboradi.
3. Broker `(PID, Partition)` juftligi uchun oxirgi Sequence Number ni eslab qoladi va bir xil raqamli xabar qayta kelsa, uni diskka yozmasdan shunchaki `ack` qaytaradi.

**Cheklovi:** U faqat bitta Producer sessiyasi ichidagi tarmoq retry dublikatlarini oldini oladi. Agar Producer ilovasi qayta yonsa (yangi PID oladi) yoki API bir xil biznes so'rovni 2 marta qabul qilsa, buni oldini olmaydi.

---

### 2. `[Middle+]` Consumer guruhida `session.timeout.ms` va `max.poll.interval.ms` farqi nimada? Rebalance bo'roni qanday yuzaga keladi?

**Javob:**
- `session.timeout.ms` (standart 45s): Background thread yuboradigan **heartbeat** ga bog'liq. Agar consumer serveri o'chib, 45 soniya heartbeat bormasa, coordinator uni o'lgan deb topadi.
- `max.poll.interval.ms` (standart 5 daqiqa): Consumer ning asosiy oqimi `poll()` chaqiruvlari orasida xabarlarni qayta ishlashga sarflaydigan maksimal vaqt.

**Rebalance bo'roni:** Agar bitta batchdagi xabarlarni qayta ishlash 5 daqiqadan ko'p cho'zilsa, consumer tirik bo'lib heartbeat yuborib tursa ham, coordinator uni "qotib qolgan" deb hisoblab guruhdan chiqaradi va **Rebalance** boshlaydi. Partition boshqa consumerga o'tadi, u ham 5 daqiqada ulgurmaydi va yana rebalance bo'ladi.
**Yechim:** `max.poll.records` ni kamaytirish yoki og'ir ishni worker poolga berib, o'sha vaqtda `pause()`/`resume()` ishlatish.

---

### 3. `[Senior]` Eager rebalancing va `CooperativeStickyAssignor` farqi nimada?

**Javob:**
- **Eager (Range / RoundRobin)**: "Stop-the-World" tamoyilida ishlaydi. Rebalance boshlanganda guruhdagi **barcha** consumerlar o'z partitionlarini tashlaydi, bir necha soniya butun topic o'qilmay turadi, keyin noldan qayta taqsimlanadi.
- **CooperativeStickyAssignor**: Incremental rebalancing. Consumerlar boshqa consumerga o'tishi shart bo'lmagan partitionlarini saqlab qoladi va o'qishda davom etadi — faqat ko'chiriladigan bir nechta partitiongina vaqtincha to'xtatiladi.

---

### 4. `[Senior]` Kafka dan o'qib PostgreSQL ga yozadigan servisda Exactly-Once Semantics (EOS) ni qanday ta'minlaysiz?

**Javob:**
Kafka ning ichki `Transactions API` si faqat **Kafka -> Process -> Kafka** zanjirida ishlaydi; u PostgreSQL tranzaksiyasini qamrab ololmaydi.

Shuning uchun Kafka <-> DB chegarasida **At-Least-Once + Idempotent Consumer** ishlatiladi:
1. Consumer `enable.auto.commit=false` rejimida ishlaydi va PostgreSQL ga yozib bo'lgandan *keyin* Kafka offsetni commit qiladi.
2. PostgreSQL da biznes jadvalga yozish bilan **bitta tranzaksiya** ichida `processed_events(event_id PRIMARY KEY)` jadvaliga `INSERT ... ON CONFLICT DO NOTHING` qilinadi. Agar `rowCount === 0` bo'lsa (xabar avval bajarilgan bo'lsa), biznes mantiq o'tkazib yuboriladi va Kafka offset commit qilinadi.
