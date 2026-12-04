# Node.js Course — Mavzular Ro'yxati

---

### QISM 1: RUNTIME ARXITEKTURASI VA ASOSLAR (Bo'lim 1-3)

### `01-architecture.md` — Node.js Arxitekturasi
**Sub-sectionlar:**
- Node.js nima va qanday muammoni hal qiladi (C10K problem)
- V8 Engine — JS'ni machine code'ga aylantirish (Ignition + TurboFan)
- libuv — Cross-platform async I/O (epoll, kqueue, IOCP)
- Node.js C++ Bindings va N-API (node-addon-api)
- Single-threaded JS vs Multi-threaded C++ runtime
- Reactor Pattern, REPL va WASI (`node:wasi`)

**Keyingi bo'limga ilova:** → `02-modules.md` — CommonJS va ESM qanday yuklanadi va keshlanadi.

### `02-modules.md` — Module Systems (CommonJS vs ESM)
**Sub-sectionlar:**
- CommonJS (`require`, `module.exports`, `exports`) — sinxron yuklash va IIFE wrapper
- `require.cache` va Circular Dependencies qanday hal qilinadi
- ES Modules (`import`/`export`) — asinxron 3-fazali yuklash (Construction, Instantiation, Evaluation)
- `package.json`: `"type"`, `"exports"`, conditional exports, dual-package hazard
- Module resolution algoritmi (`node_modules` qidiruvi)

**Keyingi bo'limga ilova:** → `03-process-globals.md` — `process`, `globalThis`, `env` va CLI argumentlar.

### `03-process-globals.md` — Process, Globals va Environment
**Sub-sectionlar:**
- `process` obyekti, `argv`, `env`, `cwd()`, `exit()` va exit kodlar
- POSIX signallari (`SIGINT`, `SIGTERM`, `SIGKILL`, `SIGHUP`)
- `stdin`, `stdout`, `stderr` — standart oqimlar va pipe'lar
- `AsyncLocalStorage` — request context'ni yo'qotmasdan uzatish

**Keyingi bo'limga ilova:** → `04-event-loop.md` — Event Loop fazalari va microtask navbatlari.

---

### QISM 2: ASYNCHRONOUS ENGINE (Bo'lim 4-6)

### `04-event-loop.md` — Event Loop — 6 Faza va Microtasks
**Sub-sectionlar:**
- Event Loop fazalari: Timers → Pending Callbacks → Idle/Prepare → Poll → Check → Close Callbacks
- `process.nextTick()` vs `queueMicrotask()` vs `Promise.then()`
- `setTimeout(fn, 0)` vs `setImmediate(fn)` — qachon qaysi biri birinchi ishlaydi
- Event Loop Blocking va Starvation — CPU-bound vazifalar ta'siri

**Keyingi bo'limga ilova:** → `05-libuv-threadpool.md` — `UV_THREADPOOL_SIZE` va OS async primitives.

### `05-libuv-threadpool.md` — libuv Thread Pool va Async I/O
**Sub-sectionlar:**
- Network I/O (OS kernel epoll/kqueue) vs File/Crypto/DNS I/O (Thread Pool)
- `UV_THREADPOOL_SIZE` (default 4, max 1024) va tuning
- `dns.lookup()` vs `dns.resolve()` — nega `dns.lookup` thread pool band qiladi
- File system operatsiyalari (`fs.promises` vs `fs.readFileSync`)

**Keyingi bo'limga ilova:** → `06-event-emitter.md` — Event-driven architecture va EventEmitter.

### `06-event-emitter.md` — EventEmitter va Observer Pattern
**Sub-sectionlar:**
- `EventEmitter` ichki tuzilishi (`_events` map, `on`, `once`, `emit`, `off`)
- Sinxron vs asinxron `emit`
- `error` event — unhandled error crash mexanizmi
- `MaxListenersExceededWarning` va memory leak'lar

**Keyingi bo'limga ilova:** → `07-buffers.md` — Binary ma'lumotlar va V8 tashqarisidagi xotira.

---

### QISM 3: MEMORY, BUFFERS VA STREAMS (Bo'lim 7-9)

### `07-buffers.md` — Buffer va Binary Data
**Sub-sectionlar:**
- `Buffer`, `ArrayBuffer`, `Uint8Array` va `DataView`
- `Buffer.alloc()` vs `Buffer.allocUnsafe()` — xavfsizlik va 8KB pool (`poolSize`)
- Endianness (LE vs BE), Encoding (`utf8`, `hex`, `base64`)
- Zero-copy va shared memory tushunchasi

