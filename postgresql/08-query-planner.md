# Bo'lim 8: Query Planner, Statistics va `EXPLAIN (ANALYZE, BUFFERS)`

SQL deklarativ til: biz PostgreSQL ga natijani **qanday** olishni emas, **nima** kerakligini aytamiz. Ma'lumotni olishning eng arzon yo'lini topish vazifasi Query Planner zimmasiga tushadi.

---

## 1. So'rovning Hayot Sikli (Query Pipeline)

Har bir SQL so'rov PostgreSQL ichida 5 bosqichdan o'tadi:

```
SQL matni
   |
   v
1. Parser    -> Sintaksisni tekshiradi, Parse Tree tuzadi
   |
   v
2. Analyzer  -> Jadval va ustunlar mavjudligini, tiplarni tekshiradi (Query Tree)
   |
   v
3. Rewriter  -> View va Rule larni kengaytiradi (masalan, View ni ichki SELECT ga aylantiradi)
   |
   v
4. Planner   -> Eng arzon bajarish rejasini (Execution Plan) tanlaydi
   |
   v
5. Executor  -> Rejadagi tugunlarni (nodes) bajarib, natijani qaytaradi
```

---

## 2. `pg_statistic` va `ANALYZE`: Planner Qanday Qaror Qabul Qiladi

Planner jadvalni o'qimasdan turib, `WHERE status = 'paid'` sharti nechta qator qaytarishini taxmin qilishi (Cardinality Estimation) kerak. Buning uchun u `pg_statistic` tizim jadvalidagi (qulay ko'rinishi: `pg_stats` view) statistikadan foydalanadi:

- **Total rows (`reltuples`) va Pages (`relpages`)**: `pg_class` da saqlanadi.
- **MCV (Most Common Values)**: Ustunda eng ko'p uchraydigan qiymatlar va ularning ulushi (masalan, `status = 'completed'` 92% ekanligi).
- **Histogram**: MCV ga kirmagan qolgan qiymatlarning teng taqsimlangan oraliqlari (diapazon so'rovlari `>` `<` uchun).
- **Correlation**: Ustun qiymatlari diskdagi fizik tartibga qanchalik mos kelishi (`-1.0` dan `+1.0` gacha). Indeks tanlashda juda muhim.

Statistika `ANALYZE` buyrug'i yoki Autovacuum orqali yangilanadi. Har bir ustun uchun yig'iladigan namuna hajmi `default_statistics_target` (standart `100` ta bucket) bilan boshqariladi.

### Seq Scan vs Index Scan vs Bitmap Index Scan

Nega indeks bor bo'lsa ham ba'zida PostgreSQL **Sequential Scan** tanlaydi?
- Agar so'rov jadvalning **5-15% dan ko'p** qismini qaytaradigan bo'lsa, indeksdan har bir qator uchun heap sahifalariga tasodifiy sakrab yurish (Random I/O) butun jadvalni boshidan oxirigacha ketma-ket o'qishdan (Sequential I/O) qimmatroq tushadi.
- **Bitmap Index Scan**: O'rtacha hajmdagi natijalar uchun (masalan, 2-15%) ishlatiladi. Avval indeksdan barcha mos `ctid` larni o'qib xotirada sahifa bo'yicha bitmap tuzadi, so'ngra jadval sahifalarini fizik tartibda (ketma-ket) o'qib chiqadi. Bu ikki indeksni (`AND` / `OR`) birlashtirish imkonini ham beradi.

**SSD uchun muhim sozlama:** PostgreSQL da `seq_page_cost = 1.0`, `random_page_cost = 4.0` (eski HDD disklar davridan qolgan standart). Zamonaviy NVMe/SSD larda tasodifiy o'qish ketma-ket o'qishdan 4 barobar sekin emas. Shu sababli SSD serverlarda `random_page_cost = 1.1` ga tushiriladi, aks holda Planner kerakli joylarda ham indeksdan voz kechib Seq Scan tanlashi mumkin.

---

## 3. `EXPLAIN (ANALYZE, BUFFERS)` O'qish

`EXPLAIN` ning o'zi so'rovni bajarmaydi, faqat Planner taxminini ko'rsatadi. Haqiqiy vaqt va xotira sarfini ko'rish uchun `ANALYZE` va `BUFFERS` qo'shiladi (`EXPLAIN ANALYZE` so'rovni haqiqatda bajaradi, shuning uchun `DELETE`/`UPDATE` ni `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;` ichida tekshiring).

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.id, o.total_amount
FROM orders o
WHERE o.user_id = 42 AND o.created_at >= '2026-10-01'
ORDER BY o.total_amount DESC
LIMIT 10;
```

Namuna natija:
```text
Limit  (cost=145.20..145.23 rows=10 width=12) (actual time=1.842..1.845 rows=10 loops=1)
  Buffers: shared hit=38 read=4
  ->  Sort  (cost=145.20..146.10 rows=360 width=12) (actual time=1.840..1.841 rows=10 loops=1)
        Sort Key: total_amount DESC
        Sort Method: top-N heapsort  Memory: 25kB
        Buffers: shared hit=38 read=4
        ->  Index Scan using idx_orders_user_created on orders o  (cost=0.43..137.42 rows=360 width=12) (actual time=0.045..1.620 rows=412 loops=1)
              Index Cond: ((user_id = 42) AND (created_at >= '2026-10-01'::timestamp))
              Buffers: shared hit=38 read=4
Planning Time: 0.312 ms
Execution Time: 1.910 ms
```

### Asosiy ko'rsatkichlar tahlili

1. **`cost=0.43..137.42`**: Chapdagi son: birinchi qatorni chiqarish xarajati (startup cost), o'ngdagi: barcha qatorlarni chiqarish xarajati (total cost). Birligi millisekund emas, shartli planner birligi.
2. **`actual time=0.045..1.620`**: Millisekundlarda haqiqiy vaqt (birinchi qator..oxirgi qator).
3. **`rows=360` vs `actual rows=412`**: Planner taxmini (`360`) va haqiqat (`412`). Agar bu ikkisi 10-100 barobar farq qilsa (masalan, taxmin `1`, haqiqat `500,000`), demak statistika eskirgan (`ANALYZE` kerak) yoki ikki ustun o'zaro bog'liq (`CREATE STATISTICS` kerak). Noto'g'ri taxmin Planner ni yomon Join tanlashga majbur qiladi.
4. **`loops=1`**: Agar tugun ichki siklda (`Nested Loop`) `loops=10000` marta aylangan bo'lsa, uning umumiy vaqti `actual time * loops` bo'ladi! Shu narsani unutmaslik kerak.
5. **`Buffers: shared hit=38 read=4`**:
   - `shared hit`: `shared_buffers` keshidan topilgan 8KB sahifalar soni (juda tez).
   - `read`: `shared_buffers` da topilmay OS cache yoki diskdan o'qilgan sahifalar soni (`4 * 8KB = 32KB`).
   - Agar `temp read / temp written` chiqsa, `work_mem` yetmagan va diskda vaqtinchalik fayl ochilgan.
6. **`Sort Method`**:
   - `top-N heapsort` (`LIMIT` bor bo'lganda eng tezkor), `quicksort` (RAM ichida), `external merge Disk` (RAM yetmagan, `work_mem` ni oshirish yoki indeks qo'yish kerak).

---

**Keyingi bo'lim:** [Bo'lim 9: Join Algoritmlari, CTE va Window Functions](09-joins-cte.md) | [Mundarija](00-index.md)
