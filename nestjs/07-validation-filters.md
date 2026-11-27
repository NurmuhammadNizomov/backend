# Bo'lim 7: Validation, DTO, Serialization va Exception Filters

Backendga kelayotgan har bir tashqi ma'lumot ishonchsiz hisoblanadi. Uni kirishda validatsiya qilish, kerakli tipga o'tkazish va chiqishda maxfiy maydonlarni (masalan, `passwordHash`) yashirish kerak.

---

## 1. `ValidationPipe` Konfiguratsiyasi

NestJS standart `ValidationPipe` ni taqdim etadi. Production uchun quyidagi 3 ta flag deyarli har doim yoqilgan bo'lishi shart:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
    transformOptions: {
      enableImplicitConversion: false, // Xavfsizlik uchun false qoldirish tavsiya etiladi
    },
  }),
);
```

Har bir flagning aniq vazifasi:
- **`whitelist: true`**: DTO klassida decorator (`@IsString()`, `@IsInt()` va h.k.) qo'yilmagan barcha ortiqcha maydonlarni body dan o'chirib tashlaydi (strip). Bu Mass Assignment hujumidan (masalan, foydalanuvchi body ga `role: "ADMIN"` qo'shib yuborishidan) himoya qiladi.
- **`forbidNonWhitelisted: true`**: Ortiqcha maydonlarni o'chirib yuborish bilan cheklanmasdan, darhol `400 Bad Request` xatosini qaytaradi. API kontraktini qat'iy ushlash uchun qulay.
- **`transform: true`**: Oddiy JSON obyektini DTO klassining haqiqiy instance'iga aylantiradi (`plainToInstance`) va `@Param('id') id: number` kabi parametrlarni avtomatik `number` tipiga o'giradi.

### Production Pitfall: `enableImplicitConversion: true` xavfi

Agar `enableImplicitConversion: true` yoqilsa, `class-transformer` TypeScript tipiga qarab konvertatsiya qiladi. Masalan, `@IsBoolean()` qo'yilgan maydonga string `"false"` yuborilsa, JavaScript da `Boolean("false") === true` bo'lib qoladi! Bunday kutilmagan xatolar bo'lmasligi uchun `@Transform()` yoki `@Type(() => Number)` decoratorlarini aniq yozish xavfsizroq.

---

## 2. `class-validator` / `class-transformer` vs `zod` (`nestjs-zod`)

Standart NestJS yondashuvi `class-validator` va `class-transformer` ga asoslanadi. Lekin katta loyihalarda uning kamchiliklari ko'rina boshlaydi:

| Mezon | `class-validator` + `class-transformer` | `zod` (`nestjs-zod`) |
| :--- | :--- | :--- |
| **Unumdorlik** | Reflection va ko'p metadata tufayli sekinroq, katta massivlarda CPU yuklaydi | Ancha tez, reflection talab qilmaydi |
| **Type Safety** | Decorator va TypeScript tipi alohida yoziladi (sinxronizatsiya qo'lda) | `z.infer<typeof Schema>` orqali schema = tip |
| **Frontend ulashish** | Klasslar va decoratorlar frontendga og'irlik qiladi | Zod schemani monorepo'da (`@repo/shared`) bemalol ulashish mumkin |
| **Swagger** | `@nestjs/swagger` bilan oson integratsiya | `nestjs-zod` OpenAPI generator bilan ishlaydi |

### `nestjs-zod` bilan misol

```typescript
import { createZodDto } from 'nestjs-zod';
import { z } from 'zod';

const CreateOrderSchema = z.object({
  userId: z.string().uuid(),
  amountCents: z.number().int().positive(),
  items: z
    .array(
      z.object({
        productId: z.string().uuid(),
        qty: z.number().int().min(1).max(100),
      }),
    )
    .min(1),
});

