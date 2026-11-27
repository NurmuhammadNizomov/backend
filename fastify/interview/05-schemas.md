# Interview: JSON Schema, Ajv & Serialization

---

### 1. Fastify'da `schema` yozishning ikkita asosiy foydasi nimada? `[Junior+]`

**Javob:**
1. **Kiruvchi ma'lumot validatsiyasi (Ajv):** `body`, `querystring`, `params` va `headers` startup paytida kompilyatsiya qilingan Ajv funksiyasi orqali tez tekshiriladi.
2. **Chiquvchi ma'lumot serializatsiyasi (`fast-json-stringify`):** `schema.response` berilganda javob 2-5x tezroq JSON ga aylanadi va schemada ko'rsatilmagan maxfiy maydonlar (`passwordHash`) avtomatik kesib tashlanadi (data leak himoyasi).

---

### 2. Ajv'da `removeAdditional: true` va `additionalProperties: false` farqi nimada? `[Middle+]`

**Javob:**
Fastify'ning default Ajv sozlamasida `removeAdditional: true` yoqilgan.
- Agar schemada `additionalProperties` yozilmagan bo'lsa ham, `removeAdditional: true` schemada ko'rsatilmagan ortiqcha maydonlarni jimjitgina o'chirib tashlaydi va so'rovni o'tkazib yuboradi.
- Agar siz ortiqcha maydon kelganda so'rovni qabul qilmasdan `400 Bad Request` qaytarishni xohlasangiz, schemada `additionalProperties: false` ni aniq yozishingiz va kerak bo'lsa `removeAdditional: false` qilib sozlashingiz kerak (aks holda `removeAdditional: true` ortiqcha maydonni o'chirib, validatsiyadan o'tkazib yuboradi).

---

### 3. Shared schemalar (`addSchema` va `$ref`) encapsulation bilan qanday ishlaydi? `[Middle+]`

**Javob:**
`fastify.addSchema({ $id: 'userSchema', ... })` bilan qo'shilgan schema encapsulation qoidasiga bo'ysunadi: u o'zi ro'yxatdan o'tgan kontekstda va uning bola pluginlarida ko'rinadi.

Boshqa route'da `$ref: 'userSchema#'` deb murojaat qilinadi. Agar sibling pluginlarda ham shu schema kerak bo'lsa, `addSchema` ni root darajada yoki `fastify-plugin` (`fp`) bilan o'ralgan plugin ichida chaqirish kerak.

---

### 4. `@sinclair/typebox` nima uchun ishlatiladi va `ajv-formats` nega kerak? `[Middle]`

**Javob:**
Oddiy JSON Schema yozilganda TypeScript uchun alohida `interface` yozishga to'g'ri keladi, natijada ikkita joyni sinxron saqlash qiyinlashadi. TypeBox + `@fastify/type-provider-typebox` bitta schema obyektidan ham runtime JSON Schema, ham compile-time TypeScript type'ini chiqarib beradi.

**Pitfall:** TypeBox da `Type.String({ format: 'email' })` yozilganda, Ajv v8 sukut bo'yicha `format` larni tekshirmaydi. Email, UUID yoki date-time formatlarini haqiqatda tekshirish uchun Fastify'ning Ajv konfiguratsiyasiga `ajv-formats` plaginini ulash shart.

---

### 5. Custom Content-Type Parser (`addContentTypeParser`) qachon kerak bo'ladi? `[Senior]`

**Javob:**
Fastify sukut bo'yicha faqat `application/json` va `text/plain` ni parse qiladi.
1. `application/xml` yoki `application/x-www-form-urlencoded` kabi formatlarni o'qish uchun.
2. To'lov tizimlari (Stripe, Click) webhooklarida HMAC imzoni tekshirish uchun JSON'ga aylantirilmagan xom baytlar (`rawBody` Buffer) kerak bo'lganda.

**Tavsiya:** Global `application/json` parser'ni o'zgartirish o'rniga, faqat `/webhooks` plugin'i (encapsulated scope) ichida `{ parseAs: 'buffer' }` bilan parser yozish xotira va CPU'ni tejaydi.
