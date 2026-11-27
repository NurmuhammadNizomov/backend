# Interview Savollari: Bo'lim 1-3 (Columnar Storage, MergeTree & Sparse Index)

### 1. `[Junior+]` ClickHouse qanday qilib milliardlab qatorlar ustida `SUM` yoki `COUNT` ni millisekundlarda hisoblaydi?
**Javob:**
1. **Columnar saqlash:** Har bir ustun alohida faylda saqlanadi. So'rov faqat kerakli 2-3 ustunni diskdan o'qiydi, qolgan o'nlab ustunlar uchun I/O sarflanmaydi.
2. **Yuqori siqish:** Bir xil tipdagi qiymatlar yonma-yon turgani uchun LZ4/ZSTD juda yaxshi siqadi va diskdan kamroq bayt o'qiladi.
3. **Vektorli bajarish (SIMD):** Ma'lumotlar qatorma-qator emas, 65k qatorli bloklar (vektorlar) holida CPU keshida va SIMD instruktsiyalari orqali parallel hisoblanadi.
4. **Sparse Index:** `ORDER BY` bo'yicha 8192 qatorli granulelar kesimida keraksiz bloklar tashlab ketiladi.

### 2. `[Middle]` Nega ClickHouse'da `ALTER TABLE ... UPDATE` va `DELETE` ni tez-tez ishlatish tavsiya etilmaydi?
**Javob:** ClickHouse'da part fayllar immutable va siqilgan. `ALTER TABLE ... UPDATE/DELETE` (mutation) asinxron ravishda shartga mos kelgan **butun part**ni diskdan o'qiydi, o'zgartiradi va yangi part qilib qaytadan yozadi. Bu katta disk I/O va CPU sarflaydi.
**Alternativa:** Yangilash o'rniga yangi versiyani `INSERT` qilib `ReplacingMergeTree` ishlatish, o'chirish uchun esa `TTL` yoki `DROP PARTITION` qo'llash kerak.

### 3. `[Middle]` `ReplacingMergeTree` jadvaliga bir xil `id` bilan qator yozdim, lekin `SELECT` ikkita qator qaytaryapti. Sababi nima?
**Javob:** `ReplacingMergeTree` dublikatlarni `INSERT` paytida emas, **fonda (background merge)** paytida tozalaydi. Merge qachon ishlashi kafolatlanmagan, shuning uchun ikkita qator turli partlarda turgan bo'lishi mumkin.
**Yechim:**
- So'rovda `SELECT ... FROM table FINAL` ishlatish (o'qish paytida xotirada birlashtiradi, lekin sekinroq).
- Yoki `GROUP BY id` bilan `argMax(col, updated_at)` agregatsiyasidan foydalanish.

### 4. `[Middle+]` ClickHouse'da `PRIMARY KEY` (Sparse Index) PostgreSQL B-Tree indeksidan qanday farq qiladi?
**Javob:** B-Tree har bir qatorga ko'rsatkich saqlaydi, bu milliardlab qatorda o'nlab GB RAM yeydi. ClickHouse'ning sparse index'i (`primary.idx`) esa har 8192 ta qator (1 ta granule) dan faqat **birinchi qatorning kalitini** saqlaydi. Shuning uchun milliard qatorli jadvalning butun indeksi bir necha MB bo'lib, doim RAM'da turadi.
**Cheklovi:** Nuqtaviy bitta qatorni topishda B-Tree dan sekinroq (butun 8192 qatorli granuleni o'qib dekompressiya qilish kerak), lekin analitik diapazon so'rovlarida juda tez.

### 5. `[Middle+]` `ORDER BY (user_id, event_date)` va `ORDER BY (event_date, user_id)` orasida qaysi birini tanlash kerak?
**Javob:** Ko'pchilik holatda **past kardinaldan yuqori kardinalga** qarab tartiblanadi: `(event_date, user_id)` (yoki `(tenant_id, event_date, user_id)`).
Sababi:
1. Analitik so'rovlar odatda sana diapazoni (`WHERE event_date >= ...`) bo'yicha filtrlaydi. Agar `user_id` birinchi tursa, `event_date` bo'yicha filtr sparse index'dan foydalana olmaydi va butun jadvalni skanerlaydi.
2. Past kardinalli ustun birinchi bo'lganda bir xil qiymatlar ketma-ket keladi va LZ4/ZSTD siqish nisbati yaxshilanadi.
*(Istisno: agar barcha so'rovlaringiz faqat `WHERE user_id = X` bilan bo'lsa, `user_id` ni birinchi qo'yish o'rinli.)*

### 6. `[Senior]` `bloom_filter` va `minmax` data skipping indekslari qachon foyda bermaydi?
**Javob:** Data skipping indekslari blok (masalan, 4 ta granule = 32,768 qator) ichida qiymat bor-yo'qligini tekshiradi. Agar qidirilayotgan qiymat **deyarli har bir blokda** uchrasa (masalan, `status = 200` yoki `country = 'UZ'` asosiy trafik bo'lsa), indeks barcha bloklarni "mos kelishi mumkin" deb belgilaydi. Natijada hech qanday blok tashlab ketilmaydi, lekin indeksni o'qish va tekshirish uchun ortiqcha vaqt sarflanadi. Bunday indekslar faqat kam uchraydigan qiymatlar (`trace_id`, `error_code = 502`) uchun samarali.
