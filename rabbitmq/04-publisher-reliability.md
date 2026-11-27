# Bo'lim 4: Publisher Confirms, Mandatory Flag va Returns

Oddiy `channel.publish()` chaqiruvi xabarni faqat lokal TCP socket buferiga yozadi va darhol `true` (yoki `false`, agar bufer to'lgan bo'lsa) qaytaradi. U xabar RabbitMQ ga yetib borganini, routing qilinganini yoki diskka yozilganini **kafolatlamaydi**. Agar tarmoq uzilsa yoki broker o'chsa, xabar izsiz yo'qoladi.

---

## 4.1. Publisher Confirms (`ConfirmChannel`) vs AMQP Transactions

Xabar brokerga yetib borganini tasdiqlashning ikki yo'li bor:

### 1. AMQP Transactions (`tx.select`, `tx.commit`)
Har bir xabar uchun sinxron tranzaksiya ochish va commit qilish. Bu brokerga juda katta yuklama beradi va throughputni **100-200 barobar** tushirib yuboradi (sekundiga minglab xabar o'rniga bir necha yuzta). Productionda deyarli ishlatilmaydi.

### 2. Publisher Confirms (`confirm.select`)
RabbitMQ ning AMQP ga qo'shgan asinxron kengaytmasi.
Channel confirm rejimiga o'tkazilgach (`createConfirmChannel()`), yuborilgan har bir xabar ketma-ket raqam (`deliveryTag`) oladi. Broker xabarni qabul qilib, barcha kerakli queue'larga yo'naltirgach (va persistent xabar bo'lsa diskka/quorumga yozgach), mijozga asinxron `basic.ack` freymi qaytaradi. Agar broker ichki xato sababli xabarni qabul qila olmasa, `basic.nack` yuboradi.

```typescript
import amqp from 'amqplib';

async function publishWithConfirm(payload: object): Promise<void> {
  const connection = await amqp.connect('amqp://localhost');
  const confirmChannel = await connection.createConfirmChannel();

  await confirmChannel.assertExchange('orders', 'topic', { durable: true });

  return new Promise((resolve, reject) => {
    confirmChannel.publish(
      'orders',
      'order.paid',
      Buffer.from(JSON.stringify(payload)),
      { persistent: true },
      (err) => {
        if (err) {
          // Broker nack berdi yoki channel yopildi
          return reject(new Error(`Publish tasdiqlanmadi: ${err.message}`));
        }
        // Broker xabarni qabul qildi va saqladi
        resolve();
      }
    );
  });
}
```

**Samaradorlik:** Har bir xabarni alohida `await` qilish o'rniga, batch qilib (masalan, 100 ta xabar yuborib, barcha 100 tasining ackini kutish) yuborilsa, throughput juda yuqori bo'ladi.

---

## 4.2. `mandatory: true` va `basic.return`

Publisher Confirm faqat xabar **Exchange** ga yetib borganini tasdiqlaydi. Lekin agar Exchange'ga mos keladigan birorta queue topilmasa (unroutable message), broker xabarni tashlab yuboradi va baribir `basic.ack` qaytaradi!

Agar siz unroutable xabarlarni yo'qotmaslikni va ularni darhol bilishni xohlasangiz:
1. `publish()` opsiyalarida `mandatory: true` ko'rsating.
2. Channel da `'return'` hodisasini (event) tinglang.

```typescript
confirmChannel.on('return', (msg) => {
  console.error('Xabar birorta queue ga tushmadi!', {
    routingKey: msg.fields.routingKey,
    replyText: msg.fields.replyText,
    content: msg.content.toString(),
  });
});

confirmChannel.publish(
  'orders',
  'order.unknown_key',
  Buffer.from('test'),
  { persistent: true, mandatory: true },
  (err) => {
    // Eslatma: return hodisasi har doim confirm ack dan OLDIN keladi
    if (!err) console.log('Confirm ack keldi');
  }
);
```

Agar sizda **Alternate Exchange (AE)** sozlangan bo'lsa, unroutable xabar AE ga o'tadi va `routable` hisoblanadi — shuning uchun `basic.return` chaqirilmaydi.

---

## 4.3. Socket Backpressure (`publish()` qaytargan `false`)

`channel.publish()` funksiyasi `boolean` qiymat qaytaradi:
- `true`: TCP yozish buferida joy bor, keyingi xabarni yuborish mumkin.
- `false`: Lokal TCP bufer to'lgan (broker flow control qo'llagan yoki tarmoq sekin). Bu xabar yo'qoldi degani emas, balki "biroz kut, keyin yoz" degan signal.

Bunday holatda `'drain'` hodisasini kutish kerak, aks holda Node.js/Go ilova xotirasi buferlangan xabarlar bilan to'lib OOM (Out of Memory) bo'ladi:

```typescript
const ok = confirmChannel.publish('orders', 'order.created', buffer, { persistent: true });
if (!ok) {
  await new Promise<void>((resolve) => confirmChannel.once('drain', resolve));
}
```

---

## Keyingi bo'lim
→ [Bo'lim 5: Consumer Ack, Nack, Reject va Prefetch (QoS) Tuning](05-consumer-ack-qos.md) — Consumer xabarlarni yo'qotmasdan va xotirani to'ldirmasdan qanday qayta ishlashini ko'ramiz.
