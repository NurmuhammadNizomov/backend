# Bo'lim 7: Clustering, Quorum Queues (Raft) vs Classic Mirrored Queues

Bitta RabbitMQ serveri o'chsa, tizim to'xtab qolmasligi uchun bir nechta RabbitMQ nodelaridan **Cluster** (odatda 3 yoki 5 ta toq sonli node) tuziladi. Lekin RabbitMQ klasterida hamma narsa ham avtomatik replikatsiya qilinavermaydi.

---

## 7.1. RabbitMQ Cluster qanday ishlaydi?

Oddiy RabbitMQ klasterida barcha nodelar quyidagi **metadata** larni o'zaro sinxronlashtiradi:
- Virtual hosts (`vhost`)
- Exchange va Bindinglar
- Queue ta'riflari (nomi, parametrlari)
- Foydalanuvchilar va ruxsatlar

Lekin **Queue ichidagi xabarlar (queue data)** standart holatda faqat shu queue yaratilgan **bitta node** da saqlanadi! Boshqa nodelar xabar kelganda uni egasi bo'lgan nodega tarmoq orqali uzatib beradi (forwarding). Agar o'sha node o'chsa, queue va uning ichidagi xabarlar node qayta yonguncha ishlamay qoladi.

Shuning uchun xabarlarni bir nechta nodelarda saqlash (replication) kerak bo'ladi.

---

## 7.2. Classic Mirrored Queues (Eskirgan) vs Quorum Queues (Raft)

Eski RabbitMQ versiyalarida (3.x) HA uchun **Classic Mirrored Queues (`ha-mode: all`)** ishlatilardi. RabbitMQ 4.0 da bu mexanizm butunlay olib tashlandi (removed). Sabablari:
- Split-brain (tarmoq uzilib, klaster 2 ga bo'linib qolishi) holatida ma'lumot yo'qolishi yoki ikkita mustaqil master paydo bo'lishi mumkin edi.
- Yangi node klasterga qaytganda barcha xabarlarni bloklab sinxronlashtirish (blocking sync) tizimni qotirib qo'yardi.

### Quorum Queues (`x-queue-type: quorum`)
RabbitMQ 3.8 dan boshlab **Raft consensus** algoritmiga asoslangan **Quorum Queues** joriy qilindi. Hozirgi kunda productionda HA uchun yagona to'g'ri tanlov shu.

Qanday ishlaydi?
- 3 ta node'li klasterda bitta **Leader** va ikkita **Follower** bo'ladi.
- Har bir xabar Leader ga keladi, u xabarni Followerlarga yuboradi.
- Kamida **ko'pchilik (quorum = `N/2 + 1`, masalan 3 tadan 2 tasi)** xabarni diskka `fsync` qilib yozgandan keyingina Producer ga `confirm ack` qaytariladi.
- Agar Leader node o'chsa, qolgan ikkita Follower Raft orqali millisekundlar ichida yangi Leader saylaydi.
- Split-brain yuz berganda (masalan, 1 ta node ajralib qolsa), ozchilikdagi (minority) qism yozish va o'qishni to'xtatadi — ma'lumot buzilishi (data divergence) mutlaqo ro'y bermaydi.

```typescript
await channel.assertQueue('critical_payments', {
  durable: true, // Quorum queue har doim durable bo'lishi shart
  arguments: {
    'x-queue-type': 'quorum',
    'x-delivery-limit': 5, // Poison pill himoyasi!
    'x-dead-letter-exchange': 'payments.dlx',
  },
});
```

### `x-delivery-limit`: Quorum Queues ning o'rnatilgan Poison Pill himoyasi
Classic queue'larda xabar necha marta `requeue: true` bo'lganini broker hisoblamas edi (faqat `redelivered: true/false` boolean bor edi). Quorum Queue esa har bir qayta urinishni `x-delivery-count` headerida sanab boradi.
Agar `x-delivery-limit: 5` qo'yilsa, xabar 5 marta `nack(requeue: true)` bo'lgandan keyin 6-safar avtomatik ravishda DLX ga yuboriladi (yoki DLX bo'lmasa o'chiriladi).

### Quorum Queues cheklovlari
- Har doim `durable: true` bo'ladi (non-durable bo'la olmaydi).
- `exclusive: true` va `autoDelete: true` bo'la olmaydi.
- `channel.prefetch(N, true)` (`global: true` QoS) qo'llab-quvvatlanmaydi.
- Raft tufayli Classic queue'ga nisbatan biroz ko'proq CPU va disk I/O ishlatadi (chunki har bir xabar tarmoq orqali ko'pchilikka yoziladi).

---

## 7.3. RabbitMQ Streams (`x-queue-type: stream`)

RabbitMQ 3.9 dan boshlab Apache Kafka ga o'xshash **Streams** turi qo'shildi.
Oddiy queue'da xabar `ack` qilingandan keyin o'chib ketadi (destructive read). Stream esa **append-only log** bo'lib:
- Xabar o'qilgandan keyin o'chmaydi, retention (vaqt yoki hajm) tugaguncha turadi.
- Bir nechta consumer guruhlari bitta streamni o'z offsetidan boshlab mustaqil o'qishi mumkin (time-travel / replay).
- Zero-copy va batching orqali sekundiga millionlab xabarni o'tkaza oladi.

Agar sizga replay, fan-out + katta throughput kerak bo'lsa, RabbitMQ ni almashtirmasdan ham `x-queue-type: stream` dan foydalanish mumkin.

---

## Keyingi bo'lim
→ [Bo'lim 8: Idempotency, Transactional Outbox Pattern va RPC over RabbitMQ](08-senior-patterns.md) — Taqsimlangan tizimlardagi eng muhim patternlarni ko'ramiz.
