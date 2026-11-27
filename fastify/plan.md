# Fastify Course — Mavzular Ro'yxati

---

### QISM 1: FASTIFY ARXITEKTURASI VA UNUMDORLIK (Bo'lim 1-3)

### `01-architecture.md` — Fastify Nega Tez?
**Sub-sectionlar:**
- Express vs Fastify arxitektura farqlari
- `find-my-way` — Radix Tree (Prefix Tree) router qanday ishlaydi (`O(k)` lookup vs linear regex)
- `fast-json-stringify` — JSON Schema'dan compile-time serializer generatsiyasi (`JSON.stringify` dan 2-5x tez)
- Object allocation va V8 Hidden Classes optimizatsiyasi (`FastifyRequest`, `FastifyReply`)

**Keyingi bo'limga ilova:** → `02-plugins-encapsulation.md` — `avvio` DAG va encapsulation.

### `02-plugins-encapsulation.md` — Plugin System va Encapsulation
**Sub-sectionlar:**
- `fastify.register()` va `avvio` asinxron plugin yuklash daraxti (DAG)
- Encapsulation konteksti — sibling isolation va parent-to-child inheritance
- `fastify-plugin` (`fp`) — encapsulation'ni qachon va nega sindirish kerak
- `fastify.after()`, `fastify.ready()`, `onReady` va `onClose` hook'lari

**Keyingi bo'limga ilova:** → `03-decorators.md` — `decorate`, `decorateRequest`, `decorateReply`.

### `03-decorators.md` — Decorators va Dependency Sharing
**Sub-sectionlar:**
- `decorate`, `decorateRequest`, `decorateReply` — V8 Hidden Class saqlash uchun boshlang'ich `null` qiymat
- Reference type muammosi (`decorateRequest('user', {})` vs `getter/setter` yoki `null`)
- TypeScript module augmentation (`declare module 'fastify'`)

**Keyingi bo'limga ilova:** → `04-lifecycle-hooks.md` — To'liq Request Lifecycle.

---

### QISM 2: LIFECYCLE, SCHEMA VA VALIDATION (Bo'lim 4-6)

### `04-lifecycle-hooks.md` — Request Lifecycle va Hooks
**Sub-sectionlar:**
- 9 ta lifecycle bosqich: `onRequest` → `preParsing` → `preValidation` → `preHandler` → `handler` → `preSerialization` → `onSend` → `onResponse` (+ `onError`, `onTimeout`)
- Hook'larda `async` vs callback (`done()`) — ikkalasini aralashtirish xatosi
- Early reply (`reply.send()` hook ichida) va lifecycle qisqarishi

**Keyingi bo'limga ilova:** → `05-schemas-validation.md` — Ajv va TypeBox.

### `05-schemas-validation.md` — JSON Schema, Ajv va TypeBox
**Sub-sectionlar:**
- Ajv schema compilation va `$ref` / `addSchema` bilan shared schemalar
- Coercion, `removeAdditional: true`, `useDefaults: true`
- `@sinclair/typebox` va `@fastify/type-provider-typebox` bilan end-to-end type safety

**Keyingi bo'limga ilova:** → `06-serialization-errors.md` — Serialization va Error Handling.

### `06-serialization-errors.md` — Serialization va Error Handling
**Sub-sectionlar:**
- Response schema (`response: { 200: ... }`) — ma'lumot sizib chiqishini (data leak) oldini olish
- Custom Content-Type Parser (`addContentTypeParser`)
- `setErrorHandler` encapsulation va `setNotFoundHandler`

**Keyingi bo'limga ilova:** → `07-logging-tracing.md` — Pino va OpenTelemetry.

---

### QISM 3: PRODUCTION VA SENIOR PATTERNS (Bo'lim 7-9)

### `07-logging-tracing.md` — Pino Logging va OpenTelemetry
**Sub-sectionlar:**
- Pino ichki mexanizmi (async worker transport, JSON logs, `redact` maxfiy maydonlar)
- `req.id` (`genReqId`) va `AsyncLocalStorage` integratsiyasi
- OpenTelemetry auto-instrumentation

**Keyingi bo'limga ilova:** → `08-security.md` — Fastify xavfsizlik pluginlari.

### `08-security.md` — Auth, Rate Limiting va Security
**Sub-sectionlar:**
- `@fastify/helmet`, `@fastify/cors`, `@fastify/rate-limit` (Redis store bilan)
- `@fastify/jwt`, `@fastify/cookie` va `@fastify/auth`

**Keyingi bo'limga ilova:** → `09-testing-production.md` — Testing va Production tuning.

### `09-testing-production.md` — Testing va Production Tuning
**Sub-sectionlar:**
- `fastify.inject()` (`light-my-request`) — tarmoq portini ochmasdan tezkor testlash
- `keepAliveTimeout`, `requestTimeout`, `connectionTimeout`, `bodyLimit`
- Graceful shutdown (`close-with-grace`) va `undici` bilan outgoing HTTP
