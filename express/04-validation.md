# Bo'lim 4: Request Validation (`Zod`/`Joi`) va DTO

Tashqi tarmoqdan keladigan har qanday ma'lumot (`req.body`, `req.query`, `req.params`, `req.headers`) ishonchsiz hisoblanadi. TypeScript tiplari faqat kompilyatsiya vaqtida ishlaydi; runtime da esa mijoz `age` maydoniga string, massiv yoki butunlay boshqa obyekt yuborishi mumkin.

---

## 1. Body parser limitlari va Payload Bomb himoyasi

Validation middleware dan oldin `express.json()` ishlaydi. Default holatda `express.json()` ning `limit` qiymati `100kb`. Lekin ko'p dasturchilar katta payload kerak bo'lganda `express.json({ limit: '50mb' })` qilib qo'yishadi.

**Xavfi:** Hujumchi bir nechta 50 MB lik JSON yuborsa, `JSON.parse` Event Loop ni bloklaydi va Node.js jarayoni Out-Of-Memory (OOM) bilan qulaydi.

```ts
// Global limit kichik bo'lishi kerak
app.use(express.json({ limit: '100kb' }));
app.use(express.urlencoded({ extended: true, limit: '100kb' }));

// Agar faqat bitta endpoint ga katta JSON kerak bo'lsa, faqat o'shanga alohida bering
app.post('/api/import', express.json({ limit: '5mb' }), importHandler);
```

Shuningdek, `verify` opsiyasi orqali raw body ni saqlab qolish mumkin (masalan, Stripe yoki Click/Payme webhook imzosini tekshirish uchun):

```ts
app.use(
  express.json({
    limit: '100kb',
    verify: (req, _res, buf) => {
      (req as Request & { rawBody?: Buffer }).rawBody = buf;
    },
  })
);
```

---

## 2. `Zod` bilan generic validation middleware

`Zod` TypeScript loyihalarida ikki vazifani birdaniga bajaradi: runtime tekshiruv va statik TypeScript tipini (`z.infer<typeof schema>`) chiqarib berish.

Quyidagi universal middleware bitta so'rovning `body`, `query` va `params` qismlarini birdan tekshiradi va ortiqcha maydonlarni kesib tashlaydi (Mass Assignment himoyasi):

```ts
import { Request, Response, NextFunction } from 'express';
import { z, ZodError, ZodTypeAny } from 'zod';

interface RequestSchemas {
  body?: ZodTypeAny;
  query?: ZodTypeAny;
  params?: ZodTypeAny;
}

export function validate(schemas: RequestSchemas) {
  return async (req: Request, res: Response, next: NextFunction) => {
    try {
      if (schemas.params) {
        req.params = await schemas.params.parseAsync(req.params);
      }
      if (schemas.query) {
        const parsedQuery = await schemas.query.parseAsync(req.query);
        // Express 5 da req.query read-only getter, shuning uchun res.locals ga qo'yish xavfsizroq
        res.locals.validatedQuery = parsedQuery;
      }
      if (schemas.body) {
        req.body = await schemas.body.parseAsync(req.body);
      }
      next();
    } catch (err) {
      if (err instanceof ZodError) {
        res.status(400).json({
          type: 'https://api.example.com/errors/validation',
          title: 'Validation Error',
          status: 400,
          errors: err.issues.map((issue) => ({
            field: issue.path.join('.'),
            message: issue.message,
          })),
        });
        return;
      }
      next(err);
    }
  };
}
```

### Foydalanish misoli va DTO

```ts
const createOrderSchema = {
  body: z
    .object({
      productId: z.string().uuid(),
      quantity: z.number().int().min(1).max(100),
      note: z.string().trim().max(500).optional(),
    })
    .strict(), // Noma'lum maydonlar kelsa xato qaytaradi
  query: z.object({
    currency: z.enum(['UZS', 'USD']).default('UZS'),
  }),
};

type CreateOrderBody = z.infer<typeof createOrderSchema.body>;

app.post('/orders', validate(createOrderSchema), (req, res) => {
  const body = req.body as CreateOrderBody;
  const { currency } = res.locals.validatedQuery as z.infer<typeof createOrderSchema.query>;

  res.status(201).json({ ...body, currency });
});
```

---

## 3. `Joi` bilan taqqoslash va qachon qaysi biri tanlanadi?

`Joi` uzoq yillardan beri ishlatiladigan barqaror kutubxona. Agar loyiha sof JavaScript da bo'lsa yoki murakkab shartli bog'liqliklar (`.when()`, `.xor()`, `.and()`) ko'p bo'lsa, `Joi` qulay. TypeScript loyihalarda esa `Zod` afzal, chunki sxemadan to'g'ridan-to'g'ri tip olish (`z.infer`) imkoniyati bor va qo'shimcha `@types` yoki qo'lda interface yozish shart emas.

### Production xatolari:
1. **Mass Assignment (ortiqcha maydonlar)**: Foydalanuvchi profilni yangilash so'rovida `{ "name": "Ali", "role": "admin" }` yuboradi. Agar siz `req.body` ni to'g'ridan-to'g'ri ORM/DB ga uzatsangiz (`UPDATE users SET ...`), foydalanuvchi o'zini admin qilib oladi. Zod da default holatda ortiqcha maydonlar tozalanadi (`strip`), `.strict()` bilan esa umuman rad etiladi.
2. **Express 5 da `req.query` ni qayta yozishga urinish**: Express 4 da `req.query = parsed` ishlardi. Express 5 da `req.query` getter bo'lgani uchun unga to'g'ridan-to'g'ri qiymat tayinlash `TypeError: Cannot set property query` xatosini beradi. Shu sababli parsed ma'lumotlarni `res.locals` ga saqlash eng toza yechimdir.
3. **`req.params` va `req.query` har doim string bo'ladi**: `?page=2&limit=10` da `page` qiymati `'2'` (string) bo'ladi. Zod da `z.coerce.number().int().positive()` ishlatish kerak, aks holda `z.number()` xato qaytaradi.

---

**Keyingi bo'lim:** [05-authentication.md](05-authentication.md) — Session vs JWT, Refresh Token Rotation va Password Hashing.
