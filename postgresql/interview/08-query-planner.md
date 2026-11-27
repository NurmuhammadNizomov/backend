# Interview Savollari: Query Planner, EXPLAIN & Joins (Bo'lim 8-9)

[← Interview Mundarijasi](00-index.md) | [Asosiy Kurs](../00-index.md)

---

### 1. `[Junior+]` Jadvalda indeks bor, lekin PostgreSQL baribir Sequential Scan tanlayapti. Sabablari nima bo'lishi mumkin?

**Javob:**
1. **Jadval juda kichik:** Masalan, 1-2 ta 8KB sahifali jadvalda indeksni o'qib keyin heap ga borishdan ko'ra bitta sahifani to'g'ridan-to'g'ri o'qish tezroq.
2. **Natija ulushi katta:** `WHERE` sharti jadvalning 10-15% dan ko'pini qaytaradigan bo'lsa, tasodifiy I/O (Index Scan) ketma-ket I/O (Seq Scan) dan qimmat tushadi.
3. **Statistika eskirgan:** Jadvalga yaqinda ko'p ma'lumot yuklangan, lekin `ANALYZE` ishlamagan.
4. **Ustunga funksiya qo'llangan:** `WHERE LOWER(email) = '...'` yozilgan, lekin indeks oddiy `(email)` ustida (expression index emas).
5. **Tip mos kelmasligi:** `varchar` ustunga `integer` berilganda yashirin type cast indeksni o'chirib qo'yishi mumkin.

---

### 2. `[Middle]` `EXPLAIN (ANALYZE, BUFFERS)` da nimaga birinchi e'tibor berasiz?

**Javob:**
1. **Estimated `rows` vs `actual rows`:** Agar Planner `rows=5` deb o'ylab, haqiqatda `rows=500000` chiqsa, demak statistika eskirgan (`ANALYZE`) yoki ustunlar bog'liqligi uchun `CREATE STATISTICS` kerak. Noto'g'ri taxmin yomon Join algoritmi tanlanishiga olib keladi.
2. **`loops` ko'paytiruvchisi:** `Nested Loop` ichidagi tugunda `actual time=0.5ms` kichik ko'rinsa ham, `loops=10000` bo'lsa, u jami `5000ms` (5 sekund) yegan bo'ladi.
3. **`Buffers: shared hit / read / temp`:** `shared hit` RAM keshdan olingan sahifalar, `read` disk/OS dan o'qilgan sahifalar. `temp written` ko'rinsa, `work_mem` yetmagan va diskda sort/hash bo'lgan.
4. **`Sort Method: external merge Disk`:** Xotira yetmaganini bildiradi.

---

### 3. `[Middle+]` `random_page_cost` nima va SSD serverlarda nega uni `1.1` ga tushirish tavsiya etiladi?

**Javob:** PostgreSQL da `seq_page_cost = 1.0` (ketma-ket 1 sahifa o'qish xarajati) va `random_page_cost = 4.0` (tasodifiy 1 sahifa o'qish xarajati). Bu qiymat mexanik HDD disklar davridan qolgan (ularda disk boshi harakatlanishi sekin edi). Zamonaviy NVMe/SSD disklarda tasodifiy o'qish ketma-ket o'qishdan 4 barobar sekin emas. `4.0` qoldirilsa, Planner indekslarni asossiz "qimmat" deb hisoblab Seq Scan tanlab yuboradi. SSD da `1.1` qo'yish Planner ga to'g'ri Index Scan tanlashga yordam beradi.

---

### 4. `[Middle+]` Nested Loop, Hash Join va Merge Join qaysi holatlarda tanlanadi?

**Javob:**
- **Nested Loop:** Tashqi jadval juda kichik (bir nechta qator) va ichki jadvalda join ustuni bo'yicha indeks bor bo'lganda eng tez.
- **Hash Join:** O'rta va katta jadvallarni `=` operatori bilan ulaganda (indeks shart emas). Kichikroq jadvaldan `work_mem` da Hash Table quradi. Agar `work_mem` ga sig'masa diskka batching qiladi va sekinlashadi.
- **Merge Join:** Ikkala jadval join kaliti bo'yicha allaqachon saralangan (masalan, B-Tree indeksdan o'qilayotgan) yoki juda katta bo'lib Hash Table xotiraga sig'maganda ishlatiladi.

---

### 5. `[Middle]` PostgreSQL 12+ dan beri CTE (`WITH`) qanday ishlaydi? `MATERIALIZED` qachon kerak?

**Javob:** PostgreSQL 12 gacha CTE har doim alohida bajarilib xotiraga yozilar edi (optimization fence), tashqi `WHERE` sharti ichkariga tushmas edi. PG 12+ da agar CTE side-effect siz (`SELECT`) bo'lsa va faqat 1 marta ishlatilsa, Planner uni avtomatik asosiy so'rovga birlashtiradi (**Inlined**), natijada indekslar ishlaydi.

Agar og'ir hisob-kitob natijasini bir necha marta qayta hisoblamaslik kerak bo'lsa yoki `WITH ... AS MATERIALIZED (...)` bilan ataylab optimization fence qo'yish zarur bo'lsa, `MATERIALIZED` kalit so'zi ishlatiladi.

---

### 6. `[Senior]` `ROW_NUMBER()`, `RANK()` va `DENSE_RANK()` farqi nimada? Window Function da `ROWS` va `RANGE` farqini tushuntiring.

**Javob:** Bir xil qiymatlar (`100, 100, 80`) kelganda:
- `ROW_NUMBER()`: `1, 2, 3` (har doim noyob tartib raqami).
- `RANK()`: `1, 1, 3` (teng qiymatlarga bir xil raqam, keyingisiga sakraydi).
- `DENSE_RANK()`: `1, 1, 2` (sakramaydi).

`SUM(x) OVER (ORDER BY created_at)` yozilganda sukut bo'yicha **`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`** ishlaydi. Agar ikkita qatorda `created_at` aynan bir xil bo'lsa, `RANGE` ularning ikkalasini ham yig'indiga qo'shib bir xil running total chiqaradi. Qat'iy qator-ba-qator yig'indi kerak bo'lsa, `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` ishlatish shart.
