# Testing Course — Mavzular Ro'yxati

---

### QISM 1: TESTING STRATEGIYASI VA UNIT TESTING (Bo'lim 1-4)

### `01-testing-strategy.md` — Testing Piramidasi vs Testing Trophy
**Sub-sectionlar:**
- Unit vs Integration vs E2E — xarajat, tezlik va ishonchlilik balansi
- Sociable vs Solitary unit tests (London vs Classicist/Detroit school)
- Code coverage (Line, Branch, Function) — nega 100% coverage sifat kafolati emas

**Keyingi bo'limga ilova:** → `02-unit-testing.md` — Unit testlarni to'g'ri yozish.

### `02-unit-testing.md` — Unit Testing
**Sub-sectionlar:**
- AAA (Arrange-Act-Assert) / Given-When-Then strukturasi
- Deterministic testlar (vaqt `useFakeTimers`, random, UUID muammolari)
- Table-driven / Parameterized tests (`test.each` / `it.each`)
- Jest vs Vitest vs `node:test` — tezlik va ESM qo'llab-quvvatlash

**Keyingi bo'limga ilova:** → `03-test-doubles.md` — Mock, Stub, Fake, Spy.

### `03-test-doubles.md` — Test Doubles
**Sub-sectionlar:**
- Dummy, Stub, Spy, Mock, Fake — har birining aniq ta'rifi
- Over-mocking xavfi (implementation details'ga bog'lanib qolish)
- In-memory repository Fake'lar yozish

**Keyingi bo'limga ilova:** → `04-tdd.md` — TDD amaliyotda.

### `04-tdd.md` — TDD (Test-Driven Development)
**Sub-sectionlar:**
- Red → Green → Refactor sikli
- Qachon TDD juda foydali (domain rules, state machines, billing) va qachon ortiqcha

**Keyingi bo'limga ilova:** → `05-integration-testing.md` — Real baza bilan testlash.

---

### QISM 2: INTEGRATION, E2E VA REAL INFRASTRUKTURA (Bo'lim 5-7)

### `05-integration-testing.md` — Integration Testing
**Sub-sectionlar:**
- Nega SQLite in-memory bilan PostgreSQL'ni testlash xavfli (SQL dialect, locks, JSONB farqlari)
- Transaction rollback vs Truncate vs Schema-per-worker izolatsiyasi
- Parallel test run'larda race condition'larni oldini olish

**Keyingi bo'limga ilova:** → `06-testcontainers.md` — Testcontainers.

### `06-testcontainers.md` — Testcontainers
**Sub-sectionlar:**
- Testcontainers arxitekturasi (Docker API, Ryuk cleanup daemon)
- Reusable containers, `globalSetup` da bitta PostgreSQL/Kafka ko'tarish va har testda izolyatsiya
- Migratsiyalarni test ichida tekshirish

**Keyingi bo'limga ilova:** → `07-e2e-testing.md` — API/E2E testing.

### `07-e2e-testing.md` — API / E2E Testing
**Sub-sectionlar:**
- HTTP level testing (`supertest`, `fastify.inject`)
- Auth tokenlar, Builder/Factory pattern (`fishery` / custom factories) bilan test data yaratish
- Tashqi HTTP API'larni mock qilish (`nock`, `msw`, `undici MockAgent`)

**Keyingi bo'limga ilova:** → `08-async-testing.md` — Async/Event-driven tizimlarni testlash.

---

### QISM 3: SENIOR TESTING PATTERNS (Bo'lim 8-11)

### `08-async-testing.md` — Event-Driven Tizimlarni Testlash
**Sub-sectionlar:**
- RabbitMQ/Kafka consumer va producer'larni testlash
- Eventual consistency uchun polling/retry helperlar (`waitFor`, `eventually`)
- Idempotency va DLQ ssenariylarini testlash

**Keyingi bo'limga ilova:** → `09-contract-testing.md` — Contract testing.

### `09-contract-testing.md` — Contract Testing
**Sub-sectionlar:**
- Consumer-Driven Contract Testing (Pact) — mikroservislar orasidagi shartnoma
- OpenAPI / AsyncAPI schema validation testlari

**Keyingi bo'limga ilova:** → `10-load-testing.md` — Yuklama testlari.

### `10-load-testing.md` — Load, Stress & Spike Testing
**Sub-sectionlar:**
- Smoke, Load, Stress, Soak (Endurance), Spike test turlari
- `k6` bilan ssenariylar yozish (VUs, RPS, p95/p99 latency thresholds)
- Connection pool exhaustion va memory leak'ni soak testda ushlash

**Keyingi bo'limga ilova:** → `11-ci-quality.md` — Flaky tests va CI optimizatsiya.

### `11-ci-quality.md` — Mutation Testing, Flaky Tests va CI
**Sub-sectionlar:**
- Mutation testing (`Stryker`) — testlarning haqiqiy sifatini o'lchash
- Flaky testlarning 5 ta asosiy sababi va ularni yo'qotish
- CI'da test sharding va parallelization
