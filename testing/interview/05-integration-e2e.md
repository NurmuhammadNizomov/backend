# Testing Interview Savollari: Integration, Testcontainers & E2E (Bo'lim 5-7)

[← Oldingi: Strategy, Unit & TDD](01-unit-tdd.md) | [Interview Mundarijasi](00-index.md) | [Keyingi: Async, Contracts & Load Testing →](08-senior-testing.md)

---

### 1. `[Middle]` Nega PostgreSQL loyihasini integration testlarda SQLite in-memory bilan almashtirish xavfli?

**Javob:**
SQLite va PostgreSQL turli SQL dialektlari va concurrency modellariga ega. SQLite da `JSONB` operatorlari (`@>`, `->>`), `ILIKE`, `SELECT ... FOR UPDATE SKIP LOCKED`, `ON CONFLICT` va qat'iy tiplash PostgreSQL dagidek ishlamaydi. Natijada SQLite da o'tgan test production PostgreSQL da syntax error yoki deadlock beradi. Integration testlar production bilan bir xil DB dvigatelida (Docker/Testcontainers) yurishi shart.

---

### 2. `[Middle+]` Integration testlarda bazani tozalash uchun Transaction Rollback va Truncate usullarining farqi nimada?

**Javob:**
- **Transaction Rollback:** Har bir test boshida `BEGIN`, oxirida `ROLLBACK` qiladi. Juda tez, lekin test qilinayotgan kod ichida o'zining `COMMIT` yoki nested transaction'lari bo'lsa, rollback ishlamay qoladi yoki noto'g'ri xatti-harakat beradi.
- **Truncate:** Testlar orasida jadvallarni tozalaydi (`TRUNCATE ... CASCADE`). Real `COMMIT/ROLLBACK` larni to'liq tekshiradi, lekin biroz sekinroq. Parallel workerlarda to'qnashmaslik uchun har bir worker'ga alohida PostgreSQL schema yoki alohida database berish kerak.

---

### 3. `[Middle+]` Testcontainers nima va uning Ryuk daemon'i nima vazifa bajaradi?

**Javob:**
Testcontainers test kodi ichidan Docker konteynerlarni (PostgreSQL, Redis, Kafka) dasturiy ravishda ko'tarish, dinamik port olish va test tugagach o'chirish kutubxonasi. **Ryuk** esa yordamchi cleanup konteyner: agar test jarayoni `Ctrl+C` yoki crash tufayli kutilmaganda to'xtab qolsa, Ryuk qolib ketgan barcha test konteynerlarini avtomatik tozalaydi.

---

### 4. `[Senior]` 50 ta integration test fayli bo'lsa, Testcontainers'ni qanday sozlaysizki, testlar 5 daqiqa cho'zilmasin?

**Javob:**
Har bir test faylida alohida konteyner ko'tarish o'rniga `globalSetup` da **bitta** PostgreSQL konteyneri ko'tariladi. Keyin har bir test fayli yoki Vitest worker'i uchun o'sha bitta konteyner ichida alohida `DATABASE` yoki `SCHEMA` yaratilib, migratsiyalar yuritiladi. Bu konteyner start vaqtini (3-4 soniya) 50 martadan 1 martaga tushiradi va parallel izolyatsiyani saqlab qoladi.

---

### 5. `[Middle]` API testlarda `fastify.inject` va `supertest` ning farqi nimada?

**Javob:**
`supertest` haqiqiy TCP socket va ephemeral port ochib HTTP so'rov yuboradi. `fastify.inject` (light-my-request) esa tarmoq socketi ochmasdan so'rov obyektini to'g'ridan-to'g'ri Fastify routeriga uzatadi. Natijada `inject` tezroq ishlaydi va parallel testlarda port to'qnashuvi muammosini chiqarmaydi.

---

### 6. `[Middle+]` Tashqi to'lov API'sini (masalan, Stripe/Payme) integration testda qanday mock qilasiz?

**Javob:**
Tarmoq darajasida tutib olish (`undici` `MockAgent` yoki `MSW`) ishlatiladi. Muhimi, `disableNetConnect()` ni yoqib qo'yish kerak: shunda test paytida kutilmagan real tashqi URL ga so'rov ketsa, test darhol yiqiladi va real pul yechilishi yoki rate-limit xavfi bo'lmaydi.

---

[← Oldingi: Strategy, Unit & TDD](01-unit-tdd.md) | [Interview Mundarijasi](00-index.md) | [Keyingi: Async, Contracts & Load Testing →](08-senior-testing.md)
