# Bo'lim 4: Request Lifecycle va Hooks

Express'da hamma narsa bitta `middleware(req, res, next)` tushunchasiga yig'ilgan. Autentifikatsiya ham, body parsing ham, logging ham bir xil mexanizmda ishlaydi. Fastify esa so'rovning hayot siklini qat'iy bosqichlarga ajratadi. Har bir bosqichning aniq vazifasi va unga mos hook'i bor.

---

## To'liq Request Lifecycle (9 ta bosqich)

So'rov serverga kirib kelgandan javob chiqib ketguncha quyidagi tartibda o'tadi:

```
Incoming Request
  │
  ▼
1. onRequest          (body hali o'qilmagan: auth, rate-limit)
  │
  ▼
2. preParsing         (stream'ni o'zgartirish: decompression)
  │
  ▼
[ Content-Type Parsing ] (JSON/Form body o'qiladi va parse qilinadi)
  │
  ▼
3. preValidation      (Ajv validation'dan oldin body'ni tuzatish)
  │
  ▼
[ Schema Validation ]    (Ajv params, query, headers, body'ni tekshiradi)
  │
  ▼
4. preHandler         (body validatsiyadan o'tgan: biznes tekshiruvlar, RBAC)
  │
  ▼
5. Route Handler      (asosiy controller logikasi)
  │
  ▼
6. preSerialization   (javob obyektini o'zgartirish, faqat JSON/Object uchun)
  │
  ▼
[ Schema Serialization ] (fast-json-stringify ishlaydi)
  │
  ▼
7. onSend             (yakuniy string/Buffer/Stream ustida ishlash, header qo'shish)
  │
  ▼
[ Outgoing Response ]
  │
  ▼
8. onResponse         (javob mijozga ketib bo'lgach: metrika, audit log)
```

Bularga qo'shimcha ravishda ikkita maxsus holat hook'i mavjud:
- `onError`: So'rov davomida xatolik yuz berganda va mijozga yuborilishidan oldin ishlaydi (faqat logging/monitoring uchun, bu yerda xatoni o'zgartirib bo'lmaydi).
- `onTimeout`: `connectionTimeout` yoki `requestTimeout` tugaganda ishga tushadi.

---

## Har bir asosiy hook'ning amaliy vazifasi

### `onRequest`
Bu eng birinchi nuqta. Bu bosqichda `request.body` hali `undefined` bo'ladi, chunki tarmoqdan kelayotgan stream hali o'qilmagan. Shu sababli:
- Rate limiting
- JWT / API Key tekshirish
- IP whitelist
kabi tekshiruvlarni aynan `onRequest` da qilish kerak. Agar foydalanuvchi ruxsatga ega bo'lmasa, server katta JSON body'ni parse qilib CPU va xotirani sarflab o'tirmaydi.

### `preParsing`
Body stream'i parser'ga tushishidan oldin ishlaydi. Masalan, siqilgan (`gzip`) yoki shifrlangan payload'ni ochib berish uchun `(request, reply, payload)` ko'rinishida yangi stream qaytaradi.

### `preValidation`
Body allaqachon JSON obyektiga aylangan, lekin Ajv hali uni tekshirmagan. Agar kelgan ma'lumotni Ajv tekshiruvidan oldin normallashtirish kerak bo'lsa (masalan, `email` ni `.trim().toLowerCase()` qilish), shu yerda bajariladi.

### `preHandler`
Schema validation muvaffaqiyatli o'tganidan keyin ishlaydi. `request.body` va `request.params` endi to'liq ishonchli va kerakli turda. Resurs egasini tekshirish (masalan, "bu buyurtma rostdan ham shu foydalanuvchiga tegishlimi?") kabi DB so'rovlari `preHandler` da yoziladi.

### `preSerialization` vs `onSend`
- `preSerialization(request, reply, payload)`: `payload` hali JavaScript obyekti. Uni o'zgartirish yoki o'rab qo'yish (`return { data: payload }`) mumkin. Agar `handler` string, Buffer yoki Stream qaytarsa, `preSerialization` chaqirilmaydi!
- `onSend(request, reply, payload)`: `payload` endi serializatsiya qilingan string, Buffer yoki Stream. Bu yerda maxsus header qo'shish (masalan, `X-Response-Time`) yoki javobni siqish mumkin.

