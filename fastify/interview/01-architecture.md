# Interview: Fastify Architecture & Performance

---

### 1. Fastify Express'dan nimasi bilan tezroq? `[Junior+]`

**Javob:**
Fastify uchta asosiy joyda Express overhead'ini yo'qotadi:
1. **Routing (`find-my-way`):** Express route'larni massivda saqlab, RegExp bilan `O(n)` chiziqli qidiradi. Fastify esa Radix Tree ishlatadi va URL uzunligi `k` ga bog'liq `O(k)` tezlikda topadi.
2. **Serialization (`fast-json-stringify`):** Route'da `schema.response` bo'lsa, Fastify server ishga tushishidan oldin JSON serializer funksiyasini kompilyatsiya qiladi. Bu oddiy `JSON.stringify()` dan 2-5 barobar tez ishlaydi.
3. **V8 Hidden Class optimizatsiyasi:** Express mavjud `IncomingMessage` va `ServerResponse` obyektlariga runtime'da dinamik property yopishtiradi. Fastify esa o'zining `FastifyRequest` va `FastifyReply` klasslarini ishlatib, V8 inline caching'ini buzmaydi.

---

### 2. `find-my-way` Radix Tree qanday ishlaydi va route ustuvorligi qanday? `[Middle]`

**Javob:**
Radix Tree (siqilgan prefix daraxti) umumiy URL boshlanishlarini bitta tugunga birlashtiradi. Masalan, `/users/profile` va `/users/settings` umumiy `/users/` tugunini bo'lishadi.

Qidiruv ustuvorligi (yuqoridan pastga):
1. Static (`/users/me`)
2. Parametric (`/users/:id`)
3. RegExp parametric (`/users/:id(^\\d+)`)
4. Wildcard (`/users/*`)

**Pitfall:** Bir darajada har xil nomli ikkita parametr (`/users/:id` va `/users/:userId/posts`) ro'yxatdan o'tkazilsa, `find-my-way` startup paytida xato otadi. Ikkalasida ham parametr nomi bir xil (`:id`) bo'lishi kerak.

---

### 3. `fast-json-stringify` qanday qilib `JSON.stringify()` dan tezroq ishlaydi? `[Middle+]`

**Javob:**
Oddiy `JSON.stringify()` har bir so'rovda obyektni rekursiv aylanib, har bir maydonning turini runtime'da aniqlaydi, kalitlarni tekshiradi va escape qiladi.

`fast-json-stringify` esa `schema.response` ni o'qib, startup vaqtida tayyor JavaScript string-konkatenatsiya funksiyasini generatsiya qiladi (`new Function` orqali). Runtime'da hech qanday tur tekshiruvi yoki kalitlarni qidirish bo'lmaydi, faqat oldindan ma'lum maydonlar o'qilib, bitta string yig'iladi.

**Eslatma:** Agar handler qaytargan maydon turi schemadagi turga mos kelmasa (masalan, schemada `integer`, lekin qiymat `"abc"`), `Number("abc")` `NaN` berib, natijada JSON da `null` chiqishi mumkin.

---

### 4. V8 Hidden Class nima va Fastify undan qanday foydalanadi? `[Senior]`

**Javob:**
V8 engine dinamik JS obyektlariga tez murojaat qilish uchun ularning maydon tartibi asosida ichki "Hidden Class" (Shape/Map) yaratadi. Agar obyektga runtime'da yangi property qo'shilsa (`req.customId = 1`), V8 yangi Hidden Class yaratadi va o'sha nuqtadagi inline cache (IC) polimorfik yoki megamorfik holatga tushib sekinlashadi.

Fastify `FastifyRequest` va `FastifyReply` konstruktorlarida barcha maydonlarni oldindan e'lon qiladi. Foydalanuvchi `decorateRequest('user', null)` qilganda ham, bu maydon server `listen()` qilishidan oldin prototip/konstruktor shablonga qo'shiladi. Natijada millionlab so'rovlar bitta Hidden Class'ni bo'lishadi va GC (Garbage Collector) bosimi kamayadi.
