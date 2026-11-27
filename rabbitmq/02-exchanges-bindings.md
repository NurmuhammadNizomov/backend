# Bo'lim 2: Exchange Turlari va Bindings

RabbitMQ da producer hech qachon xabarni to'g'ridan-to'g'ri queue'ga yozmaydi. Producer xabarni har doim **Exchange** ga yuboradi, Exchange esa **Binding** qoidalari asosida xabarni bir yoki bir nechta queue'larga yo'naltiradi (routing).

```text
                   +--> (Binding: "order.created") --> [Queue: email_queue]
                   |
[Producer] --> [Exchange]
                   |
                   +--> (Binding: "order.*")       --> [Queue: analytics_queue]
```

Bu ajratish (decoupling) producerni queue'lar soni va nomidan mustaqil qiladi. Producer faqat "men `order.created` eventini `orders_exchange` ga yubordim" deydi, uni nechta servis eshitishini bilishi shart emas.

---

## 2.1. Exchange turlari

RabbitMQ da 4 ta standart AMQP exchange turi va keng tarqalgan plugin exchange'lar bor.

### 1. Direct Exchange
Xabar `routingKey` bilan queue'ning `bindingKey` si **aynan teng (exact match)** bo'lganda yo'naltiriladi.

```text
Exchange: payments_direct (type: direct)
  |-- bindingKey: "uzcard" --> [Queue: uzcard_processor]
  |-- bindingKey: "humo"   --> [Queue: humo_processor]
```

Agar xabar `routingKey = "uzcard"` bilan kelsa, faqat `uzcard_processor` ga tushadi. Agar bir nechta queue bir xil `bindingKey` bilan bog'langan bo'lsa, xabar ularning barchasiga nusxalanadi.

### 2. Fanout Exchange
`routingKey` ga umuman qaramaydi. Exchange'ga bog'langan **barcha** queue'larga xabarni nusxalab tarqatadi (broadcast / pub-sub).

Ishlatilish holatlari:
- Keshni barcha serverlarda tozalash (`cache.invalidate`).
- Real-time bildirishnomalarni bir nechta mustaqil servislarga (audit log, analytics, notification) yuborish.

### 3. Topic Exchange
`routingKey` nuqta (`.`) bilan ajratilgan so'zlardan iborat bo'ladi (masalan: `taxi.order.tashkent.created`). `bindingKey` da ikkita maxsus belgi (wildcard) ishlatish mumkin:
- `*` (yulduzcha): **aynan bitta** so'zni almashtiradi.
- `#` (panjara): **nol yoki undan ko'p** so'zni almashtiradi.

Misollar:
- `taxi.order.*.created` -> `taxi.order.tashkent.created` ga mos keladi, lekin `taxi.order.created` ga mos kelmaydi (chunki `*` bitta so'z talab qiladi).
- `taxi.#` -> `taxi`, `taxi.order`, `taxi.order.tashkent.created` barchasiga mos keladi.
- `#` -> barcha xabarlarni ushlaydi (Fanout kabi ishlaydi, lekin sekinroq).

### 4. Headers Exchange
`routingKey` o'rniga xabar headerlaridagi (`headers` obyekti) key-value juftliklari bo'yicha yo'naltiradi.
- `x-match: all` — barcha ko'rsatilgan headerlar mos kelishi kerak (AND).
- `x-match: any` — kamida bitta header mos kelsa yetarli (OR).

Amaliyotda `topic` exchange'ga nisbatan kamroq ishlatiladi, chunki sekinroq va murakkabroq, lekin string `routingKey` ga sig'maydigan ko'p o'lchovli filtrlashda qulay.

### 5. Default Exchange (`""`)
Nomi bo'sh string (`""`) bo'lgan oldindan yaratilgan `direct` exchange. RabbitMQ dagi har bir queue avtomatik ravishda Default Exchange'ga o'zining nomi bilan teng `bindingKey` orqali bog'lanadi.
Shuning uchun kodda `channel.sendToQueue('my_queue', buf)` chaqirganingizda, `amqplib` aslida `channel.publish('', 'my_queue', buf)` ni bajaradi. Ya'ni baribir Exchange orqali o'tadi.

### 6. Consistent Hash Exchange (`x-consistent-hash` plugin)
Agar bitta katta oqimni (masalan, foydalanuvchi ID si bo'yicha) bir nechta queue'ga bo'lib, **bir xil foydalanuvchi xabarlari har doim bitta queue'ga** (tartib saqlanishi uchun) tushishini xohlasangiz, `rabbitmq_consistent_hash_exchange` plagini ishlatiladi.
Queue binding qiymati sifatida vazn (weight, masalan `"10"`) beriladi, exchange esa `routingKey` ni hash qilib tegishli queue'ni tanlaydi.

---

## 2.2. Alternate Exchange (AE)

Agar producer yuborgan xabarga birorta ham binding mos kelmasa (unroutable message), RabbitMQ standart holatda xabarni jimjit tashlab yuboradi (drop). Buni oldini olish uchun **Alternate Exchange** sozlash mumkin.

Exchange yaratishda `alternate-exchange` argumenti beriladi:

```typescript
// 1. Egasiz xabarlarni ushlaydigan fanout exchange va queue
await channel.assertExchange('unrouted_ae', 'fanout', { durable: true });
await channel.assertQueue('unrouted_messages', { durable: true });
await channel.bindQueue('unrouted_messages', 'unrouted_ae', '');

// 2. Asosiy exchange'ga alternateExchange ulash
await channel.assertExchange('orders_topic', 'topic', {
  durable: true,
  alternateExchange: 'unrouted_ae',
});
```

Endi `orders_topic` ga noto'g'ri `routingKey` bilan xabar kelsa, u yo'qolib ketmaydi, balki `unrouted_messages` queue'siga tushadi va keyinroq tahlil qilish mumkin bo'ladi.

---

## 2.3. Exchange parametrlari: Durable vs Auto-delete

Exchange e'lon qilayotganda (`assertExchange`) quyidagi parametrlar muhim:
- `durable: true`: Broker qayta yonganda (restart) exchange saqlanib qoladi. Productionda doim `true` bo'lishi kerak.
- `autoDelete: true`: Oxirgi bog'langan queue uzilganda exchange o'z-o'zidan o'chib ketadi.
- `internal: true`: Mijozlar bu exchange'ga to'g'ridan-to'g'ri xabar yubora olmaydi, faqat Exchange-to-Exchange (E2E) binding orqali ishlaydi.

| Exchange turi | Routing asosi | Tezligi | Asosiy qo'llanilishi |
| :--- | :--- | :--- | :--- |
| `direct` | Exact `routingKey` | Juda tez | Task queue, aniq servisga yo'naltirish |
| `fanout` | Hech narsa (hammaga) | Eng tez | Pub/Sub, broadcast |
| `topic` | Wildcard (`*`, `#`) | O'rtacha | Event-driven routing (`domain.entity.action`) |
| `headers` | Message headers | Sekinroq | Ko'p atributli murakkab shartlar |

---

## Keyingi bo'lim
→ [Bo'lim 3: Queues, Durability, Persistence va Lazy Queues](03-queues-persistence.md) — Xabarlar queue ichida qanday saqlanishi va xotira/disk balansini o'rganamiz.
