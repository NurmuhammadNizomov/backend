# Bo'lim 5: Locks, Deadlocks va `SELECT FOR UPDATE SKIP LOCKED`

MVCC o'quvchilar va yozuvchilarni bir-biridan himoya qilsa ham, bir xil qatorni bir vaqtda o'zgartirmoqchi bo'lgan ikki yozuvchi yoki jadval strukturasini o'zgartirayotgan DDL buyruqlar uchun qulflar (Locks) zarur. PostgreSQL da qulflar uch darajada ishlaydi: Table-level, Row-level va Advisory locks.

---

## 1. Table-Level Locks (`ACCESS SHARE` dan `ACCESS EXCLUSIVE` gacha)

Har bir SQL buyruq jadvalga kirishdan oldin ma'lum darajadagi Table Lock oladi. PostgreSQL da 8 ta table lock darajasi bor. Asosiylari:

| Lock Darajasi | Qaysi buyruqlar oladi | Nimalar bilan to'qnashadi |
| :--- | :--- | :--- |
| **`ACCESS SHARE`** | `SELECT` | Faqat `ACCESS EXCLUSIVE` bilan |
| **`ROW SHARE`** | `SELECT FOR UPDATE / SHARE` | `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| **`ROW EXCLUSIVE`** | `INSERT`, `UPDATE`, `DELETE` | `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| **`SHARE UPDATE EXCLUSIVE`** | `VACUUM`, `ANALYZE`, `CREATE INDEX CONCURRENTLY` | O'zi bilan va undan yuqorilar bilan (`SELECT`/`DML` ni bloklamaydi) |
| **`SHARE`** | `CREATE INDEX` (oddiy) | `INSERT`, `UPDATE`, `DELETE` ni **bloklaydi** (`SELECT` ishlaydi) |
| **`ACCESS EXCLUSIVE`** | `ALTER TABLE`, `DROP TABLE`, `TRUNCATE`, `VACUUM FULL` | **Hamma narsa bilan** (hatto `SELECT` ni ham bloklaydi) |

### Production dagi eng xavfli tuzoq: Lock Queue

Tasavvur qiling, tizimda `orders` jadvaliga sekundiga 5,000 ta `SELECT` va `INSERT` kelmoqda. Bitta uzoq ishlayotgan analitik `SELECT` so'rovi (masalan, 30 sekund) `orders` da `ACCESS SHARE` lock ushlab turibdi.

Shu payt kimdir kichik `ALTER TABLE orders ADD COLUMN note TEXT;` ishga tushirdi:
1. `ALTER TABLE` ga `ACCESS EXCLUSIVE` lock kerak.
2. U 30 sekundlik `SELECT` tugashini kutib **navbatga (Lock Queue)** turadi.
3. Shu soniyadan boshlab kelayotgan **barcha yangi `SELECT` va `INSERT` lar** `ALTER TABLE` ning orqasidan navbatga turib qoladi! Chunki PostgreSQL navbatda kutayotgan kuchliroq lock (`ACCESS EXCLUSIVE`) dan sakrab o'tib yangi `ACCESS SHARE` berishga ruxsat bermaydi (aks holda `ALTER TABLE` hech qachon navbat ololmasdi).
4. 30 sekund ichida barcha app connectionlar tiqilib, sayt butunlay qulab tushadi.

Yechim: DDL buyruqlaridan oldin har doim `SET lock_timeout = '2s';` qo'yish (13-bo'limda batafsil).

---

## 2. Row-Level Locks va `SKIP LOCKED`

Bir nechta tranzaksiya ayni bir qatorni yangilamoqchi bo'lganda PostgreSQL qator darajasida lock oladi. Qizig'i shundaki, PostgreSQL da qator locklari xotirada alohida ro'yxatda emas, to'g'ridan-to'g'ri qatorning `xmax` va `t_infomask` maydonlarida saqlanadi (shuning uchun millionlab qatorni lock qilsangiz ham lock table xotirasi to'lib qolmaydi).

### Row lock turlari
- **`FOR UPDATE`**: Eng kuchli row lock. Boshqa tranzaksiyalarning `UPDATE`, `DELETE`, `SELECT FOR UPDATE/SHARE` qilishini bloklaydi.
- **`FOR NO KEY UPDATE`**: PostgreSQL `UPDATE` qilayotganda agar Primary Key / Unique ustunlar o'zgarmasa, avtomatik shuni oladi. U `FOR KEY SHARE` ni (ya'ni boshqa jadvaldan Foreign Key tekshiruvini) bloklamaydi.
- **`FOR SHARE`**: Qatorni o'qiyotganda hech kim uni o'zgartirmasligini kafolatlaydi, boshqa `FOR SHARE` larni bloklamaydi.
- **`NOWAIT`**: Agar qator band bo'lsa, kutmasdan darhol xato (`could not obtain lock on row`) qaytaradi.

