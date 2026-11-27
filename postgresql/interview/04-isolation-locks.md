# Interview Savollari: Isolation Levels, Locks & Deadlocks (Bo'lim 4-5)

[← Interview Mundarijasi](00-index.md) | [Asosiy Kurs](../00-index.md)

---

### 1. `[Junior+]` PostgreSQL da standart Isolation Level qaysi va `Read Uncommitted` qanday ishlaydi?

**Javob:** Standart daraja **Read Committed**. Unda har bir alohida SQL buyruq boshlanishida yangi snapshot olinadi, shuning uchun bitta tranzaksiya ichidagi ikkita `SELECT` o'rtasida boshqa tranzaksiya commit qilgan o'zgarishlar ko'rinadi (Non-Repeatable Read mumkin).

PostgreSQL da `READ UNCOMMITTED` tanlansa ham, MVCC arxitekturasi commit bo'lmagan ma'lumotni o'qishga yo'l qo'ymagani uchun u ichki tomondan **Read Committed** kabi ishlaydi (Dirty Read umuman mavjud emas).

---

### 2. `[Middle+]` `Repeatable Read` va `Serializable` o'rtasidagi farq nimada? Write Skew misolini keltiring.

**Javob:** PostgreSQL ning `REPEATABLE READ` darajasi SQL standartidan kuchliroq: u tranzaksiya boshida bitta snapshot oladi va **Phantom Read ga ham yo'l qo'ymaydi**. Lekin unda **Write Skew** anomaliyasi sodir bo'lishi mumkin.

**Misol:** Ikki shifokor navbatda (`on_call = true`). Qoida: kamida 1 kishi qolishi shart. Tx 1 va Tx 2 bir vaqtda `SELECT count(*) ...` qilib `2` ko'radi. Tx 1 birinchi shifokorni `false` qiladi, Tx 2 ikkinchi shifokorni `false` qiladi. Har xil qatorlar yangilangani uchun lock to'qnashuvi bo'lmaydi va natijada 0 ta shifokor qoladi.

`SERIALIZABLE` (SSI: Serializable Snapshot Isolation) da PostgreSQL `SIREAD` predicate locklar orqali tranzaksiyalar orasidagi o'qish-yozish bog'liqliklarini kuzatadi va shunday sikl aniqlansa, ikkinchi tranzaksiyani `40001` (serialization failure) xatosi bilan bekor qiladi. Ilova bu xatoda tranzaksiyani retry qilishi kerak.

---

### 3. `[Middle]` `ALTER TABLE orders ADD COLUMN note TEXT;` ishga tushirilganda nega saytdagi oddiy `SELECT` lar ham qotib qolishi mumkin?

**Javob:** `ALTER TABLE` jadvalga **`ACCESS EXCLUSIVE`** lock oladi. Agar shu paytda bitta uzoq ishlayotgan `SELECT` (`ACCESS SHARE`) bo'lsa:
1. `ALTER TABLE` o'sha `SELECT` tugashini kutib **Lock Queue** ga turadi.
2. Shu paytdan boshlab kelgan **barcha yangi `SELECT` va `INSERT` lar** ham `ALTER TABLE` ning orqasidan navbatga turib qoladi, chunki PostgreSQL kutayotgan kuchliroq lock dan sakrab o'tishga ruxsat bermaydi.

Natijada bitta uzoq `SELECT` va bitta `ALTER TABLE` butun jadvalga kirishni to'xtatib qo'yadi. Shuning uchun DDL dan oldin doim `SET lock_timeout = '2s';` qo'yish shart.

---

### 4. `[Middle+]` PostgreSQL da Job Queue (ishlar navbati) qurishda `SKIP LOCKED` nega kerak?

**Javob:** Bir nechta worker bir vaqtda `jobs` jadvalidan `status = 'pending'` qatorni olishi kerak. Oddiy `SELECT ... FOR UPDATE LIMIT 1` ishlatilsa, 1-worker birinchi qatorni lock qiladi, qolgan 20 ta worker esa xuddi shu qator bo'shashini kutib navbatda turib qoladi.

`FOR UPDATE SKIP LOCKED` ishlatilganda esa boshqa worker tomonidan lock qilingan qatorlar tashlab ketiladi va har bir worker darhol keyingi bo'sh qatorni oladi:
```sql
WITH next_job AS (
    SELECT id FROM jobs WHERE status = 'pending'
    ORDER BY created_at LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE jobs SET status = 'processing' FROM next_job WHERE jobs.id = next_job.id RETURNING jobs.*;
```

---

### 5. `[Middle]` `FOR UPDATE` va `FOR NO KEY UPDATE` ning farqi nimada?

**Javob:** `FOR UPDATE` qatorni to'liq bloklaydi, shu jumladan boshqa jadvaldan bu qatorga `FOREIGN KEY` orqali bog'lanmoqchi bo'lgan `INSERT` larni ham (chunki FK tekshiruvi `FOR KEY SHARE` lock oladi).

Agar siz faqat Primary Key yoki Unique ustunlarga tegmasdan qatorni yangilamoqchi bo'lsangiz, `FOR NO KEY UPDATE` (oddiy `UPDATE` da ham PostgreSQL o'zi shuni oladi) ishlatiladi. U `FOR KEY SHARE` bilan to'qnashmaydi, shuning uchun boshqa jadvallardagi bog'liq `INSERT` lar bloklanmaydi.

---

### 6. `[Senior]` Deadlock qanday aniqlanadi va production da bloklayotgan so'rovni qanday topasiz?

**Javob:** Ikki tranzaksiya bir-birining lockini kutib sikl hosil qilganda Deadlock yuzaga keladi. PostgreSQL har bir kutishda darhol tekshirmaydi; `deadlock_timeout` (standart `1s`) o'tgach Deadlock Detector ishga tushib, sikldagi tranzaksiyalardan birini `40P01` xatosi bilan o'ldiradi.

Bloklayotgan jarayonni topish uchun `pg_stat_activity` va `pg_blocking_pids()` funksiyasi ishlatiladi:
```sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by, state, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```
Muammoli sessiyani to'xtatish uchun avval `pg_cancel_backend(pid)`, agar `idle in transaction` bo'lsa `pg_terminate_backend(pid)` chaqiriladi.

---

### 7. `[Middle+]` Advisory Locks nima va PgBouncer Transaction Pooling da qaysi turini ishlatish kerak?

**Javob:** Advisory Lock: bu jadval yoki qatorga emas, ilova mantiqidagi ixtiyoriy 64-bitli kalitga qo'yiladigan lock (`pg_advisory_lock(key)`). Distributed lock (masalan, Redis lock) o'rniga ishlatish mumkin.

PgBouncer **Transaction Pooling** rejimida sessiya darajasidagi `pg_advisory_lock()` ni ishlatib bo'lmaydi, chunki tranzaksiya tugagach backend boshqa mijozga o'tib ketadi va `pg_advisory_unlock()` umuman boshqa backendga tushib lock ochilmay qoladi. Shu sababli tranzaksiya tugashi bilan avtomatik yechiladigan **`pg_advisory_xact_lock(key)`** ishlatilishi shart.
