# Temporal — Mavzular Rejasi

---

### `01-architecture.md` — Temporal Arxitekturasi
- Oddiy queue (`BullMQ`/`RabbitMQ`) dan farqi: event history va state tiklash
- Temporal Server, Persistence, Task Queue va Worker rollari

### `02-workflows-activities.md` — Workflows va Activities
- Nima uchun Workflow kodi deterministik bo'lishi shart (tashqi I/O, `Date.now()`, `Math.random()` taqiqlanadi)
- Activity'lar ichida HTTP/DB chaqiruvlari va idempotency

### `03-retries-timeouts.md` — Retries va Timeouts
- `StartToCloseTimeout`, `ScheduleToCloseTimeout`, `HeartbeatTimeout`
- RetryPolicy (`initialInterval`, `backoffCoefficient`, `nonRetryableErrorTypes`)

### `04-signals-queries.md` — Signals, Queries va Updates
- Ishlab turgan workflow'ga tashqaridan event yuborish (`Signal`)
- Joriy holatni o'qish (`Query`) va sinxron javob olish (`Update`)

### `05-saga-pattern.md` — Saga Pattern
- To'lov band qilish → buyurtma yaratish → haydovchi biriktirish zanjiri
- Xatolik yuz berganda teskari tartibda kompensatsiya activity'larini ishga tushirish

### `06-versioning-testing.md` — Versioning va Testing
- Ishlab turgan eski workflow'larni buzmasdan kod yangilash (`patched` / `Worker Versioning`)
- `TestWorkflowEnvironment` bilan time-skipping testlar yozish