### `SKIP LOCKED`: PostgreSQL da Job Queue qurish

Ko'p workerlar bitta `jobs` jadvalidan vazifa olib ishlayotganda oddiy `FOR UPDATE` qo'llansa, barcha workerlar birinchi qatorning locki bo'shashini kutib navbatda turib qoladi. `SKIP LOCKED` esa band qatorlarni tashlab, keyingi bo'sh qatorni olish imkonini beradi:

```sql
WITH next_job AS (
    SELECT id
    FROM jobs
    WHERE status = 'pending'
    ORDER BY created_at
    LIMIT 1
    FOR UPDATE SKIP LOCKED
)
UPDATE jobs
SET status = 'processing', started_at = now()
FROM next_job
WHERE jobs.id = next_job.id
RETURNING jobs.*;
```

Har bir worker o'ziga alohida qatorni oladi, kutish nolga tushadi va bitta job ikki marta ishlanmaydi.

---

## 3. Advisory Locks (`pg_advisory_lock`)

Ba'zida jadvaldagi aniq qatorni emas, mantiqiy resursni (masalan, "foydalanuvchi #105 uchun to'lov hisoblash" yoki "cron job bir vaqtda faqat bitta pod da ishlasin") qulflash kerak bo'ladi. Redis o'rniga PostgreSQL ning **Advisory Locks** mexanizmini ishlatish mumkin:

- **`pg_advisory_lock(key bigint)`**: Eksklyuziv lock oladi, band bo'lsa kutadi. Sessiya tugaguncha yoki `pg_advisory_unlock(key)` chaqirilguncha turadi.
- **`pg_try_advisory_lock(key bigint)`**: `boolean` qaytaradi. Band bo'lsa kutmaydi, `false` beradi.
- **`pg_advisory_xact_lock(key bigint)`**: Tranzaksiya darajasidagi lock. `COMMIT` yoki `ROLLBACK` da avtomatik yechiladi (PgBouncer Transaction Pooling rejimida faqat shu xavfsiz!).

```sql
-- Bir vaqtda bitta foydalanuvchi uchun parallel balans amallarini to'xtatish
SELECT pg_advisory_xact_lock(hashtext('user_payout_' || user_id::text));
```

---

## 4. Deadlock Detection va Lock Monitoring

### Deadlock qanday yuzaga keladi
- **Tx A:** 1-qatorni lock qiladi, keyin 2-qatorni so'raydi.
- **Tx B:** 2-qatorni lock qiladi, keyin 1-qatorni so'raydi.

Ikkalasi ham bir-birini cheksiz kutadi. PostgreSQL har bir lock kutishini darhol tekshirmaydi (bu qimmat). Buning o'rniga **`deadlock_timeout`** (standart `1s`) vaqt kutadi. Agar 1 sekunddan keyin ham lock bo'shamasa, Deadlock Detector siklni tekshiradi, topilganda tranzaksiyalardan birini o'ldiradi (`ERROR: deadlock detected`, SQLSTATE `40P01`) va ikkinchisiga yo'l ochadi.

Deadlock oldini olishning eng oddiy yo'li: bir nechta qatorni yangilashdan oldin ularni har doim bir xil tartibda (`ORDER BY id`) qulflash.

### Kim kimni bloklayotganini topish

Production da so'rovlar osilib qolganda bloklovchi jarayonni topish uchun:

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.query AS blocked_query,
    blocking.pid AS blocking_pid,
    blocking.query AS blocking_query,
    now() - blocked.query_start AS wait_duration
FROM pg_stat_activity blocked
JOIN pg_locks blocked_locks ON blocked.pid = blocked_locks.pid
JOIN pg_locks blocking_locks ON (
    blocking_locks.locktype = blocked_locks.locktype
    AND blocking_locks.database IS NOT DISTINCT FROM blocked_locks.database
    AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
    AND blocking_locks.pid != blocked_locks.pid
)
JOIN pg_stat_activity blocking ON blocking.pid = blocking_locks.pid
WHERE NOT blocked_locks.granted AND blocking_locks.granted;
```

Yoki PostgreSQL 9.6+ dan beri qisqaroq yordamchi funksiya bor:

```sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by, state, query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

Muammoli sessiyani to'xtatish:
- `SELECT pg_cancel_backend(pid);`: faqat joriy so'rovni bekor qiladi (xavfsizroq).
- `SELECT pg_terminate_backend(pid);`: butun ulanishni uzadi (agar `idle in transaction` bo'lsa).

---

**Keyingi bo'lim:** [Bo'lim 6: Index Turlari: B-Tree, Hash, GIN, GiST, BRIN](06-indexes.md) | [Mundarija](00-index.md)
