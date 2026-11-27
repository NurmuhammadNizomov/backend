# Bo'lim 13: Schema Design, Migrations (Zero-Downtime) va `psql` Mastery

Production da ishlab turgan bazada noto'g'ri yozilgan bitta migratsiya fayli (masalan, katta jadvalga oddiy `CREATE INDEX` yoki `ADD COLUMN ... DEFAULT` bilan lock qo'yish) butun xizmatni to'xtatib qo'yishi mumkin. Zero-downtime migratsiya qoidalari har bir backend muhandis uchun majburiy ko'nikmadir.

---

## 1. `lock_timeout` va `statement_timeout` Qoidasi

5-bo'limda ko'rganimizdek, `ALTER TABLE` uchun `ACCESS EXCLUSIVE` lock kerak. Agar u uzoq `SELECT` ni kutib navbatga tursa, orqasidan barcha app so'rovlarini ham bloklaydi.

Shuning uchun har bir migratsiya skripti boshida albatta qisqa `lock_timeout` qo'yilishi shart:

```sql
SET lock_timeout = '2s';
SET statement_timeout = '30s';

ALTER TABLE orders ADD COLUMN promo_code TEXT;
```

Agar 2 sekund ichida lock olinmasa, `ALTER TABLE` xato bilan to'xtaydi (boshqa so'rovlarni navbatga tiqib qo'ymaydi!). Migratsiya runneri esa bir necha sekund kutib qayta urinib ko'radi (retry).

---

## 2. Xavfsiz Indeks va Cheklovlar (Constraints)

### `CREATE INDEX CONCURRENTLY`
Oddiy `CREATE INDEX` jadvalga `SHARE` lock oladi: `SELECT` ishlaydi, lekin barcha `INSERT`, `UPDATE`, `DELETE` lar indeks qurilib bo'lguncha (katta jadvalda 20-60 daqiqa!) to'xtab qoladi.

Yechim:
```sql
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders (user_id);
```
- Jadvalga faqat `SHARE UPDATE EXCLUSIVE` lock oladi (yozish va o'qish davom etaveradi).
- Ikki marta jadvalni aylanib chiqadi va tranzaksiyalar tugashini kutadi (shuning uchun sekinroq, lekin bloklamaydi).
- **Muhim:** `CREATE INDEX CONCURRENTLY` ni `BEGIN ... COMMIT` tranzaksiya bloki ichida ishlatib bo'lmaydi!
- **Xatolik holati:** Agar yaratish paytida xato chiqsa (masalan, `UNIQUE` indeksda dublikat topilsa), indeks o'chirilmaydi, `INVALID` holatda qolib ketadi va yozishni sekinlashtiraveradi. Uni `DROP INDEX CONCURRENTLY idx_name;` bilan tozalash kerak.

### `NOT VALID` + `VALIDATE CONSTRAINT`
Jadvalga `CHECK` yoki `FOREIGN KEY` qo'shganda PostgreSQL mavjud millionlab qatorlarni tekshirib chiqishi kerak. Oddiy `ADD CONSTRAINT` bu vaqtda butun jadvalni bloklaydi.

Ikki bosqichli xavfsiz usul:
```sql
-- 1-bosqich: Darhol qo'shiladi (faqat yangi yozuvlarni tekshiradi, eski qatorlarni skanerlamaydi)
ALTER TABLE orders
    ADD CONSTRAINT chk_amount_positive CHECK (amount > 0) NOT VALID;

-- 2-bosqich: Eski qatorlarni SHARE UPDATE EXCLUSIVE lock bilan (bloklamasdan) tekshiradi
ALTER TABLE orders VALIDATE CONSTRAINT chk_amount_positive;
```

### `ADD COLUMN ... NOT NULL DEFAULT` (PG 11+ vs Eski)
- **PostgreSQL 11+ da:** `ALTER TABLE t ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT true;` **darhol (O(1))** bajariladi! Chunki PostgreSQL eski qatorlarni fizik qayta yozmaydi, default qiymatni faqat tizim katalogida (`pg_attribute.attmissingval`) saqlaydi.
- Lekin agar default qiymat **volatile funksiya** bo'lsa (masalan, `DEFAULT gen_random_uuid()` yoki `clock_timestamp()`), PostgreSQL baribir butun jadvalni qayta yozishga majbur bo'ladi va jadvalni bloklaydi! Bunday hollarda avval `NULL` ustun qo'shib, batch lar bilan to'ldirib, keyin `NOT NULL` qo'yish kerak.

---

## 3. Expand & Contract Pattern

Ustun nomini o'zgartirish (`RENAME COLUMN`) yoki ustunni o'chirish (`DROP COLUMN`) to'g'ridan-to'g'ri qilinsa, eski kod versiyasi hamon ishlab turgan rolling deploy paytida xatolar yog'iladi.

**Expand & Contract (4 bosqichli) usuli:**
1. **Expand:** Yangi ustun qo'shiladi (`full_name TEXT`). Eski ustun (`name`) joyida turadi. Ilova yangi versiyasi yozishda *ikkalasiga ham* yozadi (yoki DB trigger sinxronlaydi), o'qishda yangisidan (bo'sh bo'lsa eskisidan) o'qiydi.
2. **Backfill:** Eski qatorlardagi ma'lumotlar kichik batch lar bilan (masalan, har 5000 qatorga `UPDATE ...`) yangi ustunga ko'chiriladi.
3. **Switch:** Ilova to'liq yangi ustunga o'tkaziladi. Eski ustunga yozish to'xtatiladi.
4. **Contract:** Eski kodlar to'liq o'chganiga ishonch hosil qilingach, eski ustun `ALTER TABLE ... DROP COLUMN name;` bilan olib tashlanadi.

---

## 4. `psql` Pro Buyruqlari

GUI dasturlarsiz ham `psql` CLI terminalda eng tezkor va kuchli vositadir:

| Buyruq | Vazifasi |
| :--- | :--- |
| `\d+ table_name` | Ustunlar, tiplar, indekslar, checklar, hajm va TOAST haqida to'liq ma'lumot |
| `\dt+` / `\di+` | Jadvallar va indekslar hajmini (`pg_size`) ko'rish |
| `\dx` | O'rnatilgan kengaytmalar (extensions) ro'yxati (`pg_stat_statements`, `postgis`) |
| `\x auto` | Keng natijalarni avtomatik vertikal (Expanded) ko'rinishda chiqarish |
| `\timing on` | Har bir so'rovning bajarilish vaqtini millisekundda ko'rsatish |
| `\watch 2` | Oxirgi so'rovni har 2 sekundda qayta ishlatish (jonli monitoring uchun zo'r!) |
| `\sf func_name` | Funksiya yoki protseduraning to'liq SQL kodini ko'rish |
| `\copy` | Mijoz mashinadan CSV/binary ma'lumotni serverga tez yuklash (`COPY` dan farqli o'laroq superuser talab qilmaydi) |
| `\e` | Joriy so'rovni tizim editorida (`vim`/`nano`) ochib tahrirlash |

Monitoring uchun `\watch` misoli:
```sql
SELECT pid, state, wait_event_type, wait_event, left(query, 60)
FROM pg_stat_activity
WHERE state != 'idle';
\watch 1
```

---

**Keyingi qism:** [Interview Savollari](interview/00-index.md) | [Mundarija](00-index.md)
