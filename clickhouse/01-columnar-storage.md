# Bo'lim 1: Ustunli (Columnar) vs Qatorli (OLTP) Baza Farqi

PostgreSQL va MySQL kabi OLTP bazalar bitta foydalanuvchi yoki bitta buyurtmani tez o'qish va yangilash uchun yaratilgan. Analitik so'rovlar esa millionlab qatorlardan atigi 2-3 ta ustunni yig'ishni (`SUM`, `COUNT`, `AVG`) talab qiladi. ClickHouse aynan shu analitik yuklama uchun ustunli (columnar) saqlash modelidan foydalanadi.

---

## 1. Diskdagi Joylashuv: Row-Oriented vs Column-Oriented

Qatorli (row-oriented) bazada bitta yozuvning barcha ustunlari diskda ketma-ket saqlanadi:

```text
[Row 1: id=1, user_id=42, amount=15000, status='paid', created_at=...]
[Row 2: id=2, user_id=18, amount=32000, status='paid', created_at=...]
[Row 3: id=3, user_id=42, amount=8500,  status='new',  created_at=...]
```

Agar sizda 50 ta ustunli jadval bo'lsa va `SELECT sum(amount) FROM orders` so'rovini bersangiz, PostgreSQL baribir diskdan butun sahifalarni (8 KB page) o'qiydi. Natijada kerakli `amount` ustuni bilan birga keraksiz 49 ta ustun ham xotiraga yuklanadi.

Ustunli (columnar) bazada esa har bir ustun alohida faylda ketma-ket saqlanadi:

```text
id.bin:         [1, 2, 3, ...]
user_id.bin:    [42, 18, 42, ...]
amount.bin:     [15000, 32000, 8500, ...]
status.bin:     ['paid', 'paid', 'new', ...]
```

`SELECT sum(amount) FROM orders` bajarilganda ClickHouse faqat `amount.bin` faylini o'qiydi. Qolgan 49 ta ustunga disk I/O umuman sarflanmaydi.

