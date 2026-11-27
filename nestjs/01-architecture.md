# Bo'lim 1: NestJS Arxitekturasi: Express/Fastify Adapter va Platform Agnosticism

NestJS o'zi alohida HTTP server yozmaydi. U mavjud Node.js HTTP frameworklari (default holatda Express, ixtiyoriy ravishda Fastify) ustida arxitektura qatlami (abstraksiya) sifatida ishlaydi. Bu yondashuv controller va service kodlarini transport qatlamidan ajratib turadi.

---

## 1. `NestFactory.create` va `HttpAdapterHost`

Ilova ishga tushganda `NestFactory.create(AppModule)` chaqiriladi. Agar ikkinchi argument berilmasa, NestJS ichida avtomatik tarzda `@nestjs/platform-express` paketidan `ExpressAdapter` yaratiladi.

Fastify ishlatish uchun `@nestjs/platform-fastify` o'rnatiladi va `FastifyAdapter` uzatiladi:

```typescript
// main.ts
import { NestFactory } from '@nestjs/core';
import {
  FastifyAdapter,
  NestFastifyApplication,
} from '@nestjs/platform-fastify';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create<NestFastifyApplication>(
    AppModule,
    new FastifyAdapter({ logger: false }),
  );

  // Fastify hostlari bilan ishlaganda Docker/K8s ichida '0.0.0.0' berish shart
  await app.listen(process.env.PORT ?? 3000, '0.0.0.0');
}
bootstrap();
```

### `ExpressAdapter` vs `FastifyAdapter`

| Xususiyat | `ExpressAdapter` | `FastifyAdapter` |
| :--- | :--- | :--- |
| **Default** | Ha (`@nestjs/platform-express`) | Yo'q (`@nestjs/platform-fastify`) |
| **Throughput** | O'rtacha | Yuqori (JSON schema serializer va kam overhead) |
| **Middleware API** | `(req, res, next)` Express ekotizimi | Fastify hook/plugin (`@fastify/middie` orqali Express middleware) |
| **File Upload** | `multer` (`FileInterceptor`) | `@fastify/multipart` (alohida sozlash kerak) |
| **Response** | `res.status().json()` | `reply.code().send()` |

### `HttpAdapterHost` nima uchun kerak?

Ba'zan kutubxona, global exception filter yoki custom health check yozayotganda ilova Express yoki Fastify'da ishlayotganini oldindan bilmaysiz. Shunday paytda `HttpAdapterHost` inject qilinadi. U tagidagi `AbstractHttpAdapter` nusxasiga kirish imkonini beradi:

```typescript
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
} from '@nestjs/common';
import { HttpAdapterHost } from '@nestjs/core';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly httpAdapterHost: HttpAdapterHost) {}

  catch(exception: unknown, host: ArgumentsHost): void {
    const { httpAdapter } = this.httpAdapterHost;
    const ctx = host.switchToHttp();

    const httpStatus =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const responseBody = {
      statusCode: httpStatus,
      timestamp: new Date().toISOString(),
      path: httpAdapter.getRequestUrl(ctx.getRequest()),
    };

    // Expressda res.status().json(), Fastifyda reply.code().send() o'rniga ishlaydi
    httpAdapter.reply(ctx.getResponse(), responseBody, httpStatus);
  }
}
```

### Production Pitfall: `@Res()` va `@Req()` ishlatish

Controller metodida `@Res() res: Response` (Express tipi) ishlatsangiz, NestJS shu endpoint uchun o'zining standart response handler'ini (serialization, `@HttpCode`, `Interceptors` return qiymati) o'chirib qo'yadi. Agar baribir past darajadagi response obyekti kerak bo'lsa, `{ passthrough: true }` parametrini bering:

```typescript
@Get('cookie')
setCookie(@Res({ passthrough: true }) res: Response) {
  res.cookie('session', 'abc123', { httpOnly: true });
  return { ok: true }; // NestJS interceptor va serializerlari ishlashda davom etadi
}
```

Bundan tashqari, `FastifyAdapter` ishlatilayotganda Express'ga xos middleware'lar (masalan, `helmet` yoki `cors`ning eski versiyalari) to'g'ridan-to'g'ri ishlamasligi mumkin. Fastify'da `@fastify/helmet`, `@fastify/cors` kabi rasmiy Fastify pluginlarini `app.register()` bilan ulash kerak.

---

## 2. `reflect-metadata` va TypeScript Decoratorlari

NestJS Dependency Injection va routing tizimi TypeScript'ning eksperimental decoratorlari va `reflect-metadata` kutubxonasiga tayanadi.

`tsconfig.json` faylida ikkita flag bo'lishi shart:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

