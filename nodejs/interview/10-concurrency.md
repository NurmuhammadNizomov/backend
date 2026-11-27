# Interview: Bo'lim 10 — Cluster vs Worker Threads

---

### 1. `cluster` va `worker_threads` o'rtasidagi asosiy farq nima? Qachon qaysi biri ishlatiladi? `[Middle+]`

**Javob:**
- **`cluster`**: Alohida OS jarayonlarini (`fork`) yaratadi, har birining o'z xotirasi va PID i bor, lekin bitta TCP portni bo'lishadi (Master Round-Robin bilan tarqatadi). **I/O scaling** (HTTP serverni barcha CPU yadrolarida ishlatish) uchun mos.
- **`worker_threads`**: Bitta jarayon ichida alohida threadlar ochadi, `SharedArrayBuffer` orqali xotira ulashishi mumkin va resurs jihatidan yengil. **CPU-bound** vazifalar (rasm qayta ishlash, og'ir kriptografiya, katta hisoblashlar) uchun ishlatiladi.

---

### 2. `child_process.exec()` va `child_process.spawn()` farqi nimada? `[Junior+]`

**Javob:**
- `exec(cmd)`: Shell (`/bin/sh`) ochib buyruqni bajaradi va natijani bitta `Buffer` ga yig'ib callbackka beradi (default max 1MB). Foydalanuvchi kiritgan ma'lumot tushsa **Command Injection** xavfi bor.
- `spawn(cmd, args)`: Shell ochmaydi, argumentlarni massivda oladi (xavfsiz) va natijani `stdout`/`stderr` **Stream** sifatida beradi (katta chiqishlar uchun mos).

---

### 3. Har bir HTTP so'rovda `new Worker()` yaratish nima uchun yomon? `[Middle+]`

**Javob:**
Har bir `new Worker()` chaqiruvi yangi V8 Isolate va Event Loop yaratadi (~30-50ms kechikish va bir necha MB RAM). Yuqori yuklamada bu serverni sekinlashtiradi va xotirani to'ldiradi. Buning o'rniga oldindan yaratilgan **Worker Pool** (`piscina` kabi) ishlatish kerak.
