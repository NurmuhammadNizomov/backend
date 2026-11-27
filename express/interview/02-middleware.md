# Interview: Bo'lim 2 — Middleware Pipeline

---

### 1. Express oddiy middleware bilan error-handling middleware ni qanday ajratadi? `[Junior+]`

**Javob:**
Funksiyaning parametrlari soniga (`fn.length`) qarab. Express 4 ta argumentli funksiyani (`(err, req, res, next)`) error-handling middleware deb taniydi.

**Keng tarqalgan xato:** `next` argumenti ishlatilmayapti deb `(err, req, res) => { ... }` ko'rinishida yozish. Bunday holda `fn.length === 3` bo'ladi va Express xato yuz berganda bu funksiyani umuman chaqirmaydi.

---

### 2. `next()`, `next('route')`, `next('router')` va `next(err)` orasidagi farq nima? `[Middle]`

**Javob:**
- `next()`: Zanjirdagi keyingi mos middleware ga o'tadi.
- `next(err)`: Barcha oddiy middleware va route larni chetlab o'tib, to'g'ridan-to'g'ri eng yaqin 4-argumentli error middleware ga o'tadi.
- `next('route')`: Faqat `app.METHOD()` / `router.METHOD()` ichida ishlaydi; joriy route ning qolgan callback larini tashlab, keyingi mos route ga o'tadi.
- `next('router')`: Joriy `express.Router()` dan butunlay chiqib, boshqaruvni tashqi router yoki `app` dagi keyingi middleware ga beradi.

```ts
router.use((req, _res, next) => {
  if (!req.headers['x-admin']) {
    next('router'); // Butun adminRouter ni tashlab ketadi
    return;
  }
  next();
});
```

---

### 3. `Error [ERR_HTTP_HEADERS_SENT]: Cannot set headers after they are sent to the client` xatosi qachon chiqadi va qanday oldi olinadi? `[Middle]`

**Javob:**
Mijozga javob (`res.json()`, `res.send()`) yuborib bo'lingandan keyin kod yana `res.status()`, `res.set()` yoki `next()` chaqirganda yuz beradi. Eng ko'p sabab: `if (invalid) { res.status(400).json(...); }` blokidan keyin `return` yozmaslik.

**Oldini olish:**
1. Har bir javob yuboruvchi shoxda aniq `return` yozish.
2. Error middleware boshida `if (res.headersSent) { return next(err); }` tekshiruvini qo'yish (Express ning default handler i buzuq ulanishni xavfsiz yopadi).

---

### 4. Express da Koa dagi kabi "onion model" (javob ketayotganda ham middleware ishlashi) qanday qilinadi? `[Middle+]`

**Javob:**
Express linear pipeline ishlatadi, `next()` Promise qaytarmaydi, shuning uchun `await next()` dan keyin kod yozish ishlamaydi (yozilgan kod javob tugashini kutmaydi). Javob yuborilib bo'lingandan keyin (masalan, request davomiyligini va `statusCode` ni log qilish uchun) `res.on('finish', () => { ... })` hodisasiga obuna bo'lish kerak.
