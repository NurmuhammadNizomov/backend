# Node.js To'liq Kurs — Under the Hood

> Node.js runtime'ni tubidan, V8 va libuv ichidan to'liq o'rganish kursi.  
> Junior dan Senior gacha. Runtime deep dive’ga shoshilmang: avval [umumiy roadmap’dagi Node.js yo‘lini](../../ROADMAP.md#9-backend-yoli-nodejs) va [darajalar mezonini](../../07-career/nodejs-levels.md) ko‘ring.

## Amaliy o‘rganish tartibi

1. Node.js install/version, terminal, CLI argument va environment config.
2. `package.json`, lockfile, package manager, scripts, SemVer va npm security.
3. ESM (`import`/`export`); CommonJS’ni legacy loyihani tushunish uchun.
4. `node:path`, `node:fs/promises`, `node:process`, timers, `node:events`, `node:stream`.
5. HTTP request/response va Express yoki NestJS bilan API.
6. Event loop, libuv, worker/child process — blocking va I/O talabini amalda ko‘rgach.
7. Error handling, test, security, monitoring, graceful shutdown.

**Mentor topshirig‘i:** env config oladigan CLI yozing; keyin Node built-in HTTP yoki tanlagan framework bilan CRUD API quring, Postgres’ga ulang, test qiling, Docker’da yurgizing.

---

## Mundarija

### QISM 1: RUNTIME ARXITEKTURASI VA ASOSLAR
- [Bo'lim 1: Node.js Arxitekturasi — V8, libuv va C++ Bindings](01-architecture.md)
- [Bo'lim 2: Module Systems — CommonJS vs ESM](02-modules.md)
- [Bo'lim 3: Process, Globals va Environment](03-process-globals.md)

### QISM 2: ASYNCHRONOUS ENGINE
- [Bo'lim 4: Event Loop — 6 Faza va Microtasks](04-event-loop.md)
- [Bo'lim 5: libuv Thread Pool va Async I/O](05-libuv-threadpool.md)
- [Bo'lim 6: EventEmitter va Observer Pattern](06-event-emitter.md)

### QISM 3: MEMORY, BUFFERS VA STREAMS
- [Bo'lim 7: Buffer va Binary Data](07-buffers.md)
- [Bo'lim 8: Streams va Backpressure](08-streams.md)
- [Bo'lim 9: Memory Management, GC va Memory Leaks](09-memory-gc.md)

### QISM 4: CONCURRENCY VA NETWORKING
- [Bo'lim 10: Child Process, Cluster va Worker Threads](10-concurrency.md)
- [Bo'lim 11: HTTP, TCP/UDP va TLS/HTTPS Ichidan](11-networking.md)

### QISM 5: PRODUCTION, SECURITY VA OBSERVABILITY
- [Bo'lim 12: Error Handling va Graceful Shutdown](12-error-handling.md)
- [Bo'lim 13: Node.js Security va Hardening](13-security.md)
- [Bo'lim 14: Profiling, Diagnostics va OpenTelemetry](14-diagnostics.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
