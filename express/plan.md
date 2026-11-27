# Express.js Course — Mavzular Ro'yxati

---

### QISM 1: EXPRESS ARXITEKTURASI (Bo'lim 1-3)

### `01-internals.md` — Express Ichki Tuzilishi
**Sub-sectionlar:**
- `express()` qanday qilib `http.createServer` callback funksiyasini qaytaradi
- `app`, `req` (`IncomingMessage` prototype extension), `res` (`ServerResponse` prototype extension)
- Express 4 vs Express 5 asosiy farqlari (async error handling, path-to-regexp v8)

**Keyingi bo'limga ilova:** → `02-middleware.md` — Middleware zanjiri va `next()` mexanizmi.

### `02-middleware.md` — Middleware Pipeline va Execution Order
**Sub-sectionlar:**
- Middleware turlari: Application-level, Router-level, Error-handling (4 ta argument), Built-in
- `next()`, `next('route')`, `next('router')`, `next(err)` farqlari
- Onion model vs Linear pipeline, response yuborilgandan keyin `next()` chaqirish xatolari

**Keyingi bo'limga ilova:** → `03-routing.md` — Route matching va `express.Router`.

### `03-routing.md` — Routing Engine
**Sub-sectionlar:**
- `Layer` va `Route` obyektlari, `app._router.stack`
- `path-to-regexp` qanday ishlaydi va ReDoS xavfi
- `Router({ mergeParams: true, strict: true })` va modular routing

**Keyingi bo'limga ilova:** → `04-validation.md` — Kiruvchi ma'lumotlarni validatsiya qilish.

---

### QISM 2: VALIDATION, AUTH VA ERROR HANDLING (Bo'lim 4-7)

### `04-validation.md` — Request Validation
**Sub-sectionlar:**
- Body, Query, Params va Headers validatsiyasi (`zod`, `joi`)
- Body parser limitlari (`express.json({ limit: '100kb' })`) va payload bomb himoyasi
- TypeScript bilan generic validation middleware

**Keyingi bo'limga ilova:** → `05-authentication.md` — Autentifikatsiya mexanizmlari.

### `05-authentication.md` — Authentication
**Sub-sectionlar:**
- Session-based (Cookie + Store) vs Stateless JWT (Access + Refresh token)
- Refresh Token Rotation, Reuse Detection va Token Revocation
- `httpOnly`, `Secure`, `SameSite` cookie bayroqlari
- Password hashing (`argon2` vs `bcrypt`)

**Keyingi bo'limga ilova:** → `06-authorization.md` — Ruxsatlar tizimi.

### `06-authorization.md` — Authorization
**Sub-sectionlar:**
- RBAC (Role-Based) vs ABAC (Attribute-Based)
- Resource ownership tekshiruvi (IDOR zaifligini oldini olish)

**Keyingi bo'limga ilova:** → `07-error-handling.md` — Markazlashgan xatoliklarni boshqarish.

### `07-error-handling.md` — Centralized Error Handling
**Sub-sectionlar:**
- Express 4 da `asyncHandler` wrapper nega kerak (Express 5 da avtomatik)
- Custom `AppError` klassi (`statusCode`, `code`, `isOperational`)
- RFC 7807 / RFC 9457 Problem Details formati

**Keyingi bo'limga ilova:** → `08-security.md` — Production xavfsizlik choralari.

---

### QISM 3: PRODUCTION HARDENING VA ARCHITECTURE (Bo'lim 8-11)

### `08-security.md` — Security Hardening
**Sub-sectionlar:**
- `helmet` headerlari (CSP, HSTS, X-Frame-Options)
- CORS preflight (`OPTIONS`), `origin` whitelist va `credentials: true`
- Rate limiting (Fixed Window, Sliding Window, Token Bucket) — `express-rate-limit`
- `app.set('trust proxy', 1)` — reverse proxy ortida real IP olish

**Keyingi bo'limga ilova:** → `09-file-uploads.md` — Fayl yuklash va streaming.

### `09-file-uploads.md` — File Upload va Streaming
**Sub-sectionlar:**
- `multipart/form-data` protokoli
- `multer` (disk vs memory) vs `busboy` (pure streaming)
- MIME-type spoofing (magic bytes tekshiruvi) va S3 presigned URLs

**Keyingi bo'limga ilova:** → `10-architecture.md` — Katta loyihalarda Express strukturasi.

### `10-architecture.md` — Layered & Clean Architecture
**Sub-sectionlar:**
- Controller → Service → Repository pattern
- Dependency Injection Express'da (manual DI vs `tsyringe`/`awilix`)
- Request-scoped logging (`AsyncLocalStorage` + `pino-http`)

**Keyingi bo'limga ilova:** → `11-production.md` — Tezlik va barqarorlik.

### `11-production.md` — Performance va Graceful Shutdown
**Sub-sectionlar:**
- `compression` (gzip/brotli) — qachon Express'da, qachon Nginx'da
- `ETag`, `Cache-Control` headerlari
- Graceful shutdown va `/health` (liveness vs readiness) endpointlar
