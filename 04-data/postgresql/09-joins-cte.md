# Bo'lim 9: Join Algoritmlari, CTE va Window Functions

Ikki jadvalni birlashtirganda (`JOIN`) PostgreSQL uchta fizik algoritmdan birini tanlaydi. Har birining o'z xotira talabi, vaqt murakkabligi va ideal sharoiti bor.

---

## 1. Join Algoritmlari

### Nested Loop Join
Tashqi jadvaldagi (Outer) har bir qator uchun ichki jadvalni (Inner) qidirib chiqadi.
- **Qachon tezkor:** Tashqi tomon juda kichik (masalan, 1-50 ta qator) va ichki tomonda join ustuni bo'yicha **indeks** bor bo'lsa.
- **Qachon falokat:** Ikkala jadval katta bo'lib, ichki tomonda indeks bo'lmasa: murakkablik $O(N \times M)$ ga aylanadi. Planner odatda bundan qochadi, lekin noto'g'ri `rows` statistikasi tufayli ba'zan adashib Nested Loop tanlab qo'yishi mumkin.

### Hash Join
1. Kichikroq jadvalni o'qib, join kaliti bo'yicha xotirada (`work_mem` ichida) **Hash Table** quradi.
2. Ikkinchi jadvalni ketma-ket o'qib, har bir qatorni shu Hash Table dan $O(1)$ da tekshiradi.
- **Qachon tezkor:** Katta jadvallarni tenglik (`=`) operatori bilan ulaganda (indeks bo'lmasa ham).
- **Xavfi:** Agar kichik jadval `work_mem` ga sig'masa, PostgreSQL ma'lumotni bir nechta batch larga bo'lib diskka yozadi (`Batches: 8`). Bu jarayonni sekinlashtiradi.
- **Cheklovi:** Faqat tenglik (`=`) joinlarida ishlaydi (`<`, `>` da ishlamaydi).

### Merge Join
Ikkala jadval join kaliti bo'yicha **saralangan** holatda olinadi (yoki B-Tree indeksdan tayyor saralangan holda o'qiladi, yoki `Sort` tuguni orqali saralanadi) va ikki ko'rsatkich (two-pointer) bilan bir marta yurib birlashtiriladi.
- **Qachon tezkor:** Jadvallar juda katta bo'lib, Hash Table `work_mem` ga sig'maganda yoki ikkala tomonda tayyor B-Tree indeks bo'lganda.
- **Afzalligi:** Xotirada katta hash jadval ushlab turmaydi, oqim (streaming) tarzida ishlaydi.

---

## 2. CTE (`WITH`), Materialized vs Inlined va Recursive CTE

### CTE Materialization (PG 12+ o'zgarishi)
PostgreSQL 11 va undan oldingi versiyalarda `WITH` (CTE) har doim **optimization fence** (to'siq) edi: CTE ichidagi so'rov alohida bajarilib, natijasi vaqtinchalik xotiraga (materialized) yozilar, tashqi `WHERE` sharti CTE ichiga kiritilmas edi.

**PostgreSQL 12+ dan boshlab** standart xatti-harakat o'zgargan:
- Agar CTE side-effect siz (`SELECT`) bo'lsa va tashqi so'rovda **faqat 1 marta** ishlatilsa, Planner uni avtomatik asosiy so'rov ichiga qo'shib yuboradi (**Inlined**): xuddi subquery kabi indekslardan foydalana oladi.
- Agar CTE bir necha marta ishlatilsa yoki foydalanuvchi xohlasa, boshqarish mumkin:

```sql
WITH recent_orders AS NOT MATERIALIZED (
    SELECT * FROM orders WHERE created_at >= '2026-10-01'
)
SELECT * FROM recent_orders WHERE user_id = 42;
-- Planner user_id = 42 shartini ichkariga tushiradi va (user_id, created_at) indeksini ishlatadi.
```

Agar og'ir hisob-kitob natijasini qayta hisoblamaslik uchun qat'iy bir marta bajarish kerak bo'lsa, `AS MATERIALIZED` yoziladi.

### Recursive CTE (`WITH RECURSIVE`)
Iyerarxik ma'lumotlar (kategoriyalar daraxti, tashkiliy tuzilma, xodimlar va menejerlar) uchun ishlatiladi:

```sql
WITH RECURSIVE org_tree AS (
    -- 1. Anchor member (boshlang'ich tugun)
    SELECT id, name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- 2. Recursive member
    SELECT e.id, e.name, e.manager_id, t.level + 1
    FROM employees e
    JOIN org_tree t ON e.manager_id = t.id
)
SELECT * FROM org_tree;
```

Agar ma'lumotlarda cheksiz sikl (A -> B -> A) bo'lish ehtimoli bo'lsa, PostgreSQL 14+ da `CYCLE id SET is_cycle USING path` qo'shish sikldan himoya qiladi.

---

## 3. Window Functions (`OVER (...)`)

`GROUP BY` qatorlarni bitta guruhga siqib qo'yadi. **Window Functions** esa har bir qatorni saqlab qolgan holda, unga qo'shni qatorlar yoki guruh bo'yicha hisob-kitob natijasini yoniga qo'shib beradi.

### Asosiy funksiyalar
- **Reyting:** `ROW_NUMBER()` (1, 2, 3, 4), `RANK()` (1, 2, 2, 4), `DENSE_RANK()` (1, 2, 2, 3).
- **Qo'shni qatorlar:** `LAG(col, 1)` (oldingi qator), `LEAD(col, 1)` (keyingi qator).
- **Agregatlar:** `SUM(amount) OVER (PARTITION BY user_id ORDER BY created_at)`: har bir foydalanuvchi uchun o'sib boruvchi balans (running total).

### Misol: Har bir mijozning oxirgi 2 ta buyurtmasi

```sql
WITH ranked_orders AS (
    SELECT
        id,
        user_id,
        total_amount,
        created_at,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn
    FROM orders
)
SELECT id, user_id, total_amount, created_at
FROM ranked_orders
WHERE rn <= 2;
```

### `ROWS BETWEEN` vs `RANGE BETWEEN`
Running total yozilganda (`OVER (ORDER BY created_at)`), PostgreSQL sukut bo'yicha `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` ishlatadi. Agar ikkita buyurtmaning `created_at` vaqti bir xil bo'lsa, `RANGE` ularning ikkalasini ham "current row" deb hisoblab yig'indiga qo'shib yuboradi. Aniq qatorlar ketma-ketligi kerak bo'lganda `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` yozish xavfsizroq va tezroq.

---

**Keyingi bo'lim:** [Bo'lim 10: Table Partitioning va Archiving](10-partitioning.md) | [Mundarija](00-index.md)
