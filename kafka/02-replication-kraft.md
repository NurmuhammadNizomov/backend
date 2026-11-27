# Bo'lim 2: Brokers, KRaft (ZooKeeper'siz) va Replication (Leader, Follower, ISR)

Kafka klasteri bir nechta **Broker** serverlaridan iborat. Serverlardan biri o'chib qolganda ma'lumot yo'qolmasligi va tizim to'xtamasligi uchun har bir partition bir nechta brokerga nusxalanadi (**Replication Factor**).

---

## 2.1. Leader, Follower va In-Sync Replicas (ISR)

Aytaylik, `orders` topigining `Replication Factor = 3` (ya'ni har bir partitionning 3 ta nusxasi 3 ta har xil brokerda turadi):
- **Leader Replica**: Barcha Producer yozishlari va Consumer o'qishlari (standart holatda) faqat Leader bilan ishlaydi.
- **Follower Replicas**: Ular Leader dan xabarlarni oddiy consumer kabi tortib olib (fetch), o'z disklariga nusxalab boradi.

### ISR (In-Sync Replicas) nima?
Leader dan orqada qolmasdan, uning oxirgi xabarlarini o'z vaqtida (`replica.lag.time.max.ms`, standart 30 soniya) nusxalab borayotgan replikalar ro'yxati **ISR** deyiladi (Leader o'zi ham ISR ichida). Agar biror Follower sekinlashsa yoki tarmoqdan uzilsa, Leader uni ISR ro'yxatidan chiqarib tashlaydi.

### High Watermark (HW)
Consumer faqat **High Watermark** gacha bo'lgan xabarlarni o'qiy oladi. High Watermark — bu **barcha ISR a'zolariga** nusxalanib bo'lingan eng oxirgi offsetdir.
Agar xabar faqat Leader da bor bo'lib, hali Followerlargacha yetib bormagan bo'lsa, Consumer uni ko'rmaydi. Bu Leader to'satdan o'chib qolganda ham Consumer hali tasdiqlanmagan ("dirty") ma'lumotni o'qib qo'ymasligini kafolatlaydi.

---

## 2.2. `min.insync.replicas` + `acks=all` formulasi

Ma'lumot yo'qolmasligi uchun (zero data loss) productionda ikkita parametr juftlikda ishlatiladi:
1. Broker/Topic darajasida: **`min.insync.replicas = 2`** (3 ta replikali klasterda).
2. Producer darajasida: **`acks = all`** (yoki `-1`).

Bu nimani anglatadi?
Producer `acks=all` bilan xabar yuborganda, Leader xabarni o'ziga yozadi va **ISR dagi barcha replikalar** uni yozib olguncha kutadi. Agar klasterda 3 ta brokerdan 1 tasi o'chsa, ISR da 2 ta qoladi (`>= min.insync.replicas=2`), tizim ishlashda davom etadi.
Agar 2 ta broker o'chib, ISR da faqat 1 ta (Leader) qolsa, u `min.insync.replicas=2` shartini bajara olmaydi va Producer ga `NotEnoughReplicasException` xatosini qaytaradi — ya'ni ma'lumot yo'qolishi xavfi bor paytda yozishni to'xtatib, ma'lumot xavfsizligini tanlaydi (CP xatti-harakat).

---

## 2.3. `unclean.leader.election.enable=false`

Agar barcha ISR replikalar o'chib qolsa (masalan, butun DC da elektr o'chsa) va faqat ISR dan ancha oldin chiqib ketgan (ma'lumotlari eskirgan) Follower birinchi bo'lib yonsa nima bo'ladi?
- Agar `unclean.leader.election.enable = true` bo'lsa, o'sha eskirgan Follower Leader bo'ladi. Natijada eski Leader dagi oxirgi xabarlar **abadiy yo'qoladi**.
- Agar `unclean.leader.election.enable = false` (Kafka 2.x+ da standart) bo'lsa, tizim ISR dagi replikalardan biri qaytib kelguncha kutadi. Availability biroz tushsa ham, **ma'lumot yo'qolmaydi**.

---

## 2.4. ZooKeeper dan KRaft ga o'tish

Eski Kafka versiyalarida (3.x gacha) klaster metadatasi (qaysi broker tirik, qaysi partitionning Leaderi kim, topic konfiguratsiyalari) tashqi **Apache ZooKeeper** klasterida saqlanar edi. Bu ikkita alohida taqsimlangan tizimni boshqarish, katta klasterlarda (100k+ partition) metadata yuklanishining sekinlashishi kabi muammolar tug'dirardi.

**KRaft (Kafka Raft Metadata Mode)** (Kafka 3.3+ da production-ready, Kafka 4.0 da yagona rejim):
- ZooKeeper butunlay olib tashlandi.
- Kafka ning o'zida **Controller Quorum** (Raft consensus algoritmi) ishlaydi.
- Barcha klaster metadatasi Kafka ning ichki `__cluster_metadata` topigida saqlanadi va Raft orqali replikatsiya qilinadi.
- Natija: partitionlar sonini millionlargacha oshirish mumkin, controller failover soniyalardan millisekundlarga tushdi, deployment esa ancha soddalashdi.

---

## Keyingi bo'lim
→ [Bo'lim 3: Producer Ichidan — Partitioner, Batching, Compression, `acks` va Idempotence](03-producer-internals.md) — Producer xabarni qanday yig'ib, siqib va kafolatlab yuborishini ko'ramiz.
