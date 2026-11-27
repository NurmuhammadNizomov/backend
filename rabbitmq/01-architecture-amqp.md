# Bo'lim 1: RabbitMQ Arxitekturasi: Connection, Channel va AMQP 0-9-1

RabbitMQ bu Erlang/OTP platformasida, ya'ni BEAM virtual mashinasida ishlaydigan message broker. U AMQP 0-9-1 (Advanced Message Queuing Protocol) protokolini asosiy til sifatida ishlatadi, shuningdek pluginlar orqali MQTT, STOMP va Streams protokollarini ham qo'llab-quvvatlaydi.

Backend tizimlarda RabbitMQ ko'pincha mikroservislar orasida asinxron xabar almashish, og'ir vazifalarni (email yuborish, PDF generatsiya, to'lov webhooklari) fonda bajarish uchun ishlatiladi. Lekin uni to'g'ri ishlatish uchun avvalo uning ichki ulanish modelini tushunib olish kerak.

---

## 1.1. Erlang/BEAM VM asosidagi broker arxitekturasi

RabbitMQ nega aynan Erlang'da yozilgan? BEAM virtual mashinasi millionlab yengil jarayonlarni (lightweight processes) bir vaqtda boshqarish uchun yaratilgan.

- Har bir TCP ulanish (Connection), har bir Channel va har bir Queue RabbitMQ ichida alohida Erlang process sifatida yashaydi.
- Bu processlar umumiy xotirani bo'lishmaydi (shared-nothing architecture), ular faqat xabar yuborish (message passing) orqali muloqot qiladi.
- Agar bitta queue ichida xatolik yuz bersa yoki katta yuklama tushsa, BEAM scheduler qolgan queue va connectionlarni to'xtatib qo'ymaydi.
- Har bir Erlang process o'zining alohida garbage collector (GC) va heap xotirasiga ega. Shuning uchun Java/JVM dagidek butun brokerni to'xtatib qo'yadigan "Stop-the-World" GC pauzalari bo'lmaydi.

---

## 1.2. TCP Connection vs Channel (Multiplexing)

Yangi boshlovchilar eng ko'p qiladigan xato: har bir HTTP so'rovda yoki har bir xabar yuborishda `amqp.connect()` chaqirish.

### TCP Connection nima uchun qimmat?
Bitta AMQP `Connection` ochish quyidagi bosqichlardan iborat:
1. TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`).
2. Agar TLS yoqilgan bo'lsa, TLS handshake (qo'shimcha round-triplar va CPU yuki).
3. AMQP protocol header almashinuvi, `Connection.Start`, `Connection.Tune` (heartbeat, frame_max kelishuvi) va `Connection.Open` (vhost tekshiruvi).

Bu jarayon o'nlab millisekund vaqt oladi va serverda yangi file descriptor (socket) hamda Erlang processlar ochadi. Agar API sekundiga 500 ta so'rov qabul qilib, har birida yangi TCP connection ochsa, RabbitMQ ham, operatsion tizim ham tezda socket limitiga uriladi.

### Channel (Multiplexing) qanday ishlaydi?
`Channel` bu bitta TCP Connection ichidagi mantiqiy (virtual) ulanish. U yangi TCP socket ochmaydi, mavjud TCP ulanish ustidan AMQP freymlarini `channel_id` raqami bilan ajratib uzatadi.

```text
+-------------------------------------------------------+
|              Node.js / Go Ilova (Process)             |
|                                                       |
|  [Channel 1: Publish]  [Channel 2: Consume]           |
|           \                     /                     |
|            +---------+---------+                      |
|                      |                                |
|             1 ta TCP Connection                       |
+----------------------|--------------------------------+
                       | (AMQP 0-9-1 Frames)
                       v
+-------------------------------------------------------+
|                   RabbitMQ Broker                     |
+-------------------------------------------------------+
```

**Amaliy qoidalar:**
- Har bir servis (process) ishga tushganda **1 ta uzoq yashaydigan (long-lived) TCP Connection** ochadi (ba'zan publisher va consumer uchun alohida 2 ta connection ochiladi, chunki RabbitMQ xotira to'lganda publisher connectionni bloklashi mumkin — bu consumer connectionga ta'sir qilmasligi kerak).
- Har bir concurrent oqim (worker, thread, yoki async task) uchun alohida `Channel` ochiladi.
- `Channel` thread-safe emas! Bir vaqtning o'zida bitta channeldan ikkita parallel oqimda foydalanish frame aralashib ketishiga va `CHANNEL_ERROR` ga olib keladi.
- Channel ochish va yopish ham tekin emas, shuning uchun publisherlarda channel pool yoki bitta persistent channel ishlatish tavsiya etiladi.

```typescript
import amqp, { Connection, Channel } from 'amqplib';

class RabbitMQClient {
  private connection: Connection | null = null;
  private publishChannel: Channel | null = null;

  async connect(url: string): Promise<void> {
    this.connection = await amqp.connect(url);

    this.connection.on('error', (err) => {
      console.error('RabbitMQ connection error:', err.message);
    });

    this.connection.on('close', () => {
      console.warn('RabbitMQ connection closed. Reconnecting...');
      setTimeout(() => this.connect(url), 5000);
    });

    // Bitta TCP connection ichida alohida channel ochamiz
    this.publishChannel = await this.connection.createChannel();
  }

  getPublishChannel(): Channel {
    if (!this.publishChannel) {
      throw new Error('Publish channel hali tayyor emas');
    }
    return this.publishChannel;
  }
}
```

### Heartbeat mexanizmi
TCP ulanish tarmoq uzilishi (masalan, NAT timeout yoki firewall jimjit o'chirishi) sababli "yarim ochiq" (half-open) holatda qolib ketishi mumkin. Buni aniqlash uchun AMQP `heartbeat` ishlatadi (odatda 60 soniya). Agar 2 ta heartbeat intervali davomida na freym, na heartbeat kelsa, broker ham, mijoz ham ulanishni uzilgan deb hisoblaydi va resurslarni bo'shatadi.

---

## 1.3. Virtual Hosts (`vhost`), Users va Permissions

Bitta RabbitMQ klasterida bir nechta loyiha yoki muhit (masalan, `staging`, `production`, `payments`) ishlashi mumkin. Ular bir-birining queue va exchange nomlari bilan to'qnashmasligi uchun **Virtual Host (`vhost`)** ishlatiladi.

`vhost` bu RabbitMQ ichidagi mantiqiy izolyatsiya muhiti (PostgreSQL'dagi database yoki Kubernetes'dagi namespace ga o'xshaydi):
- Har bir `vhost` o'zining alohida exchange, queue, binding va permissionlariga ega.
- Standart `vhost` nomi `/`.
- Ulanish URL manzilida ko'rsatiladi: `amqp://user:pass@localhost:5672/payments_prod`.

### Foydalanuvchi ruxsatlari (Permissions)
RabbitMQ da ruxsatlar `vhost` darajasida va regex patternlar orqali 3 ta amalga bo'linadi:
1. **Configure**: Exchange yoki queue yaratish, o'chirish (`declare`, `delete`).
2. **Write**: Exchange ga xabar yuborish (`basic.publish`).
3. **Read**: Queue dan xabar o'qish (`basic.consume`, `basic.get`).

```bash
# Yangi vhost yaratish
rabbitmqctl add_vhost orders_prod

# Foydalanuvchi yaratish
rabbitmqctl add_user order_service "StrongPassword123"

# Ruxsat berish: configure=".*", write=".*", read=".*"
rabbitmqctl set_permissions -p orders_prod order_service ".*" ".*" ".*"

# Faqat o'qish va yozishga ruxsat berish (yangi queue yaratishni taqiqlash)
rabbitmqctl set_permissions -p orders_prod worker_readonly "^$" ".*" "^orders\..*"
```

Production muhitida har bir mikroservisga alohida user va minimal kerakli permission berish, hamda dev/staging/prod uchun alohida `vhost` ishlatish xavfsizlik va tartibni saqlaydi.

---

## Keyingi bo'lim
→ [Bo'lim 2: Exchange Turlari va Bindings](02-exchanges-bindings.md) — Producer dan queue gacha xabar qanday yo'naltirilishini ko'ramiz.
