# Temporal Interview: Durable Execution, Determinism & Timeouts

---

### 1. `[Middle]` Temporal Server bizning kodimizni ishlatadimi? Temporal oddiy queue (`RabbitMQ` / `BullMQ`) dan nimasi bilan farq qiladi?

**Javob:**
Yo'q, Temporal Server sizning biznes kodingizni ishlatmaydi — kod sizning **Worker** jarayoningizda ishlaydi. Temporal Server faqat Workflow ning **Event History** sini, timerlarni, retry larni va Task Queue larni boshqaradi.

Oddiy queue dan farqi:
- Oddiy queue da ko'p bosqichli jarayon holatini (state) DB da o'zingiz saqlashingiz va cron joblar yozishingiz kerak.
- Temporal da esa jarayon ketma-ket kod sifatida yoziladi. Worker o'chsa ham, yangi Worker Event History asosida funksiyaning lokal o'zgaruvchilari va execution stackini qayta tiklab (**Deterministic Replay**), to'xtagan joyidan davom ettiradi.

---

### 2. `[Middle+]` Nima uchun Workflow kodi deterministik bo'lishi shart? Workflow ichida `Date.now()`, `Math.random()` yoki `fetch()` chaqirish nega taqiqlanadi?

**Javob:**
Chunki Worker crash bo'lganda yoki uzoq `sleep` dan uyg'onganda, Temporal Workflow funksiyasini Event History asosida boshidan qayta ishga tushiradi (**Replay**).
Agar kodda `Math.random()` yoki `fetch()` bo'lsa, Replay paytida natija birinchi ijrodan farq qilishi va kod boshqa `if/else` yo'liga kirib ketishi mumkin. Temporal buni Event History bilan solishtirganda nomuvofiqlikni ko'rib **`NonDeterminismError`** tashlaydi.

Shuning uchun barcha tashqi I/O (`fetch`, DB) **Activity** ichida, vaqt va tasodifiy sonlar esa Temporal SDK ning deterministik API lari orqali olinadi.

---

### 3. `[Middle+]` `StartToCloseTimeout`, `ScheduleToCloseTimeout` va `HeartbeatTimeout` farqlari nimada?

**Javob:**
- **`StartToCloseTimeout`**: Activity ning **bitta urinishi** uchun (Worker olganidan tugatgunigacha) maksimal vaqt. Worker crash bo'lganda Temporal qancha vaqtdan keyin boshqa Workerga qayta berishini belgilaydi.
- **`ScheduleToCloseTimeout`**: Activity navbatga qo'yilganidan boshlab, **barcha retry larni qo'shib** hisoblaganda umumiy maksimal vaqt.
- **`HeartbeatTimeout`**: Uzoq davom etadigan Activity larda (masalan, 1 soatlik video qayta ishlash) Worker tirikligini tezda aniqlash uchun ishlatiladi. Activity har bir necha soniyada `heartbeat(progress)` yuboradi; agar `HeartbeatTimeout` ichida signal kelmasa, Temporal 1 soat kutmasdan darhol boshqa Workerga topshiradi.

---

### 4. `[Middle]` Biznes xatosi (masalan, karta balansi yetarli emas) chiqqanda Activity cheksiz retry bo'lmasligi uchun nima qilinadi?

**Javob:**
`RetryPolicy` da `nonRetryableErrorTypes` ro'yxatiga o'sha xato turini qo'shish yoki Activity ichida `ApplicationFailure.nonRetryable('Insufficient funds', 'InsufficientFundsError')` tashlash kerak. Shunda Temporal retry qilmasdan darhol xatoni Workflow dagi `catch` blokiga uzatadi.
