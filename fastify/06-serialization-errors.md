# Bo'lim 6: Serialization, Content-Type Parsers va Error Handling

So'rov kelib, validatsiyadan o'tib, handler ishlagandan keyin javobni mijozga to'g'ri va xavfsiz uzatish, hamda nostandart formatlar yoki xatoliklarni boshqarish kerak bo'ladi.

---

## Response Schema (`200`, `201`): Tezlik va Data Leak Himoyasi

Oldingi bo'limda ko'rganimizdek, `schema.response` berilganda Fastify `fast-json-stringify` ishlatadi. Lekin uning ikkinchi, xavfsizlik jihati ko'pincha e'tibordan chetda qoladi.

Tasavvur qiling, handler PostgreSQL'dan `SELECT * FROM users WHERE id = $1` qilib butun qatorni qaytardi. Bazada esa `password_hash`, `pin_code`, `internal_notes` ustunlari bor.

```typescript
fastify.get('/users/:id', {
  schema: {
    response: {
      200: {
        type: 'object',
        properties: {
          id: { type: 'string' },
          fullName: { type: 'string' },
          phone: { type: 'string' }
        }
      }
    }
  }
}, async (request) => {
  const user = await db.findUserById(request.params.id)
  // user obyektida password_hash bo'lsa ham, mijozga faqat id, fullName, phone ketadi
  return user
})
```

### Status kodlar bo'yicha ajratish (`2xx`, `4xx`)
Response schemani aniq status kodga (`200`, `201`) yoki guruhga (`'2xx'`, `'4xx'`) bog'lash mumkin. Agar handler `reply.code(201).send(...)` qilsa-yu, schemada faqat `200` yozilgan bo'lsa, `201` javobi `fast-json-stringify` dan o'tmaydi va oddiy `JSON.stringify` ishlaydi (bunda data leak ham sodir bo'lishi mumkin!). Har doim handler qaytaradigan aniq status kodga mos schema yozing.

### Pitfall: `Date` obyektlari `fast-json-stringify` da
`fast-json-stringify` ichida `createdAt: { type: 'string', format: 'date-time' }` bo'lsa va siz JS `new Date()` obyektini qaytarsangiz, u avtomatik `.toISOString()` ga o'giriladi. Lekin `type: 'object'` deb qo'ysangiz, `Date` obyekti `{}` (bo'sh obyekt) bo'lib ketadi. Sana maydonlarini doim `type: 'string'` deb belgilang.

---

## Custom Content-Type Parser (`addContentTypeParser`)

Fastify sukut bo'yicha faqat `application/json` va `text/plain` ni parse qiladi. Agar webhook (masalan, Stripe yoki Click/Payme) `application/x-www-form-urlencoded`, `application/xml` yoki imzo tekshirish uchun xom `Buffer` (raw body) talab qilsa, `addContentTypeParser` ishlatiladi.

### Misol 1: Webhook uchun Raw Body olish (HMAC signature tekshirish)

Stripe yoki to'lov tizimlari imzoni tekshirish uchun JSON'ga aylantirilmagan xom baytlarni talab qiladi. Agar global `application/json` parser'ni o'zgartirsak, butun loyihaga ta'sir qiladi. Shuning uchun buni alohida encapsulated plugin ichida yozish eng to'g'ri yo'l:

```typescript
fastify.register(async function webhookScope(instance) {
  // Faqat shu scope ichida application/json parser'ni qayta yozamiz
  instance.addContentTypeParser(
    'application/json',
    { parseAs: 'buffer' },
    function (req, body, done) {
      try {
        // Xom buffer'ni saqlab qo'yamiz (oldindan decorateRequest('rawBody', null) qilingan bo'lsin)
        req.rawBody = body
        const json = JSON.parse(body.toString('utf8'))
        done(null, json)
      } catch (err: any) {
        err.statusCode = 400
        done(err, undefined)
      }
    }
  )

  instance.post('/webhooks/stripe', async (request) => {
    const signature = request.headers['stripe-signature']
    // request.rawBody va request.body ikkalasi ham mavjud
    return { received: true }
  })
})
```

### Misol 2: `application/octet-stream` yoki maxsus binary format

```typescript
fastify.addContentTypeParser(
  'application/octet-stream',
  { parseAs: 'buffer' },
  (req, payload, done) => {
    done(null, payload)
  }
)
```

---

## `setErrorHandler` Encapsulation va `setNotFoundHandler`

Fastify'da xatoliklarni ushlash ham encapsulation qoidasiga bo'ysunadi. Agar birorta modulingiz (masalan, `/api/v1/payments`) boshqacha error format qaytarishi kerak bo'lsa, o'sha plugin ichida alohida `setErrorHandler` yozishingiz mumkin.

```typescript
fastify.setErrorHandler((error, request, reply) => {
  // Ajv validation xatosi
  if (error.validation) {
    return reply.status(400).send({
      code: 'VALIDATION_ERROR',
      message: error.message,
      details: error.validation
    })
  }

  // Kutilmagan 500 xatolar
  if (!error.statusCode || error.statusCode >= 500) {
    request.log.error({ err: error }, 'Unhandled server error')
    return reply.status(500).send({
      code: 'INTERNAL_ERROR',
      message: 'Ichki server xatoligi'
    })
  }

  return reply.status(error.statusCode).send({
    code: error.code || 'APP_ERROR',
    message: error.message
  })
})
```

### `setErrorHandler` da zanjir (Parent fallback)

Agar bola plugin ichida `setErrorHandler` yozilgan bo'lsa va siz ma'lum bir xatoni qayta ishlamay, ota (parent) error handler'ga uzatmoqchi bo'lsangiz, `throw error` qilish kifoya (yoki `reply.send(error)`). Fastify uni yuqori kontekstdagi error handler'ga uzatadi.

### `setNotFoundHandler` va Xavfsizlik

Mavjud bo'lmagan route'ga so'rov kelganda `setNotFoundHandler` ishlaydi. Bu yerda ikkita muhim narsa bor:
1. Agar siz `@fastify/rate-limit` ishlatayotgan bo'lsangiz va `404` so'rovlarni ham limitlamoqchi bo'lsangiz, `setNotFoundHandler` ga `preHandler` hook'ini ulash mumkin.
2. `setNotFoundHandler` ham encapsulation'ga bo'ysunadi: `/api/*` prefix ostida yozilgan 404 handler `/admin/*` ga ta'sir qilmaydi.

```typescript
fastify.setNotFoundHandler((request, reply) => {
  return reply.code(404).send({
    code: 'NOT_FOUND',
    message: `Route ${request.method}:${request.url} topilmadi`
  })
})
```

### Production Pitfall: Error Handler ichida `error` obyektini to'g'ridan-to'g'ri qaytarish

Production'da hech qachon `error.stack` yoki PostgreSQL'dan kelgan xom xatoni (`duplicate key value violates unique constraint "users_email_key"`) mijozga qaytarmang. Bu DB strukturasini oshkor qiladi. 500-darajali xatolarni `request.log.error(error)` bilan Pino'ga yozib, mijozga umumiy xabar bering.

---

**Keyingi bo'lim:** [Bo'lim 7: Pino Logging va OpenTelemetry](07-logging-tracing.md)
