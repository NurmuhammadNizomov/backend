# Interview Savollari: NoSQL (MongoDB, DynamoDB, Cassandra)

### 1. `[Junior+]` MongoDB da BSON va JSON ning farqi nimada?
**Javob:** BSON (Binary JSON) JSON ga qaraganda qo'shimcha ma'lumot turlarini (`ObjectId`, `Date`, `Decimal128`, `Int32/64`, `BinData`) qo'llaydi. Shuningdek, BSON da har bir maydon uzunligi boshida bayt sifatida yozilgani uchun engine butun hujjatni parse qilmasdan kerakli maydonga tez sakrab o'ta oladi. Bitta BSON hujjatining maksimal hajmi 16 MB.

### 2. `[Middle]` MongoDB Compound Index yaratishda ESR qoidasi nima?
**Javob:** **ESR** — **E**quality (tenglik `=`), **S**ort (`sort()`), **R**ange (`$gt`, `$lt`, `$in`). Compound index maydonlari shu tartibda qo'yilishi kerak. Agar `Range` maydoni `Sort` dan oldin qo'yilsa, MongoDB index yordamida tartiblangan natija ololmaydi va xotirada qo'shimcha (100 MB limitli) in-memory `SORT` bosqichini bajarishga majbur bo'ladi.

### 3. `[Middle+]` MongoDB da qachon Embedding, qachon Referencing ishlatiladi? Unbounded Array nima?
**Javob:**
- **Embedding**: 1:1 yoki 1:Few bog'lanishlarda, ma'lumotlar doim birga o'qilganda va hajmi cheklangan bo'lganda.
- **Referencing**: 1:Many (cheksiz o'suvchi) yoki Many:Many bog'lanishlarda, hamda bog'langan obyekt tez-tez alohida yangilanganda.
**Unbounded Array** — hujjat ichidagi array cheksiz o'sib borishi (masalan, post ichida barcha kommentlar). Bu 16 MB limitiga uriladi va har bir qo'shishda WiredTiger katta hujjatni diskda qayta yozishi hamda multikey indexni yangilashiga olib keladi. Yechim: Referencing yoki Subset/Bucket pattern.

### 4. `[Middle]` DynamoDB da Hot Partition muammosi qanday yuzaga keladi va uni qanday hal qilasiz?
**Javob:** DynamoDB ma'lumotlarni Partition Key (PK) hash qiymati bo'yicha SSD partitionlarga bo'ladi. Har bir partition max ~1000 WCU va ~3000 RCU ko'taradi. Agar barcha so'rovlar bitta PK ga (masalan, `PK = "GLOBAL_LOG"` yoki mashhur bitta tadbir) urilsa, boshqa partitionlar bo'sh tursa ham shu partition throttle bo'ladi.
**Yechim:** Yuqori kardinal PK tanlash (`userId`, `deviceId`) yoki Write Sharding (`PK = "GLOBAL_LOG#" + random(0, 9)`).

### 5. `[Senior]` DynamoDB da LSI va GSI ning farqi nimada?
**Javob:**
- **LSI (Local Secondary Index)**: Asosiy jadval bilan bir xil PK ga ega, faqat SK boshqa. Jadval yaratilgandan keyin qo'shib bo'lmaydi, har bir PK uchun 10 GB hajm limiti bor, lekin Strongly Consistent o'qishni qo'llaydi.
- **GSI (Global Secondary Index)**: Istalgan PK va SK ga ega bo'lishi mumkin, istalgan vaqtda yaratiladi/o'chiriladi, alohida RCU/WCU ga ega, lekin faqat Eventually Consistent.

### 6. `[Middle+]` Apache Cassandra da write operatsiyasi nega B-Tree bazalarga qaraganda juda tez?
**Javob:** Cassandra **LSM-Tree** ishlatadi va random disk I/O qilmaydi. Write kelganda u faqat append-only `CommitLog` ga va xotiradagi `Memtable` ga yozib darhol javob beradi. Keyinchalik `Memtable` to'lganda diskka sequential ravishda immutable `SSTable` fayl sifatida flush qilinadi.

### 7. `[Senior]` Cassandra da `R + W > N` nimani anglatadi va Tombstone muammosi nima?
**Javob:** `N` — Replication Factor, `W` — write uchun javob berishi kerak bo'lgan replica soni, `R` — read uchun so'raladigan replica soni. `R + W > N` (masalan, `N=3, W=QUORUM(2), R=QUORUM(2)`) bajarilsa, o'qish va yozish to'plamlari kamida bitta node'da kesishadi va tizim Strong Consistency beradi.
**Tombstone**: Cassandra da `SSTable` fayllar o'zgarmas bo'lgani uchun `DELETE` ma'lumotni darhol o'chirmaydi, balki o'chirilganlik belgisi (Tombstone) yozadi. U faqat `gc_grace_seconds` dan keyin Compaction paytida tozalanadi. Ko'p delete qilinadigan jadvallarda (masalan, queue anti-pattern) Tombstone'lar to'planib, o'qish so'rovlarini sekinlashtiradi yoki crash qiladi.
