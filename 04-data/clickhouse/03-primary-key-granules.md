# Bo'lim 3: Primary Key (ORDER BY), Granules va Sparse Index

PostgreSQL'da B-Tree indeksi har bir qatorga ko'rsatkich (pointer) saqlaydi. Agar jadvalda 1 milliard qator bo'lsa, B-Tree indeksning o'zi ham o'nlab gigabayt RAM talab qiladi. ClickHouse esa **Sparse Index** (siyrak indeks) ishlatadi va indeksni to'liq RAM'da ushlab turadi.

---

## 1. Granule Tuzilishi va Sparse Index

`MergeTree` jadvalida ma'lumotlar `ORDER BY` ustunlari bo'yicha tartiblanadi va **granule**larga bo'linadi.

- Bitta granule default holatda **8192 ta qator**dan (`index_granularity = 8192`) iborat.
- Sparse index (`primary.idx` fayli) har bir qatorni emas, **har bir granulening birinchi qatori**dagi primary key qiymatini saqlaydi.

```text
Granule 0 (rows 0..8191):       first key = ('2026-05-01', 100)  <--- primary.idx[0]
Granule 1 (rows 8192..16383):   first key = ('2026-05-01', 450)  <--- primary.idx[1]
Granule 2 (rows 16384..24575):  first key = ('2026-05-02', 12)   <--- primary.idx[2]
```

1 milliard qatorli jadvalda `1,000,000,000 / 8192 ≈ 122,000` ta indeks yozuvi bo'ladi. Bu atigi bir necha megabayt RAM egallaydi!

So'rov kelganda (`WHERE event_date = '2026-05-01' AND user_id = 300`):
1. ClickHouse RAM'dagi `primary.idx` da binary search qiladi.
2. `300` qiymati `100` va `450` orasida ekanini ko'rib, faqat **Granule 0** ni diskdan o'qiydi (`mark` fayllari orqali aniq byte offset topiladi).
3. Qolgan barcha granulelar o'tkazib yuboriladi.

---

## 2. `ORDER BY` Ustunlari Tartibini To'g'ri Tanlash

ClickHouse'da `PRIMARY KEY` (yoki `ORDER BY`) — eng muhim dizayn qarori. Jadval yaratilgandan keyin `ORDER BY` ni o'zgartirish uchun jadvalni qayta yaratishga to'g'ri keladi.

### Asosiy qoida: Past kardinaldan yuqori kardinalga

`ORDER BY (A, B, C)` bo'lganda, indeks faqat **prefix** bo'yicha eng samarali ishlaydi (`A`, `(A, B)`, `(A, B, C)`).

Agar `ORDER BY (user_id, event_date)` qilsangiz (yuqori kardinal `user_id` birinchi):
- `WHERE user_id = 42` tez ishlaydi.
- `WHERE event_date = '2026-05-01'` esa deyarli butun jadvalni skanerlashga majbur bo'ladi, chunki `'2026-05-01'` har bir `user_id` ichida sochilib yotibdi.

Agar `ORDER BY (tenant_id, event_date, user_id)` qilsangiz (past kardinaldan yuqoriga):
- `tenant_id` (masalan, 500 ta kompaniya) -> `event_date` (365 kun) -> `user_id` (millionlab).
- Har qanday analitik so'rov odatda `tenant_id` va `event_date` bilan filtrlaydi, shuning uchun sparse index juda kam granule o'qiydi.
- Bundan tashqari, bir xil `tenant_id` va `event_date` yonma-yon turgani uchun siqish nisbati ham keskin oshadi.

### `PRIMARY KEY` vs `ORDER BY`

Odatda `PRIMARY KEY` berilmasa, ClickHouse `ORDER BY` ni primary key sifatida oladi. Ba'zan `ORDER BY (a, b, c, d)` qilib, `PRIMARY KEY (a, b)` berish mumkin: ma'lumot 4 ta ustun bo'yicha tartiblanadi (yaxshiroq siqish uchun), lekin RAM'dagi `primary.idx` da faqat `(a, b)` saqlanadi (RAM tejash uchun).

---

## 3. Data Skipping Indexes (Ikkinchi Darajali Indekslar)

Agar so'rov `ORDER BY` ning birinchi ustuni bo'yicha bo'lmasa (masalan, `WHERE trace_id = 'abc-123'` yoki `WHERE status_code = 500`), sparse index yordam bermaydi. Buning uchun **Data Skipping Indexes** ishlatiladi.

Ular har bir N ta granule (masalan, `GRANULARITY 4` bo'lsa, 4 * 8192 = 32,768 qator) uchun metadata saqlaydi va shartga tushmaydigan bloklarni o'qimasdan tashlab ketadi.

### 1. `minmax`
Blokdagi minimal va maximal qiymatni saqlaydi. Vaqt yoki son diapazonlari (`>`, `<`, `BETWEEN`) uchun qulay.

```sql
ALTER TABLE logs
ADD INDEX idx_resp_time response_time_ms TYPE minmax GRANULARITY 4;
```

### 2. `set(max_rows)`
Blok ichidagi unikal qiymatlar ro'yxatini saqlaydi. Kardinaligi uncha katta bo'lmagan ustunlar (`status_code`, `event_type`) uchun yaxshi. `max_rows` — bitta blokda saqlanadigan maksimal unikal qiymatlar soni (agar oshsa, indeks bu blokni o'tkazib yuborolmaydi).

```sql
ALTER TABLE logs
ADD INDEX idx_status status_code TYPE set(100) GRANULARITY 4;
```

### 3. `bloom_filter`
Yuqori kardinalli ustunlarda aniq tenglik (`=`, `IN`) qidirish uchun (masalan, `trace_id`, `email`, `ip`).

```sql
ALTER TABLE logs
ADD INDEX idx_trace trace_id TYPE bloom_filter(0.01) GRANULARITY 4;
```
Bu yerda `0.01` — false positive ehtimoli (1%). Bloom filter "yo'q" desa, qiymat bu blokda 100% yo'q va blok o'qilmaydi.

### Muhim eslatma
Data skipping index o'z-o'zidan eski ma'lumotlarga qo'llanmaydi. `ADD INDEX` dan keyin eski partlar uchun quyidagini ishlatish kerak:

```sql
ALTER TABLE logs MATERIALIZE INDEX idx_trace;
```

Shuningdek, agar qidirilayotgan qiymat deyarli har bir blokda uchrasa (masalan, `status_code = 200`), skipping index foyda bermaydi, aksincha ortiqcha tekshiruv qo'shadi.

---

Oldingi bo'lim: [Bo'lim 2: MergeTree Oilasi — MergeTree, ReplacingMergeTree, SummingMergeTree](02-mergetree-engines.md)  
Keyingi bo'lim: [Bo'lim 4: Partitioning, TTL va Disk Boshqaruvi](04-partitioning-ttl.md)
