# Bo'lim 9: Clean Architecture, DDD va CQRS (@nestjs/cqrs)

Kichik CRUD ilovalarda `Controller -> Service -> Repository` zanjiri yetarli. Lekin biznes qoidalari murakkablashganda, bitta `OrdersService` 2000 qatorga yetib, bir nechta repository, payment gateway va notification servislarini o'ziga tortib oladi. Buni tartibga solish uchun Clean Architecture (Hexagonal) va CQRS ishlatiladi.

---

## 1. Hexagonal / Clean Architecture NestJS Modullarida

Asosiy qoida: bog'liqliklar faqat ichkariga (Domain tomonga) qaraydi.

```
src/modules/orders/
├── domain/                 # Sof TypeScript! NestJS, SQL, HTTP importi YO'Q
│   ├── order.entity.ts     # AggregateRoot va biznes invariantlar
│   ├── money.vo.ts         # Value Object (integer cents)
│   ├── order.events.ts     # Domain events (OrderConfirmedEvent)
│   └── order.repository.ts # Abstract class (Port)
├── application/            # Use Cases (Command/Query handlers)
│   ├── commands/
│   │   ├── confirm-order.command.ts
│   │   └── confirm-order.handler.ts
│   └── queries/
│       └── get-order.handler.ts
├── infrastructure/         # Tashqi dunyo (Adapters)
│   ├── postgres-order.repository.ts
│   └── order.mapper.ts
└── presentation/           # HTTP / RPC / GraphQL
    └── orders.controller.ts
```

`domain` papkasida `@Injectable()` ham bo'lmasligi mumkin, chunki domain entity va value objectlar DI container'dan olinmaydi, ular `new` bilan yaratiladi. `OrderRepository` esa `abstract class` (Port) sifatida `domain` da turadi, uning `PostgresOrderRepository` (Adapter) implementatsiyasi `infrastructure` da yoziladi va `OrdersModule` da bog'lanadi:

```typescript
@Module({
  imports: [CqrsModule],
  controllers: [OrdersController],
  providers: [
    ConfirmOrderHandler,
    {
      provide: OrderRepository,
      useClass: PostgresOrderRepository,
    },
  ],
})
export class OrdersModule {}
```

---

## 2. `@nestjs/cqrs`: `CommandBus`, `QueryBus`, `EventBus`, `Saga`

CQRS (Command Query Responsibility Segregation) o'qish (Query) va yozish (Command) operatsiyalarini ajratadi.

- **Command**: Tizim holatini o'zgartiradi (`CreateOrderCommand`, `ConfirmOrderCommand`).
- **Query**: Holatni o'zgartirmaydi, faqat ma'lumot qaytaradi (`GetOrderByIdQuery`). To'g'ridan-to'g'ri read-model yoki SQL view'dan o'qishi mumkin.
- **Event**: Biror ish sodir bo'lganini bildiradi (`OrderConfirmedEvent`). Bir nechta handler mustaqil tinglashi mumkin.
- **Saga**: Eventlarni RxJS stream sifatida tinglab, yangi Command chiqaradigan jarayon (masalan, `OrderConfirmedEvent` kelganda `SendInvoiceCommand` chiqarish).

```typescript
// domain/order.entity.ts
import { AggregateRoot } from '@nestjs/cqrs';

export class Order extends AggregateRoot {
  constructor(
    public readonly id: string,
    private status: 'PENDING' | 'CONFIRMED',
  ) {
    super();
  }

  confirm() {
    if (this.status !== 'PENDING') {
      throw new Error('Faqat PENDING buyurtmani tasdiqlash mumkin');
    }
    this.status = 'CONFIRMED';
    // Eventni xotirada yig'ib turadi, hali jo'natmaydi
    this.apply(new OrderConfirmedEvent(this.id));
  }
}
```

Command Handler ichida `EventPublisher` orqali aggregate'ni kontekstga ulab, `commit()` chaqiriladi:

```typescript
// application/commands/confirm-order.handler.ts
@CommandHandler(ConfirmOrderCommand)
export class ConfirmOrderHandler implements ICommandHandler<ConfirmOrderCommand> {
  constructor(
    private readonly repo: OrderRepository,
    private readonly publisher: EventPublisher,
  ) {}

  async execute(command: ConfirmOrderCommand): Promise<void> {
    const order = await this.repo.findById(command.orderId);
    if (!order) throw new NotFoundException();

    const mergedOrder = this.publisher.mergeObjectContext(order);
    mergedOrder.confirm();

    await this.repo.save(mergedOrder);
    // DB ga muvaffaqiyatli yozilgandan KEYIN eventlar EventBus ga chiqariladi
    mergedOrder.commit();
  }
}
```

### Saga namunasi

```typescript
@Injectable()
export class OrdersSaga {
  @Saga()
  orderConfirmed = (events$: Observable<unknown>): Observable<ICommand> => {
    return events$.pipe(
      ofType(OrderConfirmedEvent),
      map((event) => new CreateDeliveryCommand(event.orderId)),
    );
  };
}
```

---

## 3. Domain Events va Outbox Pattern

`@nestjs/cqrs` dagi `EventBus` default holatda **in-memory** ishlaydi. Bu yerda jiddiy production muammosi bor (Dual Write Problem):

1. `await this.repo.save(order)` muvaffaqiyatli DB ga yozildi.
2. Keyingi qatorda `order.commit()` yoki Kafka/RabbitMQ ga event yuborish paytida server o'chib qoldi yoki broker ishlamay qoldi.
Natija: DB da buyurtma `CONFIRMED`, lekin delivery yoki notification servisi bundan bexabar qolib ketadi!

**Yechim: Transactional Outbox Pattern**

1. Bitta DB transaction ichida ham `orders` jadvali yangilanadi, ham `outbox_events` jadvaliga `{ id, event_type, payload, published: false }` qatori yoziladi.
2. Alohida background worker (yoki Debezium CDC) `outbox_events` jadvalidan `published = false` qatorlarni o'qib, RabbitMQ/Kafka ga jo'natadi va `published = true` deb belgilaydi.
3. Iste'molchi (consumer) tomonida idempotency (`processed_events` jadvali) bo'lishi kerak, chunki Outbox "at-least-once delivery" kafolatlaydi.

### Production Pitfall: `EventBus` xatolarini yutib yuborish

`@EventsHandler` ichida kutilmagan xato (`throw new Error()`) chiqsa, `@nestjs/cqrs` ning default `EventBus` i uni asosiy HTTP requestga qaytarmasligi yoki ilovani qulatishi mumkin. Event handlerlar har doim `try/catch` bilan himoyalangan va idempotent bo'lishi shart.

---

Keyingi bo'lim: [Bo'lim 10: Microservices: TCP, RabbitMQ, Kafka va gRPC Transports](10-microservices.md)
