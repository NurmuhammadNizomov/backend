# Bo'lim 7: API / E2E Testing (Supertest, Fastify Inject) va Test Data Boshqaruvi

[← Oldingi bo'lim: Testcontainers](06-testcontainers.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Async Testing →](08-async-testing.md)

HTTP API testlari dastur tashqi dunyoga qanday javob berishini tekshiradi: routing, middleware, auth guard, validation pipe (Zod/Joi), error handler va JSON formati.

---

## 1. `supertest` vs `fastify.inject`

Backend framework'ga qarab HTTP so'rovlarni ikki xil usulda yuborish mumkin:

- **TCP Socket ochmasdan (`fastify.inject`):** Light-my-request orqali so'rovni to'g'ridan-to'g'ri Fastify routeriga yuboradi. Port band qilmaydi, tez ishlaydi.
- **Haqiqiy HTTP socket orqali (`supertest`):** Express, NestJS yoki ko'pgina Node serverlar uchun ishlatiladi. Ephemeral port ochib so'rov yuboradi va yopadi.

```ts
// Fastify inject misoli
import { buildApp } from '../src/app';

describe('POST /api/v1/orders', () => {
  let app: ReturnType<typeof buildApp>;

  beforeAll(async () => {
    app = buildApp({ db });
    await app.ready();
  });

  afterAll(async () => {
    await app.close();
  });

  it('noto\'g\'ri payload bilan 400 qaytaradi', async () => {
    const res = await app.inject({
      method: 'POST',
      url: '/api/v1/orders',
      headers: { authorization: `Bearer ${testToken}` },
      payload: { items: [] },
    });

    expect(res.statusCode).toBe(400);
    expect(res.json()).toMatchObject({
      error: 'VALIDATION_ERROR',
    });
  });
});
```

Muhim qoida: API testlarda **haqiqiy validation va error middleware** yoqilgan bo'lishi kerak. Aks holda `400 Bad Request` o'rniga `500 Internal Server Error` ketayotganini sezmay qolasiz.

---

## 2. Auth Tokenlar va Test Data Factories

Har bir testda qo'lda 30 qatorlik JSON obyekt yozish testlarni o'qib bo'lmaydigan holga keltiradi. Buning o'rniga **Factory / Builder Pattern** (`fishery` kutubxonasi yoki oddiy funksiya) ishlatiladi:

```ts
// tests/factories/user.factory.ts
import { Factory } from 'fishery';
import { randomUUID } from 'node:crypto';

interface UserRecord {
  id: string;
  email: string;
  role: 'USER' | 'ADMIN';
  isVerified: boolean;
}

export const userFactory = Factory.define<UserRecord>(({ sequence }) => ({
  id: randomUUID(),
  email: `user-${sequence}-${randomUUID().slice(0, 6)}@example.com`,
  role: 'USER',
  isVerified: true,
}));

// Testda faqat kerakli maydonni o'zgartiramiz:
const admin = userFactory.build({ role: 'ADMIN' });
```

### Auth Tokenlar Bilan Ishlash
- **Unit/API testlar:** Test muhitida `jwt.sign({ sub: user.id, role: user.role }, TEST_JWT_SECRET)` helper yozib to'g'ridan-to'g'ri token yarating. Har testda `/login` endpointiga so'rov yuborish shart emas.
- **Auth flow testi:** `/login`, `/refresh`, `/logout` endpointlarining o'zi uchun alohida 3-4 ta integration test yozish kifoya.

---

## 3. Tashqi HTTP API'larni Mock Qilish (`msw` / `nock` / `undici`)

Sizning backend Stripe, Payme, Telegram Bot API yoki tashqi kuryerlik servisiga HTTP so'rov yuborsa, test paytida real internetga chiqish xato (sekin, rate-limit, internet yo'q bo'lishi mumkin).

**`undici` `MockAgent` (Node.js native `fetch` uchun):**

```ts
import { MockAgent, setGlobalDispatcher } from 'undici';

const mockAgent = new MockAgent();
mockAgent.disableNetConnect(); // Haqiqiy tarmoqqa chiqishni taqiqlaydi!
setGlobalDispatcher(mockAgent);

const paymeMock = mockAgent.get('https://checkout.paycom.uz');
paymeMock
  .intercept({ path: '/api/receipts', method: 'POST' })
  .reply(200, { result: { receipt_id: 'rcpt_123' } });
```

`disableNetConnect()` yoqilishi juda muhim: agar kod kutilmagan tashqi URL ga so'rov yuborib yuborsa, test darhol yiqiladi va siz bundan xabar topasiz.

Agar `axios` yoki aralash HTTP kutubxonalar ishlatilsa, **MSW (Mock Service Worker)** eng yaxshi tanlov, chunki u Node tarmoq qatlamini tutib oladi va kod qaysi HTTP client ishlatishidan qat'i nazar ishlaydi.

---

[← Oldingi bo'lim: Testcontainers](06-testcontainers.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Async Testing →](08-async-testing.md)
