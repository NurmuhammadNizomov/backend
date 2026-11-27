# Bo'lim 3: Routing Engine — `path-to-regexp` va `Router`

Express da routing alohida sehrli mexanizm emas: har bir middleware ham, route ham ichkarida `Layer` obyektlari ko'rinishida bitta massivda (`stack`) saqlanadi.

---

## 1. `Layer`, `Route` va `stack` tuzilishi

Express 4 da router `app._router.stack` massivida saqlanadi (Express 5 da `app.router.stack`). Har bir element `Layer` sinfining instansiyasi hisoblanadi.

`Layer` quyidagi asosiy maydonlarga ega:
- `regexp`: URL ni tekshirish uchun `path-to-regexp` orqali tuzilgan RegExp.
- `keys`: URL dan ajratib olinadigan parametrlar nomlari (`:id`, `:slug`).
- `handle`: `app.use()` uchun middleware funksiyasi yoki `app.get()` uchun `route.dispatch` funksiyasi.
- `route`: Agar `Layer` aniq HTTP metodli route ga tegishli bo'lsa, `Route` obyektiga havola; `app.use()` da esa `undefined`.

`Route` obyekti esa o'z navbatida yana bir ichki `stack` ga ega bo'lib, unda HTTP metod (`get`, `post`, `all`) va handler funksiyalar saqlanadi:

```text
app.router.stack
 ├── Layer (path: '/', handle: expressInit, route: undefined)
 ├── Layer (path: '/api', handle: apiRouter, route: undefined)
 └── Layer (path: '/users/:id', handle: route.dispatch, route: Route)
       └── Route.stack
             ├── Layer (method: 'get', handle: authMiddleware)
             └── Layer (method: 'get', handle: getUserController)
```

So'rov kelganda `router.handle` `stack` bo'ylab yuradi. `layer.match(req.path)` mos kelsa:
1. Parametrlar `req.params` ga yoziladi.
2. Agar `layer.route` bo'lsa, metod mosligi (`GET`, `POST`, ...) tekshiriladi va `Route.stack` ishga tushadi.
3. Agar error (`err`) uzatilgan bo'lsa, `layer.handle.length === 4` bo'lmagan barcha layer lar o'tkazib yuboriladi.

### Production xatosi: Umumiy middleware ni route lardan keyin qo'yish
`stack` tartibi kod yozilish tartibiga teng. Agar `app.use(express.json())` ni `app.post('/users', ...)` dan keyin yozsangiz, `POST /users` ishga tushganda `req.body` hali `undefined` bo'ladi.

---

## 2. `path-to-regexp` qanday ishlaydi va ReDoS xavfi

Express URL shablonlarini (masalan `/users/:id/orders/:orderId`) oddiy string solishtirish bilan emas, `path-to-regexp` kutubxonasi yordamida RegExp ga aylantiradi.

Masalan, `/users/:id` shabloni taxminan shunday RegExp ga aylanadi:
`/^\/users\/(?:([^\/]+?))\/?$/i`

Bu yerda `([^\/]+?)` guruhi `:id` qiymatini ushlab oladi va `layer.keys` dagi `{ name: 'id' }` bilan bog'lanadi.

### ReDoS (Regular Expression Denial of Service) xavfi
Node.js bitta thread (Event Loop) da ishlaydi. Agar URL shablonida murakkab yoki ikkilanuvchi (ambiguous) regex bo'lsa, uzun va maxsus tuzilgan URL yuborilganda regex engine "catastrophic backtracking" ga tushib, CPU ni 100% band qilib qo'yishi mumkin.

Masalan, Express 4 da `path-to-regexp` ichiga to'g'ridan-to'g'ri regex guruhi yozish mumkin edi:

```ts
// XAVFLI (Express 4): ichma-ich takrorlanuvchi regex ReDoS keltirib chiqarishi mumkin
app.get('/search/:query(([a-zA-Z0-9]+)+)', handler);
```

Agar hujumchi `/search/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!` yuborsa, Event Loop soniyalar yoki daqiqalar davomida qotib qoladi.

**Express 5 yechimi:** Express 5 `path-to-regexp` v8 ga o'tgan. v8 versiyada route string ichida ixtiyoriy RegExp guruhlari yozish butunlay olib tashlangan. Parametrlarni formatga tekshirish (masalan UUID yoki faqat raqam) route string da emas, validation middleware da (`zod` yoki regex bilan) qilinishi kerak:

```ts
// XAVFSIZ: oddiy parametr + controller/middleware da tekshirish
app.get('/users/:id', validateParams(z.object({ id: z.string().uuid() })), getUser);
```

---

## 3. `Router({ mergeParams: true, strict: true })` va modular routing

Katta ilovalarda barcha route larni `app` ga yozish tartibsizlikka olib keladi. `express.Router()` kichik, mustaqil "mini-app" sifatida ishlaydi.

`Router` konstruktoriga beriladigan muhim opsiyalar:

- `mergeParams` (default `false`): Parent router dagi `:param` larni child router ichida ko'rinadigan qiladi.
- `strict` (default `false`): `/users` va `/users/` ni farqlaydi (`strict: true` bo'lsa, `/users/` ga so'rov `/users` ga tushmaydi).
- `caseSensitive` (default `false`): `/Users` va `/users` ni farqlaydi.

### `mergeParams: true` qachon shart?
Nested resource larda, masalan `/organizations/:orgId/members/:memberId`:

```ts
// routes/members.router.ts
import { Router } from 'express';

// mergeParams: true bo'lmasa, req.params.orgId undefined bo'ladi!
export const membersRouter = Router({ mergeParams: true });

membersRouter.get('/:memberId', (req, res) => {
  const { orgId, memberId } = req.params;
  res.json({ orgId, memberId });
});

// routes/organizations.router.ts
import { Router } from 'express';
import { membersRouter } from './members.router';

export const orgsRouter = Router();
orgsRouter.use('/:orgId/members', membersRouter);

// app.ts
app.use('/organizations', orgsRouter);
```

### `app.route()` bilan bir path dagi metodlarni guruhlash
Bir xil path ga tegishli `GET`, `POST`, `PUT`, `DELETE` metodlarini takrorlamaslik uchun `router.route()` qulay:

```ts
const usersRouter = Router();

usersRouter
  .route('/:id')
  .all(requireAuth)
  .get(getUser)
  .patch(updateUser)
  .delete(deleteUser);
```

### Production xatosi: Trailing slash tufayli SEO yoki auth muammolari
Default holatda `strict: false` bo'lgani uchun `/api/users` va `/api/users/` bir xil route ga tushadi. Agar oldinda CDN yoki cache server tursa, u ikkalasini ikki xil URL deb alohida keshlashi mumkin. API larda `strict: true` ishlatish yoki reverse proxy darajasida trailing slash ni normallashtirish tavsiya etiladi.

---

**Keyingi bo'lim:** [04-validation.md](04-validation.md) — Request Validation (`zod`/`joi`) va payload himoyasi.
