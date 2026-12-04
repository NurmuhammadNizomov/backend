# Bo'lim 11: Queues (BullMQ) va Events

HTTP so'rov ichida rasm resize qilish, PDF generatsiya qilish yoki email yuborish kabi og'ir ishlarni bajarish server threadlarini band qiladi va klientga timeout beradi. Buning uchun background queue (BullMQ) va in-process eventlar (`@nestjs/event-emitter`) ishlatiladi.

---

## 1. `@nestjs/bullmq` (Redis asosidagi Navbat)

BullMQ Redis ustida ishlaydi va joblarni saqlash, qayta urinish (retry), kechiktirish (delay) hamda concurrency boshqaruvini beradi.

### Modulni ulash

```typescript
// app.module.ts
@Module({
  imports: [
    BullModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        connection: {
          url: config.getOrThrow<string>('REDIS_URL'),
        },
        defaultJobOptions: {
          attempts: 5,
          backoff: {
            type: 'exponential',
            delay: 2000, // 2s, 4s, 8s, 16s, 32s
          },
          removeOnComplete: { count: 1000 }, // Redis xotirasini to'ldirmaslik uchun!
          removeOnFail: { count: 5000 },
        },
      }),
    }),
    BullModule.registerQueue({ name: 'emails' }),
  ],
})
export class AppModule {}
```

### Producer (Job qo'shish)

```typescript
@Injectable()
export class NotificationsService {
  constructor(@InjectQueue('emails') private readonly emailQueue: Queue) {}

  async sendWelcomeEmail(userId: string, email: string) {
    await this.emailQueue.add(
      'welcome',
      { userId, email },
      {
        jobId: `welcome-${userId}`, // Dublikat job tushmasligi uchun idempotency key
        delay: 5000, // 5 soniyadan keyin ishga tushsin
      },
    );
  }
}
```

### Consumer / Worker (`WorkerHost`)

`@nestjs/bullmq` da processorlar `WorkerHost` dan meros oladi va `concurrency` sozlanadi:

```typescript
import { Processor, WorkerHost, OnWorkerEvent } from '@nestjs/bullmq';
import { Job } from 'bullmq';

@Processor('emails', { concurrency: 10 })
export class EmailsProcessor extends WorkerHost {
  async process(job: Job<{ userId: string; email: string }>): Promise<void> {
    switch (job.name) {
      case 'welcome':
        await this.sendViaSmtp(job.data.email);
        break;
      default:
        throw new Error(`Unknown job name: ${job.name}`);
    }
  }

  @OnWorkerEvent('failed')
  onFailed(job: Job, error: Error) {
    console.error(`Job ${job.id} failed (attempt ${job.attemptsMade}): ${error.message}`);
  }
}
```

### Production Pitfalllari (BullMQ)

1. **Redis xotirasi to'lishi:** `removeOnComplete` va `removeOnFail` berilmasa, barcha tugagan joblar Redis RAM da abadiy qolib ketadi va Redis `OOM` (Out of Memory) beradi.
2. **Redis eviction policy:** BullMQ uchun Redis `maxmemory-policy` albatta **`noeviction`** bo'lishi shart. Agar `allkeys-lru` tursa, Redis navbatdagi joblarni o'chirib yuboradi va BullMQ buziladi.
3. **API va Worker ajratish:** Yuqori yuklamada `@Processor` larni alohida `worker.ts` (`NestFactory.createApplicationContext`) ga chiqarish kerak, aks holda og'ir job CPU ni yeb qo'yib HTTP API javoblarini sekinlashtiradi.

---

## 2. `@nestjs/event-emitter` (In-Process Async Events)

Agar modullar orasidagi bog'liqlikni (`OrdersModule` -> `AuditModule`) uzish kerak bo'lsa, lekin tashqi broker (RabbitMQ/Kafka) ko'tarishga ehtiyoj bo'lmasa, `@nestjs/event-emitter` (`eventemitter2`) ishlatiladi.

```typescript
// app.module.ts
@Module({
  imports: [
    EventEmitterModule.forRoot({
      wildcard: true, // 'order.*' tinglash uchun
      delimiter: '.',
    }),
  ],
})
export class AppModule {}
```

Event chiqarish va tinglash:

```typescript
// orders.service.ts
this.eventEmitter.emit('order.cancelled', new OrderCancelledEvent(order.id));

// audit.listener.ts
@Injectable()
export class AuditListener {
  @OnEvent('order.cancelled', { async: true })
  async handleOrderCancelled(event: OrderCancelledEvent) {
    try {
      await this.auditRepo.logCancellation(event.orderId);
    } catch (err) {
      this.logger.error('Audit log yozishda xato', err);
    }
  }
}
```

### Cheklovlar va Ehtiyot Choralari

1. **Durability yo'q:** Event faqat Node.js jarayoni xotirasida yashaydi. Agar `{ async: true }` listener ishlayotganda pod o'chsa, event yo'qoladi. Muhim biznes amallar (to'lov, hisob-faktura) uchun EventEmitter emas, **BullMQ** yoki **Outbox + Broker** ishlatish shart.
2. **`Scope.REQUEST` ishlamaydi:** `@OnEvent()` decoratorli metodlar joylashgan klass `Scope.DEFAULT` (singleton) bo'lishi shart. `Scope.REQUEST` listenerlar hech qachon chaqirilmaydi.

---

Keyingi bo'lim: [Bo'lim 12: Testing NestJS: Unit, Integration va E2E OverrideProvider](12-testing.md)
