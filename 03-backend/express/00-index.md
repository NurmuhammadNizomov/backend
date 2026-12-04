# Express.js To'liq Kurs — Under the Hood

> Express.js framework'ini ichidan, middleware pipeline va production hardening darajasida o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Talab: JavaScript/TypeScript, Node.js va HTTP poydevori. Avval bitta kichik API’ni route → validation → error handling bilan tugating; keyin production va xavfsizlik bo‘limlariga o‘ting.

## Mundarija

### QISM 1: EXPRESS ARXITEKTURASI
- [Bo'lim 1: Express Ichki Tuzilishi — Application, Request, Response](01-internals.md)
- [Bo'lim 2: Middleware Pipeline va Execution Order](02-middleware.md)
- [Bo'lim 3: Routing Engine — path-to-regexp va Router](03-routing.md)

### QISM 2: VALIDATION, AUTH VA ERROR HANDLING
- [Bo'lim 4: Request Validation (Zod/Joi) va DTO](04-validation.md)
- [Bo'lim 5: Authentication — JWT, Refresh Token Rotation, Sessions](05-authentication.md)
- [Bo'lim 6: Authorization — RBAC, ABAC va Ownership](06-authorization.md)
- [Bo'lim 7: Centralized Error Handling va Async Errors](07-error-handling.md)

### QISM 3: PRODUCTION HARDENING VA ARCHITECTURE
- [Bo'lim 8: Security Hardening — Helmet, CORS, CSRF, Rate Limiting](08-security.md)
- [Bo'lim 9: File Upload, Streaming va Multer/Busboy](09-file-uploads.md)
- [Bo'lim 10: Layered & Clean Architecture Express'da](10-architecture.md)
- [Bo'lim 11: Performance, Compression, Caching va Graceful Shutdown](11-production.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
