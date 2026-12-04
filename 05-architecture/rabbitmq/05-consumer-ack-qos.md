# Bo'lim 5: Consumer Ack, Nack, Reject va Prefetch (QoS) Tuning

Xabar queue'ga ishonchli yetib bordi. Endi uni consumer (worker) o'qib, qayta ishlashi kerak. Bu bosqichda xabar yo'qolishi yoki tizim qotib qolishining asosiy sababi noto'g'ri Acknowledgement (Ack) va Prefetch sozlamalaridir.

---

## 5.1. `noAck: true` (Auto-Ack) xavfi vs Manual Ack

Consumer `channel.consume(queue, handler, { noAck: true })` rejimida ishlasa, RabbitMQ xabarni tarmoq orqali jo'natishi bilan uni queue'dan darhol o'chiradi.

Agar consumer xabarni olgandan keyin:
- Bazaga yozayotganda xato bersa,
- Yoki jarayon o'rtasida pod/server o'chib qolsa (OOMKill, deploy),

xabar **butunlay yo'qoladi**. Shuning uchun ishonchli tizimlarda faqat **Manual Ack (`noAck: false`)** ishlatiladi.

Manual rejimda 3 ta buyruq bor:
1. **`channel.ack(msg)`**: Xabar muvaffaqiyatli bajarildi, uni queue'dan o'chirish mumkin.
2. **`channel.nack(msg, allUpTo, requeue)`**: Xabar bajarilmadi. `allUpTo: false` faqat shu xabarni rad etadi (`true` bo'lsa ungacha bo'lgan barcha ack qilinmagan xabarlarni ham).
3. **`channel.reject(msg, requeue)`**: `nack` bilan bir xil, faqat bitta xabar uchun ishlaydi (`allUpTo` yo'q).

---

## 5.2. `requeue: true` va Poison Pill (Infinite Loop) muammosi

Xatolik yuz berganda ko'pchilik `channel.nack(msg, false, true)` (ya'ni `requeue: true`) yozib qo'yadi. Bu jiddiy muammoga olib keladi:

Agar xabarning JSON formati buzilgan bo'lsa yoki kodda bug bo'lsa (bunday xabar **Poison Pill** deyiladi):
1. Consumer xabarni oladi -> xato chiqadi -> `nack(requeue: true)`.
2. RabbitMQ xabarni darhol queue'ning boshiga qaytaradi.
3. Consumer o'sha zahoti xabarni yana oladi -> yana xato -> yana `requeue: true`.

Natijada cheksiz sikl (infinite loop) hosil bo'ladi: CPU 100% ga chiqadi, loglar bir necha daqiqada diskni to'ldiradi va boshqa sog'lom xabarlar navbatini to'sib qo'yadi.

**To'g'ri yondashuv:**
- Vaqtinchalik xatolarda (masalan, tashqi API timeout) xabarni o'sha queue'ga qayta solmaslik, balki `requeue: false` bilan **Dead Letter Exchange (DLX)** orqali kechiktirilgan retry queue'ga yuborish (Bo'lim 6).
- Doimiy xatolarda (masalan, `ValidationError`) esa to'g'ridan-to'g'ri DLQ (Dead Letter Queue) ga tashlash.

```typescript
channel.consume(
  'orders_queue',
  async (msg) => {
    if (!msg) return;
    try {
      const data = JSON.parse(msg.content.toString());
      await processOrder(data);
      channel.ack(msg);
    } catch (err) {
      console.error('Buyurtmani qayta ishlashda xato:', err);
      // requeue: false -> xabar DLX ga o'tadi (agar sozlangan bo'lsa) yoki o'chiriladi
      channel.nack(msg, false, false);
    }
  },
  { noAck: false }
);
```

---

## 5.3. `channel.prefetch(N)` (QoS): Fair Dispatch va Xotira Himoyasi

Agar `prefetch` o'rnatilmasa (standart qiymati `0`, ya'ni cheksiz), RabbitMQ queue'dagi barcha xabarlarni (masalan, 50 000 ta xabarni) TCP socket sig'dira olganicha birdaniga bitta yoki bir nechta consumerga "push" qilib yuboradi.

Buning 2 ta yomon oqibati bor:
1. **Consumer OOM**: Consumer barcha 50 000 ta xabarni o'z RAM buferida ushlab turishga majbur bo'ladi va xotirasi to'lib qulaydi.
2. **Adolatsiz taqsimot (Unfair Dispatch)**: Aytaylik, 2 ta worker bor. RabbitMQ juft xabarlarni Worker-1 ga, toq xabarlarni Worker-2 ga oldindan tarqatib tashlaydi (round-robin). Agar toq xabarlar og'ir (har biri 10 soniya), juft xabarlar yengil (10 ms) bo'lsa, Worker-1 hamma ishini tugatib bekor o'tiradi, Worker-2 ning lokal buferida esa minglab og'ir xabarlar yig'ilib yotadi.

`channel.prefetch(N)` brokerga: "Menga bir vaqtda ko'pi bilan `N` ta `ack` qilinmagan (unacknowledged) xabar ber, ularni `ack` qilmagunimcha yangisini yuborma" deydi.

```typescript
// Bir vaqtda ko'pi bilan 10 ta xabar oladi
await channel.prefetch(10);
```

### Qancha `prefetch` tanlash kerak?
- **Og'ir CPU/I/O vazifalar** (har bir xabar 1-10 soniya oladi): `prefetch = 1` yoki `2..5`. Shunda bo'shagan worker darhol keyingi ishni oladi (Fair Dispatch).
- **Tezkor vazifalar** (har bir xabar 5-20 ms oladi): `prefetch = 20..100`. Agar `1` qo'yilsa, har bir xabar uchun tarmoq round-trip (ack yuborish va yangi xabar kutish) tezlikni keskin tushirib yuboradi.
- **Juda katta `prefetch`** (`1000+`): Consumer RAM i uchun xavfli va muvozanatni buzadi.

> Eslatma: `amqplib` da `channel.prefetch(count, global)`:
> - `global: false` (standart): Cheklov **har bir consumer** uchun alohida ishlaydi.
> - `global: true`: Cheklov shu channeldagi **barcha consumerlar** yig'indisi uchun ishlaydi (Quorum Queue'larda `global: true` qo'llab-quvvatlanmaydi!).

---

## 5.4. Consumer Acknowledgement Timeout (`consumer_timeout`)

RabbitMQ 3.8.15+ versiyalaridan boshlab agar consumer xabarni olib, uni **30 daqiqa** ichida `ack` yoki `nack` qilmasa, broker channelni `PRECONDITION_FAILED` xatosi bilan majburan yopadi va xabarni boshqa consumerga beradi. Bu osilib qolgan (zombie) consumerlar xabarlarni abadiy ushlab turishini oldini oladi. Agar vazifa rostdan ham 30 daqiqadan ko'p davom etsa, bunday uzoq ishlar uchun RabbitMQ emas, Temporal yoki shunga o'xshash orchestrator ishlatish to'g'riroq.

---

## Keyingi bo'lim
→ [Bo'lim 6: Dead Letter Exchange (DLX), TTL va Exponential Backoff Retry](06-dlx-retry.md) — Xato xabarlarni kechiktirib qayta urinish arxitekturasini ko'ramiz.
