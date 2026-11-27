# Bo'lim 11: Mutation Testing, Flaky Tests va CI'da Tezkor Test Pipeline

[← Oldingi bo'lim: Load Testing](10-load-testing.md) | [Mundarija](00-index.md)

Testlar soni mingdan oshganda ikkita yangi muammo paydo bo'ladi: testlarning haqiqatan ham xatolarni ushlashiga ishonch (quality) va CI'da kutish vaqti (speed).

---

## 1. Mutation Testing (`Stryker`)

1-bo'limda ko'rganimizdek, line coverage faqat kod **bajarilganini** o'lchaydi, **tekshirilganini** emas. **Mutation testing** testlaringizning o'zini test qiladi.

StrykerJS kodni avtomatik ravishda kichik o'zgartirishlar (mutantlar) bilan buzib ko'radi:
- `a > b` ni `a >= b` yoki `a < b` ga almashtiradi
- `&&` ni `||` ga o'zgartiradi
- `return true` ni `return false` qiladi
- `price - discount` ni `price + discount` qiladi

Har bir mutant uchun testlarni yuritadi:
- Agar test yiqilsa: **Mutant Killed** (yaxshi, testimiz bu bugni ushladi).
- Agar test baribir o'tsa: **Mutant Survived** (yomon, kod buzildi lekin testlarimiz buni sezmadi).

```text
Mutation Score = Killed Mutants / Total Mutants * 100%
```

Mutation testing sekin ishlaydi, shuning uchun uni har bir commit'da emas, faqat **kritik domain modullari** (billing, auth, pricing) uchun alohida CI job yoki nightly build sifatida yuritish ma'qul.

---

## 2. Flaky Testlarning 5 Ta Asosiy Sababi va Yechimlari

Flaky test deb kod o'zgarmasa ham ba'zan o'tib, ba'zan yiqiladigan testga aytiladi. Bunday testlar jamoaning CI ga bo'lgan ishonchini o'ldiradi.

1. **Vaqtga bog'liqlik:** `new Date()` ishlatilgan test yarim tunda yoki oy oxirida sinadi.
   - *Yechim:* `vi.useFakeTimers()` yoki `Clock` interfeysi.
2. **Tartibga bog'liqlik (Shared State):** 1-test global o'zgaruvchi yoki DB jadvalini o'zgartirib, 2-testga ta'sir qiladi. Testlar tartibi o'zgarsa yiqiladi.
   - *Yechim:* Har bir test o'z ma'lumotini yaratsin va tozalasin; `shuffle` rejimida testlarni yuritib tekshiring.
3. **Hardcoded `sleep` (Async timing):** `setTimeout(500)` ga ishonish.
   - *Yechim:* `eventually()` / `vi.waitFor()` polling helperlari.
4. **Tashqi tarmoqqa chiqish:** Test ichida real API yoki DNS ga murojaat qilish.
   - *Yechim:* `MockAgent.disableNetConnect()` yoki MSW.
5. **Port to'qnashuvi:** Serverni doim `3000`-portda ko'tarish.
   - *Yechim:* `port: 0` (OS o'zi bo'sh port beradi) yoki `fastify.inject`.

---

## 3. CI'da Test Sharding va Parallelization

Loyiha kattalashganda integration testlar 15-20 daqiqa olishi mumkin. Buni 3-4 daqiqaga tushirish uchun CI'da **Sharding** qo'llaniladi: test fayllari bir nechta runnerlarga bo'lib beriladi.

GitHub Actions misoli (Vitest `--shard` bilan):

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shard: [1, 2, 3, 4]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: 'npm'
      - run: npm ci
      - run: npx vitest run --shard=${{ matrix.shard }}/4
```

Shuningdek, CI tezligini oshirish uchun:
- **Unit testlarni alohida job qiling:** Docker/Testcontainers kutmasdan 30 soniyada javob bersin.
- **Monorepo'da affected testlar:** Turborepo yoki Nx orqali faqat o'zgargan package va unga bog'liq testlarni yuriting.
- **Test natijalarini saqlash:** JUnit XML report (`--reporter=junit`) chiqarib, sekin va tez-tez yiqiladigan testlarni kuzatib boring.

---

[← Oldingi bo'lim: Load Testing](10-load-testing.md) | [Mundarija](00-index.md)
