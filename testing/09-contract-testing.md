# Bo'lim 9: Contract Testing (Pact / OpenAPI Schema Testing)

[← Oldingi bo'lim: Async Testing](08-async-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Load Testing →](10-load-testing.md)

Mikroservislar ko'payganda ikkita muammo chiqadi:
1. Barcha servislarni bitta muhitda ko'tarib E2E test qilish juda sekin va flaky.
2. Har bir servis boshqasini shunchaki mock qilsa, Provider (API beruvchi) maydon nomini `price` dan `totalAmount` ga o'zgartirganda Consumer (API oluvchi) testlari o'taveradi, lekin production'da tizim qulaydi.

**Contract Testing** bu muammoni hal qiladi: ikkala tomon ham bir-birini ishga tushirmasdan, umumiy shartnoma (contract) ga mosligini tekshiradi.

---

## 1. Consumer-Driven Contract Testing (Pact)

Pact da shartnomani **Consumer** belgilaydi ("mengacha yetib keladigan javobda mana shu maydonlar bo'lishi shart"):

```text
1. [Consumer Test]  ──> Mock Provider bilan test yuritadi ──> pact.json yaratiladi
                                                                     │
2. [Pact Broker]    <── pact.json yuklanadi ─────────────────────────┘
         │
3. [Provider CI]    ──> pact.json ni olib, real Provider API da qayta ijro etadi
```

### Consumer Tomoni (Order Service -> Payment Service)

```ts
import { PactV3, MatchersV3 } from '@pact-foundation/pact';

const provider = new PactV3({
  consumer: 'OrderService',
  provider: 'PaymentService',
});

it('to\'lov holatini oladi', async () => {
  await provider
    .given('tx_123 to\'lovi muvaffaqiyatli yakunlangan')
    .uponReceiving('to\'lov holati so\'rovi')
    .withRequest({ method: 'GET', path: '/payments/tx_123' })
    .willRespondWith({
      status: 200,
      body: {
        id: MatchersV3.string('tx_123'),
        status: MatchersV3.regex('PAID|PENDING|FAILED', 'PAID'),
        amount: MatchersV3.integer(50000),
      },
    })
    .executeTest(async (mockServer) => {
      const client = new PaymentClient(mockServer.url);
      const res = await client.getStatus('tx_123');
      expect(res.status).toBe('PAID');
    });
});
```

E'tibor bering: biz aniq qiymatga emas, **tip va formatga** (`MatchersV3.integer`, `regex`) bog'lanamiz.

### Provider Tomoni (Payment Service CI)
Payment Service o'zining CI pipeline'ida `Verifier` ni ishga tushiradi. U `pact.json` dagi barcha so'rovlarni real Payment Service'ga yuboradi. Agar Payment Service dasturchisi `status` maydonini olib tashlasa yoki nomini o'zgartirsa, Payment Service'ning o'z CI'si yiqiladi (production'ga chiqmasdan oldin).

---

## 2. OpenAPI / AsyncAPI Schema Validation Testlari

Agar jamoangizda Pact Broker ko'tarish ortiqcha bo'lsa, **OpenAPI (Swagger)** yoki **AsyncAPI** (Kafka/RabbitMQ eventlari uchun) schema'si asosida contract tekshirish ancha yengil muqobil hisoblanadi.

- **Provider tekshiruvi:** API testlarida qaytgan har bir response haqiqatan ham `openapi.yaml` dagi schema'ga mos kelishini tekshirish (`jest-openapi` yoki `ajv` orqali).
- **Breaking Change Detection (`oasdiff`):** CI da `main` branchdagi `openapi.yaml` bilan PR dagi `openapi.yaml` solishtiriladi. Agar majburiy maydon o'chirilgan yoki tipi o'zgargan bo'lsa, CI xato beradi.

```bash
# CI da OpenAPI breaking changes tekshiruvi
oasdiff breaking origin/main:openapi.yaml ./openapi.yaml
```

Bu usul ayniqsa tashqi mijozlar (mobile ilova, partnerlar) ishlatadigan public REST API'lar uchun qulay.

---

[← Oldingi bo'lim: Async Testing](08-async-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Load Testing →](10-load-testing.md)
