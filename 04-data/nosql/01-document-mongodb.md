# Bo'lim 1: MongoDB Ichidan: WiredTiger, BSON, Indekslar va Aggregation

MongoDB eng keng tarqalgan document-oriented NoSQL ma'lumotlar bazasi. Tashqaridan JSON saqlaydigan oddiy omborga o'xshasa ham, ichida BSON formati, WiredTiger storage engine va B-Tree indekslar ishlaydi.

---

## 1. BSON (Binary JSON)

MongoDB hujjatlarni diskda va tarmoqda oddiy matnli JSON emas, **BSON** (Binary JSON) ko'rinishida saqlaydi:
- **Qo'shimcha tiplar**: JSON da faqat `string`, `number`, `boolean`, `array`, `object`, `null` bor. BSON esa `ObjectId` (12 bayt), `Date` (64-bit ms), `Int32`, `Int64`, `Decimal128` (moliya uchun aniq kasr son), `BinData` (binary) ni qo'llaydi.
- **Tez parsing**: Har bir maydon oldida uning bayt uzunligi yozilgan bo'ladi. Engine kerakli maydonni topish uchun butun JSON ni parse qilmasdan, keraksiz maydonlarni bayt uzunligi bo'yicha sakrab o'tib ketadi.
- **Cheklov**: Bitta BSON hujjatining maksimal hajmi **16 MB**. Katta fayllar uchun GridFS yoki S3 ishlatiladi.

---

## 2. WiredTiger Storage Engine

MongoDB 3.2 dan boshlab asosiy storage engine bu **WiredTiger** (avvalgi MMAPv1 o'rnini bosgan).

Asosiy xususiyatlari:
- **Document-level Concurrency Control**: MMAPv1 butun collection'ni lock qilar edi. WiredTiger esa optimistik concurrency control orqali faqat bitta hujjat darajasida lock qo'yadi. Ikki thread bir vaqtda har xil hujjatlarni o'zgartira oladi.
- **WiredTiger Cache**: RAM'ning taxminan `(RAM - 1 GB) * 50%` qismini o'z keshiga oladi. Ma'lumotlar keshda siqilmagan (uncompressed) BSON ko'rinishida, diskda esa siqilgan (**Snappy** yoki **zstd**) holda saqlanadi.
- **Journal (WAL) va Checkpoints**: Yozishlar avval RAM'ga va **Journal** fayliga (har 100 ms da yoki `j: true` bo'lsa darhol) tushadi. Har 60 sekundda esa diskka izchil **Checkpoint** yoziladi. Crash bo'lganda oxirgi checkpoint'dan keyingi o'zgarishlar journal'dan tiklanadi.

---

## 3. Indekslar va ESR Qoidasi

MongoDB indekslari xuddi PostgreSQL kabi **B-Tree** strukturasidan foydalanadi (`_id` maydonida avtomatik unique index bor).

### Asosiy Index Turlari
- **Single Field & Compound Index**: Bir nechta maydon bo'yicha tartiblangan B-Tree (`{ status: 1, createdAt: -1 }`).
- **Multikey Index**: Array maydonga (`tags: ["node", "redis"]`) index qo'yilsa, MongoDB array'dagi har bir element uchun alohida index yozuvi yaratadi. Cheklov: bitta compound index ichida ikkita array maydon bo'lishi mumkin emas.
- **TTL Index**: Vaqt o'tishi bilan hujjatlarni avtomatik o'chiradi (`expireAfterSeconds: 3600`). Background thread har 60 sekundda ishlaydi (aniq sekundgacha kafolatlanmaydi).
- **Partial Index**: Faqat shartga mos hujjatlarni indekslaydi (`partialFilterExpression: { status: "active" }`) — index hajmini keskin kamaytiradi.

### Compound Index uchun ESR Qoidasi
Compound index maydonlari tartibi juda muhim. Oltin qoida — **ESR**:
1. **E (Equality)**: Aniq tenglik (`=`, `in` bitta qiymat) shartlari birinchi keladi.
2. **S (Sort)**: `sort()` maydonlari ikkinchi keladi (shunda diskda/xotirada qo'shimcha `SORT` bosqichi bo'lmaydi).
3. **R (Range)**: Oraliq (`$gt`, `$lt`, `$gte`, `$in` ko'p qiymat) shartlari oxirida keladi.

```javascript
// So'rov: db.orders.find({ tenantId: "t1", total: { $gt: 100 } }).sort({ createdAt: -1 })
// To'g'ri ESR index:
db.orders.createIndex({ tenantId: 1, createdAt: -1, total: 1 });
```

`explain("executionStats")` orqali `IXSCAN` (index ishlatildi) va `COLLSCAN` (butun jadval o'qildi — yomon) ni tekshirish shart.

---

## 4. Aggregation Pipeline

Aggregation ma'lumotlarni bosqichma-bosqich (stage) qayta ishlaydi:

```javascript
db.orders.aggregate([
  { $match: { status: "paid", createdAt: { $gte: startDate } } }, // 1. Eng boshida filtrlash (index ishlaydi!)
  { $unwind: "$items" },                                          // 2. Arrayni yoyish
  { $group: {
      _id: "$items.category",
      revenue: { $sum: { $multiply: ["$items.price", "$items.qty"] } },
      count: { $sum: 1 }
  }},
  { $sort: { revenue: -1 } },
  { $limit: 10 }
]);
```

**Optimizatsiya qoidalari:**
- `$match` va `$sort` ni iloji boricha pipeline'ning eng boshiga qo'ying, shunda ular indexdan foydalanadi.
- `$lookup` (SQL JOIN ga o'xshash) ko'p ishlatilsa, ma'lumot modelini qayta ko'rib chiqish kerak (MongoDB JOIN lar uchun optimallashmagan, ikkinchi collection'dagi `foreignField` da albatta index bo'lishi shart).
- Har bir stage xotira limiti **100 MB** (katta `$sort` yoki `$group` da `allowDiskUse: true` yoqilmasa xato beradi).

---

Keyingi bo'lim: [Bo'lim 2: Data Modeling — Embedding vs Referencing va Multi-Document Transactions](02-modeling-transactions.md)
