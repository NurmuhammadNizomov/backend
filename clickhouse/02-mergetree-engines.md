# Bo'lim 2: MergeTree Oilasi — MergeTree, ReplacingMergeTree, SummingMergeTree

ClickHouse kuchining asosiy qismi `MergeTree` engine oilasida yotadi. Bu engine ma'lumotlarni qanday saqlash, tartiblash, birlashtirish (merge) va deduplikatsiya qilishni belgilaydi.

---

## 1. Background Parts Merge Jarayoni

ClickHouse'ga har safar `INSERT` qilinganda, u yangi ma'lumotni darhol katta faylga qo'shmaydi. Buning o'rniga `ORDER BY` bo'yicha tartiblangan yangi mustaqil papka (data part) yaratadi.

```text
INSERT 1 (50k rows)  ---> part_1_1_0/
INSERT 2 (50k rows)  ---> part_2_2_0/
INSERT 3 (50k rows)  ---> part_3_3_0/
```

Agar har bir `INSERT` alohida part bo'lib qolaversa, `SELECT` paytida minglab fayllarni ochishga to'g'ri keladi. Buni oldini olish uchun ClickHouse fonda (background) kichik partlarni kattaroq partlarga birlashtiradi (merge):

```text
part_1_1_0/ + part_2_2_0/ + part_3_3_0/  ===(background merge)===>  part_1_3_1/
```

Birlashtirish jarayoni LSM-Tree (Log-Structured Merge-Tree) g'oyasiga o'xshaydi:
- Yozish (insert) har doim append-only va tez.
- Tartiblash va qayta tashkil qilish fonda merge paytida bajariladi.
- Birlashtirish tugagach, eski kichik partlar ma'lum vaqtdan keyin (`old_parts_lifetime`, default 8 daqiqa) diskdan o'chiriladi.

### `OPTIMIZE TABLE` haqida ogohlantirish

Ba'zan dasturchilar merge jarayonini majburan chaqirish uchun `OPTIMIZE TABLE ... FINAL` yozishadi. Production'da buni odatiy holga aylantirish xato:
- `OPTIMIZE TABLE ... FINAL` butun jadval yoki partitsiyani bitta katta partga qayta yozadi.
- Bu juda katta disk I/O va xotira sarflaydi, joriy `SELECT` va `INSERT` so'rovlarini sekinlashtiradi.
- Uni faqat favqulodda holatlarda (masalan, katta migratsiyadan keyin bitta sovuq partitsiyani ixchamlashtirish uchun) ishlatish kerak.

---

## 2. `ReplacingMergeTree` (Deduplikatsiya)

ClickHouse'da `UNIQUE` constraint yo'q. Agar bir xil `id` bilan ikkita qator `INSERT` qilinsa, oddiy `MergeTree` ikkalasini ham saqlaydi.

`ReplacingMergeTree` bir xil `ORDER BY` kalitiga ega qatorlarni **merge paytida** bittaga qisqartiradi (oxirgi yozilganini yoki versiyasi kattasini qoldiradi).

```sql
CREATE TABLE orders (
    order_id UInt64,
    status String,
    amount UInt64,
    updated_at DateTime
) ENGINE = ReplacingMergeTree(updated_at)
ORDER BY order_id;
```

Bu yerda `updated_at` — versiya ustuni (ixtiyoriy). Agar berilmasa, oxirgi kelgan partdagi qator qoladi. Agar berilsa, `updated_at` qiymati eng katta bo'lgan qator saqlab qolinadi.

### Muhim qoida: Deduplikatsiya darhol sodir bo'lmaydi

`INSERT` qilingan zahoti qatorlar turli partlarda turadi. Background merge qachon ishlashi kafolatlanmagan. Shuning uchun oddiy `SELECT * FROM orders WHERE order_id = 10` ikkita qator qaytarishi mumkin!

Aniq natija olishning ikki yo'li bor:

