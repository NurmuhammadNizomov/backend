# Bo'lim 8: Auth, Rate Limiting va Security

Fastify ekotizimida xavfsizlik uchun rasmiy `@fastify/*` pluginlar to'plami mavjud. Ular encapsulation va Fastify lifecycle'iga to'liq moslashtirilgan.

---

## `@fastify/helmet`, `@fastify/cors` va `@fastify/rate-limit`

### 1. `@fastify/helmet`
HTTP security header'larini (`Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`, `X-Content-Type-Options`) avtomatik qo'shadi. `onSend` hook'ida ishlaydi.

```typescript
import helmet from '@fastify/helmet'

await fastify.register(helmet, {
  // Agar Swagger UI ishlatsangiz, CSP ni moslashtirish kerak bo'lishi mumkin
  contentSecurityPolicy: process.env.NODE_ENV === 'production'
})
```

### 2. `@fastify/cors`
Cross-Origin Resource Sharing qoidalarini boshqaradi. Production'da `origin: true` (hamma domenga ruxsat) qoldirish xavfli. Aniq domenlar ro'yxatini bering:

```typescript
import cors from '@fastify/cors'

await fastify.register(cors, {
  origin: ['https://admin.taxi.uz', 'https://app.taxi.uz'],
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true
})
```

### 3. `@fastify/rate-limit` (In-Memory vs Redis Store)
DDoS va brute-force hujumlaridan himoya qiladi. Default holatda rate-limit hisoblagichi server xotirasida (`in-memory`) saqlanadi. Lekin production'da sizda 4 ta Kubernetes pod yoki 8 ta cluster worker bo'lsa, in-memory store ishlamaydi (har bir worker alohida sanaydi). Shuning uchun Redis store ulash shart:

```typescript
import rateLimit from '@fastify/rate-limit'
import Redis from 'ioredis'

const redis = new Redis(process.env.REDIS_URL!)

await fastify.register(rateLimit, {
  max: 100, // 1 daqiqada maksimal 100 ta so'rov
  timeWindow: '1 minute',
  redis,
  keyGenerator: (request) => {
    // Login bo'lgan user uchun user.id, aks holda IP bo'yicha cheklash
    return request.currentUser?.id || request.ip
  }
})
```

**Route-level cheklov:** Login yoki SMS OTP yuborish endpointlariga qattiqroq limit qo'yish mumkin:

```typescript
fastify.post('/auth/otp', {
  config: {
    rateLimit: {
      max: 3,
      timeWindow: '1 minute'
    }
  }
}, async (request) => {
  // ...
})
```

### Production Pitfall: `trustProxy` ni unutish
Agar Fastify Nginx, Cloudflare yoki AWS ALB ortida tursa, `request.ip` har doim load balancer'ning ichki IP manzili (`10.0.0.1`) bo'lib qoladi. Natijada rate-limit bitta foydalanuvchini emas, butun saytning barcha foydalanuvchilarini bloklab qo'yadi! Buning oldini olish uchun `Fastify({ trustProxy: true })` (yoki aniq proxy IP'larini) yoqish shart.

---

## `@fastify/jwt`, `@fastify/cookie` va `@fastify/auth`

### `@fastify/jwt` va `@fastify/cookie`
JWT autentifikatsiya va HttpOnly cookie bilan ishlash:

```typescript
import fastifyCookie from '@fastify/cookie'
import fastifyJwt from '@fastify/jwt'

await fastify.register(fastifyCookie)
await fastify.register(fastifyJwt, {
  secret: process.env.JWT_SECRET!,
  cookie: {
    cookieName: 'access_token',
    signed: false
  }
})

// Auth tekshiruvchi decorator
fastify.decorate('authenticate', async function (request, reply) {
  try {
    await request.jwtVerify()
  } catch (err) {
    return reply.code(401).send({ error: 'Invalid or expired token' })
  }
})
```

`request.jwtVerify()` avval `Authorization: Bearer ...` header'ini, agar u bo'lmasa `access_token` cookie'sini tekshiradi va dekodlangan payload'ni `request.user` ga yozadi.

### `@fastify/auth` bilan murakkab ruxsatlar (OR / AND logikasi)

Ba'zan bitta endpoint'ga ham Admin (JWT orqali), ham ichki mikroservis (API Key orqali) kira olishi kerak. Buni `if/else` bilan bitta hook'da aralashtirmasdan `@fastify/auth` bilan birlashtirish mumkin:

```typescript
import fastifyAuth from '@fastify/auth'

await fastify.register(fastifyAuth)

fastify.decorate('verifyApiKey', async (request) => {
  if (request.headers['x-api-key'] !== process.env.INTERNAL_API_KEY) {
    throw new Error('Invalid API Key')
  }
})

fastify.get('/internal/orders', {
  preHandler: fastify.auth([
    fastify.authenticate,
    fastify.verifyApiKey
  ], { relation: 'or' }) // Ikkalasidan biri o'tsa yetarli
}, async () => {
  return { orders: [] }
})
```

### Security Pitfall: JWT `secret` zaifligi va Algorithm Confusion
- `secret` hech qachon kod ichida hardcoded bo'lmasin va kamida 32 baytli tasodifiy satr bo'lsin.
- `@fastify/jwt` da `verify: { algorithms: ['HS256'] }` (yoki `RS256`) ni aniq ko'rsatish tavsiya etiladi, bu `none` yoki boshqa kutilmagan algoritm hujumlaridan himoya qiladi.

---

**Keyingi bo'lim:** [Bo'lim 9: Testing (`fastify.inject()`), Clustering va Production Tuning](09-testing-production.md)
