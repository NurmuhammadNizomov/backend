# Bo'lim 7: Composite, Partial, Covering (INCLUDE) va Expression Indexes

Oddiy bir ustunli indekslar ko'p shartli so'rovlarda yetarli bo'lmaydi. Indeks hajmini kamaytirish va jadval sahifalariga (heap) umuman murojaat qilmaslik uchun PostgreSQL ning kengaytirilgan indeks imkoniyatlaridan foydalaniladi.

---

## 1. Composite Index Ustunlar Tartibi

Bir nechta ustundan iborat indeks yaratganda (`CREATE INDEX ON t (a, b)`) ustunlar tartibi hal qiluvchi ahamiyatga ega. B-Tree ma'lumotlarni avval `a` bo'yicha, `a` teng bo'lgan joylarda esa `b` bo'yicha saralaydi.

Ko'p uchraydigan noto'g'ri qarash: "eng ko'p unikal qiymatli (high selectivity) ustunni birinchi qo'yish kerak". Aslida esa eng asosiy qoida: **Equality before Range** (Tenglik sharti diapazon shartidan oldin kelishi kerak).

### Misol
So'rov:
```sql
SELECT * FROM orders
WHERE status = 'pending' AND created_at >= '2026-10-01';
```

- **Noto'g'ri tartib `(created_at, status)`:** Indeks `created_at >= '2026-10-01'` ga tushadigan barcha qatorlarni (masalan, 1 millionta `completed`, `cancelled`, `pending`) o'qib chiqishga majbur bo'ladi va ulardan `status = 'pending'` larni filtrlaydi.
- **To'g'ri tartib `(status, created_at)`:** Indeks to'g'ridan-to'g'ri `status = 'pending'` bo'lgan qismga sakraydi va o'sha yerning o'zidan `created_at >= '2026-10-01'` larni uzluksiz diapazon sifatida o'qib oladi.

Shuningdek, `(a, b, c)` composite indeksi `WHERE a = 1` va `WHERE a = 1 AND b = 2` so'rovlariga yordam beradi, lekin `WHERE b = 2` so'rovi uchun B-Tree indeksi samarali ishlamaydi (leftmost prefix qoidasi).

---

## 2. Partial Index (`WHERE` bilan)

Jadvaldagi qatorlarning faqat ma'lum bir qismi tez-tez qidirilsa, butun jadvalni indekslash shart emas.

Misol: `orders` jadvalida 50 million qator bor, shundan 99% i `completed`, faqat 10,000 tasi `pending`. Workerlar esa faqat `pending` buyurtmalarni qidiradi:

```sql
CREATE INDEX idx_orders_pending ON orders (created_at)
WHERE status = 'pending';
```

Afzalliklari:
1. Indeks hajmi 5000 barobar kichik bo'ladi va doim RAM (`shared_buffers`) da turadi.
2. `completed` qatorlar yangilanganda yoki qo'shilganda bu indeksni yangilashga hojat qolmaydi (yozish tezlashadi).

Soft-delete qilingan jadvallarda ham bu standart amaliyot:
```sql
CREATE UNIQUE INDEX idx_users_active_email ON users (email)
WHERE deleted_at IS NULL;
```
**Eslatma:** Query Planner partial indeksdan foydalanishi uchun SQL so'rovdagi `WHERE` sharti indeksdagi `WHERE` shartini mantiqan qanoatlantirishi kerak (`WHERE status = 'pending'` yozilishi shart).

---

## 3. Expression Index

Agar so'rovda ustunga funksiya qo'llansa, oddiy indeks ishlamaydi:

```sql
-- Bu so'rov users(email) dagi oddiy indeksni ISHLATMAYDI:
SELECT * FROM users WHERE LOWER(email) = 'ali@example.com';
```

Buning uchun indeksni aynan o'sha ifoda ustida qurish kerak:

```sql
CREATE INDEX idx_users_email_lower ON users (LOWER(email));
```

JSONB ichidagi aniq maydonni B-Tree bilan tez qidirish uchun ham expression index qulay:

```sql
CREATE INDEX idx_events_user_id ON events ((payload->>'user_id'));
```

---

## 4. Covering Index (`INCLUDE`) va Index-Only Scan

Oddiy **Index Scan** qanday ishlaydi:
1. Indeksdan qidirilayotgan qiymatning `ctid` manzili topiladi.
2. So'ngra jadvalning (Heap) 8KB sahifasiga borib, qolgan ustunlar o'qiladi va MVCC ko'rinishi (`xmin`/`xmax`) tekshiriladi.

Agar so'rovga kerakli **barcha ustunlar** indeksning o'zida bo'lsa, PostgreSQL jadvalga umuman bormasdan natijani to'g'ridan-to'g'ri indeksdan qaytarishi mumkin: bu **Index-Only Scan**.

PostgreSQL 11+ dan beri B-Tree indeksining saralash kalitiga qo'shmasdan, faqat barg sahifalarida (leaf pages) qo'shimcha ustunlarni saqlash uchun `INCLUDE` kalit so'zi bor:

```sql
CREATE INDEX idx_orders_user_covering ON orders (user_id)
INCLUDE (status, total_amount);
```

Endi quyidagi so'rov jadvalga murojaat qilmaydi:
```sql
SELECT status, total_amount FROM orders WHERE user_id = 123;
```
Nega `(user_id, status, total_amount)` o'rniga `INCLUDE` yaxshiroq?
- `INCLUDE` ustunlari B-Tree ning yuqori (Branch/Root) sahifalariga kirmaydi, indeks kichikroq bo'ladi.
- Indeks `UNIQUE (user_id)` bo'lsa ham, `INCLUDE (status)` qo'shib uni covering unique index qilish mumkin.

### Visibility Map (VM) va `VACUUM` ning roli

Indeks ichida `xmin` va `xmax` saqlanmaydi! Shuning uchun Index-Only Scan paytida PostgreSQL qatorning barcha tranzaksiyalarga ko'rinishini qayerdan biladi?

Buning uchun har bir jadvalning **Visibility Map (`.vm`)** fayli bor. Unda har bir 8KB sahifa uchun `all-visible` biti turadi:
- Agar sahifa `all-visible` deb belgilangan bo'lsa, PostgreSQL heap sahifaga bormasdan natijani indeksdan qaytaraveradi.
- Agar sahifada yaqinda `INSERT` yoki `UPDATE` bo'lgan bo'lsa, `all-visible` biti o'chiriladi va PostgreSQL baribir heap ga borishga majbur bo'ladi (`Heap Fetches: N` `EXPLAIN` da ko'rinadi).
- Bu bitni faqat **`VACUUM`** (yoki Autovacuum) qayta yoqadi. Demak, `VACUUM` kechiksa, Index-Only Scan ham sekinlashadi.

---

**Keyingi bo'lim:** [Bo'lim 8: Query Planner, Statistics va `EXPLAIN (ANALYZE, BUFFERS)`](08-query-planner.md) | [Mundarija](00-index.md)
