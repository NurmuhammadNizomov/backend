# Bo'lim 3: Queues, Durability, Persistence va Lazy Queues

RabbitMQ da xabar yo'qolmasligi haqida gap ketganda ko'pchilik `durable: true` va `persistent: true` ni adashtirib yuboradi. Ikkalasi bir xil narsa emas: biri queue metadatasiga, ikkinchisi esa xabarning o'ziga tegishli.

---

## 3.1. `durable: true` vs `persistent: true` (`deliveryMode: 2`)

Agar RabbitMQ serveri o'chib yonsa (restart yoki crash), xotiradagi hamma narsa o'chadi. Xabar saqlanib qolishi uchun **ikkala shart** bir vaqtda bajarilishi shart:

1. **Queue durable bo'lishi kerak (`durable: true`)**: Queue'ning ta'rifi (nomi, argumentlari, bindinglari) diskdagi metadata bazasiga yoziladi. Agar queue `durable: false` bo'lsa, broker restart bo'lganda queue o'chib ketadi — ichidagi xabarlar persistent bo'lsa ham saqlanmaydi.
2. **Xabar persistent bo'lishi kerak (`persistent: true` yoki `deliveryMode: 2`)**: Xabar queue'ga tushganda diskka yoziladi. Agar xabar `deliveryMode: 1` (transient) bo'lsa, queue durable bo'lsa ham restartdan keyin xabar yo'qoladi.

```typescript
// 1. Queue durable qilib yaratiladi
await channel.assertQueue('payment_tasks', {
  durable: true,
});

// 2. Xabar persistent qilib yuboriladi
channel.publish(
  'payments_exchange',
  'payment.process',
  Buffer.from(JSON.stringify({ orderId: 1042, amount: 50000 })),
  {
    persistent: true, // AMQP da deliveryMode: 2 ga teng
    contentType: 'application/json',
  }
);
```

> Muhim eslatma: `persistent: true` qo'yish xabar o'sha millisekundda `fsync` bilan diskka yozildi degani emas. Classic queue'larda RabbitMQ disk yozishni bir necha yuz millisekundga batch qiladi. Haqiqiy kafolat uchun **Publisher Confirms** (Bo'lim 4) va **Quorum Queues** (Bo'lim 7) kerak bo'ladi.

---

## 3.2. Queue turlari va xotira boshqaruvi (Paging & Lazy Queues)

Classic queue'lar an'anaviy ravishda xabarlarni iloji boricha RAM da saqlashga harakat qiladi (tez o'qib berish uchun). Agar queue'da xabarlar to'planib qolsa (consumer sekin ishlasa yoki to'xtab qolsa), RAM to'la boshlaydi.

### Memory Paging (Page Out)
RabbitMQ xotirasi belgilangan chegaraga (`vm_memory_high_watermark`, odatda RAM ning 40%) yaqinlashganda, Classic queue'lar eski xabarlarni RAM dan diskka ko'chiradi (**paging out**).
Muammo shundaki, millionlab xabarni bir vaqtda diskka ko'chirish paytida brokerda CPU va Disk I/O keskin sakraydi va tizim sekinlashib qoladi.

### Lazy Queues (`x-queue-mode: lazy`)
Agar queue'da millionlab xabar to'planishi ehtimoli bo'lsa (masalan, batch import, kechasi ishlaydigan hisobotlar), **Lazy Queue** ishlatiladi.
- Lazy Queue xabarni olgan zahoti to'g'ridan-to'g'ri diskka yozadi va RAM da faqat kichik indeks/kesh saqlaydi.
- RAM sarfi minimal va bashorat qilinadigan (predictable) bo'ladi.
- Kamchiligi: har bir xabar diskdan o'qilishi kerakligi uchun latency biroz yuqoriroq bo'ladi.

```typescript
await channel.assertQueue('bulk_notifications', {
  durable: true,
  arguments: {
    'x-queue-mode': 'lazy',
  },
});
```

> Eslatma: RabbitMQ 3.12+ versiyalaridan boshlab Classic Queue'lar (CQv2) allaqachon Lazy rejimga yaqin arxitekturaga o'tgan (xabarlarni RAM da ushlab turmaydi, faqat kichik bufer ishlatadi). Quorum Queue'lar esa RabbitMQ 3.10+ da o'zining memory limitiga ega va diskdan samarali foydalanadi.

---

## 3.3. Queue'ning boshqa muhim xususiyatlari

- **`exclusive: true`**: Queue faqat uni yaratgan connectionga tegishli bo'ladi. Connection yopilishi bilan queue avtomatik o'chadi. Odatda RPC javob queue'lari (reply-to) uchun ishlatiladi.
- **`autoDelete: true`**: Oxirgi consumer uzilganda queue o'chib ketadi.
- **`x-max-length` / `x-max-length-bytes`**: Queue sig'imini cheklash. Limit to'lganda standart holatda eng eski xabar (`drop-head`) o'chiriladi yoki yangisi rad etiladi (`reject-publish`).
- **`x-queue-type`**: `'classic'` (standart), `'quorum'` (Raft asosidagi HA queue), yoki `'stream'` (append-only log).

```typescript
// Sig'imi 10 000 ta xabar bilan cheklangan queue
await channel.assertQueue('telemetry_events', {
  durable: true,
  arguments: {
    'x-max-length': 10000,
    'x-overflow': 'drop-head', // To'lganda eng eskisini o'chiradi
  },
});
```

---

## Keyingi bo'lim
→ [Bo'lim 4: Publisher Confirms, Mandatory Flag va Returns](04-publisher-reliability.md) — Producer yuborgan xabar brokerga haqiqatan yetib borganini qanday tasdiqlashni ko'ramiz.
