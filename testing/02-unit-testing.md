# Bo'lim 2: Unit Testing — Pure Domain Logic, Isolation va Determinizm

[← Oldingi bo'lim: Testing Strategiyasi](01-testing-strategy.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Test Doubles →](03-test-doubles.md)

Yaxshi unit test uchta talabga javob berishi kerak: **tez**, **izolyatsiyalangan** va **deterministic** (har safar bir xil natija beradigan). Agar test ba'zan o'tib, ba'zan yiqilsa, unga ishonch yo'qoladi.

---

## 1. AAA (Arrange-Act-Assert) Strukturasi

Har bir test uchta aniq qismdan iborat bo'lishi o'qishni osonlashtiradi:

```ts
import { describe, it, expect } from 'vitest';
import { Wallet } from './wallet';

describe('Wallet.withdraw', () => {
  it('balans yetarli bo\'lganda mablag\'ni yechadi', () => {
    // Arrange: boshlang'ich holatni tayyorlash
    const wallet = new Wallet(100_000);

    // Act: tekshirilayotgan amalni bajarish
    wallet.withdraw(35_000);

    // Assert: natijani tekshirish
    expect(wallet.balance).toBe(65_000);
  });

  it('balans yetarli bo\'lmaganda xato qaytaradi', () => {
    const wallet = new Wallet(10_000);

    expect(() => wallet.withdraw(25_000)).toThrow('Insufficient funds');
  });
});
```

Qoida: bitta test ichida bitta mantiqiy ssenariyni tekshiring. Bir nechta `Act` va `Assert` bloklarini aralashtirib yuborsangiz, test yiqilganda qaysi qadam buzilganini topish qiyinlashadi.

---

## 2. Deterministic Testlar: Vaqt, Random va UUID

Real kod ko'pincha `Date.now()`, `new Date()`, `Math.random()` yoki `crypto.randomUUID()` ga tayanadi. Testda bularni nazorat qilmasangiz, test kechasi soat 23:59 da yoki boshqa timezone'da yiqiladi.

### Vaqtni boshqarish (`useFakeTimers`)

```ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
import { Subscription } from './subscription';

describe('Subscription.isExpired', () => {
  beforeEach(() => {
    vi.useFakeTimers();
    vi.setSystemTime(new Date('2026-05-01T10:00:00Z'));
  });

  afterEach(() => {
    vi.useRealTimers();
  });

  it('muddat tugagandan keyin expired qaytaradi', () => {
    const sub = Subscription.createTrial(7); // 7 kunlik trial
    expect(sub.isExpired()).toBe(false);

    // Vaqtni 8 kunga oldinga suramiz
    vi.advanceTimersByTime(8 * 24 * 60 * 60 * 1000);
    expect(sub.isExpired()).toBe(true);
  });
});
```

### Dependency Injection orqali Clock va ID Generator

`vi.useFakeTimers()` dan ham tozaroq usul: vaqt va ID generatsiyasini interfeys orqali uzatish.

```ts
export interface Clock {
  now(): Date;
}

export class CouponService {
  constructor(private readonly clock: Clock) {}

  isValid(expiresAt: Date): boolean {
    return this.clock.now().getTime() <= expiresAt.getTime();
  }
}

// Testda:
const fixedClock: Clock = { now: () => new Date('2026-05-01T12:00:00Z') };
const service = new CouponService(fixedClock);
```

Shu usul bilan `Math.random()` yoki `randomUUID()` ham deterministic qiymat qaytaradigan interfeys ortiga olinadi.

---

## 3. Table-Driven / Parameterized Tests

Bir xil funksiyani 6-10 xil kirish qiymati bilan tekshirish uchun nusxa ko'chirish (copy-paste) o'rniga `it.each` ishlatiladi:

```ts
describe('calculateDeliveryFee', () => {
  it.each([
    { distanceKm: 1, weightKg: 2, expected: 10_000 },
    { distanceKm: 5, weightKg: 2, expected: 18_000 },
    { distanceKm: 5, weightKg: 12, expected: 28_000 },
    { distanceKm: 0, weightKg: 1, expected: 10_000 },
  ])(
    'masofa=$distanceKm km, vazn=$weightKg kg -> $expected so\'m',
    ({ distanceKm, weightKg, expected }) => {
      expect(calculateDeliveryFee(distanceKm, weightKg)).toBe(expected);
    }
  );
});
```

Afzalligi: yangi edge-case qo'shish bitta qator bilan hal bo'ladi va test hisobotida har bir holat alohida ko'rinadi.

---

## 4. Jest vs Vitest vs `node:test`

Node.js backend loyihalarida test runner tanlash loyiha talabiga bog'liq:

| Xususiyat | Jest | Vitest | `node:test` (Built-in) |
| :--- | :--- | :--- | :--- |
| **ESM (ECMAScript Modules)** | Eksperimental (`--experimental-vm-modules`), muammoli | Native, muammosiz | Native, muammosiz |
| **TypeScript** | `ts-jest` yoki `babel` sozlash kerak | Out-of-the-box (esbuild/oxc) | Node 22.6+ (`--experimental-strip-types`) |
| **Tezlik** | Katta loyihalarda sekinlashadi | Juda tez (Vite transform + workerlar) | Eng yengil va tez |
| **Mocking / Timers API** | Boy ekotizim | Jest API bilan deyarli bir xil | Oddiy (`mock.fn`, `mock.timers`) |
| **Qachon tanlanadi** | Eski loyihalar, NestJS default shabloni | Zamonaviy TypeScript backendlar | Tashqi dependency'siz kichik kutubxona/servislar |

Yangi TypeScript backend boshlayotgan bo'lsangiz, **Vitest** eng qulay tanlov: Jest sintaksisini saqlagan holda ESM va TS muammolarisiz ishlaydi.

---

[← Oldingi bo'lim: Testing Strategiyasi](01-testing-strategy.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: Test Doubles →](03-test-doubles.md)
