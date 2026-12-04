# Bo'lim 1: Fastify Nega Tez? (`find-my-way` va `fast-json-stringify`)

Express uzoq yillar Node.js dunyosida standart bo'lib keldi, lekin uning arxitekturasi 2010-yillardagi talablarga moslab qurilgan. Katta yuklama (high-throughput) ostida Express har bir so'rovda keraksiz xotira ajratadi va marshrutlarni (route) chiziqli qidiradi. Fastify esa boshidan ikkita aniq maqsad bilan yozilgan: minimal overhead va V8 engine optimizatsiyalariga mos kelish.

---

## Express vs Fastify arxitektura farqlari

Express'da har bir `app.use()` yoki `app.get()` chaqiruvi ichki `router.stack` massiviga bitta layer qo'shadi. So'rov kelganda Express shu massivni boshidan oxirigacha aylanib chiqadi va har bir layer'ning RegExp'ini URL bilan solishtiradi. Agar loyihada 300 ta route va 15 ta middleware bo'lsa, oxirgi route'ga kelgan so'rov oldingi 299 ta RegExp tekshiruvidan o'tishi mumkin.

Fastify esa buni uchta asosiy mexanizm bilan hal qiladi:

| Xususiyat | Express | Fastify |
| :--- | :--- | :--- |
| **Routing** | Massiv + RegExp (`O(n)`) | `find-my-way` Radix Tree (`O(k)`) |
| **JSON Serialization** | Oddiy `JSON.stringify()` | `fast-json-stringify` (schema asosida) |
| **Request/Reply** | Node `IncomingMessage` / `ServerResponse` ni kengaytiradi | Alohida wrapper klasslar (V8 Hidden Class) |
| **Validation** | Tashqi kutubxona (Zod, Joi) qo'lda ulanadi | O'rnatilgan Ajv (startup paytida kompilyatsiya) |
| **Plugin izolyatsiyasi** | Global `app.use()` hamma joyga ta'sir qiladi | `avvio` orqali qat'iy encapsulation |

---

## `find-my-way`: Radix Tree (Prefix Tree) router

Fastify marshrutlash uchun `find-my-way` kutubxonasidan foydalanadi. Bu oddiy daraxt emas, balki siqilgan prefiks daraxti (Radix Tree). Umumiy prefikslarga ega URL'lar bitta tugunda (node) birlashtiriladi.

Masalan, quyidagi 4 ta route ro'yxatga olinsin:
- `GET /api/v1/users`
- `GET /api/v1/users/:id`
- `GET /api/v1/orders`
- `GET /api/v1/orders/:id/items`

Radix Tree buni shunday saqlaydi:

```
/api/v1/
 ├── users
 │    └── /:id
 └── orders
      └── /:id/items
```

So'rov kelganda qidiruv vaqti route'lar soniga (`n`) emas, balki URL uzunligiga (`k`) bog'liq bo'ladi (`O(k)`). Loyihada 50 ta route bo'ladimi yoki 5000 ta route bo'ladimi, `/api/v1/users/42` ni topish tezligi deyarli bir xil qoladi.

### Qidiruv turlari va ustuvorlik (Priority)

`find-my-way` tugunlarni turiga qarab ajratadi va aniq tartibda tekshiradi:
1. **Static route** (`/users/profile`) - eng yuqori ustuvorlik.
2. **Parametric route** (`/users/:id`) - ikki nuqta bilan boshlangan dinamik qism.
3. **Wildcard route** (`/files/*`) - qolgan barcha path'ni ushlaydi.
4. **RegExp route** (`/users/:id(^\\d+$)`) - faqat raqamli ID kabi cheklovlar uchun.

```typescript
import Fastify from 'fastify'

const fastify = Fastify({ logger: true })

// Static route doim parametric route'dan oldin tekshiriladi
fastify.get('/users/me', async () => {
  return { role: 'current-user' }
})

// RegExp bilan cheklangan parametr: faqat raqamlar o'tadi
fastify.get('/users/:id(^\\d+)', async (request) => {
  const { id } = request.params as { id: string }
  return { userId: Number(id) }
})
```

### Route Conflict va Production Pitfall

`find-my-way` bitta darajada bir xil turdagi ikkita har xil parametr nomini ro'yxatdan o'tkazishga ruxsat bermaydi. Quyidagi kod server ishga tushayotganda (startup) xato beradi:

```typescript
// XATO: Bir xil darajada :id va :userId to'qnashadi
fastify.get('/users/:id', async (req) => req.params)
fastify.get('/users/:userId/posts', async (req) => req.params)
// Error: Method 'GET' already declared for route '/users/:id' (yoki parameter conflict)
```

Ikkala joyda ham parametr nomini `:id` qilish muammoni hal qiladi. Bundan tashqari, `maxParamLength` default qiymati `100` belgi. Agar URL parametrida uzun JWT yoki base64 token yuborilsa, router uni topa olmaydi va 404 qaytaradi. Zarur bo'lsa `Fastify({ maxParamLength: 500 })` qilib oshirish mumkin, lekin xavfsizlik uchun tokenlarni header'da yuborgan ma'qul.

---

## `fast-json-stringify`: Compile-time Serializer

