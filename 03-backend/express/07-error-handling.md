# Bo'lim 7: Centralized Error Handling va Async Errors

Har bir controller ichida `try/catch` yozib `res.status(500).json(...)` qaytarish kodni takrorlaydi va xatolik formatini turlicha qilib yuboradi. Express da xatolar bitta markaziy 4-argumentli error middleware ga yig'ilishi kerak.

---

## 1. Express 4 da `asyncHandler` vs Express 5 da native async

Express 4 `Promise` larni tushunmaydi. Agar route handler `async` bo'lsa va ichida `throw new Error(...)` yuz bersa, u `Promise.reject` qaytaradi, Express 4 esa uni ushlamaydi.

```ts
// Express 4 uchun majburiy wrapper
import { Request, Response, NextFunction, RequestHandler } from 'express';

export const asyncHandler = (
  fn: (req: Request, res: Response, next: NextFunction) => Promise<unknown>
): RequestHandler => {
  return (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
};

// Express 4 da ishlatilishi
app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await userService.getById(req.params.id);
  res.json(user);
}));
```

**Express 5 da:** Express 5 ichki `Layer.prototype.handle_request` da qaytgan qiymat `Promise` (thenable) ekanligini tekshiradi va avtomatik `.catch(next)` qo'shadi. Shuning uchun Express 5 da `asyncHandler` wrapper umuman kerak emas.

---

## 2. Custom `AppError` klassi (`statusCode`, `code`, `isOperational`)

Tizimda ikki xil xato bo'ladi:
1. **Operational errors** (`isOperational: true`): Biz kutgan va tushunadigan biznes/tarmoq xatolari (foydalanuvchi topilmadi 404, balans yetarli emas 422, validatsiya xatosi 400).
2. **Programmer / Unknown errors** (`isOperational: false`): Kod xatolari (`TypeError: Cannot read properties of undefined`), kutilmagan DB uzilishi. Bularning ichki tafsilotini mijozga ko'rsatmaslik kerak.

```ts
export class AppError extends Error {
  public readonly statusCode: number;
  public readonly code: string;
  public readonly isOperational: boolean;

  constructor(
    message: string,
    statusCode = 500,
    code = 'INTERNAL_ERROR',
    isOperational = true
  ) {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = isOperational;
    Object.setPrototypeOf(this, new.target.prototype);
    Error.captureStackTrace(this, this.constructor);
  }
}

export class NotFoundError extends AppError {
  constructor(resource = 'Resource') {
    super(`${resource} not found`, 404, 'NOT_FOUND', true);
  }
}
```

---

## 3. RFC 9457 (eski RFC 7807) Problem Details formati va `NODE_ENV`

API xatoliklarini standart formatda qaytarish uchun **RFC 9457 Problem Details for HTTP APIs** ishlatiladi (`Content-Type: application/problem+json`).

Asosiy maydonlar:
- `type`: Xato turini bildiruvchi URI (yoki `about:blank`).
- `title`: Qisqa, inson o'qiy oladigan sarlavha.
- `status`: HTTP status kodi.
- `detail`: Aynan shu so'rovga xos tushuntirish.
- `instance`: Muammo yuz bergan endpoint yoki `requestId`.

```ts
import { Request, Response, NextFunction } from 'express';
import { AppError } from './errors';

export function errorHandler(
  err: unknown,
  req: Request,
  res: Response,
  next: NextFunction
) {
  if (res.headersSent) {
    next(err);
    return;
  }

  const isProd = process.env.NODE_ENV === 'production';

  if (err instanceof AppError && err.isOperational) {
    res
      .status(err.statusCode)
      .type('application/problem+json')
      .json({
        type: `https://api.example.com/errors/${err.code.toLowerCase()}`,
        title: err.code,
        status: err.statusCode,
        detail: err.message,
        instance: req.originalUrl,
        ...(isProd ? {} : { stack: err.stack }),
      });
    return;
  }

  // Noma'lum yoki dasturiy xato: to'liq log qilamiz, mijozga esa umumiy javob beramiz
  req.log?.error({ err }, 'Unhandled error');

  res
    .status(500)
    .type('application/problem+json')
    .json({
      type: 'about:blank',
      title: 'Internal Server Error',
      status: 500,
      detail: isProd ? 'An unexpected error occurred' : (err as Error)?.message,
      instance: req.originalUrl,
    });
}
```

---

## 4. `unhandledRejection` va `uncaughtException`

Express middleware laridan tashqarida (masalan, background timer, event listener yoki DB ulanishi uzilganda) xato chiqishi mumkin. Node.js jarayoni noaniq holatda (corrupted state) ishlashda davom etmasligi uchun ularni tutib, log yozib, jarayonni toza to'xtatish kerak (keyin PM2, Docker yoki Kubernetes uni qayta ishga tushiradi):

```ts
process.on('unhandledRejection', (reason) => {
  console.error('Unhandled Rejection:', reason);
  // Express/Node serverni graceful shutdown qilish
  process.exit(1);
});

process.on('uncaughtException', (err) => {
  console.error('Uncaught Exception:', err);
  process.exit(1);
});
```

### Production xatolari:
1. **Stack trace ni production da qaytarish**: `NODE_ENV=production` tekshirilmasa, mijozga fayl yo'llari, SQL query lar va kutubxona versiyalari ko'rinib qoladi.
2. **Error middleware ni route lardan oldin qo'yish**: 4-argumentli `errorHandler` har doim barcha route lar va `404` handler dan **eng oxirida** turishi shart.
3. **`uncaughtException` da serverni o'chirmaslik**: Xatoni `console.log` qilib jarayonni tirik qoldirish xavfli, chunki xotira yoki DB pool buzuq holatda qolishi mumkin.

---

**Keyingi bo'lim:** [08-security.md](08-security.md) — Helmet, CORS, Rate Limiting va Trust Proxy.
