# Interview Savollari: Architecture, MVCC, Vacuum & WAL (Bo'lim 1-3)

[← Interview Mundarijasi](00-index.md) | [Asosiy Kurs](../00-index.md)

---

### 1. `[Junior+]` Nega PostgreSQL da `shared_buffers` ga RAM ning 80% ini berib bo'lmaydi?

**Javob:** PostgreSQL double-buffering arxitekturasida ishlaydi: u o'zining `shared_buffers` keshidan tashqari operatsion tizimning **OS Page Cache** mexanizmiga ham tayanadi. Agar `shared_buffers` ga 80% RAM berilsa:
1. OS Page Cache ga joy qolmaydi va bir xil 8KB sahifa ikkala joyda ham saqlanishi xotirani bekorga band qiladi.
2. Checkpoint paytida `shared_buffers` ichidagi katta hajmdagi dirty sahifalarni diskka tushirish (flush) I/O tizimini bo'g'ib qo'yadi.
3. Har bir backend jarayoniga `work_mem`, `maintenance_work_mem` va OS ehtiyojlari uchun ham RAM kerak bo'ladi.

Shu sababli odatda `shared_buffers` umumiy RAM ning **25%** qismiga sozlanadi.

---

### 2. `[Middle]` `work_mem` ni global ravishda katta (masalan, `512MB`) qilib qo'yish qanday xavf tug'diradi?

**Javob:** `work_mem` har bir ulanish uchun emas, bitta so'rov ichidagi **har bir alohida sort yoki hash amali (node) uchun** ajratiladi. Agar bitta murakkab so'rovda 4 ta `Sort` va `Hash Join` bo'lsa, u `4 * 512MB = 2GB` gacha RAM olishi mumkin. 50 ta faol ulanish bir vaqtda shunday so'rov yuborsa, `100GB` RAM talab qilinadi va Linux OOM Killer PostgreSQL jarayonini o'ldiradi.

Amaliyotda global `work_mem` kichik (`4MB - 16MB`) saqlanadi, og'ir analitik so'rovlar uchun esa tranzaksiya ichida `SET LOCAL work_mem = '256MB';` ishlatiladi.

---

### 3. `[Middle]` PostgreSQL da `UPDATE` qilinganda diskda nima sodir bo'ladi? HOT Update nima?

**Javob:** MVCC tufayli PostgreSQL `UPDATE` ni joyida o'zgartirmaydi (`DELETE + INSERT` kabi ishlaydi):
1. Eski qatorning `xmax` maydoniga joriy tranzaksiya XID si yoziladi.
2. Yangi qator versiyasi (`xmin = joriy XID`, `xmax = 0`) yoziladi.

