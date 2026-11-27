# Testing Interview Savollari: Async Testing, Contracts, Load Testing & Flaky Tests (Bo'lim 8-11)

[← Oldingi: Integration, Testcontainers & E2E](05-integration-e2e.md) | [Interview Mundarijasi](00-index.md)

---

### 1. `[Middle+]` Kafka yoki RabbitMQ consumer'larini testlashda nega `sleep(1000)` yozish yomon amaliyot?

**Javob:**
`sleep(1000)` testni ikki tomonlama buzadi: agar CI sekin ishlab consumer 1100ms da tugatsa test flaky bo'lib yiqiladi; agar consumer 20ms da tugatsa har bir test behuda 980ms kutadi. Buning o'rniga **polling/retry helper** (`eventually` yoki `vi.waitFor`) ishlatiladi: u har 50ms da natijani tekshiradi, shart bajarilishi bilan darhol davom etadi va faqat timeout (masalan 5s) tugagandagina xato beradi.

---

### 2. `[Senior]` Event-driven tizimda Idempotency va DLQ (Dead Letter Queue) ni qanday test qilasiz?

**Javob:**
- **Idempotency:** Consumer handleriga bir xil `eventId` li xabarni ketma-ket ikki marta yuborib, DB dagi holat (masalan balans yoki buyurtma statusi) faqat bir marta o'zgarganini tekshirish.
- **DLQ:** Buzilgan payload yoki doimiy xato qaytaradigan ssenariy yuborib, belgilangan retry sonidan keyin xabar asosiy queue'ni to'sib qo'ymasdan `*.dlq` queue'ga tushganini `eventually` bilan tekshirish.

---

### 3. `[Senior]` Mikroservislarda Consumer-Driven Contract Testing (Pact) qanday ishlaydi va nimani hal qiladi?

**Javob:**
Pact ikkita servisni birga ko'tarmasdan ularning API shartnomasi buzilmaganini tekshiradi. Consumer (masalan Order Service) o'z testida Provider'dan qanday request va response kutayotganini yozib `pact.json` faylini yaratadi va Pact Broker'ga yuklaydi. Keyin Provider (Payment Service) o'z CI pipeline'ida o'sha `pact.json` ni olib real API'da yuritadi. Agar Provider maydon nomini yoki tipini o'zgartirsa, uning o'z CI'si yiqiladi.

---

### 4. `[Middle+]` Load testda Average latency 40ms chiqsa ham, tizim nega yomon ishlayotgan bo'lishi mumkin?

**Javob:**
Average (o'rtacha) ko'rsatkich og'ir kechikishlarni yashiradi. Agar 98% so'rov 10ms da, 2% so'rov 4000ms da javob bersa, o'rtacha vaqt past ko'rinadi, lekin minglab foydalanuvchilar 4 soniya kutmoqda. Shuning uchun `k6` da thresholdlar doim **p95** va **p99** (percentile) hamda **error rate** bo'yicha qo'yiladi.

---

### 5. `[Senior]` Soak (Endurance) test nima va u oddiy Load testdan nimasi bilan farq qiladi?

**Javob:**
Load test 10-15 daqiqa davomida kutilgan yuklamani tekshiradi. **Soak test** esa o'rtacha yuklamani bir necha soat (2-12 soat) davomida uzluksiz beradi. Maqsad: qisqa testda ko'rinmaydigan **memory leak** (tozalanmaydigan cache, ochiq qolgan stream/listenerlar), **DB connection pool exhaustion** va disk/log to'lib qolish muammolarini ushlash.

---

### 6. `[Middle+]` CI pipeline'da flaky testlarni kamaytirish va tezlikni oshirish uchun nimalar qilasiz?

**Javob:**
- **Flakiness'ga qarshi:** Vaqt va random'ni mock qilish, `sleep` o'rniga `eventually`, har bir testda unikal ID/email va izolyatsiyalangan DB schema/Redis prefix ishlatish, tashqi tarmoqni `disableNetConnect()` bilan yopish.
- **Tezlik uchun:** Unit testlarni alohida tezkor jobda yuritish, integration testlarni CI matrix (`--shard=1/4`) orqali bir nechta runnerga bo'lish va Testcontainers'da `globalSetup` dan foydalanish.

---

[← Oldingi: Integration, Testcontainers & E2E](05-integration-e2e.md) | [Interview Mundarijasi](00-index.md)
