# Bo'lim 5: SQL vs NoSQL: Arxitektura Trade-offlari va Tanlov Mezonlari

Ko'p loyihalarda NoSQL "zamonaviyroq va tezroq" degan noto'g'ri tasavvur bilan tanlanadi, keyin esa JOIN lar, tranzaksiyalar va hisobotlar yetishmay qiynalishadi. Ikkala dunyo ham aniq muhandislik muammolari uchun yaratilgan.

---

## 1. Asosiy Farqlar Jadvali

| Mezon | SQL (PostgreSQL) | Document (MongoDB) | Key-Value (DynamoDB) | Wide-Column (Cassandra) |
|---|---|---|---|---|
| **Schema** | Schema-on-Write (qat'iy jadval) | Schema-on-Read (moslashuvchan BSON) | PK/SK qat'iy, qolgani erkin | Jadval qat'iy, Partition Key muhim |
| **Joins** | Kuchli (`Hash/Merge/Nested Loop`) | Cheklangan (`$lookup`, sekinroq) | Yo'q (ilova yoki Single-Table) | Yo'q (denormalizatsiya shart) |
| **Transactions** | To'liq ACID (default) | Single-doc atomik, Multi-doc bor (sekinroq) | TransactWriteItems (max 100 item) | Faqat Lightweight Transactions (Paxos — sekin) |
| **Scaling** | Vertical + Read Replicas + Partitioning (Sharding murakkab) | Built-in Auto-Sharding | Serverless Auto-Scaling | Masterless Linear Horizontal Scaling |
| **Eng kuchli tomoni** | Murakkab query, konsistensiya, hisobotlar | Tez iteratsiya, iyerarxik obyektlar | Barqaror <10ms latency har qanday hajmda | Ultra-high write throughput, multi-DC uptime |

---

## 2. Schema-on-Write vs Schema-on-Read

- **Schema-on-Write (SQL)**: Ma'lumot bazaga kirishidan oldin tur va cheklovlar (`NOT NULL`, `FOREIGN KEY`, `CHECK`) tekshiriladi. Baza tozaligini kafolatlaydi, lekin katta jadvallarda `ALTER TABLE` migratsiyasi ehtiyotkorlik talab qiladi.
- **Schema-on-Read (NoSQL)**: Baza ichida bir collection'da ikki xil strukturali hujjat turishi mumkin. Bu tezkor prototiplash va har xil atributli mahsulotlar katalogi (masalan, e-commerce: telefonning RAMi bor, ko'ylakning o'lchami bor) uchun qulay. Lekin ma'lumot validatsiyasi yuklamasi ilova kodiga tushadi.

---

## 3. Qachon Qaysi Birini Tanlash Kerak?

### PostgreSQL (SQL) ni tanlang, agar:
- Ma'lumotlar orasida murakkab bog'lanishlar (`JOIN`) va analitik so'rovlar ko'p bo'lsa.
- Moliyaviy tranzaksiyalar, balanslar, qat'iy ACID kafolatlari kerak bo'lsa.
- Kelajakda qanday yangi so'rovlar (ad-hoc queries) paydo bo'lishini oldindan bilmasangiz.
- Loyiha endi boshlanayotgan bo'lsa (90% backend loyihalar uchun PostgreSQL eng to'g'ri default tanlov).

### MongoDB (Document) ni tanlang, agar:
- Ma'lumotlar tabiiy ravishda daraxt/hujjat ko'rinishida bo'lsa (CMS, mahsulot kataloglari, foydalanuvchi profillari, konfiguratsiyalar).
- Har xil turdagi obyektlar turlicha maydonlarga ega bo'lsa (polymorphic data).

### DynamoDB ni tanlang, agar:
- Barcha **Access Pattern** lar 100% oldindan ma'lum bo'lsa.
- Serverless (AWS Lambda) arxitekturada connection pool muammosisiz cheksiz yuklama ko'tarish kerak bo'lsa (sessiyalar, savatchalar, metadata).

### Cassandra / ScyllaDB ni tanlang, agar:
- Sekundiga yuz minglab/millionlab **write** bo'lsa (IoT telemetriya, chat xabarlari tarixi, time-series loglar, audit trail).
- Multi-datacenter Active-Active ishlash va 99.999% write availability talab qilinsa.

---

## 4. Polyglot Persistence

Katta tizimlarda faqat bitta bazaga yopishib olinmaydi:
- **PostgreSQL**: foydalanuvchilar, to'lovlar, buyurtmalar (ACID).
- **Redis**: sessiyalar, rate limiting, kesh.
- **MongoDB**: mahsulotlar katalogi va dinamik atributlar.
- **Cassandra / ClickHouse**: milliardlab event va telemetriya loglari.

---

Keyingi bo'lim: [Interview Savollari](interview/00-index.md)
