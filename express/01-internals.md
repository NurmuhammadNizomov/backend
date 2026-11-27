# Bo'lim 1: Express Ichki Tuzilishi — Application, Request, Response

Express.js noldan HTTP server yozmaydi. U Node.js ning standart `http` moduliga (xususan `http.createServer`) uzatiladigan request listener funksiyani tayyorlab beradi va `IncomingMessage` hamda `ServerResponse` obyektlarini qulay metodlar bilan kengaytiradi.

---

## 1. `express()` qanday ishlaydi?

`const app = express()` chaqirilganda, `createApplication()` funksiyasi ishga tushadi. U oddiy funksiya yaratadi:

```js
function app(req, res, next) {
  app.handle(req, res, next);
}
```

Keyin bu funksiyaga `mixin` orqali `EventEmitter.prototype` va Express ning `application` prototipi (`app.get`, `app.use`, `app.listen` va boshqalar) biriktiriladi. Shu sabab `app` bir vaqtning o'zida ham chaqiriladigan funksiya (`(req, res) => void`), ham metodlari bor obyekt hisoblanadi.

`app.listen(3000)` chaqirilganda ichkarida aynan shu kod ishlaydi:

```js
app.listen = function listen() {
  const server = http.createServer(this);
  return server.listen.apply(server, arguments);
};
```

Bu xususiyat Express ilovasini bir nechta usulda ishga tushirish imkonini beradi:

```ts
import http from 'node:http';
import https from 'node:https';
import fs from 'node:fs';
import express from 'express';

const app = express();

// 1. Oddiy HTTP
http.createServer(app).listen(3000);

// 2. HTTPS yoki HTTP/2 bilan birga ishlatish
https.createServer(
  {
    key: fs.readFileSync('key.pem'),
    cert: fs.readFileSync('cert.pem'),
  },
  app
).listen(3443);
```

### Production xatosi: `app.listen()` natijasini saqlamaslik
Ko'p loyihalarda `app.listen(3000)` chaqiriladi, lekin qaytgan `http.Server` instansiyasi o'zgaruvchiga olinmaydi. Natijada `SIGTERM` kelganda `server.close()` chaqirib bo'lmaydi va faol HTTP so'rovlar uzilib qoladi. Har doim `const server = app.listen(port)` shaklida saqlash kerak.

---

## 2. `app`, `req` va `res` prototype kengaytmalari

Node.js har bir so'rovda `http.IncomingMessage` (`req`) va `http.ServerResponse` (`res`) obyektlarini yaratadi. Express har bir ilova uchun alohida `request` va `response` obyektlarini `Object.create(http.IncomingMessage.prototype)` va `Object.create(http.ServerResponse.prototype)` orqali yasaydi.

Birinchi middleware (`expressInit`) ishlaganida, joriy so'rovning prototipi dinamik ravishda almashtiriladi:

```js
Object.setPrototypeOf(req, app.request);
Object.setPrototypeOf(res, app.response);
req.res = res;
res.req = req;
```

Nima uchun prototip global `http.IncomingMessage.prototype` ga to'g'ridan-to'g'ri yozilmaydi? Chunki bitta Node.js jarayonida bir nechta mustaqil Express ilovasi (`sub-app` lar) ishlashi mumkin. Agar har bir `app` o'zining `app.request` va `app.response` obyektiga ega bo'lsa, bir ilovaga qo'shilgan custom metod boshqasiga ta'sir qilmaydi.

```ts
import express from 'express';

const app = express();

// Faqat shu app ichidagi barcha res obyektlarida mavjud bo'ladi
app.response.sendSuccess = function (data: unknown, statusCode = 200) {
  return this.status(statusCode).json({
    ok: true,
    data,
  });
};

app.get('/ping', (_req, res) => {
  res.sendSuccess({ pong: true });
});
```

### `req` va `res` da Express qo'shadigan asosiy imkoniyatlar:
- **`req`**: `req.params`, `req.query`, `req.body`, `req.ip`, `req.ips`, `req.get(header)`, `req.is(type)`, `req.accepts()`.
- **`res`**: `res.status()`, `res.json()`, `res.send()`, `res.sendFile()`, `res.cookie()`, `res.redirect()`, `res.locals`.

