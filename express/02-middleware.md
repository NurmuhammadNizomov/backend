# Bo'lim 2: Middleware Pipeline va Execution Order

Express arxitekturasi middleware funksiyalar zanjiriga asoslangan. Har bir kiruvchi HTTP so'rov ro'yxatdan o'tgan middleware va route handlerlardan ketma-ket (ro'yxatga olingan tartibda) o'tadi.

---

## 1. Middleware turlari

Express rasmiy hujjatlariga ko'ra middleware ning 5 ta asosiy turi mavjud:

1. **Application-level middleware**: `app.use()` yoki `app.METHOD()` orqali bevosita `app` ga ulanadi.
2. **Router-level middleware**: `express.Router()` instansiyasiga `router.use()` yoki `router.METHOD()` orqali ulanadi.
3. **Error-handling middleware**: Aynan 4 ta argument qabul qiladi: `(err, req, res, next)`. Express `fn.length === 4` ekanligini tekshirib, buni xato ushlovchi sifatida ajratadi.
4. **Built-in middleware**: Express bilan birga keladigan tayyor funksiyalar: `express.json()`, `express.urlencoded()`, `express.static()`, `express.raw()`, `express.text()`.
5. **Third-party middleware**: Tashqi paketlar, masalan `helmet`, `cors`, `compression`, `morgan`.

```ts
import express, { Request, Response, NextFunction } from 'express';

const app = express();
const apiRouter = express.Router();

// Built-in
app.use(express.json({ limit: '100kb' }));

// Application-level (barcha so'rovlar uchun)
app.use((req: Request, _res: Response, next: NextFunction) => {
  console.log(`${req.method} ${req.originalUrl}`);
  next();
});

// Router-level (faqat /api ostidagi so'rovlar uchun)
apiRouter.use((req: Request, res: Response, next: NextFunction) => {
  if (!req.headers['x-api-key']) {
    res.status(401).json({ error: 'API key missing' });
    return;
  }
  next();
});

app.use('/api', apiRouter);

// Error-handling (4 ta argument majburiy!)
app.use((err: Error, _req: Request, res: Response, _next: NextFunction) => {
  console.error(err);
  res.status(500).json({ error: 'Internal Server Error' });
});
```

### Muhim detal: `fn.length === 4`
Agar error-handling middleware da `_next` argumentini ishlatmayman deb olib tashlasangiz (`(err, req, res) => { ... }`), uning `length` qiymati `3` bo'lib qoladi. Express uni oddiy middleware deb o'ylaydi va xato yuz berganda umuman chaqirmaydi. TypeScript da `noUnusedParameters` yoqilgan bo'lsa, `_next: NextFunction` deb nomlash kerak.

---

## 2. `next()`, `next('route')`, `next('router')`, `next(err)` farqlari

`next` funksiyasiga qanday argument berilishiga qarab Express boshqaruv oqimini turlicha yo'naltiradi:

| Chaqiruv | Vazifasi |
|---|---|
| `next()` | Joriy zanjirdagi keyingi mos middleware ga o'tadi. |
| `next(err)` | Barcha oddiy middleware va route larni tashlab, to'g'ridan-to'g'ri eng yaqin 4-argumentli error-handling middleware ga sakraydi. |
| `next('route')` | Faqat `app.METHOD()` yoki `router.METHOD()` ichida ishlaydi. Joriy route dagi qolgan callback larni tashlab, keyingi mos route ga o'tadi (`app.use()` da oddiy `next()` kabi ishlaydi). |
| `next('router')` | Joriy `express.Router()` instansiyasidan butunlay chiqib ketadi va boshqaruvni parent `app` (yoki tashqi router) dagi keyingi middleware ga beradi. |

### Amaliy misol: `next('route')` va `next('router')`

```ts
const router = express.Router();

// 1. next('route') misoli: admin bo'lmasa boshqa handler ga o'tkazish
router.get(
  '/dashboard',
  (req, _res, next) => {
    if (req.headers['x-role'] !== 'admin') {
      next('route'); // Quyidagi admin handler ni tashlab ketadi
      return;
    }
    next();
  },
  (_req, res) => {
    res.json({ view: 'admin-dashboard' });
  }
);

router.get('/dashboard', (_req, res) => {
  res.json({ view: 'user-dashboard' });
});

// 2. next('router') misoli: butun router dan chiqib ketish
router.use((req, _res, next) => {
  if (!req.headers['x-internal-token']) {
    next('router'); // Shu router ichidagi hech qaysi route ishlamaydi
    return;
  }
  next();
});

router.get('/secret', (_req, res) => {
  res.json({ secret: 42 });
});

app.use('/internal', router);
// Agar x-internal-token bo'lmasa, so'rov bu yerga tushadi
app.use((_req, res) => {
  res.status(404).json({ error: 'Not Found' });
});
```

---

## 3. Linear Pipeline vs Onion Model va Headers-Already-Sent xatosi

Koa.js dan farqli ravishda Express **linear (callback-based) pipeline** ishlatadi. Koa da `await next()` orqali middleware ham kirishda, ham chiqishda (onion model) kod bajarishi mumkin. Express da esa `next()` sinxron chaqiriladi va `Promise` qaytarmaydi.

Shuning uchun Express da javob yuborilganidan keyin ishlash uchun `res.on('finish', ...)` hodisasidan foydalaniladi:

```ts
app.use((req, res, next) => {
  const start = performance.now();

  res.on('finish', () => {
    const durationMs = (performance.now() - start).toFixed(2);
    console.log(`${req.method} ${req.originalUrl} -> ${res.statusCode} (${durationMs}ms)`);
  });

  next();
});
```

### `ERR_HTTP_HEADERS_SENT`: Javob yuborilgandan keyin `next()` chaqirish

Production da eng ko'p uchraydigan xatolardan biri:

```text
Error [ERR_HTTP_HEADERS_SENT]: Cannot set headers after they are sent to the client
```

Sababi: handler `res.json(...)` yoki `res.send(...)` bilan javobni jo'natadi, lekin `return` yozilmagani uchun pastdagi kod davom etadi va `next()` yoki yana bir `res.status(...)` chaqiriladi.

```ts
// XATO: return yo'q
app.get('/item', (req, res, next) => {
  if (!req.query.id) {
    res.status(400).json({ error: 'id required' });
    // Bu yerda return bo'lmagani uchun pastdagi kod ham ishlaydi!
  }
  res.json({ id: req.query.id }); // ERR_HTTP_HEADERS_SENT!
});

// TO'G'RI: har doim return bilan to'xtatish
app.get('/item', (req, res) => {
  if (!req.query.id) {
    res.status(400).json({ error: 'id required' });
    return;
  }
  res.json({ id: req.query.id });
});
```

Agar streaming yoki murakkab holatda javob allaqachon ketgan-ketmaganini tekshirish kerak bo'lsa, error-handling middleware da `res.headersSent` tekshiriladi:

```ts
app.use((err: Error, _req: Request, res: Response, next: NextFunction) => {
  if (res.headersSent) {
    // Javob ketishni boshlagan, Express ning default handler iga topshiramiz (ulanishni yopadi)
    next(err);
    return;
  }
  res.status(500).json({ error: err.message });
});
```

---

**Keyingi bo'lim:** [03-routing.md](03-routing.md) — `Layer`, `Route`, `path-to-regexp` va `express.Router`.
