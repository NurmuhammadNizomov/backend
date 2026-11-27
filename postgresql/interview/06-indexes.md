# Interview Savollari: Indexes (Bo'lim 6-7)

[← Interview Mundarijasi](00-index.md) | [Asosiy Kurs](../00-index.md)

---

### 1. `[Junior+]` B-Tree, GIN, GiST va BRIN indekslarining asosiy qo'llanilish sohalari qanday?

**Javob:**
- **B-Tree:** Standart indeks. `=`, `<`, `>`, `BETWEEN`, `IN`, `IS NULL`, `ORDER BY` va boshidan boshlanuvchi `LIKE 'abc%'` uchun.
- **GIN (Generalized Inverted Index):** Bitta ustun ichida ko'p element bo'lganda (`JSONB` `@>`/`?`, `ARRAY` `&&`/`@>`, Full-Text Search `tsvector`, `pg_trgm` bilan `ILIKE '%abc%'`).
- **GiST:** Geo-koordinatalar (PostGIS), Range tiplari (`tstzrange` overlap `&&`) va `EXCLUDE USING gist` cheklovlari uchun.
- **BRIN:** Milliardlab qatorli append-only jadvallarda (vaqt bo'yicha saralangan loglar) har bir sahifa bloki uchun `MIN`/`MAX` saqlaydi. B-Tree dan 100-1000x kichik.

---

### 2. `[Middle]` `WHERE status = 'paid' AND created_at >= '2026-10-01'` so'rovi uchun `(status, created_at)` yaxshiroqmi yoki `(created_at, status)`?

**Javob:** **`(status, created_at)`** yaxshiroq. Qoida: **Equality before Range** (tenglik sharti diapazon shartidan oldin kelishi kerak).

Agar `(created_at, status)` bo'lsa, indeks `2026-10-01` dan keyingi barcha statuslarni (`cancelled`, `pending`, `paid`) o'qib chiqib, keyin `status = 'paid'` ni filtrlaydi. `(status, created_at)` da esa indeks to'g'ridan-to'g'ri `'paid'` bo'limiga sakraydi va o'sha yerdan `created_at >= '2026-10-01'` larni ketma-ket oladi.

---

### 3. `[Middle]` Partial Index nima va qachon ishlatiladi?

**Javob:** `WHERE` sharti bilan yaratilgan indeks: jadvaldagi qatorlarning faqat kerakli qismini indekslaydi:
```sql
CREATE INDEX idx_orders_pending ON orders (created_at) WHERE status = 'pending';
```
Agar 50 million qatorning faqat 10 mingtasi `pending` bo'lsa, bu indeks ming barobar kichik bo'ladi, RAM da doim saqlanadi va `completed` qatorlar yangilanganda indeksga tegilmaydi. Soft-delete (`WHERE deleted_at IS NULL`) jadvallarda `UNIQUE` email tekshiruvi uchun ham aynan shu usul qo'llaniladi.

---

### 4. `[Middle+]` Covering Index (`INCLUDE`) nima va Index-Only Scan da `VACUUM` ning qanday aloqasi bor?

**Javob:** Covering index `INCLUDE (col1, col2)` yordamida so'rovga kerakli qo'shimcha ustunlarni indeksning barg (leaf) sahifalarida saqlaydi. Natijada PostgreSQL jadvalga (Heap) bormasdan **Index-Only Scan** bajaradi.

Lekin indeksda MVCC ma'lumotlari (`xmin`/`xmax`) yo'q. Shuning uchun PostgreSQL har bir sahifaning **Visibility Map (`.vm`)** dagi `all-visible` bitini tekshiradi. Agar sahifa yaqinda `INSERT`/`UPDATE` qilingan bo'lsa, bu bit o'chirilgan bo'ladi va PostgreSQL baribir Heap ga murojaat qilishga majbur bo'ladi (`Heap Fetches > 0`). `all-visible` bitini esa faqat **`VACUUM`** qayta yoqadi. Demak, autovacuum kechiksa Index-Only Scan sekinlashadi.

---

### 5. `[Middle+]` BRIN indeksi qaysi sharoitda umuman foyda bermaydi?

**Javob:** BRIN ustun qiymatlari diskda fizik tartibda joylashgan (`correlation` 1.0 yoki -1.0 ga yaqin) bo'lsagina ishlaydi, masalan `created_at`. Agar `user_id` yoki `email` kabi tasodifiy tartibda keladigan ustunga BRIN qo'yilsa, har bir 128 sahifalik blokda `MIN` eng kichik qiymat, `MAX` eng katta qiymat bo'lib qoladi va Planner baribir barcha bloklarni skanerlashga majbur bo'ladi.

---

### 6. `[Senior]` GIN indeksida `fastupdate` (Pending List) qanday muammo keltirib chiqarishi mumkin?

**Javob:** GIN indeksini har bir `INSERT` da darhol yangilash qimmat bo'lgani uchun `fastupdate = on` rejimida yangi kalitlar vaqtinchalik **Pending List** ga tashlanadi. Pending list `gin_pending_list_limit` (default 4MB) ga to'lganda, o'sha paytda `INSERT` qilayotgan tasodifiy mijoz butun listni asosiy daraxtga ko'chirishga majbur bo'ladi va kutilmagan latency spike yuz beradi. Shuningdek, list katta bo'lsa `SELECT` vaqtida ham uni qo'shimcha skanerlashga to'g'ri keladi. Yuqori yuklamali tizimlarda `gin_pending_list_limit` kichraytiriladi yoki `Autovacuum` tezlashtiriladi.