Node.js'da `JSON.stringify()` dinamik ishlaydi. Har safar obyekt berilganda V8 uning barcha kalitlarini aylanib chiqadi, har bir maydon turini runtime'da tekshiradi, maxsus belgilarni escape qiladi va natijani yig'adi. Katta massivlar yoki murakkab obyektlarda bu CPU vaqtining katta qismini yeydi.

Fastify esa route'ga `schema.response` berilganda `fast-json-stringify` orqali server ishga tushishidan oldin (startup'da) maxsus serializer funksiyasini generatsiya qiladi.

Masalan, siz quyidagi schemani yozdingiz:

```typescript
const userResponseSchema = {
  type: 'object',
  properties: {
    id: { type: 'integer' },
    name: { type: 'string' },
    isActive: { type: 'boolean' }
  }
}
```

`fast-json-stringify` bundan taxminan quyidagicha tayyor JavaScript funksiyasi yasaydi:

```javascript
function serialize(input) {
  let json = '{'
  json += '"id":' + Number(input.id)
  json += ',"name":"' + asString(input.name) + '"'
  json += ',"isActive":' + Boolean(input.isActive)
  json += '}'
  return json
}
```

Bu yondashuv ikkita katta foyda beradi:
1. **Tezlik:** Kichik va o'rta hajmdagi JSON'lar uchun oddiy `JSON.stringify()` dan 2 barobardan 5 barobargacha tezroq ishlaydi.
2. **Xavfsizlik:** Schemada ko'rsatilmagan maydonlar (masalan, bazadan kelib qolgan `passwordHash`) javobga umuman kirmaydi, chunki generatsiya qilingan funksiya faqat schemadagi maydonlarni o'qiydi.

### Production Pitfall: `response` schemasini yozmaslik

Agar route'da `schema.response` berilmasa, Fastify oddiy `JSON.stringify()` ga tushib qoladi. Ya'ni siz `fast-json-stringify` tezligini ham, ma'lumot sizib chiqishidan himoyani ham yo'qotasiz. Shuningdek, agar schemada `id` turi `integer` deb berilgan bo'lsa-yu, handler `id: "abc"` qaytarsa, `Number("abc")` `NaN` bo'lib, JSON ichida `null` ga aylanib qolishi mumkin. Turlar har doim handler qaytaradigan ma'lumotga mos bo'lishi shart.

---

## Object Allocation va V8 Hidden Classes

V8 JavaScript engine'i obyekt xususiyatlariga tez murojaat qilish uchun ichki struktura, ya'ni **Hidden Class** (yoki Map/Shape) yaratadi. Agar ikkita obyekt bir xil tartibda va bir xil maydonlar bilan yaratilsa, V8 ular uchun bitta Hidden Class ishlatadi va property lookup'ni inline caching (IC) orqali to'g'ridan-to'g'ri xotira offset'idan oladi.

Agar obyektga runtime'da dinamik ravishda yangi property qo'shilsa (`req.user = user`), V8 eski Hidden Class'dan voz kechib yangisini yaratishga majbur bo'ladi. Bu esa inline caching'ni buzadi (megamorphic holatga tushiradi) va Garbage Collector'ga bosimni oshiradi.

### Express vs Fastify obyekt modeli

Express mavjud Node.js `http.IncomingMessage` va `http.ServerResponse` obyektlarining prototipini o'zgartiradi va har bir middleware'da unga yangi property'lar (`req.user`, `req.startTime`, `req.db`) yopishtirib chiqadi.

Fastify esa boshqacha yo'l tutadi:
- `FastifyRequest` va `FastifyReply` alohida konstruktor funksiyalar orqali yaratiladi.
- Barcha maydonlar konstruktor ichida oldindan aniq tartibda e'lon qilinadi.
- Agar siz `fastify.decorateRequest('user', null)` qilsangiz, Fastify buni `FastifyRequest` prototipiga yoki konstruktoriga server ishga tushmasidan oldin qo'shib qo'yadi. Natijada millionlab so'rov kelganda ham barcha `request` obyektlari bitta barqaror V8 Hidden Class'ni saqlab qoladi.

```typescript
import Fastify from 'fastify'

const fastify = Fastify()

// Yomon amaliyot: runtime'da request obyektiga yangi property qo'shish
// V8 Hidden Class o'zgaradi
fastify.addHook('onRequest', async (request) => {
  // @ts-expect-error dinamik qo'shish
  request.customTraceId = '123'
})

// To'g'ri amaliyot: oldindan decorateRequest bilan joy ajratish
fastify.decorateRequest('traceId', null)

fastify.addHook('onRequest', async (request) => {
  request.traceId = '123' // Hidden Class o'zgarmaydi
})
```

### Benchmark haqida real gap

Fastify "Hello World" benchmarklarida sekundiga 70,000+ so'rov ko'tarishi mumkin, Express esa odatda 15,000-20,000 atrofida bo'ladi. Lekin real loyihada asosiy vaqtni baribir PostgreSQL so'rovlari yoki tashqi API'lar oladi. Shunga qaramay, Fastify event loop'ni va CPU'ni bo'shatib beradi: framework overhead'i kamaygani uchun bitta server ko'proq bir vaqtdagi ulanishlarni (concurrency) va JSON serializatsiya yukini ko'tara oladi.

---

**Keyingi bo'lim:** [Bo'lim 2: Plugin System va Encapsulation (avvio)](02-plugins-encapsulation.md)
