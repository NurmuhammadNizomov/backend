# Kafka Interview: Commit Log, Zero-Copy, ISR & KRaft

---

### 1. `[Junior+]` Kafka diskka yozsa ham nega juda tez ishlaydi?

**Javob:**
Buning 3 ta asosiy texnik sababi bor:
1. **Sequential Disk I/O**: Kafka faylning o'rtasidan qidirib yozmaydi, faqat segment faylning oxiriga ketma-ket (`append-only`) yozadi. Sequential yozish zamonaviy disklarda random yozishdan yuzlab barobar tez.
2. **OS Page Cache**: Kafka ma'lumotlarni JVM Heap xotirasida emas, operatsion tizimning Page Cache ida keshlaydi. Bu JVM Garbage Collection pauzalarini yo'q qiladi va real-time consumerlar ma'lumotni to'g'ridan-to'g'ri RAM dan oladi.
3. **Zero-Copy (`sendfile()`)**: Consumer ma'lumot o'qiganda Kafka Linux ning `sendfile()` tizim chaqiruvidan foydalanadi — baytlar OS Page Cache dan JVM xotirasiga ko'chirilmasdan to'g'ridan-to'g'ri tarmoq kartasi (NIC) buferiga uzatiladi.

---

### 2. `[Middle]` Log Compaction (`cleanup.policy=compact`) oddiy `delete` siyosatidan nimasi bilan farq qiladi? Tombstone nima?

**Javob:**
- `delete` siyosatida ma'lumotlar vaqt (`retention.ms`) yoki hajm (`retention.bytes`) tugagach butun segment bo'yicha o'chiriladi.
- `compact` siyosatida esa vaqt bo'yicha o'chirilmaydi; Kafka fonda har bir **Message Key** uchun **faqat eng oxirgi qiymatni** saqlab qolib, eski qiymatlarni tozalaydi.

**Tombstone** — bu `key` bor, lekin `value` si `null` bo'lgan xabar. Compactor bu keyni bazadan o'chirish kerakligini tushunadi va `delete.retention.ms` (standart 24 soat) o'tgach uni butunlay o'chirib tashlaydi.

---

### 3. `[Middle+]` ISR (In-Sync Replicas) va High Watermark (HW) nima? Ma'lumot yo'qolmasligi uchun qanday konfiguratsiya qilinadi?

**Javob:**
- **ISR**: Leader bilan sinxron ishlayotgan (`replica.lag.time.max.ms` dan ortda qolmagan) replikalar ro'yxati.
- **High Watermark (HW)**: Barcha ISR a'zolari tomonidan muvaffaqiyatli nusxalab olingan eng oxirgi offset. Consumer faqat HW gacha bo'lgan xabarlarni o'qiy oladi, shuning uchun Leader o'chsa ham tasdiqlanmagan xabarni o'qib qo'ymaydi.

**Zero Data Loss formulasi** (3 ta replikali klasterda):
- Producer: `acks = all`
- Topic/Broker: `min.insync.replicas = 2`
- Broker: `unclean.leader.election.enable = false` (ISR da bo'lmagan eskirgan follower Leader bo'lishini taqiqlaydi).

---

### 4. `[Middle+]` Kafka da ZooKeeper nega olib tashlandi va KRaft nima berdi?

**Javob:**
Avval ZooKeeper klaster metadatasi (brokerlar ro'yxati, partition leaderlari, topiclar) ni saqlardi. Bu ikkita alohida tizimni boshqarish qiyinligi, metadata sinxronizatsiyasi sekinligi va katta klasterlarda partitionlar soni oshganda (100k+) failoverning daqiqalarga cho'zilishiga olib kelardi.

**KRaft (Kafka Raft)** da esa metadata Kafka ning o'zidagi Controller Quorum ichida (`__cluster_metadata` topigida) Raft consensus orqali saqlanadi. Natijada ZooKeeper ga ehtiyoj qolmadi, controller failover millisekundlarga tushdi va millionlab partitionlarni qo'llab-quvvatlash mumkin bo'ldi.
