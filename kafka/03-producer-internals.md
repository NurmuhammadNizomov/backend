# Bo'lim 3: Producer Ichidan: Partitioner, Batching, Compression, `acks` va Idempotence

Kafka Producer tarmoqqa to'g'ridan-to'g'ri xabar yuborib qo'ymaydi. Uning ichida xotira buferi (`RecordAccumulator`), batch yig'uvchi, siquvchi va qayta yuboruvchi (retry) mexanizmlar ishlaydi.

---

## 3.1. Partitioner: Xabar qaysi Partitionga tushadi?

Producer `send(topic, key, value)` chaqirganda xabar qaysi partitionga tushishi `key` ga bog'liq:

1. **Key berilgan bo'lsa (`key !== null`)**:
   - Kafka kalitni **Murmur2** hash algoritmidan o'tkazib, `hash(key) % numPartitions` formulasi bilan partitionni tanlaydi.
   - Bir xil `key` ga ega barcha xabarlar (masalan, `user_id = 55`) **har doim bir xil partitionga** tushadi, demak ularning tartibi saqlanadi.
   - *Eslatma:* Agar topicga yangi partition qo'shilsa, `numPartitions` o'zgargani uchun eski kalitlar boshqa partitionlarga tusha boshlaydi!

2. **Key berilmagan bo'lsa (`key === null`)**:
   - Eski Kafka da Round-Robin ishlatilardi (har bir xabar har xil partitionga). Bu batching samaradorligini pasaytirardi.
   - Yangi Kafka da **Sticky Partitioner** ishlatiladi: Producer bitta batch to'lguncha (yoki `linger.ms` tugaguncha) hamma xabarlarni bitta partitionga yig'ib jo'natadi, keyingi batchda esa boshqa partitionga o'tadi. Bu tarmoq so'rovlarini kamaytirib, tezlikni oshiradi.

---

## 3.2. Batching va Compression (`batch.size`, `linger.ms`, `compression.type`)

Kafka ning yuqori tezligi xabarlarni donalab emas, **batch** qilib yuborishga asoslangan:

- **`batch.size`** (standart 16 KB): Bitta partition uchun yig'iladigan batchning maksimal hajmi. Batch to'lsa, darhol yuboriladi.
- **`linger.ms`** (standart 0 ms): Batch to'lmasa ham, jo'natishdan oldin qo'shimcha xabarlar kelishini necha millisekund kutish kerak.
  - Agar `linger.ms = 10..20` qo'yilsa, Producer 10 ms kutib ko'proq xabarlarni bitta batchga yig'adi. Throughput keskin oshadi, compression yaxshilanadi (chunki katta batch yaxshiroq siqiladi).
- **`compression.type`**: `none`, `gzip`, `snappy`, `lz4`, `zstd`.
  - Productionda eng yaxshi balans **`lz4`** (juda tez) yoki **`zstd`** (eng yaxshi siqish nisbati, yaxshi tezlik). `gzip` CPU ni ko'p yeydi.
  - Muhimi: Producer batchni siqadi, Broker uni siqilgan holda diskka yozadi (ochib o'tirmaydi), Consumer esa olgandan keyin ochadi.

---

## 3.3. `acks=0`, `acks=1`, `acks=all`

Producer xabar yuborganda brokerga qanday tasdiq talab qiladi?

| Qiymat | Qanday ishlaydi? | Tezlik | Ma'lumot yo'qolish xavfi |
| :--- | :--- | :--- | :--- |
| **`acks=0`** | Producer jo'natadi va javob kutmaydi | Eng tez | Yuqori (tarmoqda yoki brokerda yo'qolsa bilmaydi) |
| **`acks=1`** | Faqat **Leader** o'z logiga yozsa ack qaytaradi | O'rtacha | O'rtacha (Leader Follower ga nusxalamay turib o'chsa, xabar yo'qoladi) |
| **`acks=all`** (`-1`) | Leader va **barcha ISR** replikalar yozgandan keyin ack qaytaradi | Sekinroq | Nol (agar `min.insync.replicas >= 2` va `unclean.leader.election=false` bo'lsa) |

---

## 3.4. `enable.idempotence=true` (PID + Sequence Number)

Tarmoq uzilishi sababli Producer `acks` ni ololmasa, xabarni qayta yuboradi (`retries`). Lekin aslida Leader xabarni yozib bo'lgan, faqat ack javobi tarmoqda yo'qolgan bo'lishi mumkin. Natijada partitionda **dublikat xabar** paydo bo'ladi va tartib buzilishi mumkin.

Buni hal qilish uchun **Idempotent Producer (`enable.idempotence=true`, Kafka 3.0+ da standart)** ishlatiladi:
1. Producer ishga tushganda brokerdan unikal **PID (Producer ID)** oladi.
2. Har bir partitionga yuborilayotgan xabarga ketma-ket **Sequence Number** (`0, 1, 2, ...`) biriktiriladi.
3. Broker har bir `(PID, Partition)` uchun oxirgi Sequence Number ni xotirada saqlaydi.
4. Agar Producer bir xil `(PID, Seq=5)` ni qayta yuborsa, broker "bu menda bor" deb diskka ikkinchi marta yozmaydi va shunchaki `ack` qaytaradi.

*(Eslatma: Idempotent Producer faqat bitta Producer sessiyasi ichidagi tarmoq retry dublikatlarini oldini oladi. Agar Producer ilovasi qayta ishga tushsa, u yangi PID oladi).*

---

## Keyingi bo'lim
→ [Bo'lim 4: Consumer Groups, Offsets, Heartbeats va Rebalancing](04-consumer-rebalancing.md) — Consumerlar partitionlarni qanday bo'lishib olishi va Rebalance bo'ronidan qochishni ko'ramiz.
