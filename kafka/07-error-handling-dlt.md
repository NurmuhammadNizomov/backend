# Bo'lim 7: Dead Letter Topics (DLT), Error Handling va Retry Strategies

RabbitMQ dan farqli o'laroq, Kafka da o'rnatilgan Dead Letter Exchange (`x-dead-letter-exchange`) yoki per-message `nack` mexanizmi **yo'q**. Partition bu oddiy append-only log, shuning uchun bitta xabarni tashlab keyingisiga o'tish yoki orqaga qaytarishni ilova kodining o'zi hal qilishi kerak.

---

## 7.1. Poison Pill muammosi: Partitionni bloklab qo'ymaslik

Agar consumer bitta buzilgan xabarni (`Poison Pill`) o'qiganda xatoga uchrab, offsetni commit qilmasa va crash bo'lsa:
- Consumer qayta yonadi va yana o'sha offsetdan o'qiydi -> yana crash.
- Bitta buzilgan xabar butun partitiondagi undan keyin kelgan minglab sog'lom xabarlarni bloklab qo'yadi.
- Agar consumer xabarni qayta ishlash uchun o'sha joyda `sleep(10000)` qilib retry qilsa, yana ikkita muammo chiqadi:
  1. Partitiondagi qolgan barcha xabarlar kutib qoladi (**Head-of-Line Blocking**).
  2. Agar kutish `max.poll.interval.ms` (5 daqiqa) dan oshsa, Group Coordinator consumerni guruhdan haydaydi va **Rebalance** boshlanadi.

---

## 7.2. Non-blocking Retry Topics (`retry-5s`, `retry-1m`, `dlt`)

Kafka da eng to'g'ri yondashuv **Non-blocking Retry Topics** arxitekturasidir (Uber va Confluent tavsiya etgan pattern):

```text
[orders] --> [Main Consumer]
                 | (xato bo'lsa, offset commit qilinadi!)
                 v
           [orders.retry.5s] --> [Retry Consumer (5s kutib ishlaydi)]
                                       | (yana xato bo'lsa)
                                       v
                                 [orders.retry.1m] --> [Retry Consumer]
                                                             | (oxirgi urinish ham xato)
                                                             v
                                                       [orders.dlt]
```

**Qanday ishlaydi?**
1. Asosiy consumer xabarda xato ko'rsa, uning **offsetini commit qiladi** (shunda asosiy partition bloklanmaydi!) va xabarni `orders.retry.5s` topigiga yuboradi.
2. `orders.retry.5s` ni o'quvchi alohida consumer xabarning `timestamp` ini tekshiradi. Agar xabar kelganiga hali 5 soniya to'lmagan bo'lsa, consumer **o'sha partitionni `pause()` qiladi**, qolgan vaqt o'tgach `resume()` qiladi va xabarni qayta urinib ko'radi.
   - *Nega `sleep()` emas, `pause()`?* Chunki `pause()` qilinganda consumer `poll()` ni chaqirishda davom etadi (shuning uchun `max.poll.interval.ms` buzilmaydi va rebalance bo'lmaydi!), lekin brokerdan yangi xabar olmaydi.
3. Agar barcha retry bosqichlari muvaffaqiyatsiz tugasa, xabar **`orders.dlt` (Dead Letter Topic)** ga yuboriladi — unga asl `topic`, `partition`, `offset`, `exception_message` va `stacktrace` header sifatida qo'shiladi.

### Tartib (Ordering) muhim bo'lsa-chi?
Non-blocking retry ning bitta kamchiligi bor: xabar `retry` topigiga o'tganda, o'sha `key` bo'yicha keyingi yangi xabarlar asosiy topicda undan oldin o'tib ketishi mumkin (tartib buziladi).
Agar sizga **qat'iy tartib** kerak bo'lsa:
- Yoki retry topigiga o'tkazmasdan, partitionni `pause()` qilib o'sha joyda retry qilasiz (lekin boshqa keylar ham kutadi).
- Yoki xabarga `version`/`sequence` raqami qo'yib, consumerda eski versiyani tashlab yuborasiz.

---

## Keyingi bo'lim
→ [Bo'lim 8: Kafka Connect (CDC / Debezium) va Kafka Streams Asoslari](08-connect-streams.md) — Ma'lumotlar bazasidan o'zgarishlarni olish va stream processingni ko'ramiz.
