# Bo'lim 5: Integration Testing — Real PostgreSQL, Redis va Brokerlar Bilan

[← Oldingi bo'lim: TDD](04-tdd.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Testcontainers →](06-testcontainers.md)

Backend tizimlarida biznes mantiqning katta qismi ma'lumotlar bazasi va kesh qatlamida yashaydi: `UNIQUE` constraintlar, transaction isolation, locklar, Redis TTL, SQL agregatsiyalar. Bularni unit testda mock qilib tekshirib bo'lmaydi.

---

## 1. Nega SQLite In-Memory Bilan PostgreSQL'ni Testlash Xavfli?

Tezlik uchun ko'pincha production'da PostgreSQL ishlatib, testda SQLite in-memory qo'yishadi. Bu jiddiy yolg'on ishonch (false confidence) beradi:

| Jihat | PostgreSQL | SQLite |
| :--- | :--- | :--- |
| **JSONB va Operatorlar** | `jsonb`, `@>`, `->>`, GIN indeks | Matn sifatida saqlanadi, PG operatorlari ishlamaydi |
| **Concurreny & Locks** | MVCC, `SELECT ... FOR UPDATE SKIP LOCKED` | Bitta fayl lock (database-level write lock) |
| **Tip qat'iyligi** | Qat'iy (`integer` ga `'abc'` yozib bo'lmaydi) | Dynamic typing (`type affinity`) |
| **Katta/kichik harf (`ILIKE`)** | `ILIKE` mavjud | `ILIKE` yo'q, `LIKE` ASCII uchun case-insensitive |
| **Returning & Upsert** | `ON CONFLICT DO UPDATE`, `RETURNING *` farqlari | Ba'zi sintaksislar mos kelmaydi |

Natija: SQLite da o'tgan test PostgreSQL da syntax xato yoki race condition berishi mumkin, va aksincha. **Production'da qaysi DB dvigateli bo'lsa, integration testda ham aynan o'shani ishlating.**

---

## 2. Izolyatsiya Strategiyalari: Transaction Rollback vs Truncate vs Schema-per-Worker

Har bir test toza holatda boshlanishi va boshqa testlarga ta'sir qilmasligi kerak. Buning uchta asosiy usuli bor:

### A. Transaction Rollback
Har bir test boshlanishida `BEGIN` ochiladi, test oxirida `ROLLBACK` qilinadi.
- **Afzalligi:** Eng tez usul (millisekundlar), jadvalga yozilgan ma'lumot diskka tushmaydi.
- **Kamchiligi:** Agar test qilinayotgan kod ichida o'zining `COMMIT` yoki `BEGIN/ROLLBACK` tranzaksiyasi bo'lsa (masalan, Outbox pattern yoki nested transaction), tashqi rollback buzilishi mumkin. Shuningdek, `SERIAL` / `IDENTITY` sequence'lar orqaga qaytmaydi.

### B. Truncate Between Tests
Testdan oldin (`beforeEach`) barcha jadvallarni tozalash:

```sql
TRUNCATE TABLE order_items, orders, users RESTART IDENTITY CASCADE;
```

- **Afzalligi:** Kod ichidagi real `COMMIT` va `ROLLBACK` larni to'liq tekshiradi.
- **Kamchiligi:** Rollback'dan sekinroq (ayniqsa jadvallar ko'p bo'lsa, 30-100ms per test).

### C. Schema-per-Worker (Parallel Testlar Uchun)
Vitest yoki Jest bir nechta worker processlarda parallel ishlaganda, bitta `public` sxemaga `TRUNCATE` qilish boshqa worker'ning testini o'chirib yuboradi.

Yechim: har bir worker uchun alohida PostgreSQL schema yoki alohida database yaratish:

```ts
// vitest worker ID asosida alohida schema
const workerId = process.env.VITEST_POOL_ID ?? '1';
const schemaName = `test_worker_${workerId}`;

await pool.query(`CREATE SCHEMA IF NOT EXISTS ${schemaName}`);
await pool.query(`SET search_path TO ${schemaName}`);
// Migratsiyalarni shu schema'ga yuritamiz
```

---

## 3. Parallel Test Run'larda Race Condition'larni Oldini Olish

Parallel testlarda uchraydigan klassik muammolar va yechimlari:

1. **Global Redis kalitlari to'qnashuvi:** Agar ikkita test bir vaqtda `user:1:session` kalitini yozsa, biri ikkinchisini o'chiradi.
   - *Yechim:* Har bir testda prefix ishlating (`test_${testId}:user:1`) yoki har worker uchun alohida Redis DB index (`SELECT 1`, `SELECT 2`) bering.
2. **Hardcoded ID va Email:** Ikkita testda ham `email: 'test@mail.com'` ishlatilsa, `UNIQUE` constraint yiqiladi.
   - *Yechim:* Har testda unikal qiymatlar generatsiya qiling (`user-${crypto.randomUUID()}@mail.com`).
3. **Connection Pool tugashi:** 8 ta worker har biri 10 tadan connection ochsa, Postgres `max_connections=100` ga yetib qoladi.
   - *Yechim:* Test muhitida pool hajmini kichik (`max: 3` yoki `5`) qilib belgilang.

---

[← Oldingi bo'lim: TDD](04-tdd.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Testcontainers →](06-testcontainers.md)
