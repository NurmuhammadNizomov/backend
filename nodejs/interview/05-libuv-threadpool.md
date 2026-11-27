# Interview: Bo'lim 5 — libuv Thread Pool

---

### 1. Qaysi operatsiyalar libuv Thread Poolni band qiladi, qaysilari esa yo'q? `[Middle+]`

**Javob:**
- **Thread Poolni band qilmaydi (OS Kernel epoll/kqueue/IOCP)**: TCP/UDP soketlar, HTTP server va klient so'rovlari, `dns.resolve()`.
- **Thread Poolni band qiladi (default 4 ta thread)**: `node:fs` (barcha asinxron fayl operatsiyalari), `dns.lookup()`, `crypto.pbkdf2/scrypt/randomBytes` (async), `node:zlib` (siqish/ochish).

---

### 2. `dns.lookup()` va `dns.resolve()` o'rtasidagi farq nima? `[Senior]`

**Javob:**
`dns.lookup()` OS ning sinxron `getaddrinfo()` funksiyasini chaqiradi, shuning uchun u **libuv thread poolini** band qiladi (`/etc/hosts` ni ham o'qiydi). `dns.resolve()` esa `c-ares` orqali to'g'ridan-to'g'ri UDP/TCP tarmoq so'rovi yuboradi va thread poolni band qilmaydi.

**Production misol:** Agar servis tashqi API larga doimiy yangi ulanish ochsa, `dns.lookup()` thread poolni to'ldirib, parallel ishlayotgan `fs` yoki `crypto` amallarini sekinlashtirib qo'yishi mumkin. HTTP Keep-Alive ishlatish bu muammoni kamaytiradi.

---

### 3. `UV_THREADPOOL_SIZE` ni qachon va qanday o'zgartirish kerak? `[Middle]`

**Javob:**
Default qiymat `4`, maksimal `1024`. Agar ilovada parallel `fs`, `scrypt` yoki `zlib` amallari ko'p bo'lsa, uni CPU yadrolar soniga moslab (masalan, 8 yoki 16) oshirish mumkin. Muhim shart: bu env o'zgaruvchi thread pool ishga tushishidan **oldin** (eng yaxshisi shell/Docker env da) berilishi kerak.
