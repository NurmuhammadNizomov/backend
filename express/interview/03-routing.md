# Interview: Bo'lim 3 — Routing Engine

---

### 1. Express ichida `Layer` va `Route` obyektlari qanday farqlanadi? `[Senior]`

**Javob:**
Express 4 da `app._router.stack` (Express 5 da `app.router.stack`) massivida barcha middleware va route lar `Layer` obyektlari sifatida saqlanadi.

- `app.use(fn)` qo'shilganda `Layer` yaratiladi va uning `layer.route` maydoni `undefined` bo'ladi.
- `app.get('/users', fn1, fn2)` qo'shilganda esa `Layer` ichida alohida `Route` obyekti yaratiladi (`layer.route = route`). `Route` ning o'z `stack` massivi bo'lib, `fn1` va `fn2` metod (`get`) bilan birga o'sha ichki stack da turadi.

So'rov kelganda `Layer` avval URL mosligini tekshiradi, keyin `Route` HTTP metodini tekshirib ichki handlerlarni ketma-ket ishga tushiradi.

---

### 2. Express route larida ReDoS (Regular Expression Denial of Service) xavfi qayerdan keladi va Express 5 buni qanday hal qilgan? `[Senior]`

**Javob:**
Express URL shablonlarini `path-to-regexp` orqali RegExp ga aylantiradi. Express 4 da route ichiga murakkab regex yozish mumkin edi, masalan `/search/:q(([a-z0-9]+)+)`. Ikkilanuvchi (catastrophic backtracking) regex larga maxsus uzun URL yuborilganda V8 regex dvigateli CPU ni 100% band qilib, Event Loop ni bloklaydi.

Express 5 `path-to-regexp` v8 ga o'tgan va route string ichida ixtiyoriy regex guruhlari yozishni taqiqlagan. Parametr formatini (UUID, raqam va h.k.) route da emas, validation middleware da tekshirish kerak.

---

### 3. `Router({ mergeParams: true })` nima uchun kerak? `[Middle]`

**Javob:**
Nested router larda parent router dagi URL parametrlari default holatda child router ichida ko'rinmaydi (`req.params` bo'sh bo'ladi).

Masalan, `orgsRouter.use('/:orgId/members', membersRouter)` bo'lsa, `membersRouter` ichida `req.params.orgId` ni olish uchun `express.Router({ mergeParams: true })` bilan yaratish shart.

---

### 4. `Router({ strict: true })` qanday muammoni hal qiladi? `[Junior+]`

**Javob:**
Default holatda `strict: false` bo'ladi va `/users` hamda `/users/` bir xil route ga tushadi. `strict: true` yoqilsa, `/users` va `/users/` ikki xil yo'l sifatida qaraladi. Bu CDN keshlashda bitta resursning ikkita kalit ostida keshlanishini yoki SEO duplicate URL larni oldini olishda foydali.
