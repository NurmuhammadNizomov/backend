# Bo'lim 10: Layered & Clean Architecture Express'da

Kichik loyihada hamma kodni route handler ichiga yozish tez ishlaydi. Lekin 20+ endpoint dan keyin biznes mantiq, SQL so'rovlar va HTTP detallari aralashib, kodni test qilish va o'zgartirish qiyinlashadi.

---

## 1. Controller -> Service -> Repository pattern

Har bir qatlam aniq bitta mas'uliyatga ega:

- **Controller (HTTP qatlami)**: `req` dan ma'lumotni oladi, Service ni chaqiradi, `res.status().json()` qaytaradi. Biznes mantiq va SQL yozilmaydi.
- **Service (Biznes mantiq)**: Tranzaksiyalar, hisob-kitoblar, qoidalar, tashqi xizmatlarga murojaat. Express (`Request`, `Response`) haqida hech narsa bilmasligi kerak.
- **Repository (Ma'lumotlar qatlami)**: Faqat SQL / DB query lar.

```ts
// 1. Repository
export class OrderRepository {
  constructor(private readonly db: Pool) {}

  async findById(id: string): Promise<Order | null> {
    const { rows } = await this.db.query('SELECT * FROM orders WHERE id = $1', [id]);
    return rows[0] ?? null;
  }
}

// 2. Service (Express dan to'liq mustaqil -> unit test yozish oson)
export class OrderService {
  constructor(private readonly orderRepo: OrderRepository) {}

  async getOrderForUser(orderId: string, userId: string): Promise<Order> {
    const order = await this.orderRepo.findById(orderId);
    if (!order || order.userId !== userId) {
      throw new NotFoundError('Order');
    }
    return order;
  }
}

// 3. Controller
export class OrderController {
  constructor(private readonly orderService: OrderService) {}

  getById = async (req: Request, res: Response) => {
    const order = await this.orderService.getOrderForUser(req.params.id, req.user!.id);
    res.json(order);
  };
}
```

E'tibor bering: `getById = async (req, res) => ...` arrow function sifatida yozilgan, chunki `router.get('/:id', orderController.getById)` qilib uzatilganda `this` konteksti yo'qolmasligi kerak.

---

## 2. Dependency Injection: Manual DI vs `awilix` / `tsyringe`

### Manual DI (Composition Root)
Ko'pchilik Express loyihalari uchun eng sodda va shaffof usul — barcha bog'liqliklarni `container.ts` (yoki `app.ts`) faylida qo'lda ulash:

```ts
// container.ts
export function createContainer(db: Pool) {
  const orderRepo = new OrderRepository(db);
  const orderService = new OrderService(orderRepo);
  const orderController = new OrderController(orderService);
  return { orderController };
}
```

Afzalligi: hech qanday dekorator, `reflect-metadata` yoki "sehrli" runtime xatolar yo'q; TypeScript compile vaqtida hamma bog'liqlikni tekshiradi.

### `awilix` / `tsyringe`
Juda katta loyihalarda (50+ servis) har bir konstruktorni qo'lda yig'ish uzun bo'lib ketsa:
- `tsyringe`: Decorator (`@injectable()`) va `reflect-metadata` talab qiladi, NestJS uslubiga yaqin.
- `awilix`: Decorator talab qilmaydi, proxy orqali constructor parametrlarini nomi bo'yicha ulaydi va request-scoped container yaratish oson.

---

## 3. Request-scoped Logging (`AsyncLocalStorage` + `pino-http`)

Loglarda "qaysi xato qaysi so'rovga tegishli?" ekanini bilish uchun har bir so'rovga `requestId` (`correlationId`) beriladi. Uni Service va Repository funksiyalariga parametr qilib (`service.doWork(data, requestId)`) uzatib yurish kodni bulg'aydi.

Node.js ning ichki `AsyncLocalStorage` mexanizmi bu muammoni hal qiladi:

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
import crypto from 'node:crypto';
import pino from 'pino';
import pinoHttp from 'pino-http';

interface RequestContext {
  requestId: string;
  userId?: string;
}

export const als = new AsyncLocalStorage<RequestContext>();
export const baseLogger = pino({ level: process.env.LOG_LEVEL ?? 'info' });

// Logger har doim joriy requestId ni avtomatik qo'shadi
export function getLogger() {
  const ctx = als.getStore();
  return ctx ? baseLogger.child(ctx) : baseLogger;
}

// Middleware
app.use(
  pinoHttp({
    logger: baseLogger,
    genReqId: (req) => (req.headers['x-request-id'] as string) ?? crypto.randomUUID(),
  })
);

app.use((req, _res, next) => {
  als.run({ requestId: String(req.id) }, next);
});
```

Endi istalgan chuqurlikdagi Service yoki Repository ichida `getLogger().info('Order created')` chaqirilsa, logga `requestId` avtomatik tushadi.

### Production xatosi: `app.ts` da `app.listen()` ni chaqirish
`app` ni yaratish (`createApp()`) va serverni portga bog'lash (`server.ts` da `app.listen()`) ni ajratish shart. Aks holda `supertest(app)` bilan integratsion test yozganda har safar haqiqiy port band bo'lib, testlar `EADDRINUSE` xatosi bilan yiqiladi.

---

**Keyingi bo'lim:** [11-production.md](11-production.md) — Performance, Compression, Caching va Graceful Shutdown.
