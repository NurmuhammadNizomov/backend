# Bo'lim 10: Table Partitioning (Range, List, Hash) va Archiving

Jadval yuz millionlab qatorga (yuzlab gigabaytga) yetganda, oddiy B-Tree indekslar ham RAM ga sig'may qoladi, `VACUUM` soatlab ishlaydi, eski ma'lumotlarni `DELETE` qilish esa ulkan bloat va WAL yuklamasini keltirib chiqaradi. Bunday hollarda **Declarative Partitioning** qo'llaniladi.

---

## 1. Partitioning Turlari

PostgreSQL 10+ dan beri deklarativ partitioning qo'llab-quvvatlanadi. Tashqi tomondan bitta mantiqiy jadval ko'rinadi, ichki tomondan esa ma'lumotlar alohida kichik jadvallarda (partitionlarda) saqlanadi.

### Range Partitioning (Eng ko'p tarqalgan: vaqt bo'yicha)
Loglar, tranzaksiyalar, buyurtmalar uchun ideal:

```sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    user_id BIGINT NOT NULL,
    event_type TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_10 PARTITION OF events
    FOR VALUES FROM ('2026-10-01') TO ('2026-11-01');

CREATE TABLE events_2026_11 PARTITION OF events
    FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');
```
E'tibor bering: `FROM` chegarasi kiradi (`>=`), `TO` chegarasi kirmaydi (`<`).

### List Partitioning
Aniq diskret qiymatlar bo'yicha (masalan, `country_code`, `tenant_id`, `status`):
```sql
CREATE TABLE invoices (
    id BIGINT,
    region TEXT NOT NULL,
    amount BIGINT
) PARTITION BY LIST (region);

CREATE TABLE invoices_uz PARTITION OF invoices FOR VALUES IN ('UZ');
CREATE TABLE invoices_kz PARTITION OF invoices FOR VALUES IN ('KZ');
```

### Hash Partitioning
Ma'lumotni N ta bo'lakka teng taqsimlash uchun (masalan, `user_id` bo'yicha):
```sql
CREATE TABLE user_sessions (
    user_id BIGINT NOT NULL,
    token TEXT
) PARTITION BY HASH (user_id);

CREATE TABLE user_sessions_p0 PARTITION OF user_sessions FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE user_sessions_p1 PARTITION OF user_sessions FOR VALUES WITH (MODULUS 4, REMAINDER 1);
-- p2 va p3 ham xuddi shunday
```

---

## 2. Partition Pruning (Static va Dynamic)

Partitioning ning asosiy tezlik foydasi **Partition Pruning** da: Planner so'rovga aloqasi bo'lmagan bo'limlarni umuman ochmaydi.

1. **Static Pruning (Plan Time):** `WHERE created_at >= '2026-11-05'` kabi doimiy qiymat berilganda Planner reja tuzish paytidayoq `events_2026_10` ni chiqarib tashlaydi va faqat `events_2026_11` ni skanerlaydi.
2. **Dynamic Pruning (Execution Time):** Agar qiymat `JOIN` yoki tayyorlangan parametr (`$1`) dan kelsa, Planner barcha partitionlarni rejaga kiritadi, lekin Executor bajarish paytida keraksizlarini tashlab ketadi (`Subplans Removed: 11` ko'rinishida `EXPLAIN` da chiqadi).

---

## 3. `ATTACH` / `DETACH PARTITION CONCURRENTLY` va Archiving

Partitioning ning eng katta operational ustunligi: eski ma'lumotni o'chirishda `DELETE` emas, **`DROP TABLE`** ishlatish.
- 100 million qatorni `DELETE FROM events WHERE created_at < '2025-01-01'` qilish soatlab vaqt oladi, WAL ni to'ldiradi va jadvalda katta bloat qoldiradi.
- Partitionni uzib tashlash esa millisekundlarda tugaydi va disk joyini darhol OS ga qaytaradi.

### Bloklamasdan arxivlash (PostgreSQL 14+)

Oddiy `ALTER TABLE events DETACH PARTITION events_2025_01;` asosiy jadvalga `ACCESS EXCLUSIVE` lock oladi (barcha so'rovlarni to'xtatadi). Shuning uchun production da `CONCURRENTLY` ishlatiladi:

```sql
-- 1. Asosiy jadvaldan bloklamasdan uzish (faqat SHARE UPDATE EXCLUSIVE lock)
ALTER TABLE events DETACH PARTITION events_2025_01 CONCURRENTLY;

-- 2. Endi events_2025_01 oddiy mustaqil jadval. Uni pg_dump qilib S3 ga arxivlash yoki o'chirish mumkin:
DROP TABLE events_2025_01;
```

### Yangi partition ulash (`ATTACH PARTITION`)
Agar asosiy jadvalda `DEFAULT` partition yaratilgan bo'lsa, yangi partition `ATTACH` qilinganda PostgreSQL `DEFAULT` partitionni to'liq tekshirib chiqishga majbur bo'ladi va bu lock oladi. Shuning uchun iloji boricha `DEFAULT` partition o'rniga kelajakdagi 2-3 oylik partitionlarni oldindan (`pg_partman` yordamida) yaratib qo'yish tavsiya etiladi.

---

## 4. Partitioning Cheklovlari

1. **Primary Key va Unique Index:** Partitioned jadvalda har qanday `PRIMARY KEY` yoki `UNIQUE` cheklov **albatta partition kalitini o'z ichiga olishi shart** (masalan, `PRIMARY KEY (id, created_at)`). Sababi: PostgreSQL global bitta indeks emas, har bir partition uchun alohida lokal indeks saqlaydi, shuning uchun boshqa partitionlardagi `id` takrorlanmasligini tekshira olmaydi.
2. **Juda ko'p partition xavfi:** Bitta jadvalda 10,000 ta partition yaratish Planning Time ni sekinlashtiradi va backend jarayonlari xotirasini oshiradi. Odatda bir jadvalda bir necha yuztagacha (masalan, oylik yoki haftalik) partition maqbul hisoblanadi.

---

**Keyingi bo'lim:** [Bo'lim 11: Connection Pooling: PgBouncer (Session vs Transaction Mode)](11-connection-pooling.md) | [Mundarija](00-index.md)