### `onResponse`
Javob socket'ga yozib bo'lingandan keyin chaqiriladi. Bu yerda `reply.send()` chaqirib bo'lmaydi. Faqat metrikalar (`Prometheus` histogram), audit loglar va resurslarni tozalash uchun ishlatiladi.

---

## `async` vs `done()` callback

Fastify hook'larni ikki xil usulda qabul qiladi: `async/await` (Promise) yoki `done()` callback.

```typescript
// 1-usul: async/await (tavsiya etiladi)
fastify.addHook('onRequest', async (request, reply) => {
  const token = request.headers.authorization
  if (!token) {
    return reply.code(401).send({ error: 'Unauthorized' })
  }
})

// 2-usul: callback (done)
fastify.addHook('onRequest', (request, reply, done) => {
  if (!request.headers.authorization) {
    reply.code(401).send({ error: 'Unauthorized' })
    return // reply.send() dan keyin done() chaqirish shart emas, lekin return qilish kerak
  }
  done()
})
```

### Eng xavfli xato: `async` va `done()` ni aralashtirish

```typescript
// XATO: async funksiya parametrida done bor
fastify.addHook('onRequest', async (request, reply, done) => {
  await checkSomething()
  done() // XATO! Promise ham resolve bo'ladi, done() ham chaqiriladi
})
```

Bu holatda Fastify hook ikki marta tugadi deb o'ylaydi va keyingi bosqichlar yoki handler ikki marta ishga tushib ketishi, yoki `FST_ERR_REP_ALREADY_SENT` xatosi chiqishi mumkin. `async` ishlatsangiz, `done` parametrini umuman yozmang.

---

## Early Reply (`reply.send()` hook ichida)

Agar `onRequest`, `preParsing`, `preValidation` yoki `preHandler` ichida `reply.send()` chaqirilsa, Fastify qolgan barcha hook'larni va asosiy route handler'ni **bekor qiladi** (short-circuit). So'rov to'g'ridan-to'g'ri `onSend` va `onResponse` bosqichlariga o'tadi.

```typescript
fastify.addHook('onRequest', async (request, reply) => {
  const cached = await cache.get(request.url)
  if (cached) {
    // Handler umuman ishlamaydi!
    return reply.code(200).send(cached)
  }
})
```

### Production Pitfall: `return reply.send()` yozmaslik

`async` hook ichida `reply.send(...)` ni chaqirib, lekin `return` qilmaslik juda keng tarqalgan xato:

```typescript
// XATO:
fastify.addHook('onRequest', async (request, reply) => {
  if (!request.headers['x-api-key']) {
    reply.code(401).send({ error: 'Missing key' })
    // return yo'q! Funksiya pastga qarab davom etadi
  }
  await heavyDbAudit(request) // Bu ham ishlab ketadi!
})
```

Bundan tashqari, agar `reply.send()` chaqirilgandan keyin funksiya oxirida `return` bo'lmasa va yana xatolik otilsa, Fastify allaqachon yuborilgan javob ustiga xato yuborishga urinib warning beradi. Har doim `return reply.code(401).send(...)` deb yozing.

### Route-level vs Instance-level hook

`fastify.addHook(...)` o'sha encapsulation kontekstidagi barcha route'larga ta'sir qiladi. Agar hook faqat bitta route uchun kerak bo'lsa, uni route opsiyasida berish mumkin:

```typescript
fastify.get('/secret', {
  preHandler: async (request, reply) => {
    if (request.headers['x-admin'] !== '1') {
      return reply.code(403).send({ error: 'Forbidden' })
    }
  }
}, async () => {
  return { secret: 42 }
})
```

---

**Keyingi bo'lim:** [Bo'lim 5: JSON Schema, Ajv va TypeBox](05-schemas-validation.md)
