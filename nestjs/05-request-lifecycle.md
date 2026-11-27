# Bo'lim 5: Execution Order: Middleware, Guards, Interceptors, Pipes, Filters

NestJS da bitta HTTP so'rov kelgandan javob qaytguncha bir nechta qatlamdan o'tadi. Har bir qatlamning qat'iy tartibi va vazifasi bor. Noto'g'ri joyga qo'yilgan logika (masalan, Guard o'rniga Middleware'da RBAC tekshirish) ko'pincha metadata yoki DI muammolariga olib keladi.

---

## 1. Aniq Ketma-ketlik (Request Lifecycle)

So'rov quyidagi ketma-ketlikda ishlaydi:

```
Incoming Request
       │
       ▼
1. Middleware (Global -> Module)
       │
       ▼
2. Guards (Global -> Controller -> Route)
       │
       ▼
3. Interceptors BEFORE (Global -> Controller -> Route)
       │
       ▼
4. Pipes (Global -> Controller -> Route -> Route Param)
       │
       ▼
5. Route Handler (Controller metodi)
       │
       ▼
6. Interceptors AFTER (Route -> Controller -> Global) [RxJS Observable]
       │
       ▼
7. Exception Filters (Route -> Controller -> Global) [Faqat xato chiqsa]
       │
       ▼
Outgoing Response
```

### Har bir bosqichning vazifasi va farqi

- **Middleware**: Express/Fastify darajasida ishlaydi (`req, res, next`). `ExecutionContext` ga ega emas, qaysi Controller yoki Handler chaqirilishini bilmaydi (`Reflector` ishlamaydi). Raw body parsing, CORS, logger, correlation ID uchun mos.
- **Guards**: `CanActivate` interfeysini implement qiladi. `ExecutionContext` ga kirishi bor, shuning uchun `@Roles('admin')` kabi custom metadatalarni `Reflector` orqali o'qiy oladi. Faqat `true`/`false` (yoki `Promise<boolean>`) qaytaradi. Autentifikatsiya va avtorizatsiya uchun ishlatiladi.
- **Interceptors (Before)**: `NestInterceptor` interfeysini implement qiladi. Handler chaqirilishidan oldin ham, keyin ham kod ishlata oladi (AOP - Aspect Oriented Programming). Kesh tekshirish, request vaqtini o'lchash, javob formatini o'zgartirish uchun mos.
- **Pipes**: `PipeTransform` interfeysini implement qiladi. Controller metodiga kiradigan argumentlarni (`@Body`, `@Param`, `@Query`) transformatsiya va validatsiya qiladi.
- **Exception Filters**: Yuqoridagi bosqichlarning istalgan birida (Guard, Interceptor, Pipe yoki Handler ichida) tashlangan xatoni ushlab oladi. **Muhim:** Middleware ichida tashlangan xato agar `next(err)` bo'lsa, Exception Filter'ga yetib borishi mumkin, lekin agar middleware javobni o'zi yuborib yuborsa, filter ishlamaydi.

---

## 2. `ExecutionContext` va `ArgumentsHost`

NestJS faqat HTTP uchun emas, WebSocket va Microservices (RPC) uchun ham ishlaydi. Shu sababli Guard, Interceptor va Filter'lar to'g'ridan-to'g'ri Express `Request` obyektini olmaydi, ular `ArgumentsHost` yoki undan meros olgan `ExecutionContext` oladi.

`ArgumentsHost` metodlari:
- `host.getType()`: `'http'`, `'rpc'` yoki `'ws'` qaytaradi.
- `host.switchToHttp()`: `.getRequest()`, `.getResponse()`, `.getNext()`.
- `host.switchToRpc()`: `.getData()`, `.getContext()`.
- `host.switchToWs()`: `.getClient()`, `.getData()`.

`ExecutionContext` esa qo'shimcha ikkita muhim metod beradi:
- `context.getClass()`: joriy Controller klassini qaytaradi (`OrdersController`).
- `context.getHandler()`: joriy metodni qaytaradi (`createOrder`).

Bular `Reflector` bilan metadata o'qishda ishlatiladi:

```typescript
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!requiredRoles) return true;

    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.some((role) => user?.roles?.includes(role));
  }
}
```

### Production Pitfall: `app.useGlobalGuards()` vs `APP_GUARD`

`main.ts` ichida `app.useGlobalGuards(new RolesGuard(...))` yozsangiz, DI container undan xabardor bo'lmaydi. `Reflector` yoki `UsersService` kabi bog'liqliklarni qo'lda `new` ichiga uzatishga majbur bo'lasiz.

Buning o'rniga `AppModule` da maxsus token bilan ro'yxatdan o'tkazing:

```typescript
@Module({
  providers: [
    {
      provide: APP_GUARD,
      useClass: RolesGuard,
    },
    {
      provide: APP_INTERCEPTOR,
      useClass: LoggingInterceptor,
    },
    {
      provide: APP_PIPE,
      useValue: new ValidationPipe({ whitelist: true, transform: true }),
    },
    {
      provide: APP_FILTER,
      useClass: AllExceptionsFilter,
    },
  ],
})
export class AppModule {}
```

Shunda DI container barcha dependency'larni avtomatik inject qiladi.

---

## 3. Interceptorlar Ichida RxJS `Observable`

Interceptor'ning `intercept(context: ExecutionContext, next: CallHandler)` metodi `next.handle()` ni chaqirganda, Route Handler ishga tushadi va natija RxJS `Observable` sifatida qaytadi. Agar `next.handle()` ni chaqirmasangiz (masalan, keshdan javob qaytarsangiz `of(cachedData)`), Route Handler umuman ishlamaydi.

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  RequestTimeoutException,
} from '@nestjs/common';
import { Observable, throwError, TimeoutError } from 'rxjs';
import { catchError, map, tap, timeout } from 'rxjs/operators';

@Injectable()
export class TimeoutTransformInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<unknown> {
    const startedAt = Date.now();

    return next.handle().pipe(
      timeout(5000),
      map((data) => ({
        success: true,
        data,
        durationMs: Date.now() - startedAt,
      })),
      tap(() => {
        // Javob muvaffaqiyatli shakllangandan keyin log yozish
      }),
      catchError((err) => {
        if (err instanceof TimeoutError) {
          return throwError(() => new RequestTimeoutException());
        }
        return throwError(() => err);
      }),
    );
  }
}
```

### Production Pitfall: Global vs Route Interceptorlar Tartibi

- Kirishda (Before): `Global -> Controller -> Route` tartibida ishlaydi.
- Chiqishda (After / RxJS `pipe`): teskari tartibda `Route -> Controller -> Global` ishlaydi.

Agar Route darajasidagi interceptor javobni o'zgartirsa (`map`), Global interceptor o'sha o'zgartirilgan javobni oladi. Bundan tashqari, `timeout()` operatori HTTP socketni avtomatik yopmaydi, u faqat Observable oqimini to'xtatib `TimeoutError` chiqaradi. Bazadagi og'ir so'rovni ham to'xtatish uchun `AbortController` yoki DB statement timeout ishlatish kerak.

---

Keyingi bo'lim: [Bo'lim 6: Application Lifecycle Hooks va Graceful Shutdown](06-lifecycle-hooks.md)
