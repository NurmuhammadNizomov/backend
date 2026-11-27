# Bo'lim 3: Consistency Models, Clock Skew va Distributed Consensus

Bir nechta server va ma'lumotlar bazasi replikalaridan iborat tizimda "hamma bir xil ma'lumotni ko'ryaptimi?" degan savol tizimning to'g'riligini belgilaydi.

---

## 1. Consistency Modellari

1. **Strong Consistency (Linearizability)**: Yozish yakunlangandan so'ng, istalgan nodelan qilingan har qanday o'qish eng oxirgi qiymatni qaytaradi. Xuddi bitta nusxa borligidek ishlaydi, lekin sinxronizatsiya tufayli latency yuqori.
2. **Sequential Consistency**: Barcha nodelar amallarni bir xil tartibda ko'radi, lekin real vaqt (wall-clock) bo'yicha biroz kechikish bo'lishi mumkin.
3. **Causal Consistency**: Sabab-oqibat bog'liqligi bor amallar (masalan, izohga javob yozish) hamma joyda to'g'ri tartibda ko'rinadi; bog'liq bo'lmagan amallar esa har xil tartibda ko'rinishi mumkin.
4. **Eventual Consistency**: Yangi yozishlar to'xtasa, ma'lum vaqtdan keyin (odatda millisekundlar/soniyalar) barcha replikalar bir xil holatga keladi. DNS, CDN, ijtimoiy tarmoq layklari uchun mos.

### Foydalanuvchi darajasidagi kafolatlar:
- **Read-your-own-writes**: Foydalanuvchi profilini yangilagandan so'ng sahifani yangilasa, o'z o'zgarishini darhol ko'rishi shart (o'qishni Primary DB ga yo'naltirish yoki qisqa vaqt cookie/session bilan boshqarish).
- **Monotonic Reads**: Foydalanuvchi yangi ma'lumotni ko'rgandan keyin keyingi so'rovda orqadagi kechikkan replikaga tushib eski ma'lumotni ko'rib qolmasligi (foydalanuvchini bitta replikaga bog'lash).

---

## 2. Clock Skew (NTP) va Lamport Timestamps

Taqsimlangan tizimlarda serverlarning fizik soatlari (**Wall Clock**) hech qachon mutlaq bir xil yurmaydi. NTP (Network Time Protocol) sinxronizatsiyasi ham bir necha millisekunddan yuzlab millisekundgacha farq (**Clock Skew**) berishi mumkin. Shu sababli "qaysi event oldin bo'lganini" aniqlash uchun oddiy `Date.now()` ga ishonish xavfli (Last-Write-Wins da ma'lumot yo'qoladi).

- **Lamport Timestamps / Vector Clocks**: Fizik vaqt o'rniga mantiqiy hisoblagich (`counter`) ishlatiladi. Agar A hodisa B ga sabab bo'lsa, `TS(A) < TS(B)` kafolatlanadi.
- **TrueTime (Google Spanner)**: GPS va atom soatlari yordamida vaqt xatolik chegarasini (`[earliest, latest]`) aniq biladi va commitdan oldin shu xatolik oynasi tugashini kutadi.

---

## 3. Distributed ID Generatsiyasi: UUIDv4 vs UUIDv7 / ULID / Snowflake

Taqsimlangan tizimlarda DB `AUTO_INCREMENT` bottleneck va ma'lumot sizdirish (nechta buyurtma borligini bilib olish) muammosini keltirib chiqaradi.

| Format | O'lchami | Tartiblanadimi? (B-Tree do'sti) | Afzalligi |
|---|---|---|---|
| **UUIDv4** | 128-bit | Yo'q (tasodifiy) | B-Tree indeksni fragmentatsiya qiladi (sekin insert) |
| **UUIDv7** | 128-bit | **Ha** (48-bit timestamp + random) | Standart UUID ustuniga sig'adi, PostgreSQL B-Tree uchun ideal |
| **ULID** | 128-bit | **Ha** (48-bit timestamp + random) | Qisqa Base32 matn (26 belgi), URL uchun qulay |
| **Snowflake ID** | 64-bit | **Ha** (Timestamp + WorkerID + Seq) | Eng ixcham (BIGINT), lekin WorkerID va Clock Skew boshqaruvi kerak |

---

## 4. Distributed Consensus: Raft

Bir nechta nodelar o'rtasida "hozir kim Leader?" yoki "logga qaysi qiymat yozildi?" degan kelishuvga erishish uchun **Raft** (yoki Paxos) ishlatiladi (masalan, `etcd`, `Consul`, `Kafka KRaft`).
- **Leader Election**: Agar followerlar Leader dan `heartbeat` olmasa, election timeout tugab nomzod (Candidate) bo'ladi va ko'pchilik ovozini (`N/2 + 1`, Quorum) olgan node Leader bo'ladi.
- **Log Replication**: Barcha yozishlar Leader orqali o'tadi. Leader yozuvni ko'pchilik followerlar tasdiqlagandan keyingina commit qiladi. Split-brain oldini olish uchun nodelar soni har doim toq (3, 5, 7) olinadi.

---

**Keyingi bo'lim:** [04-clean-architecture-ddd.md](04-clean-architecture-ddd.md) — Clean Architecture, Hexagonal, SOLID va DDD asoslari.
