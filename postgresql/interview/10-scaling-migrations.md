# Interview Savollari: Partitioning, PgBouncer, Replication & Zero-Downtime Migrations (Bo'lim 10-13)

[← Interview Mundarijasi](00-index.md) | [Asosiy Kurs](../00-index.md)

---

### 1. `[Middle]` Eski ma'lumotlarni o'chirishda `DELETE` dan ko'ra Table Partitioning + `DROP TABLE` nega afzal?

**Javob:** 100 million qatorni `DELETE` qilish soatlab vaqt oladi, ulkan WAL oqimi yaratadi (replikatsiya lagini oshiradi) va jadvalda katta bloat qoldiradi (disk joyi OS ga qaytmaydi). Range Partitioning da esa eski oyning partitioni `ALTER TABLE events DETACH PARTITION events_2025_01 CONCURRENTLY;` bilan asosiy jadvalni bloklamasdan uzib olinadi va `DROP TABLE` orqali millisekundlarda o'chirilib, disk joyi darhol OS ga qaytariladi.

---

### 2. `[Middle+]` Partitioned jadvalda `PRIMARY KEY (id)` qo'yib bo'ladimi?

**Javob:** Agar jadval `created_at` bo'yicha partition qilingan bo'lsa, `PRIMARY KEY (id)` qo'yib bo'lmaydi. PostgreSQL har bir partition uchun alohida lokal indeks saqlaydi, global bitta indeks yo'q. Shuning uchun `PRIMARY KEY` yoki `UNIQUE` cheklov **albatta partition kalitini o'z ichiga olishi shart**: `PRIMARY KEY (id, created_at)`.

---

### 3. `[Middle+]` PgBouncer ning `Transaction` va `Session` pooling rejimlari farqi nimada? `Transaction` mode da qanday muammolar chiqadi?

**Javob:**
- **Session mode:** Mijoz ulanganda DB backend unga ulanish yopilguncha biriktiriladi. Agar ilovalar o'zida pool ushlab tursa, DB connectionlar soni kamaymaydi.
- **Transaction mode:** DB backend faqat bitta tranzaksiya (`BEGIN`...`COMMIT`) vaqtidagina beriladi, keyin pool ga qaytadi. Minglab ilova ulanishlarini 30-50 ta DB backendga sig'dirish mumkin.

Transaction mode da sessiya holatiga bog'liq funksiyalar muammo chiqaradi:
1. **Prepared Statements:** Bir tranzaksiyada `Backend A` da tayyorlangan statement ni keyingi tranzaksiyada `Backend B` topa olmaydi (`prepared statement does not exist`). Yechim: PgBouncer 1.21+ da `max_prepared_statements` yoqish yoki drayverda simple protocol / unnamed statements ishlatish.
2. `SET` (o'rniga `SET LOCAL`), `TEMP TABLE` (o'rniga `ON COMMIT DROP`), `LISTEN/NOTIFY` va session-level `pg_advisory_lock` (o'rniga `pg_advisory_xact_lock`) ishlamaydi.

---

### 4. `[Middle+]` Replication Slot ishlatilganda Primary serverning diski to'lib qulashi qanday yuz beradi?

**Javob:** Replication Slot Primary serverga "Standby bu WAL larni hali olmadi, ularni o'chirma" deb buyruq beradi. Agar Standby server o'chib qolsa va hech kim uni tiklamasa (yoki slot ni o'chirmasa), Primary WAL fayllarini cheksiz yig'ib boraveradi va disk 100% to'lib, Primary server o'zi to'xtab qoladi. Buning oldini olish uchun `max_slot_wal_keep_size` (masalan, `50GB`) limiti qo'yiladi.

---

### 5. `[Senior]` Physical va Logical Replication farqi nimada? Major version upgrade da qaysi biri ishlatiladi?

**Javob:**
- **Physical Replication:** Disk bloklari/WAL baytlari darajasida butun klaster nusxalanadi. Standby faqat read-only bo'ladi va Primary bilan **aynan bir xil** PostgreSQL major versiyasida bo'lishi shart.
- **Logical Replication:** WAL yozuvlari `INSERT`/`UPDATE`/`DELETE` kabi mantiqiy o'zgarishlarga dekodlanadi. Alohida jadvallarni tanlab replikatsiya qilish, replica tomonda qo'shimcha indekslar qo'yish va **har xil PostgreSQL versiyalari** orasida (masalan, PG 14 -> PG 17) zero-downtime upgrade qilish mumkin.

---

### 6. `[Middle+]` Katta jadvalga production da `INDEX` va `FOREIGN KEY` qo'shishning zero-downtime usuli qanday?

**Javob:**
- **Indeks:** Oddiy `CREATE INDEX` barcha `INSERT`/`UPDATE`/`DELETE` larni bloklaydi. Shuning uchun tranzaksiyadan tashqarida **`CREATE INDEX CONCURRENTLY`** ishlatiladi (u `SHARE UPDATE EXCLUSIVE` lock oladi). Agar xato bilan to'xtab `INVALID` qolsa, `DROP INDEX CONCURRENTLY` bilan o'chiriladi.
- **Foreign Key / Check Constraint:** Oddiy `ADD CONSTRAINT` butun jadvalni skanerlab yozishni bloklaydi. Ikki qadamda qilinadi:
  1. `ALTER TABLE orders ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id) NOT VALID;` (darhol tugaydi, faqat yangi yozuvlarni tekshiradi).
  2. `ALTER TABLE orders VALIDATE CONSTRAINT fk_user;` (eski qatorlarni yozishni bloklamasdan tekshiradi).

---

### 7. `[Senior]` Ustun nomini o'zgartirish yoki o'chirishni zero-downtime bilan qanday bajarasiz?

**Javob:** To'g'ridan-to'g'ri `RENAME COLUMN` yoki `DROP COLUMN` qilish rolling deploy paytida eski kod versiyasini sindiradi. **Expand & Contract** pattern qo'llaniladi:
1. **Expand:** Yangi ustun qo'shiladi (`ADD COLUMN`), eski ustun qoladi. Yangi kod ikkala ustunga ham yozadi, yangisidan (bo'sh bo'lsa eskisidan) o'qiydi.
2. **Backfill:** Eski qatorlar kichik batch lar bilan yangi ustunga ko'chiriladi.
3. **Switch:** Kod faqat yangi ustunni o'qib-yozadigan qilib deploy qilinadi.
4. **Contract:** Eski kodlar to'liq o'chirilgach, `SET lock_timeout = '2s'; ALTER TABLE ... DROP COLUMN ...;` bilan eski ustun olib tashlanadi.