| Ko'rsatkich | Qatorli (PostgreSQL) | Ustunli (ClickHouse) |
|---|---|---|
| Asosiy vazifa | OLTP (nuqtaviy o'qish/yozish) | OLAP (katta agregatsiya) |
| `SELECT * WHERE id = 5` | Juda tez (bitta sahifa) | Sekin (barcha ustun fayllarini ochish kerak) |
| `SELECT sum(x) GROUP BY y` | Sekin (butun qatorlar o'qiladi) | Juda tez (faqat `x` va `y` o'qiladi) |
| Diskdagi siqish nisbati | Past (har xil turlar aralash) | Yuqori (bir xil tipdagi qiymatlar yonma-yon) |

---

## 2. Siqish (LZ4, ZSTD) va Vektorli (SIMD) Hisoblash

### Nima uchun ustunli ma'lumot yaxshi siqiladi?

Bir xil turdagi qiymatlar yonma-yon turgani uchun entropiya past bo'ladi. Masalan, `country_code` ustunida `'UZ'`, `'UZ'`, `'UZ'`, `'KZ'` qiymatlari ketma-ket keladi. `status` yoki `created_date` ustunlari ham ko'p takrorlanadi.

ClickHouse default holatda **LZ4** kompressiyasidan foydalanadi. LZ4 dekompressiyada juda tez (bir necha GB/s), lekin siqish nisbati o'rtacha. Sovuq yoki arxiv ma'lumotlar uchun **ZSTD** ishlatish mumkin:

```sql
CREATE TABLE events (
    event_date Date,
    user_id UInt64,
    country LowCardinality(String) CODEC(ZSTD(1)),
    payload String CODEC(ZSTD(3))
) ENGINE = MergeTree()
ORDER BY (event_date, user_id);
```

Kamdan-kam o'zgaradigan yoki takrorlanuvchi matnlar uchun `LowCardinality(String)` tipi alohida lug'at (dictionary encoding) yaratadi. Bu xotirani ham, CPU sarfini ham sezilarli kamaytiradi.

### Vektorli bajarish (Vectorized Execution & SIMD)

PostgreSQL ko'pchilik operatsiyalarni qatorma-qator (tuple-at-a-time) bajaradi: har bir qator uchun funksiya chaqiriladi, tip tekshiriladi va natija olinadi.

ClickHouse esa ma'lumotlarni **bloklar** (odatda 65,536 qatorlik vektorlar) shaklida qayta ishlaydi:
- Ma'lumotlar CPU L1/L2 keshiga yaxshi joylashadi (cache locality).
- Kompyuter protsessorining **SIMD** (Single Instruction, Multiple Data — AVX2, AVX-512) instruktsiyalari bitta siklda 4, 8 yoki 16 ta sonni parallel qo'shadi yoki solishtiradi.
- Tip tekshiruvi har bir qatorga emas, butun blok boshida bir marta bajariladi.

---

## 3. Nima uchun `UPDATE` va `DELETE` qimmat?

ClickHouse'da ma'lumotlar diskka **o'zgarmas (immutable) fayl bo'laklari (parts)** ko'rinishida yoziladi. Ustun fayllari siqilgan va tartiblangan bo'lgani uchun faylning o'rtasidan bitta qatorni o'zgartirish yoki o'chirish imkonsiz.

Standart SQL'dagi kabi `UPDATE` yoki `DELETE` berilsa, ClickHouse `ALTER TABLE ... UPDATE/DELETE` (mutation) ishga tushiradi:

```sql
-- Bu operatsiya butun part fayllarni qaytadan yozadi!
ALTER TABLE events DELETE WHERE user_id = 105;
ALTER TABLE events UPDATE status = 'archived' WHERE event_date < '2025-01-01';
```

Mutation qanday ishlaydi:
1. Shartga mos keladigan barcha **part**lar topiladi.
2. Har bir part diskdan to'liq o'qiladi, shart bo'yicha o'zgartiriladi va yangi part sifatida diskka qaytadan yoziladi.
3. Eski partlar o'chiriladi.
4. Bu jarayon asinxron (background) ishlaydi va katta disk I/O hamda CPU sarflaydi.

Shu sababli production'da odatda:
- Yozuvni yangilash o'rniga yangi versiyani `INSERT` qilib, `ReplacingMergeTree` ishlatiladi.
- Eski ma'lumotlarni `DELETE` qilish o'rniga `TTL` yoki `ALTER TABLE ... DROP PARTITION` qo'llaniladi.
- Haqiqiy nuqtaviy CRUD operatsiyalari PostgreSQL'da qoldiriladi, ClickHouse'ga esa faqat append-only eventlar va snapshotlar yuboriladi.

> ClickHouse 23+ versiyalarida `DELETE FROM table WHERE ...` (lightweight delete) mavjud. U qatorni darhol qayta yozmasdan, yashirin `_row_exists` bitmap ustunini belgilaydi. Lekin baribir tez-tez nuqtaviy o'chirish uchun mo'ljallanmagan, chunki merge paytida baribir part qayta yoziladi.

---

## 4. Qachon ClickHouse tanlanmaydi?

Quyidagi vazifalar uchun ClickHouse mos kelmaydi:
- Tranzaksiyalar (ACID, multi-row rollback, `SELECT ... FOR UPDATE`).
- Sekundiga minglab nuqtaviy `UPDATE` operatsiyalari (masalan, foydalanuvchi balansi).
- Ko'p ustunli `SELECT *` bilan bitta qatorni tez-tez o'qish (KV store yoki PostgreSQL yaxshiroq).
- Katta jadvallar orasida murakkab ko'p tomonlama `JOIN`lar (ClickHouse'da ma'lumotni oldindan denormalizatsiya qilish afzal).

---

Keyingi bo'lim: [Bo'lim 2: MergeTree Oilasi — MergeTree, ReplacingMergeTree, SummingMergeTree](02-mergetree-engines.md)
