# Bo'lim 5: JSON Schema, Ajv va TypeBox

Fastify'da validatsiya ixtiyoriy qo'shimcha emas, balki asosiy arxitektura bo'lagi. Route'ga `schema` berilganda Fastify uni startup paytida `Ajv` (Another JSON Schema Validator) orqali kompilyatsiya qiladi. Har bir so'rov kelganda oldindan kompilyatsiya qilingan tez funksiya ishlaydi.

---

## Ajv Schema Compilation va Shared Schemalar (`addSchema`, `$ref`)

Har bir route'da `params`, `querystring`, `headers` va `body` uchun JSON Schema yozish mumkin:

```typescript
fastify.post('/orders', {
  schema: {
    body: {
      type: 'object',
      required: ['pickupLat', 'pickupLng', 'tariff'],
      additionalProperties: false,
      properties: {
        pickupLat: { type: 'number', minimum: -90, maximum: 90 },
        pickupLng: { type: 'number', minimum: -180, maximum: 180 },
        tariff: { type: 'string', enum: ['economy', 'comfort', 'business'] },
        comment: { type: 'string', maxLength: 200 }
      }
    }
  }
}, async (request) => {
  return { created: true, order: request.body }
})
```

### `$ref` va `fastify.addSchema()` bilan qayta foydalanish

Bir xil `User` yoki `Address` schemasini 20 ta route'da takrorlamaslik uchun `fastify.addSchema()` ishlatiladi. Ajv `$id` bo'yicha schemalarni bog'laydi va `$ref` orqali chaqiradi. Muhim jihati: `addSchema` bilan qo'shilgan schema o'zining encapsulation kontekstiga va uning bolalariga ko'rinadi.

```typescript
// Umumiy schema ro'yxatdan o'tkazish
fastify.addSchema({
  $id: 'addressSchema',
  type: 'object',
  required: ['city', 'street'],
  properties: {
    city: { type: 'string' },
    street: { type: 'string' }
  }
})

// Route ichida $ref orqali ishlatish
fastify.post('/users', {
  schema: {
    body: {
      type: 'object',
      required: ['name', 'address'],
      properties: {
        name: { type: 'string' },
        address: { $ref: 'addressSchema#' }
      }
    }
  }
}, async (req) => req.body)
```

E'tibor bering: `$ref: 'addressSchema#'` oxiridagi `#` belgisi JSON Schema standartiga ko'ra butun root schemaga ishora qiladi. Agar ichki property kerak bo'lsa, `addressSchema#/properties/city` deb yoziladi.

---

## Coercion, `removeAdditional` va `useDefaults`

Fastify'ning default Ajv konfiguratsiyasi quyidagi muhim sozlamalar bilan keladi:

```typescript
// Fastify ichidagi default Ajv sozlamalari
{
  coerceTypes: 'array', // yoki true (query stringlar uchun)
  useDefaults: true,
  removeAdditional: true
}
```

Bular amalda nimani anglatadi?

1. **`coerceTypes`:** HTTP query string'da hamma narsa matn (`?page=2&active=true`). Ajv schemada `type: 'integer'` va `type: 'boolean'` ni ko'rib, `"2"` ni `2` ga, `"true"` ni `true` ga avtomatik o'girib beradi.
2. **`removeAdditional: true`:** Agar mijoz body'da schemada ko'rsatilmagan ortiqcha maydon yuborsa (masalan, `{ name: 'Ali', role: 'superadmin' }`), Ajv xato bermaydi, shunchaki `role` maydonini olib tashlaydi. Bu mass-assignment hujumlaridan himoya qiladi. Agar ortiqcha maydon kelganda 400 xato qaytarish kerak bo'lsa, schemada `additionalProperties: false` yozish shart.
3. **`useDefaults: true`:** Schemada `default` berilgan maydon kelmasa, Ajv uni avtomatik to'ldiradi (`limit: { type: 'integer', default: 20 }`).

### Production Pitfall: `coerceTypes` kutilmagan o'girishlari

Default `coerceTypes` ba'zan `body` ichidagi ma'lumotlarda ham ishlab ketadi. Masalan, `body` da `phone: { type: 'string' }` bo'lsa-yu, mijoz raqam yuborsa (`998901234567`), Ajv uni string'ga aylantiradi. Yoki `isActive: { type: 'boolean' }` maydoniga `"false"` string kelsa `false` bo'ladi, lekin bo'sh string `""` ham `false` ga aylanib qolishi mumkin. Qat'iy API'larda `body` uchun coercion'ni o'chirib, faqat `querystring` va `params` uchun qoldirish mumkin (maxsus Ajv instance orqali).

---

## `@sinclair/typebox` va Type-Safe Fastify

Oddiy JSON Schema yozganda bitta noqulaylik bor: `schema.body` ni yozasiz, keyin TypeScript uchun alohida `interface CreateOrderBody` yozishingiz kerak bo'ladi. Ikkalasini sinxron saqlash qiyin.

`@sinclair/typebox` va `@fastify/type-provider-typebox` bu muammoni hal qiladi: siz TypeBox bilan bitta schema yozasiz, u ham runtime'da JSON Schema bo'ladi, ham compile-time'da TypeScript type'ini avtomatik chiqarib beradi.

```typescript
import Fastify from 'fastify'
import { Type, TypeBoxTypeProvider } from '@fastify/type-provider-typebox'

const fastify = Fastify().withTypeProvider<TypeBoxTypeProvider>()

const CreateUserBody = Type.Object({
  email: Type.String({ format: 'email' }),
  age: Type.Integer({ minimum: 18 }),
  role: Type.Optional(Type.Union([
    Type.Literal('driver'),
    Type.Literal('passenger')
  ]))
})

const UserResponse = Type.Object({
  id: Type.String(),
  email: Type.String()
})

fastify.post('/users', {
  schema: {
    body: CreateUserBody,
    response: {
      201: UserResponse
    }
  }
}, async (request, reply) => {
  // request.body avtomatik ravishda { email: string; age: number; role?: 'driver' | 'passenger' } tipida!
  const { email, age } = request.body

  return reply.code(201).send({
    id: 'usr_123',
    email
  })
})
```

### TypeBox ishlatishda e'tibor berish kerak bo'lgan jihatlar

1. **Encapsulated pluginlarda `withTypeProvider`:** Agar `index.ts` da `.withTypeProvider<TypeBoxTypeProvider>()` qilgan bo'lsangiz, alohida fayldagi plugin ichida `fastify: FastifyInstance` turi default bo'lib qoladi. Shuning uchun plugin faylida `FastifyPluginAsyncTypebox` tipidan foydalanish kerak:

```typescript
import { FastifyPluginAsyncTypebox } from '@fastify/type-provider-typebox'

export const userRoutes: FastifyPluginAsyncTypebox = async (fastify) => {
  fastify.get('/:id', {
    schema: {
      params: Type.Object({ id: Type.String() })
    }
  }, async (request) => {
    // request.params.id bu yerda string sifatida taniladi
    return { id: request.params.id }
  })
}
```

2. **`format: 'email'` yoki `'uuid'`:** TypeBox schemada `format: 'email'` yozishning o'zi yetarli emas. Ajv v8 da formatlarni tekshirish uchun `ajv-formats` plagini ulanishi kerak, aks holda `format` faqat metadata bo'lib qoladi va tekshirilmaydi. Fastify'ga custom Ajv plugin sifatida `ajv-formats` ni ulab qo'yish production'da shart.

---

**Keyingi bo'lim:** [Bo'lim 6: Serialization, Content-Type Parsers va Error Handling](06-serialization-errors.md)
