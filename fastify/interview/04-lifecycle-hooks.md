# Interview: Lifecycle & Hooks

---

### 1. Fastify Request Lifecycle bosqichlarini ketma-ket sanab bering. `[Middle]`

**Javob:**
Asosiy oqim tartibi:
1. `onRequest` (body hali o'qilmagan)
2. `preParsing` (stream'ni o'zgartirish, masalan decompression)
3. *Content-Type Parsing* (body parse qilinadi)
4. `preValidation` (Ajv dan oldin body'ni tozalash)
5. *Schema Validation* (Ajv tekshiruvi)
6. `preHandler` (validatsiyadan keyingi biznes tekshiruvlar)
7. *Route Handler* (asosiy controller)
8. `preSerialization` (javob obyektini o'zgartirish)
9. *Schema Serialization* (`fast-json-stringify`)
10. `onSend` (yakuniy string/Buffer/Stream, header qo'shish)
11. `onResponse` (javob ketgandan keyin: metrikalar, audit)

Qo'shimcha: `onError` (xato yuz berganda) va `onTimeout` (timeout tugaganda).

---

### 2. Auth tekshiruvini `onRequest` da yozish bilan `preHandler` da yozishning farqi nimada? `[Middle+]`

**Javob:**
- `onRequest` body stream'i o'qilishidan va JSON parse qilinishidan **oldin** ishlaydi. Agar foydalanuvchi JWT tokeni noto'g'ri bo'lsa, so'rov darhol 401 bilan rad etiladi va server katta JSON payload'ni parse qilishga CPU/xotira sarflamaydi (DoS himoyasi).
- `preHandler` esa body parse qilinib, Ajv validatsiyasidan o'tgandan **keyin** ishlaydi. Agar ruxsatni tekshirish uchun `request.body` yoki `request.params` dagi ma'lumot kerak bo'lsa (masalan, buyurtma egasini tekshirish), u `preHandler` da yoziladi.

---

### 3. Hook ichida `async` va `done()` ni aralashtirsa nima bo'ladi? `[Middle]`

**Javob:**
`async` funksiya avtomatik ravishda `Promise` qaytaradi. Agar siz `async (request, reply, done) => { done() }` deb yozsangiz, Fastify ikki xil tugatish signalini oladi: ham `Promise` resolve bo'ladi, ham `done()` chaqiriladi.

Natijada keyingi hook yoki route handler ikki marta ishga tushib ketishi, yoki `FST_ERR_REP_ALREADY_SENT` xatosi yuzaga kelishi mumkin. Qoida: `async` hook'da `done` parametrini umuman yozmang.

---

### 4. Hook ichida `reply.send()` chaqirilsa lifecycle qanday o'zgaradi? `[Middle+]`

**Javob:**
`onRequest`, `preParsing`, `preValidation` yoki `preHandler` ichida `reply.send()` chaqirilsa, lifecycle qisqaradi (short-circuit): qolgan barcha hook'lar va asosiy route handler **umuman ishlamaydi**. So'rov to'g'ridan-to'g'ri `onSend` va `onResponse` bosqichlariga o'tadi.

**Pitfall:** `async` hook ichida `return reply.code(401).send(...)` deb `return` yozish shart. Agar `return` yozilmasa, hook funksiyasining qolgan qismi baribir bajarilishda davom etadi.

---

### 5. `preSerialization` va `onSend` hook'larining farqi nimada? `[Senior]`

**Javob:**
- `preSerialization(request, reply, payload)`: `fast-json-stringify` dan **oldin** ishlaydi. `payload` bu yerda hali JavaScript obyekti. Uni o'zgartirish yoki wrapper obyektga o'rash mumkin. Muhim jihati: agar handler `string`, `Buffer` yoki `Stream` qaytarsa, `preSerialization` umuman chaqirilmaydi.
- `onSend(request, reply, payload)`: Serializatsiyadan **keyin** ishlaydi. `payload` endi tayyor `string`, `Buffer` yoki `Stream`. Bu bosqichda response header'larini qo'shish (masalan, `X-Response-Time`) yoki payload'ni siqish bajariladi.
