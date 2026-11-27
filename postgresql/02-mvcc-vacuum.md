# Bo'lim 2: MVCC (Multi-Version Concurrency Control), Tuple Visibility va Vacuum

An'anaviy ma'lumotlar bazalarida o'qish va yozish amallari bir-birini bloklashi mumkin: bir tranzaksiya qatorni yangilayotganda boshqa tranzaksiya uni o'qish uchun kutib turadi. PostgreSQL buning o'rniga **MVCC** modelidan foydalanadi: har bir o'zgarish qatorning yangi versiyasini yaratadi, eski versiya esa bir muddat joyida qoladi.

---

## 1. `xmin`, `xmax`, `ctid`: Qator Versiyalari Qanday Saqlanadi

Jadvaldagi har bir qatorda (tuple) ko'rinmas tizim ustunlari mavjud. Ularni oddiy `SELECT` bilan ko'rish mumkin:

```sql
SELECT ctid, xmin, xmax, id, balance FROM accounts;
```

```
  ctid  | xmin | xmax | id | balance
--------+------+------+----+---------
 (0,1)  | 1050 |    0 |  1 | 50000
 (0,2)  | 1051 | 1055 |  2 | 10000
 (0,3)  | 1055 |    0 |  2 | 12000
```

Bu tizim ustunlarining ma'nosi:
- **`xmin`**: Shu qator versiyasini yaratgan (`INSERT` yoki `UPDATE`) tranzaksiyaning Transaction ID (XID) raqami.
- **`xmax`**: Shu qator versiyasini o'chirgan (`DELETE` yoki `UPDATE`) tranzaksiyaning XID raqami. Agar qator hali tirik bo'lsa, `xmax = 0`.
- **`ctid`**: Qatorning fizik manzili `(page_number, line_pointer_index)`. Masalan, `(0,3)`: 0-sahifa, 3-pointer.

### `INSERT`, `UPDATE`, `DELETE` ichida nima bo'ladi

- **`INSERT`**: Yangi tuple yoziladi, `xmin = joriy XID`, `xmax = 0`.
- **`DELETE`**: Qator fizik jihatdan diskdan o'chirilmaydi! Faqat mavjud tuple ning `xmax` maydoniga joriy tranzaksiya XID si yoziladi.
- **`UPDATE`**: PostgreSQL da `UPDATE` bu `DELETE + INSERT` birikmasidir. Eski tuple da `xmax = joriy XID` belgilanadi, sahifadagi bo'sh joyga (yoki boshqa sahifaga) yangi tuple yoziladi (`xmin = joriy XID`, `xmax = 0`).

### HOT (Heap-Only Tuples) Optimizatsiyasi

Agar har bir `UPDATE` da yangi tuple yaratilsa va uning `ctid` manzili o'zgarsa, jadvaldagi barcha indekslar ham yangilanishi kerak bo'lardi. Indekslanmagan ustun (masalan, `last_login` yoki `balance`) tez-tez yangilanganda bu katta yuklama beradi.

PostgreSQL buni **HOT Update** orqali tezlashtiradi. Agar:
1. Yangilanayotgan ustunlarda indeks bo'lmasa, va
2. Yangi tuple **xuddi shu 8KB sahifa ichidagi** bo'sh joyga sig'sa,

PostgreSQL eski tuple ichidan yangi tuple ga to'g'ridan-to'g'ri ichki zanjir (HOT chain) bog'laydi. Indekslar esa eski `ctid` ga qaraganicha qolaveradi va o'zgarmaydi. Shu sababli tez-tez yangilanadigan jadvallarda `fillfactor = 80` yoki `70` qilib sahifada 20-30% bo'sh joy qoldirish HOT Update foizini keskin oshiradi.

---

## 2. Readers Never Block Writers

MVCC ning asosiy qoidasi: **o'quvchilar yozuvchilarni bloklamaydi, yozuvchilar ham o'quvchilarni bloklamaydi.**