### Production xatosi: `req` yoki `res` ga tartibsiz maydon yozish
TypeScript loyihalarida `req.user` yoki `req.requestId` kabi maydonlarni to'g'ridan-to'g'ri qo'shishda `Express.Request` interfeysini kengaytirish (`declare global { namespace Express { interface Request { ... } } }`) kerak. Aks holda `any` ishlatishga to'g'ri keladi va tip xavfsizligi yo'qoladi. Yana bir jihat: `res.locals` aynan request davomida template yoki keyingi middleware larga ma'lumot uzatish uchun mo'ljallangan rasmiy joydir.

---

## 3. Express 4 vs Express 5 asosiy farqlari

Express 5 uzoq kutilgan major reliz bo'lib, Node.js 18+ ni talab qiladi va ko'plab eski xatolarni bartaraf etadi.

| Xususiyat | Express 4 | Express 5 |
|---|---|---|
| Minimal Node.js | Node 0.10+ | Node 18+ |
| Async route xatolari | `try/catch` yoki `asyncHandler` shart | Rejected Promise avtomatik `next(err)` ga tushadi |
| `path-to-regexp` | Eski versiya (ReDoS xavfi bor) | v8 (qat'iy sintaksis, ReDoS ga chidamli) |
| `req.query` | Har safar `req.query` getter qayta hisoblanadi | Read-only getter (`qs` parser default o'zgargan: `simple`) |
| `app.del()` | Deprecated, lekin ishlaydi | Olib tashlangan (`app.delete()` ishlatiladi) |
| `res.send(status)` / `res.json(obj, status)` | Deprecated | Olib tashlangan (`res.status(code).json(obj)`) |
| `req.param(name)` | Mavjud | Olib tashlangan (`req.params`, `req.body`, `req.query` aniq ishlatiladi) |
| `res.redirect('back')` | Ishlaydi (`Referer` header orqali) | Olib tashlangan (`req.get('Referrer') \|\| '/'` ishlatiladi) |

### Eng muhim farq 1: Async error handling
Express 4 da `async` handler ichida xato chiqsa, Promise reject bo'ladi, lekin Express 4 uni ushlamaydi. Natijada so'rov osilib qoladi (timeout) yoki `unhandledRejection` sabab jarayon qulaydi.

```ts
// Express 4: xato ushlanmaydi, so'rov osilib qoladi
app.get('/users/:id', async (req, res) => {
  const user = await userService.findById(req.params.id); // Agar throw qilsa, 4xx/5xx qaytmaydi!
  res.json(user);
});

// Express 5: xato avtomatik error-handling middleware ga o'tadi
app.get('/users/:id', async (req, res) => {
  const user = await userService.findById(req.params.id);
  res.json(user);
});
```

### Eng muhim farq 2: `path-to-regexp` v8 va wildcard route lar
Express 4 da hamma route larni ushlash uchun `*` ishlatilar edi: `app.all('*', ...)`. Express 5 da `*` nomi bo'lmagan wildcard sifatida taqiqlangan va xato beradi. Buning o'rniga nomlangan wildcard ishlatiladi:

```ts
// Express 4
app.all('*', notFoundHandler);
app.get('/files/*', fileHandler);

// Express 5
app.all('/{*splat}', notFoundHandler);
app.get('/files/{*path}', fileHandler);
```

Shuningdek, Express 5 da `?`, `+`, `*` kabi regex belgilari path ichida to'g'ridan-to'g'ri ishlamaydi. Ixtiyoriy segmentlar uchun figurali qavs ishlatiladi: `/users{/:id}`.

### Eng muhim farq 3: `req.query` parseri
Express 4 da `query parser` default holatda `extended` (`qs` kutubxonasi) edi. Bu esa `?filter[a]=1&filter[b]=2` kabi nested obyektlarni avtomatik parse qilar edi (ba'zan prototype pollution yoki kutilmagan obyekt turlari xavfini tug'diradi). Express 5 da default parser `simple` (Node ning ichki `URLSearchParams` ga yaqin) qilib belgilangan. Agar nested query kerak bo'lsa, ochiqchasiga yoqish kerak:

```ts
app.set('query parser', 'extended');
```

---

**Keyingi bo'lim:** [02-middleware.md](02-middleware.md) — Middleware pipeline, `next()` mexanizmi va execution order.
