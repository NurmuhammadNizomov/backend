# Bo'lim 10: Microservices: TCP, RabbitMQ, Kafka va gRPC Transports

NestJS da mikroservis bu HTTP o'rniga boshqa transport (TCP, Redis, RabbitMQ, Kafka, NATS, gRPC) orqali xabar almashadigan ilovadir. Eng qulay tomoni: Guard, Interceptor, Pipe va Exception Filterlar HTTP dagidek ishlaydi (`host.switchToRpc()` orqali).

---

## 1. Pure Microservice vs Hybrid Application

### Pure Microservice (`createMicroservice`)
Faqat transport protokolini tinglaydi, HTTP server ko'tarmaydi:

```typescript
const app = await NestFactory.createMicroservice<MicroserviceOptions>(
  AppModule,
  {
    transport: Transport.RMQ,
    options: {
      urls: ['amqp://localhost:5672'],
      queue: 'orders_queue',
      noAck: false,
      queueOptions: { durable: true },
    },
  },
);
await app.listen();
```

### Hybrid Application (`connectMicroservice`)
Ham HTTP API (masalan, `/health/live` Kubernetes uchun yoki tashqi REST endpointlar), ham message broker tinglashi kerak bo'lganda ishlatiladi:

```typescript
const app = await NestFactory.create(AppModule);

app.connectMicroservice<MicroserviceOptions>(
  {
    transport: Transport.KAFKA,
    options: {
      client: { brokers: ['localhost:9092'] },
      consumer: { groupId: 'billing-consumer' },
    },
  },
  { inheritAppConfig: true }, // Global pipes/guards/filters microservicega ham o'tadi!
);

await app.startAllMicroservices();
await app.listen(3000);
```

**Diqqat:** `{ inheritAppConfig: true }` berilmasa, HTTP uchun qo'yilgan global `ValidationPipe` yoki `ExceptionFilter` mikroservis handlerlarida ishlamaydi!

---

## 2. `@MessagePattern` vs `@EventPattern`

- **`@MessagePattern(cmd)` (Request-Response)**: Producer javob kutadi (`client.send('get_user', { id })`). Natija `Observable` sifatida qaytadi.
- **`@EventPattern(event)` (Event-based / Fire-and-forget)**: Producer javob kutmaydi (`client.emit('user.created', { id })`). Bir nechta servis tinglashi mumkin.

```typescript
@Controller()
export class OrdersRpcController {
  @MessagePattern({ cmd: 'get_order' })
  getOrder(@Payload() data: { id: string }) {
    return this.ordersService.findOne(data.id);
  }

  @EventPattern('payment.completed')
  async handlePayment(@Payload() data: PaymentEventDto, @Ctx() context: RmqContext) {
    // ...
  }
}
```

---

## 3. Transportlar: RabbitMQ, Kafka, gRPC

### RabbitMQ (`RmqOptions`) va Manual `ack`/`nack`

Default holatda `noAck: true` bo'ladi. Bu degani RabbitMQ xabarni yuborishi bilan o'chirib yuboradi: agar worker xabarni qayta ishlash o'rtasida qulasa, xabar yo'qoladi. Production'da `noAck: false` qo'yib, qo'lda `ack` qilish shart:

```typescript
@EventPattern('order.created')
async handleOrderCreated(
  @Payload() data: CreateOrderEvent,
  @Ctx() context: RmqContext,
) {
  const channel = context.getChannelRef();
  const originalMsg = context.getMessage();

  try {
    await this.processOrder(data);
    channel.ack(originalMsg); // Muvaffaqiyatli tasdiqlash
  } catch (err) {
    // requeue: false -> Dead Letter Queue (DLQ) ga yuborish, cheksiz siklga tushmaslik uchun!
    channel.nack(originalMsg, false, false);
  }
}
```

### Kafka (`KafkaOptions`)

Kafka da `ack` emas, consumer group va offset commit ishlaydi. Xabarni ketma-ket o'qish va partitionlar bo'yicha scale qilish uchun ishlatiladi:
- Bir xil `groupId` ga ega podlar orasida partitionlar taqsimlanadi.
- Agar `ClientKafka` orqali `@MessagePattern` (`send()`) ishlatsangiz, `onModuleInit` da `this.kafkaClient.subscribeToResponseOf('topic.name')` chaqirish majburiy, aks holda javob kelmaydi.

### gRPC (`.proto` codegen)

Yuqori tezlikdagi servis-to-servis (internal) so'rovlar uchun HTTP/JSON o'rniga gRPC + Protocol Buffers ishlatiladi. NestJS `@GrpcMethod('OrdersService', 'FindOne')` dekoratori orqali `.proto` fayldagi RPC metodlarni to'g'ridan-to'g'ri controller metodiga bog'laydi.

```proto
// orders.proto
syntax = "proto3";
package orders;

service OrdersService {
  rpc FindOne (OrderById) returns (Order) {}
}

message OrderById {
  string id = 1;
}

message Order {
  string id = 1;
  int32 total_cents = 2;
}
```

Production'da `.proto` fayllardan TypeScript tiplarini `ts-proto` bilan generatsiya qilish tavsiya etiladi, qo'lda interface yozish xatolarga olib keladi.

### Production Pitfall: `RpcException` vs `HttpException`

Mikroservis handlerida `throw new BadRequestException()` (HTTP exception) tashlasangiz, u standart `RpcException` formatiga o'tmaydi va chaqiruvchi servisda `Internal server error` sifatida ko'rinishi mumkin. Mikroservislarda `throw new RpcException({ code: 'INVALID_ARG', message: '...' })` va `BaseRpcExceptionFilter` ishlatish kerak.

---

Keyingi bo'lim: [Bo'lim 11: Queues (BullMQ) va Events](11-queues-events.md)
