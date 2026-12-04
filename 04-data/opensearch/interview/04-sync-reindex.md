# Interview Savollari: Bo'lim 4-6 (Aggregations, Bulk Sync & Zero-Downtime Reindex)

### 1. `[Middle]` `bool` query ichida `must` va `filter` ning farqi nimada?
**Javob:** `must` **Query Context** da ishlaydi: har bir hujjat uchun BM25 `_score` hisoblaydi va natija keshlanmaydi. `filter` esa **Filter Context** da ishlaydi: faqat "mos/mos emas" (ha/yo'q) deb tekshiradi, `_score` hisoblamaydi va bitset ko'rinishida Node Query Cache'da keshlanadi. Status, narx diapazoni, sana kabi aniq shartlarni har doim `filter` ga yozish kerak.

### 2. `[Middle+]` PostgreSQL'dagi o'zgarishlarni OpenSearch'ga uzatishda `Dual Write` nega muammoli va qanday hal qilinadi?
**Javob:** Dual write'da DB commit bo'lib, OpenSearch so'rovi tarmoq xatosi bilan yiqilsa ma'lumotlar sinxronizatsiyadan chiqib ketadi. Bundan tashqari, parallel so'rovlarda tarmoq kechikishi tufayli eski qiymat yangisining ustidan yozilib qolishi (race condition) mumkin.
**Yechim:** **Transactional Outbox** (yoki Debezium CDC) → Kafka → Sync Worker (`_bulk` API). Outbox'da DB o'zgarishi va event bitta tranzaksiyada yoziladi; OpenSearch'ga yozishda esa `version_type=external` (yoki `updated_at` versiyasi) bilan eski xabarlarning ustidan yozib yuborish oldi olinadi.

### 3. `[Middle+]` `_bulk` API HTTP `200 OK` qaytardi, lekin bazada ba'zi hujjatlar yo'q. Sababi nima?
**Javob:** `_bulk` API bitta batchdagi hujjatlarning bir qismi xato bersa ham (partial failure) umumiy HTTP statusni `200 OK` qilib qaytaradi. Worker javobdagi `"errors": true` bayrog'ini tekshirib, `items` ichidan har bir elementning `status` kodini ko'rishi shart: `429`/`503` bo'lsa backoff bilan retry qilish, `400` (mapping xatosi) bo'lsa DLQ ga tashlash kerak.

### 4. `[Senior]` Production'da ishlab turgan indeksning mapping'ini (masalan, `integer` ni `float` ga yoki analyzer'ni) downtime'siz qanday o'zgartirasiz?
**Javob:** Mavjud maydon tipini in-place o'zgartirib bo'lmaydi.
Jarayon:
1. Ilova doim to'g'ridan-to'g'ri indeks nomiga emas, **Index Alias** (`products`) ga murojaat qiladi.
2. Yangi mapping bilan `products_v2` indeksi yaratiladi (`refresh_interval: "-1"`, `replicas: 0` bilan).
3. `_reindex` orqali `v1` dan `v2` ga ma'lumot ko'chiriladi (va delta o'zgarishlar sinxronlanadi).
4. `v2` da `refresh_interval` va `replicas` tiklanadi.
5. `POST /_aliases` orqali **bitta atomik so'rovda** alias `v1` dan olinib `v2` ga ulanadi.

### 5. `[Senior]` Loglar saqlanadigan OpenSearch klasteri disk to'lib `FORBIDDEN/12/index read-only / allow delete` xatosiga tushib qoldi. Nega bunday bo'ldi va oldini qanday olasiz?
**Javob:** Disk bandligi OpenSearch'ning **flood-stage watermark** chegarasidan (default 95%) oshib ketgan, shuning uchun klaster disk butunlay to'lib qolmasligi uchun indekslarni avtomatik read-only blokiga tushirgan.
**Tezkor yechim:** Keraksiz eski indekslarni o'chirish (`DELETE /logs-old-*`) va blokni yechish (`index.blocks.read_only_allow_delete: null`).
**Tizimli yechim:** **ISM (Index State Management)** policy sozlash — har kuni/50 GB da rollover qilish va 30 kundan eski indekslarni avtomatik `delete` holatiga o'tkazish.