**Keyingi bo'limga ilova:** → `08-streams.md` — Katta fayllarni xotirani to'ldirmasdan qayta ishlash.

### `08-streams.md` — Streams va Backpressure
**Sub-sectionlar:**
- 4 ta stream turi: `Readable`, `Writable`, `Duplex`, `Transform`
- `highWaterMark`, objectMode va internal buffer
- **Backpressure** mexanizmi (`write()` returning `false` va `drain` event)
- `.pipe()` vs `stream.pipeline()` — error propagation va cleanup
- Async Iterators (`for await (const chunk of stream)`) va Web Streams API

**Keyingi bo'limga ilova:** → `09-memory-gc.md` — V8 Heap, Garbage Collection va Memory Leaks.

### `09-memory-gc.md` — Memory Management, GC va Memory Leaks
**Sub-sectionlar:**
- V8 Heap tuzilishi: New Space (Scavenger/Minor GC) vs Old Space (Mark-Sweep-Compact/Major GC)
- `process.memoryUsage()` (`rss`, `heapTotal`, `heapUsed`, `external`, `arrayBuffers`)
- `--max-old-space-size` va container memory limits
- Real memory leak sabablari (globals, closures, detached timers, uncleaned listeners)
- Heap snapshot tahlili (`--inspect`, Chrome DevTools)

**Keyingi bo'limga ilova:** → `10-concurrency.md` — Multi-core CPU'dan to'liq foydalanish.

---

### QISM 4: CONCURRENCY VA NETWORKING (Bo'lim 10-11)

### `10-concurrency.md` — Child Process, Cluster va Worker Threads
**Sub-sectionlar:**
- `child_process` (`spawn`, `exec`, `execFile`, `fork`) va IPC kanal
- `cluster` moduli — Round-Robin load balancing, master-worker arxitektura
- `worker_threads` — `MessageChannel`, `SharedArrayBuffer`, `Atomics`, Worker Pool
- Qachon `cluster` (I/O scaling) vs `worker_threads` (CPU-bound) ishlatiladi

**Keyingi bo'limga ilova:** → `11-networking.md` — HTTP, TCP, Keep-Alive va TLS.

### `11-networking.md` — HTTP, TCP/UDP va TLS/HTTPS Ichidan
**Sub-sectionlar:**
- `node:net` (TCP sockets) va `node:http` (`IncomingMessage`, `ServerResponse`)
- HTTP Keep-Alive, `http.Agent` va connection pooling (`keepAliveTimeout`, `headersTimeout`)
- HTTP/2 multiplexing va `undici` (`fetch`) ichki mexanizmi
- TLS handshake, mTLS va sertifikat boshqaruvi

**Keyingi bo'limga ilova:** → `12-error-handling.md` — Production error handling va graceful shutdown.

---

### QISM 5: PRODUCTION, SECURITY VA OBSERVABILITY (Bo'lim 12-14)

### `12-error-handling.md` — Error Handling va Graceful Shutdown
**Sub-sectionlar:**
- Operational errors vs Programmer errors
- `uncaughtException` va `unhandledRejection` — qachon jarayonni to'xtatish kerak
- Graceful Shutdown: `SIGTERM` → yangi so'rovlarni rad etish → faol so'rovlarni tugatish → DB/Broker ulanishlarini yopish

**Keyingi bo'limga ilova:** → `13-security.md` — Node.js xavfsizlik zaifliklari va himoya.

### `13-security.md` — Node.js Security va Hardening
**Sub-sectionlar:**
- Prototype Pollution, ReDoS (Regular Expression DoS), Command Injection, Path Traversal
- `--permission` modeli (Node 20+), `crypto` (`scrypt`, `timingSafeEqual`)
- Supply chain xavfsizligi (`npm audit`, lockfile integrity)

**Keyingi bo'limga ilova:** → `14-diagnostics.md` — Profiling va observability.

### `14-diagnostics.md` — Profiling, Diagnostics va OpenTelemetry
**Sub-sectionlar:**
- CPU profiling (`--cpu-prof`), Flamegraphs (`clinic.js`, `0x`)
- `diagnostics_channel`, `perf_hooks` (Event Loop Utilization - ELU)
- Structured logging (`pino`) va OpenTelemetry tracing
