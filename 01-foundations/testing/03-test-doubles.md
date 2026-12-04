# Bo'lim 3: Test Doubles — Dummy, Stub, Spy, Mock va Fake'lar

[← Oldingi bo'lim: Unit Testing](02-unit-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: TDD →](04-tdd.md)

Amaliyotda hamma test double turlarini bitta so'z bilan "mock" deb atashadi. Lekin Gerard Meszaros tasnifidagi 5 ta tushunchani farqlash testlarni toza va chidamli yozishga yordam beradi.

---

## 1. Beshta Test Double Ta'rifi

1. **Dummy:** Faqat funksiya signaturasi talab qilgani uchun uzatiladigan bo'sh obyekt. Testda hech qachon ishlatilmaydi.
   ```ts
   const dummyLogger = {} as Logger;
   ```
2. **Stub:** Oldindan tayyorlangan javobni qaytaradigan obyekt. State yoki mantiq saqlamaydi.
   ```ts
   const exchangeRateStub: ExchangeRateClient = {
     getUsdToUzs: async () => 12_800,
   };
   ```
3. **Spy:** Real obyekt yoki funksiyani o'rab olib, u necha marta va qanday argumentlar bilan chaqirilganini yozib boradi.
   ```ts
   const sendSpy = vi.spyOn(emailService, 'sendWelcome');
   await userService.register('ali@example.com');
   expect(sendSpy).toHaveBeenCalledWith('ali@example.com');
   ```
4. **Mock:** Oldindan kutilgan chaqiruvlarni (expectations) belgilaydigan va test oxirida shu chaqiruvlar bajarilganini tekshiradigan obyekt.
5. **Fake:** Haqiqiy implementatsiyaning soddalashtirilgan, lekin ishlaydigan varianti (masalan, PostgreSQL o'rniga `Map` bilan ishlaydigan `InMemoryUserRepository`).

---

## 2. Over-Mocking Xavfi

Eng ko'p uchraydigan anti-pattern: test qilinayotgan metod ichidagi har bir qadamni mock qilib, aslida hech narsani tekshirmaslik.

```ts
// Yomon test: implementation details'ga bog'lanib qolgan
it('buyurtma yaratadi', async () => {
  mockRepo.findById.mockResolvedValue(user);
  mockPricing.calc.mockReturnValue(50_000);
  mockRepo.save.mockResolvedValue({ id: '1', total: 50_000 });

  await orderService.create('u1', items);

  expect(mockRepo.findById).toHaveBeenCalledBefore(mockPricing.calc);
  expect(mockRepo.save).toHaveBeenCalledTimes(1);
});
```

Bu testdagi muammolar:
- Agar siz ertaga `findById` o'rniga `findActiveUser` metodini ishlatsangiz, biznes mantiq to'g'ri ishlasa ham test sinadi (**fragile test**).
- Agar `mockPricing.calc` ning real kodida bug bo'lsa, test buni sezmaydi, chunki u `50_000` ni o'zingiz yozib qo'ygansiz.

Qoida: **Faqat o'zingiz egalik qilmaydigan yoki sekin/nondeterministic chegaralarni** (tashqi HTTP API, payment gateway, email sender, DB) almashtiring. Ichki domain obyektlarini real holatda ishlating.

---

## 3. In-Memory Repository Fake Yozish

Mock'lar bilan `mockResolvedValue` zanjirini yozgandan ko'ra, bitta toza **Fake** repository yozib, uni barcha service testlarida ishlatish ancha ishonchli.

```ts
export interface Order {
  id: string;
  userId: string;
  status: 'PENDING' | 'PAID' | 'CANCELLED';
  total: number;
}

export interface OrderRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order | null>;
  findByUser(userId: string): Promise<Order[]>;
}

export class InMemoryOrderRepository implements OrderRepository {
  private store = new Map<string, Order>();

  async save(order: Order): Promise<void> {
    // Reference mutatsiyasini oldini olish uchun clone qilamiz
    this.store.set(order.id, { ...order });
  }

  async findById(id: string): Promise<Order | null> {
    const order = this.store.get(id);
    return order ? { ...order } : null;
  }

  async findByUser(userId: string): Promise<Order[]> {
    return [...this.store.values()]
      .filter((o) => o.userId === userId)
      .map((o) => ({ ...o }));
  }
}
```

E'tibor bering: `InMemoryOrderRepository` ichida `{ ...order }` qilib nusxa olingan. Aks holda testdagi kod va servis bitta JS obyekt reference'ini o'zgartirib, real DB'da uchramaydigan holatni yashirib qo'yadi.

Shuningdek, Fake va Real PostgreSQL repository bir xil kontraktni bajarishini tekshirish uchun **Contract Test Suite** yozish mumkin: bitta test to'plami ham `InMemoryOrderRepository`, ham `PostgresOrderRepository` ustida yuritiladi.

---

[← Oldingi bo'lim: Unit Testing](02-unit-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: TDD →](04-tdd.md)
