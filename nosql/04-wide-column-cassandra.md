# Bo'lim 4: Apache Cassandra: LSM-Tree, Consistent Hashing va Quorum

Apache Cassandra — yuqori write throughput, chiziqli gorizontal scaling (linear scalability) va bitta ham Single Point of Failure (SPOF) yo'q Masterless Wide-Column bazasi.

---

## 1. Masterless Peer-to-Peer Arxitektura va Consistent Hashing

PostgreSQL yoki MongoDB dan farqli o'laroq, Cassandra da "Master" va "Replica" node'lar yo'q. Barcha node'lar teng huquqli (**Peer-to-Peer**). Mijoz istalgan node'ga ulanishi mumkin — o'sha node vaqtincha **Coordinator** vazifasini bajarib, so'rovni kerakli node'larga yo'naltiradi.

### Token Ring (Consistent Hashing)
Cluster dagi barcha node'lar mantiqiy halqa (**Token Ring**, `-2^63` dan `2^63 - 1` gacha) bo'ylab joylashtiriladi.
Har bir qatorning **Partition Key** qiymati `Murmur3Partitioner` orqali hash qilinadi va o'sha token joylashgan node'ga (hamda keyingi `RF - 1` ta node'ga, bu yerda `RF` = Replication Factor) yoziladi.

---

## 2. LSM-Tree Write Path (Nega Cassandra Write Juda Tez?)

B-Tree da ma'lumotni diskdagi tasodifiy joyga (random I/O) yozish kerak bo'ladi. Cassandra esa **LSM-Tree (Log-Structured Merge-Tree)** ishlatadi va barcha yozishlarni **sequential I/O** ga aylantiradi:

1. **CommitLog**: Yozish kelganda avval diskdagi CommitLog faylining oxiriga ketma-ket (append-only) yoziladi (crash recovery uchun).
2. **Memtable**: Shu zahoti xotiradagi tartiblangan strukturaga (Memtable) yoziladi va mijozga `OK` qaytariladi.
3. **SSTable (Sorted String Table)**: Memtable to'lganda diskka immutable (o'zgarmas) fayl sifatida flush qilinadi.
4. **Compaction**: Vaqt o'tishi bilan ko'payib ketgan SSTable fayllar fon rejimida birlashtiriladi (merge), eski va o'chirilgan yozuvlar tozalanadi.

O'qish (Read) paytida esa node ham Memtable'ni, ham bir nechta SSTable'ni tekshirishi kerak bo'ladi (Bloom Filter qaysi SSTable'da kalit yo'qligini tez aniqlab beradi). Shuning uchun Cassandra da **write o'qishdan tezroq**.

---

## 3. Tunable Consistency va `R + W > N`

Cassandra **PACELC** teoremasiga ko'ra **PA/EL** tizim (tarmoq uzilganda Availability'ni, normal holatda Latency'ni tanlaydi), lekin har bir so'rov uchun Consistency darajasini o'zgartirish mumkin:

- `N` (Replication Factor): Ma'lumot nechta node'da saqlanishi (odatda `3`).
- `W` (Write Consistency): Yozish muvaffaqiyatli bo'lishi uchun nechta replica javob berishi kerak.
- `R` (Read Consistency): O'qish paytida nechta replica'dan so'ralishi kerak.

### Qat'iy izchillik formulasi: `R + W > N`
Agar `N = 3` bo'lsa:
- `W = QUORUM` (2 ta node), `R = QUORUM` (2 ta node): `2 + 2 > 3` — Strong Consistency (o'qish doim eng oxirgi yozilgan qiymatni ko'radi, chunki kamida 1 ta node kesishadi).
- `W = ONE`, `R = ONE`: Juda tez va yuqori availability, lekin stale data o'qish ehtimoli bor.
- `LOCAL_QUORUM`: Multi-datacenter tizimlarda faqat mahalliy datacenter ichidagi quorum'ni kutadi (WAN latency'ni yo'qotadi).

---

## 4. Tombstones va Anti-Patterns

Cassandra da `DELETE` bajarilganda ma'lumot diskdan darhol o'chirilmaydi (chunki SSTable immutable!). Buning o'rniga **Tombstone** (qabr toshi — o'chirilganlik belgisi va timestamp) yoziladi. Tombstone faqat `gc_grace_seconds` (default 10 kun) o'tgandan keyin Compaction paytida haqiqatan o'chiriladi.

**Production pitfall (Queue Anti-pattern):** Agar Cassandra jadvalidan navbat (queue) sifatida foydalansangiz (tinimsiz `INSERT` va `DELETE`), jadvalda millionlab Tombstone yig'ilib qoladi. Keyingi `SELECT` so'rovi barcha Tombstone'larni o'qib chiqishga majbur bo'ladi va `TombstoneOverwhelmingException` bilan qulaydi. Navbat uchun Kafka yoki RabbitMQ ishlatish kerak.

---

Keyingi bo'lim: [Bo'lim 5: SQL vs NoSQL — Trade-offs, CAP/PACELC va Polyglot Persistence](05-sql-vs-nosql.md)
