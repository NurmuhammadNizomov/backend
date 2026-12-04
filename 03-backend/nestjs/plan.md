# NestJS Course — Mavzular Ro'yxati

---

### QISM 1: CORE ARXITEKTURA VA IoC/DI CONTAINER (Bo'lim 1-4)

### `01-architecture.md` — NestJS Arxitekturasi
**Sub-sectionlar:**
- `NestFactory.create` — `HttpAdapterHost` (ExpressAdapter vs FastifyAdapter)
- `reflect-metadata` va TypeScript decoratorlari (`emitDecoratorMetadata`, `design:paramtypes`)
- Standalone applications (`NestFactory.createApplicationContext`) — worker va CLI uchun

**Keyingi bo'limga ilova:** → `02-di-container.md` — NestJS IoC Container qanday ishlaydi.

### `02-di-container.md` — IoC Container va DI Ichidan
**Sub-sectionlar:**
- `ModulesContainer`, `InstanceLoader`, `Injector` — dependency graph qurish
- Topological sort va instanciation bosqichi
- Token turlari: Class, String/Symbol, InjectionToken

**Keyingi bo'limga ilova:** → `03-modules.md` — Modullar va circular dependency.

### `03-modules.md` — Modules va Circular Dependencies
**Sub-sectionlar:**
- Encapsulation (`exports`, `imports`), `@Global()` va uning zararlari
- Dynamic Modules (`forRoot`, `forRootAsync`, `forFeature`, `ConfigurableModuleBuilder`)
- Circular Dependencies (`forwardRef()`) — aslida arxitektura xatosi va uni EventEmitter/Mediator bilan yechish

**Keyingi bo'limga ilova:** → `04-providers-scopes.md` — Provider turlari va Scope'lar.

### `04-providers-scopes.md` — Custom Providers va Scopes
**Sub-sectionlar:**
- `useClass`, `useValue`, `useFactory`, `useExisting`
- `Scope.DEFAULT` (Singleton) vs `Scope.REQUEST` vs `Scope.TRANSIENT`
- **Scope Bubbling** muammosi (`REQUEST` scope butun zanjirni har so'rovda qayta yaratadi) va `nestjs-cls` (`AsyncLocalStorage`) alternativasi

**Keyingi bo'limga ilova:** → `05-request-lifecycle.md` — Request Lifecycle execution order.

---

### QISM 2: REQUEST LIFECYCLE VA BUILDING BLOCKS (Bo'lim 5-7)

### `05-request-lifecycle.md` — Request Lifecycle Execution Order
**Sub-sectionlar:**
- Aniq ketma-ketlik: Middleware → Guards → Interceptors (before) → Pipes → Route Handler → Interceptors (after) → Exception Filters
- `ExecutionContext` va `ArgumentsHost` (`switchToHttp`, `switchToRpc`, `switchToWs`)
- RxJS `Observable` interceptorlar ichida (`tap`, `catchError`, `timeout`, `map`)

**Keyingi bo'limga ilova:** → `06-lifecycle-hooks.md` — App start va shutdown hooklari.

### `06-lifecycle-hooks.md` — Application Lifecycle Hooks
**Sub-sectionlar:**
- `onModuleInit` → `onApplicationBootstrap` → `onModuleDestroy` → `beforeApplicationShutdown` → `onApplicationShutdown`
- `app.enableShutdownHooks()` — Docker/Kubernetes `SIGTERM` bilan ishlash

**Keyingi bo'limga ilova:** → `07-validation-filters.md` — ValidationPipe va Exception Filters.

### `07-validation-filters.md` — Validation, DTO va Exception Filters
**Sub-sectionlar:**
- `ValidationPipe` (`whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`)
- `class-validator` / `class-transformer` vs `zod` (`nestjs-zod`) unumdorlik farqi
- Global Exception Filter (`@Catch()`, `HttpAdapterHost`)

**Keyingi bo'limga ilova:** → `08-config-observability.md` — Config, Logging va Health Checks.

---

### QISM 3: ENTERPRISE PATTERNS VA MICROSERVICES (Bo'lim 8-12)

### `08-config-observability.md` — Config, Logging va Health Checks
**Sub-sectionlar:**
- `@nestjs/config` + `zod`/`joi` bilan startup environment validation (fail-fast)
- `nestjs-pino` va correlation ID (`x-request-id`)
- `@nestjs/terminus` — DB, Redis, Memory, Disk health indicators

**Keyingi bo'limga ilova:** → `09-ddd-cqrs.md` — DDD va CQRS.

### `09-ddd-cqrs.md` — Clean Architecture, DDD va CQRS
**Sub-sectionlar:**
- Hexagonal / Clean Architecture NestJS modullarida (Domain ↔ Application ↔ Infrastructure)
- `@nestjs/cqrs`: `CommandBus`, `QueryBus`, `EventBus`, `Saga`
- Domain Events va Outbox pattern

**Keyingi bo'limga ilova:** → `10-microservices.md` — NestJS Microservices.

### `10-microservices.md` — Microservices Transports
**Sub-sectionlar:**
- Hybrid app (`connectMicroservice`) vs Pure Microservice (`createMicroservice`)
- `@MessagePattern` (Request-Response) vs `@EventPattern` (Event-based)
- RabbitMQ (`RmqOptions`, manual `ack`/`nack`), Kafka (`KafkaOptions`), gRPC (`.proto` codegen)

**Keyingi bo'limga ilova:** → `11-queues-events.md` — BullMQ va EventEmitter2.

### `11-queues-events.md` — Queues (BullMQ) va Events
**Sub-sectionlar:**
- `@nestjs/bullmq` — job retries, exponential backoff, delayed jobs, concurrency
- `@nestjs/event-emitter` — in-process async events

**Keyingi bo'limga ilova:** → `12-testing.md` — NestJS Testing strategiyasi.

### `12-testing.md` — Testing NestJS
**Sub-sectionlar:**
- `Test.createTestingModule()` va `.overrideProvider()` / `.overrideGuard()`
- Unit testing (DI container'siz to'g'ridan-to'g'ri yoki `TestBed` bilan)
- E2E testing `supertest` va Testcontainers bilan
