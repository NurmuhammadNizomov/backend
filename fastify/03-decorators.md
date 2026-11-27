# Bo'lim 3: Decorators va Dependency Sharing

Fastify'da pluginlar o'rtasida obyekt, funksiya yoki qiymatlarni ulashish uchun `decorate`, `decorateRequest` va `decorateReply` API'lari ishlatiladi. Bu oddiy `obj.prop = val` dan farqli o'laroq ikkita muammoni hal qiladi: nom to'qnashuvini (collision) oldini oladi va V8 Hidden Class'ni saqlab qoladi.

---

## `decorate`, `decorateRequest`, `decorateReply`

### 1. `fastify.decorate(name, value)`
`FastifyInstance` obyektiga yangi xususiyat yoki metod qo'shadi. Odatda DB pool, config, cache client yoki umumiy servislarni ulashish uchun ishlatiladi.

```typescript
fastify.decorate('config', {
  jwtSecret: process.env.JWT_SECRET!,
  env: process.env.NODE_ENV
})

// Agar 'config' nomli decorator allaqachon mavjud bo'lsa, Fastify xato otadi:
// FST_ERR_DEC_ALREADY_PRESENT: The decorator 'config' has already been added!
```

### 2. `fastify.decorateRequest(name, initialValue)`
Har bir kelayotgan `request` obyektiga maydon qo'shadi. Bu yerda V8 Hidden Class optimizatsiyasi juda muhim. Agar boshlang'ich qiymatni `null` qilib bersangiz, V8 konstruktor vaqtidayoq `request` obyekti shakliga shu maydonni qo'shib qo'yadi. Keyin `onRequest` yoki `preHandler` hook'ida unga haqiqiy qiymat berilganda V8 yangi Hidden Class yaratmaydi.

```typescript
fastify.decorateRequest('currentUser', null)

fastify.addHook('preHandler', async (request) => {
  request.currentUser = await verifyToken(request.headers.authorization)
})
```

### 3. `fastify.decorateReply(name, initialValue)`
`reply` obyektiga yordamchi metodlar yoki maydonlar qo'shadi. Masalan, standartlashtirilgan API javob formati uchun:

```typescript
fastify.decorateReply('sendSuccess', function (data: unknown, statusCode = 200) {
  return this.code(statusCode).send({
    ok: true,
    data
  })
})

fastify.get('/ping', async (_request, reply) => {
  return reply.sendSuccess({ pong: true })
})
```

E'tibor bering: `decorateReply` da `this` `FastifyReply` instance'iga ishora qilishi uchun arrow function `() => {}` emas, oddiy `function () {}` ishlatish shart.

---

## Reference Type Muammosi (Jiddiy Pitfall)

Fastify'da eng ko'p uchraydigan va xavfli xatolardan biri bu `decorateRequest` yoki `decorateReply` ga obyekt yoki massivni (reference type) to'g'ridan-to'g'ri boshlang'ich qiymat qilib berishdir.

```typescript
// XAVFLI VA XATO KOD:
fastify.decorateRequest('context', {})

fastify.addHook('onRequest', async (request) => {
  request.context.userId = getUserId(request)
})
```

Nima uchun bu xavfli? Chunki `decorateRequest` berilgan qiymatni `FastifyRequest.prototype` ga yozadi. Barcha HTTP so'rovlar aynan bitta `context` obyektiga havola (reference) oladi. Natijada:
1. A foydalanuvchining so'rovi `request.context.userId = 10` yozadi.
2. Parallel kelgan B foydalanuvchining so'rovi `request.context.userId` ni o'qiganda `10` ni ko'rib qoladi (Cross-request data leak!).
3. Yangiroq Fastify versiyalari (v4/v5) bundan himoyalanish uchun `decorateRequest('x', {})` yozsangiz darhol `FST_ERR_DEC_REFERENCE_TYPE` xatosi bilan serverni to'xtatadi.

### To'g'ri yechimlar

**1-usul: Boshlang'ich qiymatni `null` qilish va hook ichida yangi obyekt berish**

```typescript
fastify.decorateRequest('reqContext', null)

fastify.addHook('onRequest', async (request) => {
  request.reqContext = {
    startTime: Date.now(),
    userId: null
  }
})
```

**2-usul: `getter` va `setter` ishlatish**
Agar maydon har safar yangi obyekt bo'lishi kerak bo'lsa yoki lazy initialization qilmoqchi bo'lsangiz, descriptor berish mumkin:

```typescript
const kContext = Symbol('requestContext')

fastify.decorateRequest(kContext, null)

fastify.decorateRequest('reqContext', {
  getter() {
    if (!this[kContext]) {
      this[kContext] = { startTime: Date.now() }
    }
    return this[kContext]
  }
})
```

---

## TypeScript Module Augmentation (`declare module 'fastify'`)

JavaScript'da decorator qo'shgandan keyin `fastify.db` yoki `request.currentUser` ishlayveradi. TypeScript esa `Property 'db' does not exist on type 'FastifyInstance'` deb kompilyatsiya xatosini beradi.

Buni hal qilish uchun TypeScript'ning **Module Augmentation** mexanizmidan foydalaniladi. Odatda `src/types/fastify.d.ts` fayli ochiladi (yoki tegishli plugin faylining o'zida yoziladi):

```typescript
// src/types/fastify.d.ts
import { Pool } from 'pg'

export interface AuthUser {
  id: string
  role: 'admin' | 'driver' | 'passenger'
}

declare module 'fastify' {
  interface FastifyInstance {
    db: Pool
  }

  interface FastifyRequest {
    currentUser: AuthUser | null
  }

  interface FastifyReply {
    sendSuccess: (data: unknown, statusCode?: number) => FastifyReply
  }
}
```

### TypeScript Pitfall: `tsconfig.json` va `export {}`

1. Agar `.d.ts` faylida birorta ham `import` yoki `export` bo'lmasa, TypeScript uni global fayl deb tushunadi va `declare module 'fastify'` Fastify'ning asl turlarini to'liq o'chirib, ustidan yozib yuborishi mumkin. Shuning uchun fayl tepasida doim `import ...` yoki pastida `export {}` bo'lishi kerak.
2. `tsconfig.json` ichidagi `include` massivida `src/types/**/*.d.ts` qamrab olinganini tekshiring, aks holda `tsc` turlarni ko'rmaydi.

### `hasDecorator` bilan xavfsiz tekshirish

Katta loyihalarda bir plugin boshqa plugin tomonidan qo'shilgan decorator bor-yo'qligini tekshirishi kerak bo'ladi. `fastify.register()` ichida dependencies ko'rsatish yoki runtime tekshiruv qilish mumkin:

```typescript
async function ordersPlugin(fastify: FastifyInstance) {
  if (!fastify.hasDecorator('db')) {
    throw new Error('ordersPlugin requires db decorator')
  }
  // ...
}
```

---

**Keyingi bo'lim:** [Bo'lim 4: Request Lifecycle va Hooks](04-lifecycle-hooks.md)