Tranzaksiya boshlanganda (yoki `READ COMMITTED` da har bir SQL buyruq boshlanganda) PostgreSQL **Snapshot** oladi. Snapshot ichida 3 ta ma'lumot bo'ladi:
- `xmin`: Hali tugamagan eng kichik faol XID (bundan kichiklari aniq yakunlangan).
- `xmax`: Keyingi beriladigan XID (bundan kattalari mening snapshotimdan keyin boshlangan).
- `xip_list`: `xmin` va `xmax` oralig'idagi hali ham ishlab turgan (in-flight) tranzaksiyalar ro'yxati.

```
XID vaqt chizig'i:
... 1048  1049  [1050]  1051  [1052]  1053 ...
                  ^             ^
              xmin=1050     xmax=1053
           (faol: 1050, 1051)
```

Qatorni o'qiyotganda PostgreSQL `tuple.xmin` va `tuple.xmax` ni snapshot bilan solishtiradi:
- Agar `xmin` mening snapshotimga ko'ra commit qilingan bo'lsa va `xmax` hali commit qilinmagan (yoki 0) bo'lsa, qator **ko'rinadi**.
- Agar boshqa tranzaksiya qatorni `UPDATE` qilayotgan bo'lsa ham, uning yangi versiyasi mening snapshotim uchun ko'rinmas, eski versiyasi esa hamon ko'rinadi. Hech qanday lock kutish bo'lmaydi.

### Hint Bits (`t_infomask`)

Har safar qatorni o'qiganda `xmin` commit bo'lgan-bo'lmaganini `pg_xact` (Commit Log) dan tekshirish qimmatga tushadi. Shuning uchun birinchi marta qatorni o'qigan backend jarayoni `pg_xact` dan natijani bilib olgach, to'g'ridan-to'g'ri tuple sarlavhasidagi `t_infomask` bitlariga "xmin committed" belgisini yozib qo'yadi. Keyingi o'qishlar `pg_xact` ga bormaydi. Shu sababli ba'zida oddiy `SELECT` so'rovi ham sahifani "dirty" qilib diskka yozishga olib kelishi mumkin.

---

## 3. Dead Tuples, Table Bloat va `VACUUM` vs `VACUUM FULL`

`DELETE` va `UPDATE` dan keyin eski qatorlar (`xmax` belgilangan) hech qaysi faol snapshotga kerak bo'lmay qolganida ular **Dead Tuple** (o'lik qator) ga aylanadi.

Agar dead tuple lar tozalanmasa, jadval hajmi shishib ketadi (**Table Bloat**). 1 million tirik qatorli jadval diskda 50GB joy egallab, `SELECT COUNT(*)` amali bo'sh sahifalarni aylanib sekundlab ishlashi mumkin.

### `VACUUM` (Oddiy Vacuum)
- Dead tuple larni topadi, indekslardagi ularga qaragan yozuvlarni o'chiradi va sahifa ichidagi joyni "bo'sh" (reusable) deb belgilaydi.
- **Disk hajmini OS ga qaytarmaydi** (faqat fayl oxiridagi sahifalar butunlay bo'sh bo'lsagina kesishi mumkin). Bo'shatilgan joy keyingi `INSERT`/`UPDATE` lar uchun qayta ishlatiladi.
- Jadvalni o'qish va yozish uchun bloklamaydi (`SHARE UPDATE EXCLUSIVE` lock oladi, faqat `ALTER TABLE` va boshqa `VACUUM` lar bilan to'qnashadi).
- Visibility Map (VM) ni yangilaydi (Index-Only Scan uchun muhim).

### `VACUUM FULL`
- Jadvalning mutlaqo yangi, siqilgan nusxasini boshqa faylga ko'chirib yozadi va eski faylni o'chiradi.
- **Disk hajmini OS ga qaytaradi.**
- Jadvalga **`ACCESS EXCLUSIVE`** lock oladi: `VACUUM FULL` tugamaguncha jadvaldan na `SELECT`, na `INSERT` qilib bo'ladi!
- Production da `VACUUM FULL` o'rniga odatda `pg_repack` kengaytmasidan foydalaniladi, chunki u deyarli bloklamasdan shishgan jadvalni qayta yig'adi.