export class CreateOrderDto extends createZodDto(CreateOrderSchema) {}
```

Controllerda esa oddiy DTO kabi ishlatiladi:

```typescript
@Post()
create(@Body() dto: CreateOrderDto) {
  return this.ordersService.create(dto);
}
```

Global pipe sifatida `ZodValidationPipe` (`APP_PIPE` orqali) ulanadi.

---

## 3. Serialization (`ClassSerializerInterceptor`)

Ma'lumotlar bazasidan olingan entity ichida `passwordHash`, `refreshToken` kabi maydonlar bo'ladi. Ularni qo'lda har bir controllerda `delete user.passwordHash` qilib o'tirish xavfli.

`class-transformer` dagi `@Exclude()` va `@Expose()` decoratorlari hamda `ClassSerializerInterceptor` buni hal qiladi:

```typescript
import { Exclude, Expose } from 'class-transformer';

export class UserResponseDto {
  id: string;
  email: string;

  @Exclude()
  passwordHash: string;

  @Expose()
  get displayName(): string {
    return this.email.split('@')[0];
  }

  constructor(partial: Partial<UserResponseDto>) {
    Object.assign(this, partial);
  }
}
```

**Muhim:** `ClassSerializerInterceptor` faqat **klass instance'lari** ustida ishlaydi (`return new UserResponseDto(user)`). Agar Prisma yoki Drizzle'dan qaytgan oddiy plain object (`{ id, email, passwordHash }`) ni to'g'ridan-to'g'ri qaytarsangiz, `@Exclude()` ishlamaydi va `passwordHash` klientga ketib qoladi!

---

## 4. Global Exception Filter (`@Catch()`, `HttpAdapterHost`)

NestJS da default `BaseExceptionFilter` faqat `HttpException` dan meros olgan xatolarni chiroyli JSON qilib qaytaradi. Boshqa barcha kutilmagan xatolar (`TypeError`, Postgres unique constraint `23505`, tarmoq xatosi) `500 Internal Server Error` ga aylanadi.

Production tizimida DB xatolarini, domen xatolarini va noma'lum xatolarni yagona formatga (masalan, RFC 7807 Problem Details yoki standart error JSON) keltirish uchun Global Exception Filter yoziladi:

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
  Logger,
} from '@nestjs/common';
import { HttpAdapterHost } from '@nestjs/core';

@Catch() // Argument berilmasa, BARCHA xatolarni ushlaydi
export class GlobalExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(GlobalExceptionFilter.name);

  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: unknown, host: ArgumentsHost): void {
    const { httpAdapter } = this.httpAdapterHost;
    const ctx = host.switchToHttp();
    const request = ctx.getRequest();

    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let message: string | object = 'Internal server error';

    if (exception instanceof HttpException) {
      status = exception.getStatus();
      message = exception.getResponse();
    } else if (exception instanceof Error) {
      // Kutilmagan server xatolarini logga yozamiz, lekin stack trace'ni klientga bermaymiz
      this.logger.error(
        `Unhandled error on ${httpAdapter.getRequestUrl(request)}: ${exception.message}`,
        exception.stack,
      );
    }

    const body = {
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: httpAdapter.getRequestUrl(request),
      error: message,
    };

    httpAdapter.reply(ctx.getResponse(), body, status);
  }
}
```

Agar siz faqat bitta aniq xato turini ushlamoqchi bo'lsangiz (`@Catch(DomainError)`), bitta filter o'sha xato uchun yoziladi, ikkinchi `@Catch()` filter esa qolgan barcha xatolarni ushlaydi. Filterlar ro'yxatdan o'tkazishda **eng umumiy (`@Catch()`) filter birinchi, eng xususiy (`@Catch(HttpException)`) esa keyin** ro'yxatga olinishi kerak, chunki NestJS ularni teskari tartibda tekshiradi.

---

Keyingi bo'lim: [Bo'lim 8: Configuration, Logging (Pino) va Health Checks (Terminus)](08-config-observability.md)
