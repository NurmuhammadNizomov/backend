# Bo'lim 9: Testing (`fastify.inject()`), Clustering va Production Tuning

Ilovani yozib bo'lgach, uni ishonchli testlash va production yuklamasiga moslab sozlash kerak. Fastify'ning o'zi buning uchun kuchli vositalarni beradi.

---

## `fastify.inject()` (`light-my-request`) bilan tezkor testlash

Express'da test yozish uchun ko'pincha `supertest` ishlatiladi. `supertest` har safar haqiqiy TCP port ochadi (yoki ephemeral portga ulanadi), HTTP so'rovni tarmoq stack'idan o'tkazadi.

Fastify esa `light-my-request` kutubxonasiga asoslangan `fastify.inject()` metodiga ega. `inject()` hech qanday TCP port ochmasdan, soxta (simulated) HTTP `IncomingMessage` va `ServerResponse` obyektlarini yaratib, to'g'ridan-to'g'ri Fastify'ning router va lifecycle'iga uzatadi.

```typescript
import { describe, it, expect, beforeAll, afterAll } from 'vitest'
import { buildApp } from '../src/app'

describe('Orders API', () => {
  const app = buildApp()

  beforeAll(async () => {
    await app.ready() // Pluginlarni yuklaydi, lekin port ochmaydi
  })

  afterAll(async () => {
    await app.close()
  })

  it('POST /orders returns 201 for valid payload', async () => {
    const response = await app.inject({
      method: 'POST',
      url: '/orders',
      headers: {
        authorization: 'Bearer test-token'
      },
      payload: {
        pickupLat: 41.311,
        pickupLng: 69.279,
        tariff: 'comfort'
      }
    })

    expect(response.statusCode).toBe(201)
    const body = response.json()
    expect(body).toHaveProperty('id')
  })

  it('POST /orders returns 400 on invalid tariff', async () => {
    const response = await app.inject({
      method: 'POST',
      url: '/orders',
      payload: {
        pickupLat: 41.311,
        pickupLng: 69.279,
        tariff: 'helicopter'
      }
    })

    expect(response.statusCode).toBe(400)
  })
})
```

`app.inject()` natijasida `response.json()` tayyor parse qilingan obyektni qaytaradi. Tarmoq overhead'i bo'lmagani uchun yuzlab integration testlar bir necha soniyada o'tadi va CI/CD da port to'qnashuvi (`EADDRINUSE`) muammosi bo'lmaydi.

---

## Production Timeout va Limit Sozlamalari

Production'da Node.js va Fastify'ning default sozlamalarini o'zgartirmasdan qoldirish Slowloris hujumlariga yoki `502 Bad Gateway` xatolariga olib kelishi mumkin.

```typescript
const fastify = Fastify({
  logger: true,
  // 1. Tarmoq ulanishi va so'rov timeoutlari
  connectionTimeout: 10_000, // TCP ulanishdan keyin headerlar kelishi uchun max vaqt (ms)
  requestTimeout: 30_000,    // Butun HTTP so'rov tugashi uchun max vaqt (ms)
  keepAliveTimeout: 65_000,  // Muhim! Load balancer'dan katta bo'lishi kerak

  // 2. Payload hajmi cheklovi
  bodyLimit: 1048576, // 1 MB (default). Katta fayllar uchun stream ishlating
  maxParamLength: 100
})
```

### `keepAliveTimeout` va 502 Bad Gateway muammosi

Bu real production'da eng ko'p uchraydigan tarmoq xatosi. AWS ALB (yoki Nginx) default `idle_timeout` qiymati `60` soniya. Node.js'ning default `keepAliveTimeout` qiymati esa `5` soniya (`5000ms`), Fastify'da esa `72000ms` (72 soniya) qilib qo'yilgan (lekin Node versiyasiga qarab tekshirish kerak).

Agar Node.js server `keepAliveTimeout` ni `5s` da ushlab tursa:
1. ALB ochiq TCP ulanishdan yangi so'rov yuboradi.
2. Aynan shu millisekundda Node.js `5s` tugadi deb TCP ulanishni yopib qo'yadi (`FIN`).
3. ALB mijozga `502 Bad Gateway` qaytaradi.

Qoida: Serverning `keepAliveTimeout` qiymati har doim Load Balancer'ning idle timeout'idan **kattaroq** (masalan, LB = 60s bo'lsa, Fastify = 65s) bo'lishi kerak.

---

## Graceful Shutdown (`close-with-grace`)

Kubernetes yoki Docker konteynerni yangilaganda (`SIGTERM` yuborganda) jarayonni darhol `process.exit(0)` qilib o'ldirish mumkin emas. Aks holda ayni damda bajarilayotgan to'lov yoki buyurtma so'rovlari yarim yo'lda uzilib qoladi.

`close-with-grace` kutubxonasi `SIGTERM` va `SIGINT` signallarini ushlaydi, `fastify.close()` ni chaqiradi (yangi so'rovlarni qabul qilishni to'xtatadi, mavjudlarini tugatishni kutadi va `onClose` hook'lari orqali DB/Redis ulanishlarini yopadi).

```typescript
import closeWithGrace from 'close-with-grace'

const fastify = Fastify({ logger: true })

// ... pluginlar va routelar

const closeListeners = closeWithGrace({ delay: 10_000 }, async ({ signal, err }) => {
  if (err) {
    fastify.log.error({ err }, 'Server crashing due to error')
  } else {
    fastify.log.info(`Received ${signal}, shutting down gracefully`)
  }
  await fastify.close()
})

fastify.addHook('onClose', async () => {
  closeListeners.uninstall()
})

await fastify.listen({ port: 3000, host: '0.0.0.0' })
```

### `host: '0.0.0.0'` eslatmasi
Docker ichida `fastify.listen({ port: 3000 })` deb yozsangiz, Fastify faqat `127.0.0.1` (localhost) ni tinglaydi va konteyner tashqarisidan so'rov kira olmaydi. Konteynerlar uchun doim `host: '0.0.0.0'` ko'rsating.

---

## Tashqi HTTP so'rovlar uchun `undici`

Fastify yaratuvchilari tomonidan yozilgan `undici` Node.js'ning rasmiy va eng tez HTTP/1.1 & HTTP/2 klientidir (`fetch()` ham Node.js ichida `undici` ustiga qurilgan). Mikroservislar o'rtasida yuqori tezlikda so'rov yuborish uchun `axios` o'rniga `undici.Pool` ishlatish tavsiya etiladi, chunki u connection pooling (HTTP Keep-Alive ulanishlarini qayta ishlatish) va minimal xotira ajratishni ta'minlaydi.

```typescript
import { Pool } from 'undici'

// Bitta hostga doimiy ulanishlar hovuzi (connection pool)
const paymentPool = new Pool('https://payments.internal.svc', {
  connections: 50,
  pipelining: 1
})

fastify.post('/pay', async (request) => {
  const { statusCode, body } = await paymentPool.request({
    path: '/v1/charge',
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify(request.body)
  })

  const data = await body.json()
  return { statusCode, data }
})
```

### Clustering haqida qisqacha
Node.js bitta CPU yadrosida ishlaydi. 8 yadroli serverda `node:cluster` yoki PM2 (`exec_mode: 'cluster'`) ishlatish mumkin, lekin zamonaviy Kubernetes muhitida har bir pod'ga 1 vCPU berib, gorizontal scaling (N ta pod) qilish afzalroq: bunda loglar, metrikalar va graceful shutdown ancha sodda va bashoratli bo'ladi.

---

**Kurs yakunlandi.** Interview savollariga o'tish: [Interview Savollari](interview/00-index.md)
