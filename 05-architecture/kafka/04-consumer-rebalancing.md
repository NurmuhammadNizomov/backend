# Bo'lim 4: Consumer Groups, Offsets, Heartbeats va Rebalancing

Kafka da ma'lumotni parallel o'qish va yuklamani taqsimlash **Consumer Group** mexanizmi orqali ishlaydi.

---

## 4.1. Partition-to-Consumer mapping

Bitta Consumer Group ichida har bir Partition **aynan bitta Consumer** ga biriktiriladi. Bitta Consumer bir nechta partitionni o'qishi mumkin, lekin bitta partitionni bir guruhdagi ikkita consumer parallel o'qiy olmaydi (tartib buzilmasligi uchun).

- Agar topicda **6 ta partition** va guruhda **3 ta consumer** bo'lsa -> har bir consumer 2 tadan partition o'qiydi.
- Agar topicda **6 ta partition** va guruhda **8 ta consumer** bo'lsa -> 6 ta consumer 1 tadan partition oladi, qolgan **2 ta consumer bekor turadi (idle)**!

Shuning uchun maksimal parallelizm darajasi har doim **partitionlar soni** bilan cheklanadi.

---

## 4.2. `__consumer_offsets`, Auto-Commit vs Manual Commit

Consumer qaysi xabargacha o'qiganini Kafka ning ichki **`__consumer_offsets`** topigiga yozib boradi (`commitOffset`).

### Auto-commit (`enable.auto.commit=true`) xavfi
Standart holatda har 5 soniyada (`auto.commit.interval.ms`) consumer oxirgi `poll()` qilgan offsetni avtomatik commit qiladi.
Agar consumer `poll()` bilan 100 ta xabar olib, hali 10-xabarni qayta ishlayotganda 5 soniya o'tib ketsa, barcha 100 ta offset commit bo'lib ketadi. Keyin pod o'chsa, qolgan 90 ta xabar **yo'qoladi (At-Most-Once)**.

### Manual Commit
Ishonchli tizimlarda `enable.auto.commit=false` qilib, xabarlar to'liq qayta ishlangandan keyingina `commitOffsets()` chaqiriladi.

---

## 4.3. Heartbeats va `max.poll.interval.ms` (Rebalance bo'roni!)

Consumer guruhida 2 ta alohida timer ishlaydi — ularni chalkashtirmaslik juda muhim:

1. **`session.timeout.ms`** (standart 45s) va **`heartbeat.interval.ms`** (standart 3s):
   - Fon oqimi (background thread) Group Coordinator ga har 3 soniyada "men tirikman" deb heartbeat yuboradi. Agar 45 soniya heartbeat bormasa, coordinator consumerni o'lgan deb topadi va rebalance boshlaydi.

2. **`max.poll.interval.ms`** (standart 5 daqiqa):
   - Bu `poll()` chaqiruvlari orasidagi maksimal vaqt. Consumer tirik bo'lib heartbeat yuborib tursa ham, agar bitta batchdagi xabarlarni qayta ishlash 5 daqiqadan ko'p cho'zilib ketsa (`poll()` ga qaytmasa), coordinator consumerni "qotib qolgan (livelock)" deb hisoblab, uni guruhdan haydaydi va **Rebalance** boshlaydi!

**Rebalance bo'roni (Rebalance Storm):** Agar bitta og'ir batch 6 daqiqa olsa, consumer chiqariladi -> partition boshqa consumerga o'tadi -> u ham 6 daqiqa o'ylaydi -> yana rebalance. Tizim birorta ham offsetni commit qila olmay aylanaveradi.
**Yechim:** `max.poll.records` ni kamaytirish (masalan, 500 dan 50 ga) yoki og'ir ishlarni alohida worker poolga topshirib, `pause()`/`resume()` ishlatish.

---

## 4.4. Eager vs CooperativeStickyAssignor

Consumer qo'shilganda yoki chiqqanda partitionlar qayta taqsimlanadi (Rebalance).

- **Eager Rebalance (Range / RoundRobin)**: "Stop-the-World". Rebalance boshlanganda **barcha** consumerlar o'z partitionlarini tashlaydi, butun guruhda o'qish bir necha soniyaga to'xtaydi, keyin hamma partitionlar noldan qayta bo'linadi.
- **CooperativeStickyAssignor (Incremental Cooperative Rebalancing)**:
  - Consumerlar barcha partitionlarini tashlamaydi! Faqat boshqa consumerga o'tishi kerak bo'lgan bir nechta partitiongina vaqtincha to'xtatiladi, qolgan partitionlar uzluksiz ishlashda davom etadi.
  - **Static Group Membership (`group.instance.id`)**: Agar pod restart bo'lib `session.timeout.ms` ichida qaytsa, umuman rebalance bo'lmaydi — u o'zining eski partitionlarini saqlab qoladi.

---

## Keyingi bo'lim
→ [Bo'lim 5: Delivery Semantics — At-Most-Once, At-Least-Once va Exactly-Once (EOS)](05-delivery-semantics.md) — Kafka da tranzaksiyalar va EOS qanday ishlashini ko'ramiz.
