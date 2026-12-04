# NestJS To'liq Kurs — Under the Hood

> NestJS enterprise framework'ini ichidan — IoC/DI Container, Metadata Reflection, Request Lifecycle, CQRS va Microservices darajasida o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Talab: TypeScript, HTTP, dependency injection va backend test asoslari. Avval controller/service/module zanjirini tushuning, keyin CQRS va microservice mavzulariga o‘ting.

## Mundarija

### QISM 1: CORE ARXITEKTURA VA IoC/DI CONTAINER
- [Bo'lim 1: NestJS Arxitekturasi — Express/Fastify Adapter va Platform Agnosticism](01-architecture.md)
- [Bo'lim 2: IoC Container va Dependency Injection Ichidan](02-di-container.md)
- [Bo'lim 3: Modules — Dynamic Modules, Global, ForwardRef va Circular Dependencies](03-modules.md)
- [Bo'lim 4: Custom Providers, Scopes (DEFAULT, REQUEST, TRANSIENT) va Injection Pitfalls](04-providers-scopes.md)

### QISM 2: REQUEST LIFECYCLE VA BUILDING BLOCKS
- [Bo'lim 5: Execution Order — Middleware, Guards, Interceptors, Pipes, Filters](05-request-lifecycle.md)
- [Bo'lim 6: Application Lifecycle Hooks va Graceful Shutdown](06-lifecycle-hooks.md)
- [Bo'lim 7: Validation, DTO, Serialization va Exception Filters](07-validation-filters.md)

### QISM 3: ENTERPRISE PATTERNS VA MICROSERVICES
- [Bo'lim 8: Configuration, Logging (Pino) va Health Checks (Terminus)](08-config-observability.md)
- [Bo'lim 9: Clean Architecture, DDD va CQRS (@nestjs/cqrs)](09-ddd-cqrs.md)
- [Bo'lim 10: Microservices — TCP, RabbitMQ, Kafka va gRPC Transports](10-microservices.md)
- [Bo'lim 11: Caching, Queues (BullMQ) va Event-Driven Architecture](11-queues-events.md)
- [Bo'lim 12: Testing NestJS — Unit, Integration va E2E OverrideProvider](12-testing.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
