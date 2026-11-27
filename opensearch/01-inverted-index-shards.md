# Bo'lim 1: Inverted Index, Shardlar va Replikalar

OpenSearch (va Elasticsearch) — Apache Lucene ustiga qurilgan taqsimlangan qidiruv va analitika tizimi. PostgreSQL to'liq matnli qidiruvda (full-text search) qiynaladigan joyda OpenSearch millisekundlarda natija qaytaradi.

---

## 1. B-Tree (`LIKE '%...%'`) Muammosi vs Inverted Index

PostgreSQL'da B-Tree indeksi qiymatlarni chapdan o'ngga alifbo tartibida saqlaydi.
- `WHERE title LIKE 'iphone%'` — B-Tree ishlaydi (prefix qidiruv).
- `WHERE title LIKE '%iphone%'` — B-Tree ishlamaydi! Baza jadvaldagi barcha qatorlarni ketma-ket o'qib chiqishga (Sequential Scan) majbur bo'ladi.

OpenSearch esa **Inverted Index** (teskari indeks) quradi. Matn so'zlarga (tokenlarga) bo'linadi va har bir so'z qaysi hujjatlarda uchrashi ro'yxat qilib saqlanadi:

```text
Hujjatlar:
Doc 1: "Apple iPhone 15 Pro"
Doc 2: "Samsung Galaxy S24"
Doc 3: "iPhone 15 g'ilof"

Inverted Index:
"apple"   -> [Doc 1]
"galaxy"  -> [Doc 2]
"g'ilof"  -> [Doc 3]
"iphone"  -> [Doc 1, Doc 3]
"pro"     -> [Doc 1]
"samsung" -> [Doc 2]
"15"      -> [Doc 1, Doc 3]
```

Foydalanuvchi `"iphone 15"` deb qidirganda, OpenSearch `"iphone"` (`[Doc 1, Doc 3]`) va `"15"` (`[Doc 1, Doc 3]`) ro'yxatlarini kesishmasini oladi. Millionlab hujjat ichidan ham qidiruv `O(1)` ga yaqin tezlikda ishlaydi.

---

## 2. Primary Shard va Replica Shard

OpenSearch'da bitta **Index** (SQL dagi jadvalga o'xshash) bir nechta **Shard**larga bo'linadi. Har bir shard — mustaqil Apache Lucene instansiyasi.

- **Primary Shard:** Ma'lumotning asosiy bo'lagi. Hujjat indeksga yozilganda, avval primary shardga tushadi.
- **Replica Shard:** Primary shardning aniq nusxasi. U ikkita vazifani bajaradi:
  1. **Fault tolerance:** Primary shard turgan node o'chsa, replica darhol primary ga aylanadi.
  2. **Read throughput:** Qidiruv (`SELECT`) so'rovlari primary va replica shardlar orasida taqsimlanadi.

*Qoida:* Replica shard hech qachon o'zining primary shardi bilan bitta node'da joylashtirilmaydi.

### Nima uchun Primary Shardlar sonini keyin o'zgartirib bo'lmaydi?

Hujjat qaysi primary shardga tushishi quyidagi formula bilan aniqlanadi:

```text
shard_num = hash(_routing) % number_of_primary_shards
```

Default holatda `_routing` bu hujjatning `_id` qiymati. Agar boshida `number_of_primary_shards = 3` bo'lsa va keyinchalik uni `4` ga o'zgartirsangiz, eski hujjatlarning hash moduli boshqa shardga tushib qoladi va qidiruv ularni topa olmaydi.

Shuning uchun primary shardlar soni indeks yaratilayotganda belgilanadi. Uni o'zgartirish uchun yangi indeks yaratib, `_reindex` qilish kerak bo'ladi (6-bo'limda). Replica shardlar sonini esa istalgan vaqtda dinamik o'zgartirish mumkin.

**Shard o'lchami bo'yicha tavsiya:** Bitta shard hajmini **10 GB – 50 GB** oralig'ida ushlash maqsadga muvofiq. Juda ko'p mayda shardlar (oversharding) klaster RAM va CPU sini yeb qo'yadi.

---

## 3. Near Real-Time (NRT) Qidiruv va `refresh_interval`

OpenSearch'ga hujjat yuborilgan (`POST /products/_doc/1`) zahoti u qidiruvda ko'rinmaydi! Buning sababi Lucene segmentlarining ishlash tartibi:

1. Yozilgan hujjat avval **In-memory buffer** ga tushadi va chidamlilik uchun **translog** (WAL ga o'xshash) ga yoziladi. Bu bosqichda hujjat qidiruvda ko'rinmaydi.
2. Har **1 sekundda** (default `refresh_interval = 1s`) in-memory buffer'dan yangi **Lucene segment** hosil qilinadi va OS filesystem cache'ga tushadi. Shu ondan boshlab hujjat qidiruvda ko'rinadi (**Near Real-Time**).
3. Har 30 daqiqada yoki translog to'lganda (`flush`) segmentlar diskka `fsync` qilinadi va translog tozalanadi.

```text
Index Request -> [Memory Buffer + Translog] --(refresh: 1s)--> [Lucene Segment (Searchable)] --(flush)--> [Disk]
```

### Production tuning
- **Loglar va katta yozish yuklamasi uchun:** `refresh_interval` ni `30s` yoki `60s` ga ko'tarish yozish tezligini (indexing throughput) bir necha barobar oshiradi, chunki har sekundda mayda segmentlar yaratilmaydi.
- **Bulk reindex paytida:** `refresh_interval: "-1"` qilib vaqtincha o'chirib qo'yish va tugagach qayta yoqish eng tez usul.

---

Keyingi bo'lim: [Bo'lim 2: Mapping, Analyzers va Tokenizers (Lotin/Kirill/Autocomplete)](02-mapping-analyzers.md)
