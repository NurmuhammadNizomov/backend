# 3-bosqich: Node.js backend

Backend yo‘lini JavaScript, TypeScript, Git, terminal va HTTP poydevoridan keyin boshlang. Avval bitta framework, bitta SQL baza va bitta deployment oqimini oxirigacha bajaring; frameworklar va distributed systems’ni keyin solishtiring.

## Tavsiya etilgan tartib

1. Node.js runtime/ESM/package manager/CLI/env — [Node.js kursi](nodejs/00-index.md).
2. HTTP/REST/OpenAPI — [API Protocols](api-protocols/00-index.md).
3. Express **yoki** NestJS — [Express](express/00-index.md), [NestJS](nestjs/00-index.md); Fastify’ni alternativ framework sifatida keyin ko‘ring.
4. SQL asoslari → PostgreSQL — [Ma’lumotlar indeksi](../04-data/00-index.md).
5. Input validation, authn/authz, error handling, unit/integration/E2E test.
6. Redis/cache, NoSQL, queue — faqat ma’lumot va trafik ehtiyoji paydo bo‘lganda.
7. Docker/CI/CD/observability/security — [Platform](../06-platform/00-index.md).
8. Modular monolith, system design, event-driven/microservices — [Arxitektura](../05-architecture/00-index.md).

## Backend layihə mezonlari

REST API’da CRUD, pagination/filter, validation, auth/authorization, schema migration, test, structured logs, Docker va CI bo‘lsin. API documentation va error response client uchun izchil bo‘lsin. [Node.js 1–5 darajali ko‘nikmalar](../07-career/nodejs-levels.md) bilan keyingi bilimni baholang.

## Framework tanlovi

Node.js runtime va HTTP tushunchasi framework’dan oldin. Express — kichik va aniq middleware pipeline; NestJS — ko‘proq konvensiya/module/DI; Fastify — plugin/schema lifecycle. Uchalasini bir vaqtda o‘rganmang; ish yoki loyiha ehtiyojiga ko‘ra tanlang.
