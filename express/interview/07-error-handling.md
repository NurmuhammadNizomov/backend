# Interview: Bo'lim 7 — Error Handling

---

### 1. Express 4 da `asyncHandler` nima uchun kerak edi va Express 5 da bu qanday o'zgardi? `[Middle]`

**Javob:**
Express 4 `async` funksiyalardan qaytadigan rejected Promise ni kuzatmaydi. `async` handler ichida `throw` bo'lsa, `next(err)` chaqirilmaydi va HTTP so'rov timeout bo'lguncha osilib qoladi. `asyncHandler` esa `Promise.resolve(fn(req, res, next)).catch(next)` orqali xatoni Express ga uzatadi.

Express 5 da router layer ichki darajada thenable/Promise larni tekshiradi va reject bo'lganda avtomatik `next(err)` ni chaqiradi, shuning uchun `asyncHandler` kerak emas.

---

### 2. Operational error va Programmer error farqi nima? `[Middle+]`

**Javob:**
- **Operational error (`isOperational: true`)**: Kutilgan va boshqariladigan holatlar (404 topilmadi, 400 validatsiya, 409 dublikat). Foydalanuvchiga tushunarli xabar qaytariladi.
- **Programmer / Unknown error (`isOperational: false`)**: Kod xatolari (`TypeError`, `ReferenceError`) yoki kutilmagan DB qulashi. To'liq stack trace faqat server logiga yoziladi, mijozga esa ichki detallarsiz umumiy `500 Internal Server Error` qaytariladi.

---

### 3. RFC 9457 (Problem Details) formati nima beradi? `[Middle]`

**Javob:**
Barcha API xatolari uchun yagona standart JSON tuzilmasini (`Content-Type: application/problem+json`, `type`, `title`, `status`, `detail`, `instance`) beradi. Frontend va integratsiya qiluvchi mijozlar har bir endpoint dan har xil format (`{ error: ... }`, `{ message: ... }`, `{ msg: ... }`) kutishga majbur bo'lmaydi.

---

### 4. `unhandledRejection` va `uncaughtException` hodisalarida nima uchun serverni to'xtatish (`process.exit(1)`) tavsiya etiladi? `[Senior]`

**Javob:**
`uncaughtException` yuz berganda Node.js ning V8/C++ holati, ochiq fayl deskriptorlari yoki xotira noaniq (corrupted) holatda qolishi mumkin. Xatoni logga yozib, jarayonni toza to'xtatish va tashqi orchestrator (Kubernetes, Docker, PM2) orqali yangi toza jarayon ko'tarish eng xavfsiz yondashuvdir.
