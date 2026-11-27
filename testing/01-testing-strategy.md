# Bo'lim 1: Testing Piramidasi vs Testing Trophy (Backend Kontekstida)

[← Mundarija](00-index.md) | [Keyingi bo'lim: Unit Testing →](02-unit-testing.md)

Testlashning asosiy maqsadi: production'ga chiqishdan oldin xatoni topish va kodni qo'rqmasdan refactor qilish imkoniyatini berish. Lekin hamma test ham bir xil foyda bermaydi. Noto'g'ri tanlangan strategiya tufayli testlar sekin ishlaydi, tez-tez sinadi (flaky) va jamoa ularni o'chirib tashlashga majbur bo'ladi.

---

## 1. Unit vs Integration vs E2E: Xarajat, Tezlik va Ishonchlilik

Har bir test darajasi uchta ko'rsatkich o'rtasidagi muvozanatdan iborat:

| Jihat | Unit Test | Integration Test | E2E / API Test |
| :--- | :--- | :--- | :--- |
| **Scope** | Bitta funksiya, class yoki modul | Bir nechta modul + real DB/Redis/Broker | To'liq tizim (HTTP -> Service -> DB -> External) |
| **Tezlik** | Millisekundlar (1000 ta test ~1-2s) | Sekundlar (konteyner va I/O bor) | O'nlab sekundlar yoki daqiqalar |
| **Xarajat (yozish/saqlash)** | Past | O'rtacha | Yuqori (setup, seed, flakiness) |
| **Ishonchlilik (Confidence)** | Past/O'rtacha (SQL va tarmoqni tekshirmaydi) | Yuqori (real integratsiyani ko'radi) | Eng yuqori (foydalanuvchi oqimini tekshiradi) |

Backend tizimlarida ko'p xatolar kodning ichidagi matematikada emas, chegaralarda (boundaries) chiqadi: SQL so'rovining noto'g'ri yozilishi, JSON serializatsiya, Redis TTL, tranzaksiya izolyatsiyasi yoki HTTP status kodlar.

---

## 2. Testing Piramidasi vs Testing Trophy

```text
   Testing Piramidasi               Testing Trophy (Backend uchun)
          /\                                   ___
         /E2E\                                /E2E\
        /-----\                              /-----\
       /Integr.\                            /       \
      /---------\                          / Integr. \
     /   Unit    \                        /-----------\
    /-------------\                      /    Unit     \
                                        /---------------\
                                       / Static Analysis \
```

**Testing Piramidasi** (Mike Cohn) ko'p unit test, kamroq integration va juda kam E2E yozishni taklif qiladi. Bu model algoritmik kutubxonalar uchun yaxshi ishlaydi.

**Testing Trophy** (Kent C. Dodds) esa zamonaviy backend API'lar uchun ancha amaliy:
1. **Static Analysis:** TypeScript (`strict: true`), ESLint, Prisma/Zod schema tekshiruvlari. Bu xatolarning katta qismini test yozmasdan ushlaydi.
2. **Unit Tests:** Murakkab biznes qoidalari, narx hisoblash, state machine, parserlar.
3. **Integration Tests (eng katta qism):** Controller -> Service -> Real PostgreSQL/Redis oqimi. Testcontainers va tezkor NVMe disklar sabab integration testlar bugun ancha tezlashgan.
4. **E2E Tests:** Eng kritik biznes oqimlari (ro'yxatdan o'tish, to'lov, buyurtma yaratish) uchun kam sonli, lekin to'liq testlar.

---

## 3. Sociable vs Solitary Unit Tests

Unit testing ichida ikki xil maktab bor:

- **Solitary (London school):** Test qilinayotgan classning barcha bog'liqliklari (hatto ichki domain servislari ham) mock qilinadi. Test tez, xato qayerdaligini aniq ko'rsatadi, lekin refactor paytida ichki struktura o'zgarsa ham test sinaveradi.
- **Sociable (Classicist / Detroit school):** Faqat tashqi chegaralar (DB, HTTP client, email provider, clock) almashtiriladi. Ichki helper va value object'lar real holatda ishlaydi.

```ts
// Solitary: OrderService ichidagi TaxCalculator ham mock qilingan
const mockTax = { calculate: vi.fn().mockReturnValue(1200) };
const service = new OrderService(mockRepo, mockTax);

// Sociable: TaxCalculator real, faqat OrderRepository fake/in-memory
const service = new OrderService(new InMemoryOrderRepo(), new TaxCalculator());
```

Backend'da **Sociable** yondashuv foydaliroq: siz `TaxCalculator` ni alohida refactor qilsangiz, `OrderService` testi sinmaydi, faqat xatti-harakat (behavior) o'zgarganda sinadi.

---

## 4. Code Coverage: Nega 100% Sifat Kafolati Emas?

Coverage turlari:
- **Line coverage:** Nechta qator bajarildi.
- **Branch coverage:** `if/else`, `switch`, `&&/||` shoxlarining nechtasi tekshirildi.
- **Function coverage:** Nechta funksiya chaqirildi.

100% line coverage bo'lsa ham kodda jiddiy bug bo'lishi mumkin:

```ts
function applyDiscount(price: number, percent: number): number {
  return price - (price * percent) / 100;
}

// Test faqat bitta holatni tekshiradi, lekin coverage 100%:
expect(applyDiscount(1000, 10)).toBe(900);
```

Bu test `percent < 0`, `percent > 100`, `price < 0` yoki float yaxlitlash (`0.1 + 0.2`) muammolarini umuman tekshirmaydi. Qolaversa, `assert` yozmasdan shunchaki funksiyani chaqirib qo'yish ham 100% coverage beradi.

Coverage ko'rsatkichidan **maqsad** sifatida emas, **qaysi muhim branch'lar testdan chetda qolganini ko'rish** vositasi sifatida foydalaning. Odatda domain qatlami uchun 80-90% branch coverage yetarli, 100% ga intilish esa keraksiz getter/setter testlariga olib keladi.

---

[← Mundarija](00-index.md) | [Keyingi bo'lim: Unit Testing →](02-unit-testing.md)
