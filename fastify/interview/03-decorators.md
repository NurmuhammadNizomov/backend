# Interview: Decorators & V8 Hidden Classes

---

### 1. `decorate`, `decorateRequest`, `decorateReply` farqi nimada? `[Junior+]`

**Javob:**
- `fastify.decorate(name, val)`: `FastifyInstance` ga (butun server yoki plugin kontekstiga) xususiyat/metod qo'shadi (masalan, `fastify.db`, `fastify.config`).
- `fastify.decorateRequest(name, val)`: Har bir HTTP so'rov uchun `request` obyektiga maydon qo'shadi (masalan, `request.user`).
- `fastify.decorateReply(name, val)`: `reply` obyektiga yordamchi metod yoki maydon qo'shadi (masalan, `reply.sendSuccess()`).

Oddiy `fastify.db = pool` dan farqli o'laroq, `decorate` nom to'qnashuvini tekshiradi (bir xil nom ikki marta qo'shilsa xato beradi) va V8 Hidden Class'ni saqlaydi.

---

### 2. Nega `decorateRequest('user', {})` yozish xavfli va Fastify buni taqiqlaydi? `[Middle+]`

**Javob:**
`decorateRequest` berilgan boshlang'ich qiymatni `FastifyRequest.prototype` ga joylashtiradi. Agar boshlang'ich qiymat obyekt (`{}`) yoki massiv (`[]`) kabi reference type bo'lsa, barcha HTTP so'rovlar xotiradagi **bitta** obyektga havola oladi.

Natijada bir foydalanuvchining so'rovi `request.user.id = 1` yozsa, parallel kelayotgan boshqa foydalanuvchining so'rovi ham shu ma'lumotni ko'rib qoladi (cross-request data leak). Fastify v4/v5 da bu holat darhol `FST_ERR_DEC_REFERENCE_TYPE` xatosi bilan to'xtatiladi.

**To'g'ri yechim:**
1. Boshlang'ich qiymatni `null` qilish (`decorateRequest('user', null)`) va `onRequest` hook'ida yangi obyekt tayinlash (`request.user = { ... }`).
2. Yoki `getter`/`setter` descriptor berib, har bir so'rov uchun lazy obyekt yaratish.

---

### 3. Nima uchun `decorateRequest` da boshlang'ich qiymat sifatida `null` berish tavsiya etiladi? `[Senior]`

**Javob:**
Agar `decorateRequest('user', null)` qilinmasa va shunchaki hook ichida `request.user = data` yozilsa, `FastifyRequest` obyektiga runtime'da yangi property qo'shilgan bo'ladi. Bu V8 da yangi Hidden Class yaratilishiga olib keladi.

`null` bilan oldindan decorate qilinganda esa maydon konstruktor/prototip bosqichidayoq ajratiladi. Keyinchalik hook ichida `null` o'rniga haqiqiy qiymat berilganda ham obyekt shakli (Hidden Class) barqaror qoladi.

---

### 4. TypeScript'da decorator'larni qanday tipizatsiya qilinadi? `[Middle]`

**Javob:**
Module augmentation (`declare module 'fastify'`) orqali:

```typescript
import { Pool } from 'pg'

declare module 'fastify' {
  interface FastifyInstance {
    db: Pool
  }
  interface FastifyRequest {
    currentUser: { id: string } | null
  }
}
```

**Pitfall:** `.d.ts` faylida kamida bitta `import` yoki `export {}` bo'lishi shart, aks holda TypeScript uni global skript deb o'ylab `fastify` modulining asl tiplarini o'chirib yuboradi.
