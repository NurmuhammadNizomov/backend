# Bo'lim 4: TDD (Test-Driven Development) — Red-Green-Refactor Amaliyotda

[← Oldingi bo'lim: Test Doubles](03-test-doubles.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Integration Testing →](05-integration-testing.md)

TDD test yozish texnikasi bo'lishi bilan birga, kod dizaynini boshqarish usulidir. Koddan oldin test yozilganda, siz funksiyaning ichki tuzilishini emas, tashqi interfeysini (API'sini) birinchi o'ylaysiz.

---

## 1. Red → Green → Refactor Sikli

```text
  [1. RED]    Ishlamaydigan (yiqiladigan) kichik test yozing
     │
     ▼
  [2. GREEN]  Testdan o'tish uchun eng minimal kodni yozing
     │
     ▼
  [3. REFACTOR] Testlar yashil turgan holda kodni tozalang, dublikatlarni oling
     │
     └──────────────────────────────────────────────────────┐
                                                            ▼
                                                       Keyingi talab
```

### Amaliy misol: Promo-kod chegirmasi

**1-qadam (RED):** Birinchi talab: promo-kod summani foizda kamaytiradi.

```ts
// discount.test.ts
it('foizli promo-kod summani kamaytiradi', () => {
  expect(applyPromo(100_000, { type: 'PERCENT', value: 20 })).toBe(80_000);
});
```
Test yiqiladi, chunki `applyPromo` hali yo'q.

**2-qadam (GREEN):** Eng sodda yechim:

```ts
export function applyPromo(amount: number, promo: { type: 'PERCENT'; value: number }): number {
  return amount - (amount * promo.value) / 100;
}
```

**3-qadam (RED -> GREEN -> REFACTOR):** Endi cheklov qo'shamiz: maksimal chegirma (`maxDiscount`) dan oshmasligi kerak va summa manfiy bo'lmaydi.

```ts
it('chegirma maxDiscount dan oshmaydi', () => {
  expect(
    applyPromo(500_000, { type: 'PERCENT', value: 50, maxDiscount: 100_000 })
  ).toBe(400_000);
});

it('fiksirlangan chegirma summadan katta bo\'lsa 0 qaytaradi', () => {
  expect(applyPromo(30_000, { type: 'FIXED', value: 50_000 })).toBe(0);
});
```

Endi ikkala testni qanoatlantiradigan toza kod yozamiz:

```ts
type Promo =
  | { type: 'PERCENT'; value: number; maxDiscount?: number }
  | { type: 'FIXED'; value: number };

export function applyPromo(amount: number, promo: Promo): number {
  if (amount <= 0) return 0;

  let discount = promo.type === 'PERCENT'
    ? Math.floor((amount * promo.value) / 100)
    : promo.value;

  if (promo.type === 'PERCENT' && promo.maxDiscount !== undefined) {
    discount = Math.min(discount, promo.maxDiscount);
  }

  return Math.max(0, amount - discount);
}
```

---

## 2. Qachon TDD Juda Foydali, Qachon Ortiqcha?

TDD ni hamma joyda majburiy qilish jamoani sekinlashtiradi. Qayerda qo'llash kerakligini bilish muhim:

**TDD juda yaxshi ishlaydigan joylar:**
- **Moliyaviy hisob-kitoblar va billing:** Komissiya, soliq, valyuta konvertatsiyasi, bo'lib to'lash jadvali.
- **State machine'lar:** Buyurtma holatlari (`CREATED -> PAID -> SHIPPED -> DELIVERED`), ruxsat etilmagan o'tishlarni bloklash.
- **Murakkab validatsiya va parserlar:** CSV/Webhook parser, cron expression, narxlash qoidalari.
- **Bug fix:** Xatoni tuzatishdan oldin aynan o'sha bugni takrorlaydigan test yozing (regression test), keyin fix qiling.

**TDD ortiqcha bo'ladigan joylar:**
- **Eksperimental prototiplash (Spike):** Talab hali aniq emas, arxitektura bir kunda 3 marta o'zgarayotgan paytda avval kod yozib sinab ko'rish tezroq.
- **Oddiy CRUD va boilerplate:** Ma'lumotni bazadan olib JSON qilib qaytaradigan oddiy endpointlar (bular uchun integration/API test samaraliroq).
- **Tashqi SDK bilan dastlabki integratsiya:** API qanday javob qaytarishini hali bilmaganingizda avval real so'rov yuborib ko'rish kerak.

---

[← Oldingi bo'lim: Test Doubles](03-test-doubles.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Integration Testing →](05-integration-testing.md)
