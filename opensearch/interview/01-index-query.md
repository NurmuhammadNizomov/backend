# Interview Savollari: Bo'lim 1-3 (Inverted Index, Mapping & Query DSL)

### 1. `[Junior+]` PostgreSQL'da `LIKE '%iphone%'` sekin ishlaydi, OpenSearch esa nega millisekundlarda topadi?
**Javob:** PostgreSQL B-Tree indeksi qiymatlarni chapdan o'ngga tartiblaydi, shuning uchun boshida `%` belgisi bo'lsa indeks ishlamaydi va butun jadvalni skanerlashga (Sequential Scan) tushadi. OpenSearch esa **Inverted Index** quradi: matnni so'zlarga (tokenlarga) bo'lib, har bir so'z qaysi hujjatlarda borligini xaritada saqlaydi (`"iphone" -> [Doc 1, Doc 3]`). Qidiruv to'g'ridan-to'g'ri token bo'yicha ro'yxatni oladi.

### 2. `[Middle]` Nima uchun OpenSearch'da primary shardlar sonini indeks yaratilgandan keyin o'zgartirib bo'lmaydi?
**Javob:** Hujjat qaysi shardga joylashishi `hash(_id) % number_of_primary_shards` formulasi bilan aniqlanadi. Agar shardlar soni o'zgarsa, eski hujjatlarning hash moduli boshqa shardga tushib qoladi va qidiruv hamda yangilash operatsiyalari ularni topa olmaydi. Primary shardlar sonini o'zgartirish uchun yangi indeks yaratib, `_reindex` qilish shart.

### 3. `[Middle]` Hujjatni OpenSearch'ga yozdim (`201 Created`), lekin darhol `GET /_search` qilsam topilmayapti. Sababi nima?
**Javob:** OpenSearch **Near Real-Time (NRT)** ishlaydi. Yozilgan hujjat avval in-memory buffer va translogga tushadi, lekin bu bosqichda qidiruvda ko'rinmaydi. Faqat `refresh` jarayoni (default har **1 sekundda**) bajarilib, Lucene segmenti hosil bo'lgandan keyingina hujjat qidiruv uchun ochiq bo'ladi.
*(Testlarda darhol ko'rish uchun `?refresh=wait_for` ishlatiladi, lekin production'da har yozishda `refresh=true` berish unumdorlikni keskin tushiradi.)*

### 4. `[Middle+]` `text` va `keyword` maydonlarining farqi nimada? `text` maydon bo'yicha `sort` yoki `terms` agregatsiya qilsa nima bo'ladi?
**Javob:**
- `text` maydoni analyzer'dan o'tadi (so'zlarga bo'linadi, lowercase bo'ladi) va full-text `match` qidiruv uchun ishlatiladi.
- `keyword` analyzer'dan o'tmaydi, butun qiymat bitta token sifatida saqlanadi; aniq `term` filtr, `sort` va `aggs` uchun mo'ljallangan.
`text` maydon bo'yicha `sort` yoki `aggs` qilish default holatda taqiqlangan (`fielddata` xatosi chiqadi), chunki u juda katta JVM heap xotirasini yeb qo'yadi. Buning uchun `title.keyword` kabi multi-field ishlatiladi.

### 5. `[Middle+]` Autocomplete uchun `edge_ngram` analyzer qo'llaganda nima uchun `analyzer` va `search_analyzer` ni alohida ko'rsatish kerak?
**Javob:** Indekslashda (`analyzer`) `"iphone"` so'zi `"i"`, `"ip"`, `"iph"`, `"ipho"`, `"iphon"`, `"iphone"` tokenlariga bo'linishi kerak. Lekin qidiruvda (`search_analyzer`) foydalanuvchi `"iph"` yozsa, agar u ham `edge_ngram` dan o'tsa `"i"`, `"ip"`, `"iph"` ga bo'linib, `"i"` bilan boshlanadigan barcha keraksiz so'zlar ham topiladi. Shuning uchun `search_analyzer` oddiy `standard` (yoki `lowercase`) bo'lishi kerak.

### 6. `[Senior]` `from: 50000, size: 10` so'rovi nega xato beradi va limitni oshirish nega xavfli? Chuqur pagination qanday qilinadi?
**Javob:** 5 ta shardli indeksda `from: 50000, size: 10` so'ralsa, har bir shard 50,010 ta hujjatni saralab coordinator node'ga yuboradi (jami 250,050 ta hujjat RAM'da birlashtiriladi). Bu JVM heap'ni to'ldirib OOM ga olib keladi, shuning uchun `max_result_window = 10000` qo'yilgan.
**Yechim:** `search_after` (cursor-based pagination) va unikal `sort` (masalan, `[created_at, _id]`) ishlatish. U faqat oxirgi ko'rilgan hujjatdan keyingi 10 tasini oladi va RAM'ni ortiqcha band qilmaydi.
