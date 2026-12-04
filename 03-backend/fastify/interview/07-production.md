# Interview: Logging, Security & Production

---

### 1. Pino logger'i nima uchun `console.log()` dan tez va `redact` nima vazifa bajaradi? `[Middle]`

**Javob:**
`console.log()` stdout'ga yozishda event loop'ni band qilishi va formatlashda sekin ishlashi mumkin. Pino esa minimal JSON serializatsiya qiladi va v7+ dan boshlab transportlarni (faylga yozish, `pino-pretty`, tashqi servisga yuborish) alohida Worker Thread'ga ko'chiradi.

`redact` opsiyasi esa logga tushishidan oldin `req.headers.authorization`, `body.password` kabi maxfiy maydonlarni `[REDACTED]` ga almashtirib, xavfsizlikni ta'minlaydi. `pino-pretty` ni hech qachon production'da yoqmaslik kerak, chunki u CPU'ni ko'p yeydi va JSON log parserlarini buzadi.

---

### 2. `AsyncLocalStorage` Fastify'da nima uchun ishlatiladi? `[Senior]`

**Javob:**
Clean Architecture'da biznes servislar `FastifyRequest` obyektidan xabardor bo'lmasligi kerak. Lekin servis ichida log yozganda `req.id` (correlation ID) logga tushishi zarur.

`onRequest` hook'ida `AsyncLocalStorage.run({ reqId: request.id, log: request.log }, done)` chaqirilsa, shu so'rov doirasidagi barcha asinxron funksiyalar (DB repository, domain service) parametr uzatmasdan (`prop drilling` siz) `requestContext.getStore()` orqali joriy so'rov logger'ini olishi mumkin.

---

### 3. `@fastify/rate-limit` ishlatganda `trustProxy: true` va Redis nega kerak? `[Middle+]`

**Javob:**
1. **`trustProxy: true`:** Agar Fastify Nginx yoki Cloudflare ortida tursa, `trustProxy` yoqilmasa `request.ip` har doim proxy'ning ichki IP manzili bo'lib qoladi. Natijada rate-limit barcha foydalanuvchilarni bitta IP deb o'ylab, butun tizimni bloklab qo'yadi.
2. **Redis Store:** Default `in-memory` store faqat bitta Node.js jarayonida ishlaydi. Production'da bir nechta pod/worker bo'lganda umumiy limitni sanash uchun Redis ulanishi shart.

---

### 4. `fastify.inject()` ning `supertest` dan ustunligi nimada? `[Middle]`

**Javob:**
`fastify.inject()` (`light-my-request` asosida) haqiqiy TCP socket va port ochmasdan, soxta HTTP so'rov obyektini to'g'ridan-to'g'ri Fastify router va lifecycle'iga uzatadi. Natijada testlar bir necha barobar tez ishlaydi va CI/CD muhitida port to'qnashuvi (`EADDRINUSE`) muammosi yuzaga kelmaydi.

---

### 5. AWS ALB / Nginx ortidagi Fastify serverda `502 Bad Gateway` xatosi nima uchun chiqadi va qanday tuzatiladi? `[Senior]`

**Javob:**
Sababi `keepAliveTimeout` nomutanosibligi. Agar Load Balancer (masalan, AWS ALB) `idle_timeout = 60s` bo'lsa va Node.js/Fastify serverining `keepAliveTimeout` qiymati undan kichik bo'lsa (masalan, Node default `5s`), server ochiq TCP ulanishni yopayotgan millisekundda LB o'sha ulanishdan yangi so'rov yuborib qolishi mumkin. LB yopiq socket'ga urilib mijozga `502 Bad Gateway` qaytaradi.

**Yechim:** Fastify'da `keepAliveTimeout` ni LB timeout'idan kattaroq qilish (masalan, LB = 60s bo'lsa, `keepAliveTimeout: 65_000`).

---

### 6. Graceful shutdown nima va `close-with-grace` qanday ishlaydi? `[Middle+]`

**Javob:**
Serverga `SIGTERM` yoki `SIGINT` kelganda jarayonni darhol to'xtatib qo'yish bajarilayotgan so'rovlarni uzib qo'yadi. `close-with-grace` signalni ushlab `fastify.close()` ni chaqiradi:
1. Server yangi ulanishlarni qabul qilishni to'xtatadi.
2. Hozir bajarilayotgan HTTP so'rovlar tugashini kutadi.
3. `onClose` hook'larini ishga tushirib, DB va Redis ulanishlarini xavfsiz yopadi.
4. Agar `delay` (masalan, 10 soniya) ichida tugamasa, jarayonni majburiy yakunlaydi.
