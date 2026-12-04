# Bo'lim 12: Testing NestJS: Unit, Integration va E2E OverrideProvider

NestJS DI container test yozishni osonlashtirish uchun yaratilgan, lekin noto'g'ri yondashuv testlarni juda sekin (har bir unit testda butun `AppModule` ni ko'tarish) yoki mo'rt (real DB siz faqat mocklarga tayanib qolish) qilib qo'yadi.

---

## 1. Unit Testing: DI Container'siz vs `Test.createTestingModule()`

### Sof Unit Test (Eng tez usul)
Agar servisni tekshirayotgan bo'lsangiz, ko'pincha `Test.createTestingModule()` ham shart emas. Servis konstruktoriga mock obyektlarni to'g'ridan-to'g'ri uzatish mumkin:

```typescript
describe('OrdersService', () => {
  let service: OrdersService;
  let repo: jest.Mocked<OrderRepository>;

  beforeEach(() => {
    repo = {
      findById: jest.fn(),
      save: jest.fn(),
    } as unknown as jest.Mocked<OrderRepository>;

    service = new OrdersService(repo);
  });

  it('mavjud bo\'lmagan buyurtma uchun NotFoundException tashlaydi', async () => {
    repo.findById.mockResolvedValue(null);
    await expect(service.confirm('missing-id')).rejects.toThrow(NotFoundException);
  });
});
```

Bu usul millisekundlarda ishlaydi va DI overhead'i yo'q.

### `Test.createTestingModule()` qachon kerak?
Agar modul ichidagi bir nechta providerlar o'zaro bog'liqligini, custom providerlarni yoki `useMocker` bilan avtomatik mocklashni tekshirmoqchi bo'lsangiz:

```typescript
const moduleRef = await Test.createTestingModule({
  providers: [
    OrdersService,
    {
      provide: OrderRepository,
      useValue: { findById: jest.fn(), save: jest.fn() },
    },
  ],
}).compile();

const service = moduleRef.get(OrdersService);
```

---

## 2. `.overrideProvider()`, `.overrideGuard()` va E2E Testing (`supertest`)

E2E (End-to-End) testlar haqiqiy HTTP qatlamini (`ValidationPipe`, `Guards`, `Interceptors`, `ExceptionFilters`, `Controller`, `Service`, `Database`) birgalikda tekshiradi.

Ko'pincha E2E testda tashqi to'lov tizimi (Stripe) yoki Auth guardni almashtirish, lekin qolgan hamma narsani real qoldirish kerak bo'ladi. Buning uchun `.overrideProvider()` va `.overrideGuard()` ishlatiladi:

```typescript
import { Test } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';
import { StripeClient } from '../src/payments/stripe.client';
import { JwtAuthGuard } from '../src/auth/jwt-auth.guard';

describe('Orders (e2e)', () => {
  let app: INestApplication;

  const mockStripe = {
    charge: jest.fn().mockResolvedValue({ id: 'ch_123', status: 'succeeded' }),
  };

  beforeAll(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule],
    })
      .overrideProvider(StripeClient)
      .useValue(mockStripe)
      .overrideGuard(JwtAuthGuard)
      .useValue({
        canActivate: (ctx) => {
          const req = ctx.switchToHttp().getRequest();
          req.user = { id: 'user-1', role: 'CUSTOMER' };
          return true;
        },
      })
      .compile();

    app = moduleFixture.createNestApplication();
    // MUHIM: main.ts dagi global konfiguratsiyani testda ham qo'llash shart!
    app.useGlobalPipes(
      new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }),
    );
    await app.init();
  });

  afterAll(async () => {
    await app.close(); // DB pool va serverni yopish
  });

  it('POST /orders noto\'g\'ri body uchun 400 qaytaradi', async () => {
    await request(app.getHttpServer())
      .post('/orders')
      .send({ amount: -100, extraField: 'hack' })
      .expect(400);
  });
});
```

### Production Pitfall: `main.ts` sozlamalarini E2E testda unutish

`Test.createTestingModule().compile()` chaqirilganda `main.ts` fayli ishga tushmaydi! Agar `ValidationPipe` yoki `ClassSerializerInterceptor` `main.ts` da `app.useGlobalPipes()` bilan ulangan bo'lsa, E2E testda ular ishlamaydi.
**Yechim:** Global pipe, filter va interceptorlarni `AppModule` ichida `APP_PIPE`, `APP_FILTER`, `APP_INTERCEPTOR` tokenlari bilan ulang yoki ularni umumiy `configureApp(app)` funksiyasiga chiqarib, ham `main.ts`, ham E2E testda chaqiring.

---

## 3. Testcontainers bilan Real Database Testlari

SQL so'rovlarni, migratsiyalarni, constraint va transactionlarni SQLite yoki mock repository bilan tekshirish xavfli (masalan, PostgreSQL `JSONB` yoki `FOR UPDATE` SQLite da ishlamaydi).

`testcontainers` kutubxonasi har bir test suite uchun avtomatik ravishda haqiqiy PostgreSQL / Redis Docker konteynerini ko'taradi va test tugagach o'chiradi:

```typescript
import { PostgreSqlContainer, StartedPostgreSqlContainer } from '@testcontainers/postgresql';

let container: StartedPostgreSqlContainer;

beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:18-alpine').start();
  process.env.DATABASE_URL = container.getConnectionUri();
  // Bu yerda migratsiyalarni yurgizish va Test.createTestingModule() qilish mumkin
}, 60000);

afterAll(async () => {
  await app?.close();
  await container?.stop();
});
```

### Production Pitfall: `afterAll` da `app.close()` ni unutish

Agar `afterAll` da `await app.close()` chaqirilmasa, PostgreSQL `Pool` yoki Redis client ochiq qoladi va Jest testlar tugagandan keyin chiqib ketolmay `"Jest did not exit one second after the test run has completed"` xatosini beradi.

---

Kurs yakuni. Interview tayyorgarligi uchun: [Interview Savollari](interview/00-index.md)
