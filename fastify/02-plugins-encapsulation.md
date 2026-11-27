# Bo'lim 2: Plugin System va Encapsulation (`avvio`)

Fastify'da deyarli hamma narsa plugin: route'lar, database ulanishlari, autentifikatsiya, hatto CORS ham. Express'dagi `app.use()` dan farqli o'laroq, Fastify pluginlarni tartibli daraxt (DAG) shaklida yuklaydi va har bir plugin uchun alohida izolyatsiya qilingan muhit (encapsulation context) yaratadi.

---

## `fastify.register()` va `avvio` asinxron yuklash daraxti

Fastify ichida pluginlar tartibini `avvio` kutubxonasi boshqaradi. Siz `fastify.register(plugin)` ni chaqirganingizda, plugin darhol ishga tushmaydi. `avvio` uni navbatga (Directed Acyclic Graph, DAG) qo'shadi va har bir plugin o'zining ichidagi asinxron ishlarni (masalan, DB ga ulanish, schema yuklash) tugatganidan keyingina navbatdagi sibling plugin'ni ishga tushiradi.

```typescript
import Fastify from 'fastify'

const fastify = Fastify()

// 1-plugin: Baza ulanishi
fastify.register(async function dbPlugin(instance) {
  // DB ulanishini kutish (masalan, 200ms)
  await new Promise((resolve) => setTimeout(resolve, 200))
  console.log('1. DB tayyor')
})

// 2-plugin: Route'lar
fastify.register(async function routesPlugin(instance) {
  console.log('2. Routelar yuklandi')
})

fastify.listen({ port: 3000 })
```

Bu yerda `2. Routelar yuklandi` yozuvi har doim `1. DB tayyor` dan keyin chiqadi. `avvio` ketma-ketlikni kafolatlaydi.

### Muhim qoida: `register()` ichida `listen()` yoki `ready()` kutish

Plugin funksiyasini yozishda ikkita usul bor: `async function` yoki `(instance, opts, done)` callback. Ikkalasini aralashtirish qat'iyan man etiladi: agar `async` funksiya ichida `done()` chaqirsangiz, `avvio` ikki marta tugatish signalini oladi va xatolik yuz beradi.

---

## Encapsulation Konteksti: Parent-to-Child va Sibling Isolation

Encapsulation Fastify'ning eng kuchli va shu bilan birga yangi boshlovchilar eng ko'p adashadigan qismidir. Qoida oddiy:
1. **Parent-to-child inheritance:** Ota kontekstda ro'yxatdan o'tgan decorator, hook, parser yoki plugin barcha bola (child) kontekstlarga o'tadi.
2. **Sibling isolation:** Aka-uka (sibling) pluginlar bir-birining ichidagi decorator, hook yoki schemalarni ko'rmaydi.
3. **Child-to-parent isolation:** Bola kontekstda qo'shilgan narsa ota kontekstga chiqmaydi.

```
Root (fastify)
 ├── Auth Plugin (decorate('verifyJwt', ...))
 │    └── Admin Routes (verifyJwt ni ko'radi)
 └── Public Routes (verifyJwt ni KO'RMAYDI!)
```

Kodda bu qanday ko'rinishini ko'raylik:

```typescript
import Fastify from 'fastify'

const fastify = Fastify()

// Sibling A: Private kontekst
fastify.register(async function privateScope(instance) {
  instance.addHook('onRequest', async (request) => {
    // Faqat shu scope va uning bolalari uchun ishlaydi
    if (!request.headers.authorization) {
      throw new Error('Unauthorized')
    }
  })

  instance.get('/admin/stats', async () => ({ users: 1200 }))
})

// Sibling B: Public kontekst
fastify.register(async function publicScope(instance) {
  // privateScope dagi onRequest hook bu yerga ta'sir qilmaydi
  instance.get('/health', async () => ({ status: 'ok' }))
})
```

Express'da `app.use(authMiddleware)` yozsangiz, undan keyingi barcha route'larga ta'sir qiladi va tartibni qo'lda poylab o'tirishga to'g'ri keladi. Fastify'da esa prefix yoki scope bo'yicha mantiqiy ajratish tabiiy ravishda ishlaydi.

---

## `fastify-plugin` (`fp`): Encapsulation'ni qachon sindirish kerak?

