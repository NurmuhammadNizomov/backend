# Bo'lim 8: Asynchronous & Event-Driven Tizimlarni Testlash (Kafka/RabbitMQ)

[← Oldingi bo'lim: E2E Testing](07-e2e-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Contract Testing →](09-contract-testing.md)

Sinxron HTTP API'da siz so'rov yuborasiz va javob kelishi bilan `expect` qilasiz. Event-driven tizimlarda esa producer xabarni brokerga tashlaydi va javobni darhol olmaydi. Consumer esa uni 50ms dan keyin yoki 800ms dan keyin qayta ishlaydi.

---

## 1. `sleep(1000)` Anti-Patterni va `eventually` Helperi

Eng ko'p uchraydigan xato: `await new Promise(r => setTimeout(r, 1000))` yozib kutish.
- Agar CI sekin ishlasa va consumer 1100ms da tugatsa, test flaky bo'lib yiqiladi.
- Agar consumer 30ms da tugatsa, har bir test behuda 970ms vaqt yo'qotadi.

Buning o'rniga **polling/retry helper** (`eventually` yoki Vitest'ning `vi.waitFor`) ishlatiladi:

```ts
export async function eventually(
  assertion: () => Promise<void> | void,
  options: { timeoutMs?: number; intervalMs?: number } = {}
): Promise<void> {
  const { timeoutMs = 5000, intervalMs = 50 } = options;
  const deadline = Date.now() + timeoutMs;
  let lastError: unknown;

  while (Date.now() < deadline) {
    try {
      await assertion();
      return; // Muvaffaqiyatli o'tdi!
    } catch (err) {
      lastError = err;
      await new Promise((r) => setTimeout(r, intervalMs));
    }
  }

  throw lastError;
}
```

Testda qo'llanilishi:

```ts
await orderService.confirmPayment(orderId);

await eventually(async () => {
  const notification = await db.query.notifications.findFirst({
    where: eq(notifications.orderId, orderId),
  });
  expect(notification?.status).toBe('SENT');
});
```

---

## 2. Producer va Consumer'larni Testlash Strategiyasi

Event-driven servisni testlashni ikki qismga ajratish tavsiya etiladi:

1. **Logic (Unit/Integration) darajasida:** Consumer handler funksiyasini broker'siz, to'g'ridan-to'g'ri chaqirib tekshirish (`await handleOrderPaidEvent(payload)`). Bu juda tez va biznes mantiqning 90% holatlarini tekshiradi.
2. **Broker Integratsiya darajasida (Testcontainers Kafka/RabbitMQ):** Haqiqiy serializatsiya, topic/queue nomi, routing key, consumer group va ack/nack mexanizmlarini tekshirish uchun bir nechta test.

```ts
// Kafka Testcontainers misoli
const kafkaContainer = await new KafkaContainer('confluentinc/cp-kafka:7.6.0').start();
```

Broker bilan ishlaganda har bir test uchun **unikal topic yoki queue nomi** (`orders.paid.${randomUUID()}`) yaratish oldingi testlardan qolib ketgan xabarlar (poison pill messages) yangi testga aralashishini oldini oladi.

---

## 3. Idempotency va DLQ (Dead Letter Queue) Ssenariylarini Testlash

Event-driven tizimlarda xabar kamida bir marta (at-least-once) yetkaziladi, ya'ni dublikat xabar kelishi normal holat. Shuningdek, xato xabarlar DLQ ga tushishi shart.

### Idempotency Testi
Xuddi shu `eventId` bilan handler'ni ikki marta chaqirib, balans faqat bir marta o'zgarganini tekshiring:

```ts
it('bir xil event_id ikki marta kelsa balansni bir marta oshiradi', async () => {
  const event = { eventId: 'evt_100', userId: 'u_1', amount: 50_000 };

  await consumer.handle(event);
  await consumer.handle(event); // Dublikat

  const wallet = await walletRepo.findByUser('u_1');
  expect(wallet.balance).toBe(50_000);
});
```

### DLQ Ssenariysi Testi
Consumer doimiy xato (masalan, invalid payload yoki DB constraint xatosi) olganda, retry limitidan keyin xabarni DLQ ga yuborishini va asosiy queue'ni to'sib qo'ymasligini tekshiring:

```ts
it('retry tugagach xabar DLQ ga tushadi', async () => {
  await channel.publish('orders', 'order.created', Buffer.from('{"broken": true}'));

  await eventually(async () => {
    const dlqMsg = await channel.get('orders.dlq', { noAck: true });
    expect(dlqMsg).not.toBe(false);
  });
});
```

---

[← Oldingi bo'lim: E2E Testing](07-e2e-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Contract Testing →](09-contract-testing.md)