1. **`FINAL` modifikatori**:
```sql
SELECT * FROM orders FINAL WHERE order_id = 10;
```
`FINAL` o'qish paytida partlardagi dublikatlarni xotirada birlashtirib beradi.
**Narxi:** `FINAL` ko'proq CPU va RAM sarflaydi, chunki barcha mos keluvchi partlardagi primary key ustunlarini o'qib, solishtirishi kerak. Yangi ClickHouse versiyalarida `do_not_merge_across_partitions_select_final = 1` sozlamasi bilan ancha tezlashgan, lekin baribir oddiy `SELECT`dan sekinroq.

2. **`argMax` agregatsiyasi (ko'pincha tezroq usul)**:
```sql
SELECT
    order_id,
    argMax(status, updated_at) AS status,
    argMax(amount, updated_at) AS amount
FROM orders
GROUP BY order_id;
```

---

## 3. `SummingMergeTree`

`SummingMergeTree` bir xil `ORDER BY` kalitiga ega qatorlarni merge paytida yig'ib (summa qilib) bitta qatorga aylantiradi. Hisoblagichlar (counters) va kundalik statistika uchun qulay.

```sql
CREATE TABLE daily_stats (
    event_date Date,
    app_id UInt32,
    views UInt64,
    clicks UInt64
) ENGINE = SummingMergeTree((views, clicks))
ORDER BY (event_date, app_id);
```

Agar siz ikki marta quyidagini kiritsangiz:
- `('2026-05-01', 10, 100, 5)`
- `('2026-05-01', 10, 50, 2)`

Merge'dan keyin diskda bitta qator qoladi: `('2026-05-01', 10, 150, 7)`.

Lekin bu yerda ham merge kutilmasdan so'rov berilsa, `SELECT` da baribir `sum()` ishlatish shart:

```sql
SELECT
    event_date,
    app_id,
    sum(views) AS total_views,
    sum(clicks) AS total_clicks
FROM daily_stats
GROUP BY event_date, app_id;
```

`SummingMergeTree` faqat saqlanadigan qatorlar sonini kamaytirib, kelajakdagi `sum()` so'rovlarini tezlashtiradi.

---

## 4. `CollapsingMergeTree` va `VersionedCollapsingMergeTree`

Agar qatorni o'zgartirish yoki o'chirish kerak bo'lsa, `ReplacingMergeTree` ga alternativa sifatida `CollapsingMergeTree` ishlatiladi. U `Sign` ustuni (`Int8`: `1` yoki `-1`) bilan ishlaydi:
- Yangi holat: `sign = 1`
- Oldingi holatni bekor qilish: `sign = -1`

Merge paytida bir xil `ORDER BY` kalitli `1` va `-1` juftliklari bir-birini yo'qotadi (collapse).

```sql
CREATE TABLE user_balances (
    user_id UInt64,
    balance Int64,
    sign Int8
) ENGINE = CollapsingMergeTree(sign)
ORDER BY user_id;

-- Balans 100 edi, endi 150 bo'ldi:
INSERT INTO user_balances VALUES (1, 100, -1), (1, 150, 1);
```

So'rov paytida:
```sql
SELECT user_id, sum(balance * sign) AS current_balance
FROM user_balances
GROUP BY user_id
HAVING sum(sign) > 0;
```

**Kamchiligi:** Agar `-1` qatori `1` qatoridan oldin kelib qolsa (parallel insertlarda tartib buzilsa), oddiy `CollapsingMergeTree` chalkashadi. Bunday holatda `VersionedCollapsingMergeTree(sign, version)` ishlatish kerak.

---

## Qaysi engine'ni tanlash kerak?

| Vazifa | Engine |
|---|---|
| Loglar, eventlar, o'zgarmas faktlar | `MergeTree` |
| O'zgarib turuvchi yozuvlar (buyurtma holati, profil) | `ReplacingMergeTree(updated_at)` |
| Oldindan yig'ilgan hisoblagichlar (views, revenue) | `SummingMergeTree` |
| Murakkab agregatlar (`uniq`, `quantile`) | `AggregatingMergeTree` (5-bo'limda) |

---

Oldingi bo'lim: [Bo'lim 1: Ustunli (Columnar) vs Qatorli (OLTP) Baza Farqi](01-columnar-storage.md)  
Keyingi bo'lim: [Bo'lim 3: Primary Key (ORDER BY), Granules va Sparse Index](03-primary-key-granules.md)
