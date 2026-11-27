# Bo'lim 3: DynamoDB: Partition Key, Sort Key va Single-Table Design

AWS DynamoDB — serverless, fully-managed Key-Value va Document bazasi. U millionlab so'rovlarda ham bir xonali millisekund (single-digit ms) latency berish uchun yaratilgan, lekin buning evaziga so'rov yozishda qat'iy cheklovlar qo'yadi.

---

## 1. Primary Key: Partition Key (PK) va Sort Key (SK)

DynamoDB da ikki xil Primary Key bor:
1. **Simple Primary Key**: Faqat **Partition Key (PK)** (hash key). Har bir element uchun unikal.
2. **Composite Primary Key**: **Partition Key (PK)** + **Sort Key (SK)** (range key). Bitta PK ostida ko'p SK lar bo'lishi mumkin; `(PK, SK)` juftligi unikal bo'ladi.

### Ichida qanday ishlaydi?
DynamoDB `PK` qiymatini ichki hash funksiyadan o'tkazib, ma'lumot qaysi fizik **storage partition** (SSD node) ga tushishini aniqlaydi. O'sha partition ichida esa ma'lumotlar `SK` bo'yicha B-Tree tartibida saqlanadi.

Bu shuni anglatadiki:
- `PK` ni bilmasdan samarali `Query` qilib bo'lmaydi (`Scan` butun jadvalni o'qiydi va juda qimmat/sekin).
- `Query` faqat bitta `PK` ichida va `SK` bo'yicha shartlar (`=`, `<`, `>`, `BETWEEN`, `begins_with`) bilan ishlaydi.

### Hot Partition Muammosi
Agar barcha foydalanuvchilar bitta `PK = "status#ACTIVE"` ga yozsa, bitta partition (1000 WCU / 3000 RCU limiti bilan) haddan tashqari yuklanib **Throttling (`ProvisionedThroughputExceededException`)** beradi.
**Yechim:** Yuqori kardinal PK tanlash (`userId`, `orderId`) yoki write sharding (`PK = "status#ACTIVE#" + random(0, 9)`).

---

## 2. LSI vs GSI (Secondary Indexes)

Agar sizga boshqa atributlar bo'yicha ham qidiruv kerak bo'lsa:

| Xususiyat | LSI (Local Secondary Index) | GSI (Global Secondary Index) |
|---|---|---|
| **Partition Key** | Asosiy jadval PK si bilan bir xil | Istalgan boshqa atribut bo'lishi mumkin |
| **Sort Key** | Boshqa atribut | Istalgan boshqa atribut |
| **Yaratish** | Faqat jadval yaratilayotganda | Istalgan vaqtda qo'shish/o'chirish mumkin |
| **Consistency** | Strongly yoki Eventual | Faqat Eventual Consistent |
| **Limit** | Jadvalga max 5 ta (har bir PK max 10 GB) | Jadvalga max 20 ta |

---

## 3. Single-Table Design va Access Patterns

SQL da avval entitylar (Users, Orders, Items) loyihalanadi, keyin so'rovlar yoziladi. DynamoDB da esa **teskari**: avval barcha **Access Patterns** (ilova qanday so'rovlar berishi) ro'yxati tuziladi, keyin jadval loyihalanadi.

Ko'pincha barcha entitylar bitta jadvalga (`AppTable`) joylanadi (`PK` va `SK` umumiy nomlanadi).

Misol: E-commerce ilovasi:
1. User profilini olish: `PK = USER#101`, `SK = PROFILE`
2. User'ning barcha buyurtmalarini olish: `PK = USER#101`, `SK begins_with ORDER#`
3. Bitta buyurtma ichidagi mahsulotlarni olish: `PK = ORDER#555`, `SK begins_with ITEM#`

| PK | SK | Entity | Atributlar |
|---|---|---|---|
| `USER#101` | `PROFILE` | User | `name: "Ali", email: "a@b.uz"` |
| `USER#101` | `ORDER#2026-11-27#555` | Order | `total: 250000, status: "PAID"` |
| `ORDER#555` | `ITEM#BOOK-1` | OrderItem | `qty: 2, price: 125000` |

**Nega bitta jadval?** Bitta `Query(PK="USER#101")` bilan ham user profili, ham uning oxirgi buyurtmalarini bitta tarmoq so'rovida (JOIN siz) olish mumkin.

### RCU va WCU (Narx va Kapasitet)
- **1 RCU**: Sekundiga 1 ta Strongly Consistent read (4 KB gacha) yoki 2 ta Eventually Consistent read.
- **1 WCU**: Sekundiga 1 ta write (1 KB gacha).
Shuning uchun hujjat hajmini kichik saqlash va GSI ga faqat kerakli atributlarni (`ProjectionType: INCLUDE`) ko'chirish to'g'ridan-to'g'ri AWS hisob-kitobini tejaydi.

---

Keyingi bo'lim: [Bo'lim 4: Apache Cassandra — LSM-Tree, Consistent Hashing, Quorum va Tombstones](04-wide-column-cassandra.md)