---

## 4. Autovacuum Tuning va XID Wraparound Muammosi

### Autovacuum ishlash formulasi

Autovacuum jadvalda dead tuple lar soni quyidagi chegaradan oshganda ishga tushadi:

$$\text{Threshold} = \text{autovacuum\_vacuum\_threshold} + \text{autovacuum\_vacuum\_scale\_factor} \times \text{reltuples}$$

Standart qiymatlar: `threshold = 50`, `scale_factor = 0.2` (20%).
- 1,000 qatorli jadvalda: `50 + 0.2 * 1000 = 250` ta dead tuple bo'lganda ishga tushadi.
- **100 million** qatorli jadvalda: `50 + 0.2 * 100,000,000 = 20,000,050` ta dead tuple yig'ilmaguncha autovacuum umuman kelmaydi! Bu paytgacha jadvalda katta bloat yuzaga keladi.

Shuning uchun katta jadvallarda per-table sozlash beriladi:

```sql
ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor = 0.01,  -- 1%
    autovacuum_analyze_scale_factor = 0.005 -- 0.5%
);
-- Yoki aniq qator soni bilan:
ALTER TABLE events SET (
    autovacuum_vacuum_scale_factor = 0.0,
    autovacuum_vacuum_threshold = 50000
);
```

### Transaction ID (XID) Wraparound

PostgreSQL da Transaction ID (XID) **32-bitli butun son** (~4.2 milliard). Tranzaksiyalar soni cheksiz o'sib borgani sari XID aylanib (wraparound) nolga qaytishi xavfi tug'iladi.

PostgreSQL XID larni doiraviy taqqoslaydi: joriy XID dan oldingi $2^{31}$ (~2.1 milliard) ta XID "o'tmish", keyingi $2^{31}$ tasi "kelajak" hisoblanadi. Agar biror qatorning `xmin` i 2.1 milliard tranzaksiya oldin yaratilgan bo'lsa va o'zgarmagan bo'lsa, XID aylanib kelganda o'sha qator to'satdan "kelajakda yaratilgan" ko'rinib, barcha so'rovlardan g'oyib bo'lishi mumkin!

Buning oldini olish uchun **Transaction Freezing** mexanizmi ishlaydi:
- `VACUUM` eski (`vacuum_freeze_min_age = 50 million` dan oshgan) qatorlarning `t_infomask` qismiga `HEAP_XMIN_FROZEN` belgisini qo'yadi. Muzlatilgan qator endi XID taqqoslashsiz barcha tranzaksiyalarga ko'rinadi.
- Agar jadvalning eng eski muzlatilmagan XID yoshi (`age(relfrozenxid)`) `autovacuum_freeze_max_age` (standart 200 million) ga yetsa, PostgreSQL hatto autovacuum o'chirilgan bo'lsa ham **anti-wraparound vacuum** ni majburan ishga tushiradi.
- Agar yosh 2 milliard chegarasiga yaqinlashsa, ma'lumotlar bazasi ma'lumotlarni saqlab qolish uchun yangi tranzaksiyalarni qabul qilishni to'xtatadi (`ERROR: database is not accepting commands to avoid wraparound data loss`).

Holatni monitoring qilish:

```sql
SELECT relname, age(relfrozenxid), pg_size_pretty(pg_total_relation_size(oid))
FROM pg_class
WHERE relkind = 'r'
ORDER BY age(relfrozenxid) DESC
LIMIT 10;
```

**Uzoq davom etadigan tranzaksiyalar xavfi:** Agar tizimda `IDLE IN TRANSACTION` holatida soatlab osilib qolgan tranzaksiya bo'lsa, uning snapshotidagi `xmin` dan keyin yaratilgan birorta ham dead tuple ni `VACUUM` tozalay olmaydi. Barcha jadvallarda bloat tez o'sishni boshlaydi.

---

**Keyingi bo'lim:** [Bo'lim 3: WAL (Write-Ahead Logging), Checkpoints va Crash Recovery](03-wal-recovery.md) | [Mundarija](00-index.md)