Agar yangilanayotgan ustunda indeks bo'lmasa va yangi tuple **xuddi shu 8KB sahifa ichidagi** bo'sh joyga sig'sa, **HOT (Heap-Only Tuple)** sodir bo'ladi: eski tuple dan yangisiga ichki havola qo'yiladi va jadvaldagi indekslar yangilanmaydi. Agar sahifada joy bo'lmasa (yoki indeksli ustun o'zgarsa), yangi `ctid` bilan barcha indekslarni ham yangilashga to'g'ri keladi.

---

### 4. `[Middle+]` `VACUUM` va `VACUUM FULL` ning farqi nimada? Production da qachon qaysi biri ishlatiladi?

**Javob:**
- **`VACUUM`:** Dead tuple larni tozalaydi, sahifadagi joyni keyingi `INSERT`/`UPDATE` lar uchun bo'shatadi, Visibility Map ni yangilaydi. Lekin **disk joyini OS ga qaytarmaydi** (fayl oxiridagi to'liq bo'sh sahifalardan tashqari). U jadvalga `SHARE UPDATE EXCLUSIVE` lock oladi, ya'ni `SELECT`, `INSERT`, `UPDATE`, `DELETE` ni bloklamaydi. Production da doimiy (Autovacuum orqali) ishlaydi.
- **`VACUUM FULL`:** Jadvalni mutlaqo yangi faylga siqib qayta yozadi va **disk joyini OS ga qaytaradi**. Lekin **`ACCESS EXCLUSIVE` lock** oladi: tugamaguncha jadvaldan o'qish ham, yozish ham to'xtaydi. Production da `VACUUM FULL` o'rniga jadvalni bloklamasdan qayta yig'adigan `pg_repack` ishlatiladi.

---

### 5. `[Senior]` 200 million qatorli jadvalda dead tuple lar ko'payib ketmoqda, lekin Autovacuum umuman ishga tushmayapti. Sababi nima va qanday tuzatasiz?

**Javob:** Autovacuum chegarasi `autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor * reltuples` formulasi bilan hisoblanadi. Standart `scale_factor = 0.2` (20%) bo'lganda, 200 million qatorli jadvalda `40 million` ta dead tuple yig'ilmaguncha autovacuum ishga tushmaydi.

Yechim: Jadval darajasida `scale_factor` ni pasaytirish yoki nolga tushirib aniq son berish:
```sql
ALTER TABLE big_orders SET (
    autovacuum_vacuum_scale_factor = 0.0,
    autovacuum_vacuum_threshold = 100000
);
```
Bundan tashqari, tizimda uzoq vaqt ochiq qolgan `IDLE IN TRANSACTION` sessiya bor-yo'qligini (`pg_stat_activity`) tekshirish kerak, chunki eski snapshot dead tuple larni tozalashga to'sqinlik qiladi.

---

### 6. `[Senior]` Transaction ID (XID) Wraparound nima va u qanday to'xtatib qolinadi?

**Javob:** PostgreSQL da XID 32-bitli (~4.2 milliard) son. Yangi tranzaksiyalar ko'payganda XID aylanib nolga qaytadi. Agar eski qatorning `xmin` i 2.1 milliard tranzaksiya oldin yaratilgan bo'lib, muzlatilmagan bo'lsa, XID aylanib kelganda u qator "kelajakda yaratilgan" ko'rinib so'rovlardan g'oyib bo'lishi mumkin.

Buning oldini olish uchun `VACUUM` eski qatorlarni **freeze** qiladi (`HEAP_XMIN_FROZEN` belgisini qo'yadi). Agar jadvalning `age(relfrozenxid)` qiymati `autovacuum_freeze_max_age` (200M) ga yetsa, PostgreSQL majburiy anti-wraparound vacuum boshlaydi. Agar yosh 2 milliardga yetsa, ma'lumotlarni yo'qotmaslik uchun baza yangi yozuvlarni to'xtatib qo'yadi.

---

### 7. `[Middle+]` `full_page_writes = on` nima uchun kerak va u WAL hajmiga qanday ta'sir qiladi?

**Javob:** PostgreSQL sahifasi **8KB**, Linux OS va disk bloklari esa odatda **4KB**. Agar server 8KB sahifani diskka yozayotganda yarmida tok o'chib qolsa, diskda yarmi eski, yarmi yangi buzilgan sahifa (**Torn Page**) qoladi. Oddiy WAL delta yozuvini bunday sahifaga qo'llab bo'lmaydi.

`full_page_writes = on` bo'lganda, har bir **Checkpoint dan keyin** sahifaga qilingan birinchi o'zgarishda PostgreSQL WAL ga to'liq 8KB sahifani yozadi. Crash recovery da sahifa to'liq tiklanadi. Lekin `checkpoint_timeout` juda qisqa (masalan, 1-2 daqiqa) bo'lsa, sahifalar tez-tez qayta to'liq yozilib WAL hajmi keskin oshib ketadi. Shuning uchun `checkpoint_timeout` odatda `15-30min` qo'yiladi.

---

### 8. `[Middle]` `synchronous_commit = off` qo'yilsa, server qulaganda baza buziladimi (corrupt bo'ladimi)?

**Javob:** Yo'q, baza buzilmaydi (ACID ning Consistency va Atomicity qismi saqlanadi). Faqat Durability biroz yumshaydi: `COMMIT` buyrug'i WAL diskka `fsync` bo'lishini kutmasdan mijozga javob qaytaradi, WAL Writer esa uni ~200ms ichida yozadi. Server to'satdan o'chib qolsa, oxirgi bir necha yuz millisekundda commit bo'lgan tranzaksiyalar yo'qolishi mumkin, lekin ma'lumotlar bazasi toza holatda qayta tiklanadi.
