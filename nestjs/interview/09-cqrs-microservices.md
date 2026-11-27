# Interview Savollari: Bo'lim 9-11 (DDD, CQRS & Microservices)

### 1. `[Middle]` Clean Architecture'da `domain` qatlamini NestJS dan qanday izolyatsiya qilasiz?
**Javob:** `domain` papkasida `@nestjs/*`, SQL, HTTP kutubxonalaridan birorta import bo'lmasligi kerak. Repository interfeyslari (Portlar) `domain` ichida `abstract class` sifatida e'lon qilinadi. `infrastructure` qatlamida ularning implementatsiyasi (Adapter) yoziladi va modul darajasida `{ provide: OrderRepository, useClass: PostgresOrderRepository }` orqali bog'lanadi.

### 2. `[Middle+]` `@nestjs/cqrs` da `EventBus` va Transactional Outbox Pattern orasidagi bog'liqlik nima?
**Javob:** `@nestjs/cqrs` dagi `EventBus` in-memory ishlaydi. Agar `repo.save()` dan keyin broker'ga event yuborishda server o'chsa, ma'lumot DB da saqlanadi, lekin event yo'qoladi (Dual Write muammosi). Buni yechish uchun bitta DB transaction ichida ham biznes jadvali yangilanadi, ham `outbox_events` jadvaliga event yoziladi. Keyin alohida worker o'sha jadvaldan o'qib RabbitMQ/Kafka ga jo'natadi.

### 3. `[Middle]` Hybrid ilovada (`connectMicroservice`) global `ValidationPipe` nima uchun ishlamay qoladi?
**Javob:** `app.connectMicroservice(options)` chaqirilganda ikkinchi argument `{ inheritAppConfig: true }` berilmasa, HTTP ilovaga ulangan global pipe, guard va filterlar mikroservis kontekstiga meros bo'lib o'tmaydi.

### 4. `[Middle+]` `@MessagePattern` va `@EventPattern` farqi nima? RabbitMQ da `noAck: false` nega muhim?
**Javob:** `@MessagePattern` request-response (producer javob kutadi, `send()`), `@EventPattern` esa fire-and-forget (`emit()`). RabbitMQ da `noAck: true` bo'lsa xabar worker'ga berilishi bilan o'chiriladi; agar worker o'rtada qulasa xabar yo'qoladi. `noAck: false` qilib, ish muvaffaqiyatli tugagach `channel.ack(msg)`, xato chiqsa `channel.nack(msg, false, false)` (requeue qilmasdan DLQ ga) berish kerak.

### 5. `[Senior]` BullMQ da `removeOnComplete` va Redis `maxmemory-policy` noto'g'ri bo'lsa nima sodir bo'ladi?
**Javob:** `removeOnComplete` berilmasa tugagan joblar Redis RAM ni to'ldirib OOM ga olib keladi. Agar Redis da `maxmemory-policy` `allkeys-lru` tursa, Redis xotira to'lganda BullMQ ning navbatdagi job kalitlarini o'chirib tashlaydi va queue buziladi. BullMQ uchun Redis albatta `noeviction` rejimida bo'lishi shart.

### 6. `[Middle]` `@nestjs/event-emitter` ni qachon ishlatmaslik kerak?
**Javob:** Eventlar jarayon xotirasida turadi va server o'chsa yo'qoladi (durability yo'q). To'lov, hisob-faktura yoki yo'qolishi mumkin bo'lmagan biznes hodisalar uchun EventEmitter emas, BullMQ yoki Outbox + Broker ishlatish kerak. Shuningdek, `@OnEvent()` `Scope.REQUEST` klasslarda ishlamaydi.
