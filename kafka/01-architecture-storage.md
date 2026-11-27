# Bo'lim 1: Kafka Arxitekturasi: Topics, Partitions, Segments va Zero-Copy

Apache Kafka an'anaviy message brokerlardan farqli ravishda **Distributed Commit Log** (taqsimlangan append-only jurnal) sifatida qurilgan. Kafka xabarlarni consumer o'qigandan keyin o'chirib yubormaydi; ularni diskda ma'lum vaqt (retention) davomida saqlaydi va consumerlar o'zlari xohlagan pozitsiyadan (offsetdan) o'qishi mumkin.

---

## 1.1. Topic, Partition va Segment tuzilishi

Kafka da ma'lumotlar mantiqiy ravishda **Topic** larga bo'linadi. Har bir Topic esa jismoniy jihatdan bir yoki bir nechta **Partition** lardan iborat bo'ladi.

- **Partition**: Tartiblangan (ordered), o'zgarmas (immutable) xabarlar ketma-ketligi. Har bir yangi xabar partitionning eng oxiriga qo'shiladi (append-only) va unga ketma-ket o'sib boruvchi raqam — **Offset** (`0, 1, 2, ...`) beriladi.
- Tartib (ordering) faqat **bitta partition ichida** kafolatlanadi, butun topic bo'ylab emas.

### Diskdagi Segment fayllar
Bitta partition bitta ulkan fayl emas, balki ma'lum hajmdagi (`log.segment.bytes`, standart 1 GB) **Segment** fayllarga bo'linadi. Har bir segment 3 ta asosiy fayldan iborat:
1. `00000000000000000000.log` — haqiqiy xabarlar (records) saqlanadigan fayl (fayl nomi shu segmentdagi birinchi xabarning offseti).
2. `00000000000000000000.index` — offsetdan fayldagi bayt pozitsiyasiga (byte offset) o'tish uchun sparse indeks.
3. `00000000000000000000.timeindex` — timestamp bo'yicha offset topish indeksi.

Segmentlarga bo'lish eski ma'lumotlarni tozalashni juda tezlashtiradi: retention tugaganda Kafka fayl ichidan qator o'chirmaydi, shunchaki eski `.log` va `.index` fayllarni diskdan `unlink` qilib tashlaydi.

---

## 1.2. Kafka nega juda tez? (Sequential I/O, Page Cache, Zero-Copy)

Ko'pchilik "Kafka diskka yozsa, nega xotiradagi bazalardan ham tez ishlaydi?" deb hayron bo'ladi. Buning 3 ta sababi bor:

### 1. Sequential Disk I/O
Random disk I/O da disk boshchasi (yoki SSD controller) har xil joylarga sakrab sekin ishlaydi. Kafka esa faqat fayl oxiriga ketma-ket (**append-only**) yozadi. Zamonaviy disklar va RAID/NVMe larda sequential write tezligi xotira tezligiga yaqinlashadi.

### 2. OS Page Cache (JVM Heap o'rniga)
Kafka xabarlarni o'zining JVM Heap xotirasida keshlamaydi (bu og'ir Garbage Collection pauzalariga olib kelardi). Buning o'rniga u operatsion tizimning **OS Page Cache** idan foydalanadi:
- Producer yozgan xabar avval OS Page Cache ga tushadi va OS uni fonda diskka flush qiladi.
- Consumer yangi xabarlarni o'qiyotganda (real-time tailing), ma'lumotlar diskdan emas, to'g'ridan-to'g'ri OS Page Cache dan (RAM dan) olinadi.
- Broker restart bo'lsa ham, OS Page Cache saqlanib qoladi (JVM o'chsa ham OS keshni o'chirmaydi).

### 3. Zero-Copy (`sendfile()` syscall)
Oddiy ilovada diskdagi faylni tarmoqqa uzatish uchun ma'lumot 4 marta nusxalanadi va 4 marta context switch bo'ladi:
`Disk -> OS Kernel Buffer -> Application (JVM) Buffer -> Socket Buffer -> NIC (Tarmoq kartasi)`.

Kafka esa Linux ning `sendfile()` tizim chaqiruvidan (Zero-Copy) foydalanadi. Ma'lumot ilova xotirasiga (JVM ga) umuman kirmasdan, to'g'ridan-to'g'ri **OS Page Cache dan tarmoq kartasi (NIC) buferiga** uzatiladi. CPU va xotira sarfi minimal bo'ladi.

*(Eslatma: Agar TLS/SSL yoqilgan bo'lsa, shifrlash uchun ma'lumot user-space ga o'tishi kerak bo'lgani uchun Zero-Copy ishlamaydi; zamonaviy Linux larda `kTLS` bu muammoni qisman yumshatadi).*

---

## 1.3. Log Retention vs Log Compaction

Kafka topicda ma'lumotlarni tozalashning ikki xil siyosati (`cleanup.policy`) bor:

1. **`delete` (standart)**:
   - `retention.ms` (standart 7 kun) yoki `retention.bytes` dan oshgan eski segmentlar butunlay o'chiriladi. Eventlar oqimi, loglar uchun ishlatiladi.

2. **`compact` (Log Compaction)**:
   - Vaqt bo'yicha o'chirmaydi, balki har bir **Message Key** bo'yicha **faqat eng oxirgi qiymatni** saqlab qoladi.
   - Masalan, `user_id: 42` ning manzili 10 marta o'zgargan bo'lsa, compaction ishlagandan keyin diskda faqat 10-chi (eng oxirgi) qiymati qoladi.
   - Agar biror keyni butunlay o'chirish kerak bo'lsa, `key: 42, value: null` (**Tombstone** xabar) yuboriladi. Compactor buni ko'rib, `delete.retention.ms` (standart 24 soat) dan keyin bu keyni butunlay o'chiradi.
   - `__consumer_offsets` topigi va CDC/KTable snapshotlari aynan `compact` rejimida ishlaydi.

---

## Keyingi bo'lim
→ [Bo'lim 2: Brokers, KRaft (ZooKeeper'siz) va Replication (Leader, Follower, ISR)](02-replication-kraft.md) — Klaster ichida ma'lumotlar qanday nusxalanishi va saqlanishini ko'ramiz.
