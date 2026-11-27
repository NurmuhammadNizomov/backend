# Bo'lim 8: Idempotency, Transactional Outbox Pattern va RPC over RabbitMQ

Mikroservislarda tarmoq xatolari muqarrar. RabbitMQ **At-Least-Once Delivery** (kamida bir marta yetkazib berish) kafolatini beradi. Bu esa xabar ba'zan **2 marta** kelishi mumkinligini anglatadi. Senior muhandis bunday holatlarda ma'lumot buzilmasligini ta'minlashi kerak.

---

## 8.1. At-Least-Once Delivery va Idempotent Consumer

Nega xabar ikki marta keladi?
1. Consumer xabarni oldi, to'lovni yechdi, lekin `channel.ack(msg)` yuborishidan oldin tarmoq uzildi yoki pod o'chdi.
2. RabbitMQ ack olmagani uchun xabarni boshqa consumerga `redelivered: true` bilan qayta berdi.

Agar consumer **idempotent** bo'lmasa, mijozdan 2 marta pul yechilib ketadi!

**Yechim: Idempotency Key (Deduplication)**
Har bir xabarga producer tomonidan unikal `messageId` (UUID) beriladi. Consumer xabarni qayta ishlashdan oldin bu `messageId` avval bajarilganmi yoki yo'qmi tekshiradi:
- **PostgreSQL bilan (eng ishonchli):** Biznes amal bilan **bitta DB tranzaksiyasi** ichida `processed_messages(message_id PRIMARY KEY)` jadvaliga `INSERT` qilinadi. Agar `UniqueViolation (23505)` xatosi chiqsa, demak xabar allaqachon bajarilgan — shunchaki `ack` qilib tashlab yuboriladi.
- **Redis bilan:** `SET idempotency:<messageId> 1 NX EX 86400` (agar DB tranzaksiyasi shart bo'lmasa va kichik race-condition xavfi maqbul bo'lsa).

```typescript
async function processPaymentIdempotent(db: Pool, msg: amqp.ConsumeMessage) {
  const messageId = msg.properties.messageId;
  if (!messageId) throw new Error('messageId majburiy');

  const payload = JSON.parse(msg.content.toString());
  const client = await db.connect();

  try {
    await client.query('BEGIN');

    // 1. Deduplication tekshiruvi
    const res = await client.query(
      'INSERT INTO processed_messages (message_id) VALUES ($1) ON CONFLICT DO NOTHING',
      [messageId]
    );

    if (res.rowCount === 0) {
      // Allaqachon qayta ishlangan
      await client.query('ROLLBACK');
      return;
    }

    // 2. Asosiy biznes mantiq
    await client.query(
      'UPDATE wallets SET balance = balance - $1 WHERE user_id = $2',
      [payload.amount, payload.userId]
    );

    await client.query('COMMIT');
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release();
  }
}
```

---

## 8.2. Transactional Outbox Pattern (Dual-Write muammosini yechish)

Tasavvur qiling, buyurtma yaratish API si:
1. PostgreSQL ga `INSERT INTO orders` qiladi.
2. RabbitMQ ga `order.created` eventini yuboradi.

Agar 1-qadam o'tib, 2-qadamda RabbitMQ o'chib qolsa yoki tarmoq uzilsa nima bo'ladi? Buyurtma bazada bor, lekin boshqa servislar (ombordagi qoldiq, yetkazib berish) bundan bexabar qoladi. Agar avval RabbitMQ ga yuborib, keyin DB ga yozsangiz va DB xato bersa — bazada yo'q buyurtma haqida event ketib qoladi! Bu **Dual-Write muammosi** deyiladi.

**Yechim: Transactional Outbox**
1. API to'g'ridan-to'g'ri RabbitMQ ga yozmaydi.
2. API **bitta PostgreSQL tranzaksiyasi** ichida ham `orders` jadvaliga, ham `outbox_events` jadvaliga yozadi (`COMMIT`).
3. Alohida fon jarayoni (Outbox Relay worker — masalan, har 500ms da `SELECT ... FOR UPDATE SKIP LOCKED` bilan o'qiydigan poller yoki Debezium CDC) `outbox_events` dan yuborilmagan eventlarni olib, **Publisher Confirm** bilan RabbitMQ ga jo'natadi va `published_at` ni belgilaydi.

```text
[Order API] --(1 ta DB Tx)--> [orders table] + [outbox_events table]
                                                       |
                                              (Relay Worker / CDC)
                                                       v
                                              [RabbitMQ Broker]
```

Bu usul ma'lumotlar bazasi va RabbitMQ orasida **100% atomiklik (eventual consistency)** ni kafolatlaydi.

---

## 8.3. Request-Reply (RPC) over RabbitMQ

Ba'zan HTTP o'rniga RabbitMQ orqali so'rov yuborib, javob kutish (RPC) kerak bo'ladi. Buning uchun AMQP ning ikkita standart property si ishlatiladi:
- `replyTo`: Javob qaysi queue'ga yuborilishi kerak (odatda mijoz ochgan `exclusive` vaqtinchalik queue yoki `amq.rabbitmq.reply-to` pseudo-queue).
- `correlationId`: Qaysi so'rovga qaysi javob tegishli ekanini bog'lash uchun unikal UUID.

```text
[Client] --(replyTo: "amq.rabbitmq.reply-to", correlationId: "abc-123")--> [rpc_queue] --> [Server]
[Client] <--(correlationId: "abc-123")--------------------------------------------------- [Server]
```

**Direct Reply-To (`amq.rabbitmq.reply-to`)**: Har bir RPC so'rov uchun yangi vaqtinchalik queue yaratish o'rniga, RabbitMQ ning ichki `amq.rabbitmq.reply-to` mexanizmidan foydalanish mumkin. Mijoz `noAck: true` bilan `amq.rabbitmq.reply-to` ni consume qiladi va `replyTo: 'amq.rabbitmq.reply-to'` qilib yuboradi. Bu juda tez va brokerda ortiqcha queue yaratmaydi.

> Eslatma: Agar sinxron javob kutish ko'p bo'lsa, ko'pincha gRPC yoki HTTP/2 ishlatish RabbitMQ RPC dan ko'ra soddaroq va tezroq bo'ladi. RabbitMQ RPC asosan ichki tarmoqda firewall ortidagi workerlarga murojaat qilishda qo'l keladi.

---

## Keyingi bo'lim
→ [Bo'lim 9: Monitoring, Memory Alarms, Backpressure va RabbitMQ vs Kafka](09-operations.md) — Production ekspluatatsiyasi va arxitektura tanlovini ko'ramiz.
