# Bo'lim 6: Dead Letter Exchange (DLX), TTL va Exponential Backoff Retry

Xabarni qayta ishlashda vaqtinchalik xato yuz berganda (masalan, to'lov shlyuzi 503 qaytarsa), uni darhol qayta urinish befoyda va tashqi servisni yanada og'irlashtiradi. Xabarni ma'lum vaqtdan keyin (10 soniya, 1 daqiqa, 10 daqiqa) qayta urinish uchun RabbitMQ da **Dead Letter Exchange (DLX)** va **TTL (Time-To-Live)** mexanizmlari ishlatiladi.

---

## 6.1. Dead Letter Exchange (DLX) qachon ishga tushadi?

Oddiy exchange'dan farqi yo'q: DLX ham shunchaki oddiy Exchange (`direct`, `topic` yoki `fanout`). Uni "Dead Letter" qiladigan narsa queue'ga berilgan `x-dead-letter-exchange` argumentidir.

Queue'dagi xabar quyidagi **3 ta holatdan birida** avtomatik ravishda DLX ga yuboriladi (dead-lettered):
1. Consumer `basic.reject` yoki `basic.nack` ni `requeue: false` bilan chaqirsa (yoki Quorum Queue da `x-delivery-limit` tugasa).
2. Xabarning **TTL (yashash muddati)** tugasa.
3. Queue maksimal sig'imiga (`x-max-length` yoki `x-max-length-bytes`) yetib, `x-overflow` qoidasi `drop-head` bo'lsa (eng eski xabar DLX ga tushadi).

```typescript
// Asosiy queue xato bo'lgan xabarlarni 'dlx_exchange' ga yuboradi
await channel.assertExchange('dlx_exchange', 'direct', { durable: true });
await channel.assertQueue('orders_dlq', { durable: true });
await channel.bindQueue('orders_dlq', 'dlx_exchange', 'orders_failed');

await channel.assertQueue('orders_queue', {
  durable: true,
  arguments: {
    'x-dead-letter-exchange': 'dlx_exchange',
    'x-dead-letter-routing-key': 'orders_failed', // Ixtiyoriy, berilmasa asl routingKey saqlanadi
  },
});
```

---

## 6.2. Per-Queue TTL vs Per-Message TTL (Head-of-Line Blocking muammosi)

RabbitMQ da TTL ni ikki xil usulda berish mumkin:

### 1. Per-Queue TTL (`x-message-ttl`)
Queue'dagi **barcha** xabarlar uchun bir xil amal qilish muddati belgilanadi (masalan, 10 000 ms).
Bunda har bir xabarning muddati bir xil bo'lgani uchun queue boshidagi xabar doim birinchi bo'lib eskiradi.

### 2. Per-Message TTL (`expiration` property)
Har bir xabar yuborilayotganda alohida `expiration: '5000'` beriladi. Lekin bu yerda jiddiy **Head-of-Line Blocking** muammosi bor!

RabbitMQ xabarlarni o'chirishda faqat **queue'ning eng boshidagi (head)** xabarning TTL ini tekshiradi.
Tasavvur qiling:
- 1-xabar queue'ga `expiration: 60000` (60 soniya) bilan tushdi.
- Undan keyin 2-xabar `expiration: 1000` (1 soniya) bilan tushdi.
- 1 soniya o'tdi, lekin 2-xabar o'chmaydi va DLX ga o'tmaydi! Chunki u 1-xabarning orqasida turibdi. U faqat 60 soniyadan keyin, 1-xabar chiqib ketgandan keyingina tekshiriladi.

**Xulosa:** Har xil vaqtli retry uchun bitta queue'da `expiration` ishlatmang. Buning o'rniga har bir kechikish darajasi uchun alohida `x-message-ttl` li queue yarating.

---

## 6.3. Multi-Tier Retry Queues (Exponential Backoff)

Productionda eng ishonchli va plugin talab qilmaydigan usul bu **Multi-tier Retry Queues + Parking Lot (DLQ)** arxitekturasidir.

```text
[orders_queue] --(nack, requeue: false)--> [retry_10s (TTL: 10s, DLX: main)]
                                                  | (10s dan keyin qaytadi)
                                                  v
                                           [orders_queue]
```

Agar xabar 3 marta urinib ham ishlamasa, uni **Parking Lot (DLQ)** ga tashlash kerak. Qaysi bosqichda ekanini bilish uchun RabbitMQ xabar headeriga avtomatik qo'shadigan **`x-death`** massividan yoki custom `x-retry-count` headeridan foydalaniladi:

```typescript
const MAX_RETRIES = 3;
const RETRY_DELAYS = [
  { queue: 'orders.retry.10s', ttl: 10_000 },
  { queue: 'orders.retry.1m', ttl: 60_000 },
  { queue: 'orders.retry.10m', ttl: 600_000 },
];

async function setupRetryTopology(channel: amqp.Channel) {
  await channel.assertExchange('orders.main', 'direct', { durable: true });
  await channel.assertExchange('orders.dlx', 'direct', { durable: true });

  await channel.assertQueue('orders.work', { durable: true });
  await channel.bindQueue('orders.work', 'orders.main', 'process');

  // Parking lot (oxirgi manzil)
  await channel.assertQueue('orders.parking_lot', { durable: true });
  await channel.bindQueue('orders.parking_lot', 'orders.dlx', 'parking_lot');

  // Har bir retry bosqichi uchun alohida queue (Head-of-Line blocking yo'q)
  for (const tier of RETRY_DELAYS) {
    await channel.assertQueue(tier.queue, {
      durable: true,
      arguments: {
        'x-message-ttl': tier.ttl,
        'x-dead-letter-exchange': 'orders.main',
        'x-dead-letter-routing-key': 'process',
      },
    });
    await channel.bindQueue(tier.queue, 'orders.dlx', tier.queue);
  }
}

// Consumer ichida retry hisoblash
async function handleFailure(channel: amqp.Channel, msg: amqp.ConsumeMessage) {
  const headers = msg.properties.headers || {};
  const retryCount = Number(headers['x-retry-count'] || 0);

  if (retryCount >= MAX_RETRIES) {
    // Parking lot ga yuboramiz
    channel.publish('orders.dlx', 'parking_lot', msg.content, {
      persistent: true,
      headers: { ...headers, 'x-final-error-at': new Date().toISOString() },
    });
    channel.ack(msg);
    return;
  }

  const nextTier = RETRY_DELAYS[retryCount];
  channel.publish('orders.dlx', nextTier.queue, msg.content, {
    persistent: true,
    headers: { ...headers, 'x-retry-count': retryCount + 1 },
  });
  channel.ack(msg); // Asl xabarni ack qilamiz, chunki nusxasini retry queue ga yubordik
}
```

### `rabbitmq_delayed_message_exchange` plagini haqida
RabbitMQ uchun rasmiy bo'lmagan (community) `x-delayed-message` plagini ham bor. U xabarlarni Mnesia bazasida saqlab, `x-delay` vaqti kelganda jo'natadi. Lekin u **katta hajmdagi xabarlarda (100k+) RAM va Mnesia unumdorligini tushiradi** hamda Quorum Queues bilan yaxshi chiqishmaydi. Shuning uchun katta tizimlarda yuqoridagi Multi-tier Retry Queues afzal ko'riladi.

---

## Keyingi bo'lim
→ [Bo'lim 7: Clustering, Quorum Queues (Raft) vs Classic Mirrored Queues](07-clustering-quorum.md) — High Availability va ma'lumotlar xavfsizligini ko'ramiz.
