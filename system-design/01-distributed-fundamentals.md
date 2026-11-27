# Bo'lim 1: Scalability, Latency vs Throughput, CAP & PACELC Teoremalari

Yuqori yuklamali (highload) tizimlarni loyihalashda asosiy muammo trafik oshganda tizimni qanday kengaytirish va tarmoq uzilishlarida qaysi xususiyatdan voz kechishni to'g'ri tanlashdir.

---

## 1. Vertical vs Horizontal Scaling, Stateless vs Stateful

- **Vertical Scaling (Scale Up)**: Mavjud serverga ko'proq CPU, RAM yoki NVMe disk qo'shish. Oddiy va kod o'zgartirishni talab qilmaydi, lekin apparat chegarasi bor (Single Point of Failure).
- **Horizontal Scaling (Scale Out)**: Serverlar sonini ko'paytirish (masalan, 1 ta 64-yadroli mashina o'rniga 8 ta 8-yadroli node). Cheksiz kengayish imkonini beradi, lekin tizim **Stateless** bo'lishini talab qiladi.

**Stateless vs Stateful**:
- **Stateless**: API servisi o'z xotirasida foydalanuvchi sessiyasi yoki fayl saqlamaydi. Istalgan so'rov istalgan node ga tushishi mumkin; holat tashqi saqlagichda (PostgreSQL, Redis, S3) turadi.
- **Stateful**: Ma'lumotlar bazasi, message broker, WebSocket serverlari (ulanish xotirada turadi). Ularni horizontal scale qilish uchun sharding, replikatsiya yoki Sticky Sessions / Pub-Sub kerak bo'ladi.

---

## 2. Latency (p50, p95, p99) vs Throughput (RPS)

- **Throughput (RPS / QPS)**: Tizim 1 soniyada qayta ishlay oladigan so'rovlar soni.
- **Latency**: Bitta so'rovga javob berish uchun ketgan vaqt (ms).

O'rtacha qiymat (`average latency`) productionda yolg'on ko'rsatkich beradi, chunki 99 ta tez so'rov (10ms) 1 ta juda sekin so'rovni (5000ms) yashirib qo'yadi. Shuning uchun **Percentiles** ishlatiladi:
- **p50 (Median)**: So'rovlarning 50% i shu vaqtdan tezroq bajarilgan.
- **p95 / p99 (Tail Latency)**: Eng sekin 5% yoki 1% so'rovlarning chegarasi. Agar bitta API so'rovi ichida 10 ta mikroservisga ketma-ket murojaat qilinsa, har bir servisning p99 kechikishi yig'ilib foydalanuvchi uchun katta kechikishga (Tail Latency Amplification) aylanadi.

---

## 3. CAP Teoremasi

Taqsimlangan ma'lumotlar tizimida tarmoq uzilishi (**P**artition Tolerance) sodir bo'lganda tizim ikkitadan bittasini tanlashga majbur:
- **C (Consistency)**: Barcha nodelar bir xil, eng oxirgi yozilgan ma'lumotni qaytaradi.
- **A (Availability)**: Har bir ishlab turgan node xato bermasdan javob qaytaradi (hatto ma'lumot biroz eski bo'lsa ham).
- **P (Partition Tolerance)**: Nodelar orasidagi tarmoq aloqasi uzilsa ham tizim ishlashda davom etadi.

Real tarmoqlarda uzilishlar (P) har doim bo'lishi mumkinligi sabab, tanlov **CP** (masalan, bank tranzaksiyalari, Zookeeper, etcd) va **AP** (masalan, ijtimoiy tarmoq lentalari, Cassandra, DynamoDB) o'rtasida kechadi.

---

## 4. PACELC Teoremasi

CAP faqat tarmoq uzilgan paytni tasvirlaydi. **PACELC** esa tizim normal ishlayotgan paytdagi trade-off ni ham qo'shadi:
- **If Partition (P)**: **A**vailability yoki **C**onsistency ni tanla.
- **Else (E - normal holat)**: **L**atency (tezlik) yoki **C**onsistency (izchillik) ni tanla.

| Tizim | P (Uzilishda) | E (Normal holatda) | Izoh |
|---|---|---|---|
| PostgreSQL (sync replication) | C | C | Ma'lumot aniqligi ustun, yozishda replika tasdig'ini kutadi |
| DynamoDB / Cassandra (default) | A | L | Tez javob va yuqori availability, eventual consistency |
| MongoDB (default) | C | C | Primary node ga yozadi va o'qiydi |

---

**Keyingi bo'lim:** [02-load-balancing-hashing.md](02-load-balancing-hashing.md) — L4 vs L7 Load Balancing, Nginx, CDN va Consistent Hashing.