`emitDecoratorMetadata: true` yoqilganda, TypeScript kompilatori klass konstruktori va metodlari uchun kompilyatsiya vaqtida quyidagi uchta metadata kalitini JS kodga qo'shadi:
1. `design:type`: xususiyat (property) turi.
2. `design:paramtypes`: konstruktor yoki metod parametrlarining turlari (massiv ko'rinishida).
3. `design:returntype`: metod qaytaradigan qiymat turi.

Misol uchun, quyidagi TypeScript kodi:

```typescript
@Injectable()
export class OrdersService {
  constructor(private readonly paymentService: PaymentService) {}
}
```

Kompilyatsiyadan keyin JS da taxminan shunday ko'rinishga keladi:

```javascript
__decorate([
  Injectable(),
  __metadata("design:paramtypes", [PaymentService])
], OrdersService);
```

NestJS ishga tushganda `Reflect.getMetadata('design:paramtypes', OrdersService)` orqali `[PaymentService]` massivini o'qiydi va `OrdersService` ni yaratish uchun avval `PaymentService` kerakligini tushunadi.

### Decoratorlar nima qiladi?

`@Controller('orders')`, `@Get(':id')`, `@Injectable()` kabi decoratorlar runtime'da obyekt yaratmaydi. Ular faqat `Reflect.defineMetadata(key, value, target)` orqali klass yoki metodga metadata yopishtiradi. Keyin `MetadataScanner` va `RouterExplorer` shu metadatalarni o'qib, HTTP route'lar va DI bog'liqliklarni yig'adi.

### Production Pitfall: Interface va `isolatedModules` / SWC

1. **Interface'lar runtime'da yo'qoladi.** TypeScript interface'lari JS ga kompilyatsiya qilinganda o'chib ketadi. Agar konstruktorda `constructor(private repo: IOrderRepository)` yozsangiz, `design:paramtypes` ichiga `Object` tushib qoladi va NestJS qaysi klassni inject qilishni bilmay xato beradi (`Nest can't resolve dependencies`). Yechim: `@Inject('ORDER_REPO')` tokeni yoki `abstract class OrderRepository` ishlatish.
2. **Barrel fayllar (`index.ts`) va circular import.** Agar `PaymentService` `index.ts` orqali import qilinsa va fayllar yuklanish tartibida `PaymentService` hali `undefined` bo'lsa, `design:paramtypes` ichiga `[undefined]` yoziladi. Natijada runtime'da `UnknownDependenciesException` chiqadi.
3. **SWC / esbuild bilan kompilyatsiya.** `esbuild` `emitDecoratorMetadata` ni qo'llab-quvvatlamaydi. Tezroq build uchun NestJS CLI da `swc` ishlatilsa, `.swcrc` da `jsc.parser.decorators: true` va `jsc.transform.decoratorMetadata: true` yoqilgan bo'lishi shart.

---

## 3. Standalone Applications (`NestFactory.createApplicationContext`)

Har bir NestJS ilovasi HTTP server ko'tarishi shart emas. Cron workerlar, CLI skriptlar, queue consumerlar yoki database seed skriptlari uchun `NestFactory.createApplicationContext` ishlatiladi.

```typescript
// worker.ts
import { NestFactory } from '@nestjs/core';
import { WorkerModule } from './worker.module';
import { ReportGeneratorService } from './report-generator.service';

async function bootstrap() {
  // HTTP server (Express/Fastify) umuman yaratilmaydi, port ochilmaydi
  const appContext = await NestFactory.createApplicationContext(WorkerModule, {
    logger: ['error', 'warn', 'log'],
  });

  try {
    const reportService = appContext.get(ReportGeneratorService);
    await reportService.generateDailyReports();
  } finally {
    // Lifecycle hooklarni (onModuleDestroy, onApplicationShutdown) ishga tushiradi
    await appContext.close();
  }
}
bootstrap();
```

`createApplicationContext` butun DI container'ni, modullarni, `onModuleInit` va `onApplicationBootstrap` hooklarini ishga tushiradi, lekin HTTP adapter, middleware va HTTP route'larni yuklamaydi.

### Production Pitfall: `appContext.close()` ni unutish

CLI skript yoki one-off Kubernetes Job yozganda `await appContext.close()` chaqirilmasa, PostgreSQL connection pool yoki Redis ulanishlari ochiq qolib ketadi va Node.js jarayoni hech qachon tugamaydi (osilgan holda qoladi). Shuning uchun `try / finally` ichida albatta `close()` chaqirish kerak.

---

Keyingi bo'lim: [Bo'lim 2: IoC Container va Dependency Injection Ichidan](02-di-container.md)