Ba'zan siz yozgan plugin butun ilova uchun umumiy bo'lishi kerak. Masalan, PostgreSQL pool (`fastify.pg`), Redis client yoki umumiy `authenticate` decorator'i. Agar uni oddiy `fastify.register(dbPlugin)` qilsangiz, `fastify.pg` faqat `dbPlugin` ichida ko'rinadi, boshqa sibling pluginlarda `undefined` bo'ladi.

Buning uchun `fastify-plugin` (`fp`) ishlatiladi. `fp` plugin funksiyasiga maxsus belgi (`Symbol.for('skip-override')`) qo'yadi. Natijada `avvio` yangi bola kontekst ochmaydi, pluginni to'g'ridan-to'g'ri chaqiruvchi (parent) kontekstga qo'shadi.

```typescript
import fp from 'fastify-plugin'
import { FastifyInstance } from 'fastify'

async function dbPlugin(fastify: FastifyInstance, opts: { connectionString: string }) {
  const pool = createPool(opts.connectionString) // shartli funksiya
  fastify.decorate('db', pool)

  fastify.addHook('onClose', async (instance) => {
    await instance.db.end()
  })
}

// fp() bilan o'ralgani uchun 'db' endi parent kontekstda ham ko'rinadi
export default fp(dbPlugin, {
  name: 'db-plugin',
  fastify: '5.x'
})
```

### Production Pitfall: `fp` ni noto'g'ri joyda ishlatish

Agar siz `fp()` ni auth hook yoki `setErrorHandler` bor route plugin'ga qo'llasangiz, o'sha hook va error handler butun loyihaga tarqalib ketadi. Qoida aniq:
- **Infratuzilma va umumiy utility pluginlar** (DB, Redis, Auth decorator, Swagger) -> `fp()` bilan.
- **Biznes modullar va route'lar** (`users`, `orders`, `payments`) -> oddiy funksiya (encapsulated) bilan.

---

## `after()`, `ready()`, `onReady` va `onClose` hook'lari

Pluginlar asinxron yuklangani uchun ularning hayot siklini boshqarish vositalari kerak bo'ladi.

### `fastify.after(cb)`
Oldingi `register()` chaqiruvi va uning barcha ichki pluginlari yuklanib bo'lgandan keyin ishlaydi, lekin server hali to'liq `ready` bo'lmagan bo'ladi. Masalan, DB plugin'ni `register` qilib, uning decorator'idan root darajada foydalanmoqchi bo'lsangiz:

```typescript
fastify.register(dbPlugin)

// Bu yerda fastify.db hali undefined! Chunki dbPlugin hali yuklanmadi.

fastify.after(() => {
  // Endi fastify.db tayyor
  fastify.get('/users', async () => {
    return fastify.db.query('SELECT * FROM users')
  })
})
```

### `fastify.ready()` va `onReady`
- `onReady` hook'i barcha pluginlar yuklanib bo'lgandan keyin, server portni tinglashni (`listen`) boshlashidan oldin chaqiriladi. Cache'ni isitish (warm-up) yoki DB migratsiya holatini tekshirish uchun qulay.
- `await fastify.ready()` esa tashqaridan (masalan, testlarda yoki CLI skriptlarda) barcha pluginlar yuklanishini kutish uchun ishlatiladi. Bunda HTTP port ochilmaydi.

```typescript
fastify.addHook('onReady', async function () {
  // Barcha pluginlar va route'lar yuklangan, lekin traffic hali ochilmagan
  await fastify.db.query('SELECT 1')
})
```

### `onClose` hook
`fastify.close()` chaqirilganda ishga tushadi. Barcha ochiq DB ulanishlarini, worker'larni yoki queue ulanishlarini xavfsiz yopish uchun ishlatiladi. E'tibor bering: `onClose` encapsulation qoidasiga bo'ysunadi, lekin odatda `fp` bilan o'ralgan DB plugin ichida yozilgani uchun ilova yopilganda to'g'ri ishlaydi.

### Yana bir Production Pitfall: Plugin ichida `avvio` deadlock

Agar `async` plugin ichida `await fastify.ready()` ni chaqirsangiz, server abadiy osilib (hang) qoladi. Chunki `ready()` barcha pluginlar tugashini kutadi, plugin esa `ready()` ni kutadi. Plugin ichida hech qachon `ready()` chaqirmang, buning o'rniga `onReady` hook'idan foydalaning.

---

**Keyingi bo'lim:** [Bo'lim 3: Decorators va Dependency Sharing](03-decorators.md)
