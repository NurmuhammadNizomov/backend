# Fastify To'liq Kurs — Under the Hood

> Fastify framework'ini ichidan — Radix Tree routing, Schema compilation, Encapsulation va High-Throughput arxitektura darajasida o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Talab: Node.js, HTTP va kamida bitta API loyihasi. Fastify’ni Express/Nest bilan bir paytda o‘rganmang; plugin/schema yondashuvining loyiha uchun foydasini taqqoslang.

## Mundarija

### QISM 1: FASTIFY ARXITEKTURASI VA UNUMDORLIK
- [Bo'lim 1: Fastify Nega Tez? — find-my-way va fast-json-stringify](01-architecture.md)
- [Bo'lim 2: Plugin System va Encapsulation (avvio)](02-plugins-encapsulation.md)
- [Bo'lim 3: Decorators va Dependency Sharing](03-decorators.md)

### QISM 2: LIFECYCLE, SCHEMA VA VALIDATION
- [Bo'lim 4: Request Lifecycle va Hooks (onRequest dan onResponse gacha)](04-lifecycle-hooks.md)
- [Bo'lim 5: JSON Schema, Ajv va TypeBox (Type-Safe Fastify)](05-schemas-validation.md)
- [Bo'lim 6: Serialization, Content-Type Parsers va Error Handling](06-serialization-errors.md)

### QISM 3: PRODUCTION VA SENIOR PATTERNS
- [Bo'lim 7: Async/Await, Pino Logging va OpenTelemetry](07-logging-tracing.md)
- [Bo'lim 8: Auth, Rate Limiting va Security Plugins](08-security.md)
- [Bo'lim 9: Testing (`fastify.inject()`), Clustering va Production Tuning](09-testing-production.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
