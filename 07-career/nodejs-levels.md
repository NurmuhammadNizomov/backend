# Node.js texnik darajalari: o‘rganish mezoni

Quyidagi 1–5 daraja foydalanuvchi yuborgan Node.js tech-check ro‘yxatini tartibli o‘quv yo‘liga aylantiradi. Bu rasmiy baholash tizimi emas; har bir bosqich avvalgisidagi poydevorga tayanadi.

## Level 1 — poydevor

- JavaScript: object/reference, scope, `this`/context, closure, function, error, Promise va async/await.
- Modullar: ESM; CommonJS’ni mavjud loyihani o‘qish darajasida tanish.
- Runtime: process/env/CLI args, npm yoki pnpm, `package.json`, lockfile, scripts, semver.
- Asinxron kod: callback’ni kam uchraydigan holatlarda tushuning; kundalik kodda Promise va async/await ishlating.
- Node API: `node:path`, `node:fs/promises`, timers, EventEmitter va streams’dan foydalanish.
- Bitta HTTP framework’da route/config va request/response.
- **Amaliyot:** `.env` sozlamali kichik CLI yoki CRUD API yozib, GitHub’ga joylang.

## Level 2 — mustaqil backend developer

- Event loop: call stack, microtask va libuv vazifasi; barcha asinxron ish thread pool’da deb o‘ylamang.
- Framework: routing, middleware/plugin, validation, xatolarni markazlashgan holda qayta ishlash.
- Network: HTTP methods/status/header/cookie, REST, OpenAPI, HTTPS/TLS maqsadi.
- Test: unit, integration va kerakli E2E; mock bilan test database farqi.
- Error model, structured log, lint/style va API documentation.
- Patterns: SOLID nima uchun kerakligini tushunish; design pattern’larni ehtiyoj tug‘ilganda ishlatish.
- **Amaliyot:** PostgreSQL, test va auth bilan API qurib, API hujjatini qo‘shing.

## Level 3 — production poydevori

- Modular/layered architecture, API versioning, schema/query design.
- Security: authentication va authorization farqi; session/JWT tanlovi; HTTPS.
- CPU/I/O ish turiga qarab process, worker thread yoki child process tanlash.
- Docker, CI/CD, OpenAPI, cloud basics va serverless/SOA atamalarini tushunish.
- SQL va NoSQL data modeling; consistency va access pattern.
- **Amaliyot:** deploy qilingan API, health check, log/metric va rollback rejasi bo‘lsin.

## Level 4 — ishonchli ishlash

- TLS certificate/handshake, OAuth 2.0/OIDC, Passport strategy, OWASP xavflarini kamaytirish.
- Node process, file system, crypto, cluster/worker/thread va stream uchun production diagnostics.
- V8 profiling, heap snapshot, GC; o‘lchovga asoslanib optimization qilish.
- Framework performance: latency, pooling, backpressure, cache; benchmark cheklovlarini tushunish.
- **Amaliyot:** bottleneck yoki xavfsizlik xatarini o‘lchab aniqlang va o‘zgarish natijasini qayta o‘lchang.

## Level 5 — distributed systems va operatsiyalar

- Queue/broker: RabbitMQ va Kafka; delivery, ordering, retry/DLQ, idempotency.
- WebSocket, SSE va raw TCP/IP socket farqi hamda cheklovlari.
- Monitoring/observability: metrics/logs/traces; Grafana/Kibana/New Relic’dan oldin kerakli signalni tushunish.
- Capacity planning, incident review, failure mode va service ownership.
- **Amaliyot:** bir nechta qismli tizimning trade-off’ini izohlang va nosozlikdan tiklashni sinang.

## Atamalar haqida

“Event Splitting” keng tarqalgan standart atama emas. Event partitioning yoki event processing nazarda tutilsa, aniq tushunchaning nomini ishlating; noaniq atamani yodlash shart emas. Socket.IO’ni WebSocket’ning o‘zi deb atamang.

Poydevor → API → testli production → ishonchli ishlash → distributed systems tartibida o‘ting. [Node.js rasmiy API hujjatlari](https://nodejs.org/docs/latest/api/) va ishlatayotgan versiyangiz uchun qo‘llanmani tekshiring.
