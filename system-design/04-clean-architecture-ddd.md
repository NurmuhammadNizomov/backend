# Bo'lim 4: Clean Architecture, Hexagonal (Ports & Adapters), SOLID va DDD

Katta backend loyihalarda asosiy muammo kod hajmi emas, balki biznes mantiqning ma'lumotlar bazasi, HTTP framework yoki tashqi API larga qorishib ketishidir.

---

## 1. Clean Architecture va Dependency Rule

Clean Architecture (va unga yaqin Hexagonal / Ports & Adapters) tizimni konsentrik qatlamlarga ajratadi. Yagona qat'iy qoida (**Dependency Rule**): **ichki qatlamlar tashqi qatlamlarni bilmasligi kerak**.

1. **Domain (Entities & Value Objects)**: Sof biznes qoidalari. Hech qanday framework (`express`, `nestjs`), ORM (`prisma`, `typeorm`) yoki DB driver import qilmaydi.
2. **Application (Use Cases)**: Foydalanuvchi ssenariylarini boshqaradi (`CreateOrderUseCase`). Tashqi dunyo bilan faqat **Portlar (Interfeyslar)** orqali gaplashadi (`OrderRepository`, `PaymentGateway`).
3. **Infrastructure (Adapters)**: Portlarning real implementatsiyasi (`PostgresOrderRepository`, `StripePaymentAdapter`, `RedisCache`).
4. **Presentation (Delivery)**: HTTP Controller, gRPC handler, GraphQL resolver, CLI. Kiruvchi ma'lumotni validatsiya qilib Use Case ga uzatadi.

```text
Presentation -> Application -> Domain <- Infrastructure (implements Application ports)
```

---

## 2. DDD (Domain-Driven Design) Asosiy Tushunchalari

- **Entity**: O'zining unikal identifikatoriga (`id`) ega va vaqt o'tishi bilan holati o'zgaradigan obyekt (`User`, `Order`, `Trip`).
- **Value Object**: Identifikatori yo'q, faqat qiymati bilan aniqlanadigan va **immutable** obyekt (`Money`, `Email`, `Coordinates`). `Money(100, 'UZS')` bilan boshqa `Money(100, 'UZS')` teng hisoblanadi. Pul hisob-kitobida `float` o'rniga integer (tiyin/cent) saqlovchi `Money` Value Object ishlatish yaxlitlash xatolarini yo'qotadi.
- **Aggregate va Aggregate Root**: Birgalikda bitta tranzaksion birlik sifatida saqlanadigan Entitylar guruhi. Tashqaridan faqat **Aggregate Root** (masalan, `Order`) orqali murojaat qilinadi (`order.addItem(...)`), `OrderItem` ga to'g'ridan-to'g'ri tegilmaydi. Bu biznes invariantlarni (masalan, "bekor qilingan buyurtmaga mahsulot qo'shib bo'lmaydi") kafolatlaydi.
- **Domain Events**: Domain ichida muhim biznes hodisa yuz berganda chiqariladigan obyekt (`OrderPaid`, `TripCompleted`).

---

## 3. Anemic Domain Model vs Rich Domain Model

- **Anemic Domain Model**: Entitylar faqat `getter`/`setter` (yoki TypeScript `interface`) dan iborat, barcha biznes mantiq esa katta `OrderService` ichida yoziladi. Kichik CRUD loyihalarda tez yoziladi, lekin murakkab tizimlarda mantiq turli servislarga sochilib ketadi.
- **Rich Domain Model**: Biznes qoidalari va holat o'zgarishlari bevosita Entity metodlari ichida (`order.cancel()`, `order.pay()`) joylashadi. Servislar esa faqat DB dan yuklash, Entity metodini chaqirish va saqlashni koordinatsiya qiladi.

```ts
// Rich Domain Model misoli
export class Order {
  private constructor(
    public readonly id: string,
    private status: 'PENDING' | 'PAID' | 'CANCELLED'
  ) {}

  cancel(): void {
    if (this.status === 'PAID') {
      throw new Error("To'langan buyurtmani bekor qilib bo'lmaydi");
    }
    this.status = 'CANCELLED';
  }
}
```

---

**Keyingi bo'lim:** [05-api-protocols.md](05-api-protocols.md) — REST, GraphQL, gRPC, WebSockets va SSE taqqoslovi.
