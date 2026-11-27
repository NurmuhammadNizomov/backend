# Bo'lim 4: Custom Providers, Scopes (DEFAULT, REQUEST, TRANSIENT) va Injection Pitfalls

Oddiy holatda `@Module({ providers: [OrdersService] })` yozamiz. Lekin real loyihalarda qiymat, dinamik konfiguratsiya, interfeys implementatsiyasi yoki tashqi kutubxona obyektlarini inject qilishga to'g'ri keladi.

---

## 1. Custom Providers: `useClass`, `useValue`, `useFactory`, `useExisting`

### `useValue`
Tayyor obyekt, primitiv qiymat, mock obyekt (testlarda) yoki tashqi kutubxona nusxasini inject qilish uchun:

```typescript
const mockConfig = { apiKey: 'test-key', timeout: 5000 };

@Module({
  providers: [
    {
      provide: 'APP_CONFIG',
      useValue: mockConfig,
    },
  ],
})
export class AppModule {}
```

### `useClass`
Bir token ostida shartga qarab har xil klass implementatsiyasini berish uchun:

```typescript
@Module({
  providers: [
    {
      provide: StorageService,
      useClass:
        process.env.NODE_ENV === 'production'
          ? S3StorageService
          : LocalDiskStorageService,
    },
  ],
})
export class StorageModule {}
```

### `useFactory`
Providerni yaratish uchun boshqa providerlarni o'qish yoki asinxron amal (`await`) bajarish kerak bo'lganda ishlatiladi. `inject` massividagi tartib factory funksiyasi parametrlarining tartibi bilan bir xil bo'lishi shart:

```typescript
@Module({
  imports: [ConfigModule],
  providers: [
    {
      provide: 'REDIS_CLIENT',
      inject: [ConfigService],
      useFactory: async (config: ConfigService) => {
        const client = new Redis(config.getOrThrow<string>('REDIS_URL'));
        await client.ping();
        return client;
      },
    },
  ],
  exports: ['REDIS_CLIENT'],
})
export class RedisModule {}
```

### `useExisting`
Mavjud providerga yangi taxallus (alias) yaratish. Yangi obyekt yaratmaydi, konteynerdagi o'sha bitta singleton nusxaga yo'naltiradi:

```typescript
@Module({
  providers: [
    PostgresOrderRepository,
    {
      provide: 'ORDER_READ_REPO',
      useExisting: PostgresOrderRepository, // Yangi nusxa yaratilmaydi!
    },
  ],
})
export class OrdersModule {}
```

Agar bu yerda `useClass: PostgresOrderRepository` yozilganida, konteyner `PostgresOrderRepository` dan ikkita alohida nusxa yaratgan bo'lardi. `useExisting` xotira va ulanishlarni tejaydi.

---

## 2. Injection Scopes: `DEFAULT`, `REQUEST`, `TRANSIENT`

NestJS da har bir provider 3 ta scope'dan biriga ega bo'lishi mumkin:

| Scope | Hayot davri | Qachon ishlatiladi |
| :--- | :--- | :--- |
| **`Scope.DEFAULT`** (Singleton) | Butun ilova davomida 1 ta nusxa | 99% servislar, repositorylar, HTTP clientlar |
| **`Scope.REQUEST`** | Har bir HTTP/RPC so'rovda yangi nusxa, javob qaytgach GC ga ketadi | So'rovga xos izolyatsiya (lekin ehtiyot bo'lish kerak) |
| **`Scope.TRANSIENT`** | Har bir inject qilingan joy uchun alohida yangi nusxa | Har bir servisda mustaqil ichki holat (masalan, logger context) |

```typescript
@Injectable({ scope: Scope.TRANSIENT })
export class ContextLogger {
  private context = 'App';
  setContext(ctx: string) {
    this.context = ctx;
  }
}
```

Agar `OrdersService` va `UsersService` ikkalasi ham `ContextLogger` ni inject qilsa, `Scope.TRANSIENT` bo'lgani uchun har biri o'zining alohida `ContextLogger` nusxasini oladi.

---

## 3. Scope Bubbling Muammosi va `nestjs-cls` Alternativasi

`Scope.REQUEST` ishlatishda eng katta tuzoq bu **Scope Bubbling** (yuqoriga tarqalish).

Tasavvur qiling:
- `TenantService` ga `Scope.REQUEST` berdingiz (`@Inject(REQUEST)` olish uchun).
- `OrdersRepository` `TenantService` ni inject qildi.
- `OrdersService` `OrdersRepository` ni inject qildi.
- `OrdersController` `OrdersService` ni inject qildi.

Natijada `OrdersRepository`, `OrdersService` va `OrdersController` ham **avtomatik tarzda `Scope.REQUEST` ga aylanadi**. Ya'ni, har bir HTTP so'rov kelganda NestJS DI container ushbu zanjirdagi barcha obyektlarni noldan `new` qilib yaratadi va garbage collector'ga yuk tushiradi.

Yuqori yuklamali (high-load) tizimda bu:
1. RPS (Requests Per Second) ni keskin tushiradi.
2. `ModuleRef` yoki `EventEmitter` listenerlari kabi singleton'lar bilan mos kelmaydi (`@OnEvent()` listenerlari `Scope.REQUEST` bo'lsa ishlamaydi!).
3. `OnModuleInit` va `OnApplicationBootstrap` hooklari `REQUEST` va `TRANSIENT` scope'dagi providerlar uchun chaqirilmaydi.

### Yechim: `nestjs-cls` (`AsyncLocalStorage`)

Node.js'ning `AsyncLocalStorage` mexanizmi (va NestJS uchun `nestjs-cls` paketi) servislarni `Scope.DEFAULT` (singleton) holatda qoldirib, so'rovga xos ma'lumotlarni (tenantId, userId, correlationId) butun async call-stack bo'ylab uzatish imkonini beradi.

```typescript
// app.module.ts
import { Module } from '@nestjs/common';
import { ClsModule } from 'nestjs-cls';

@Module({
  imports: [
    ClsModule.forRoot({
      global: true,
      middleware: {
        mount: true,
        setup: (cls, req) => {
          cls.set('tenantId', req.headers['x-tenant-id']);
          cls.set('requestId', req.headers['x-request-id']);
        },
      },
    }),
  ],
})
export class AppModule {}
```

Endi `OrdersService` oddiy singleton bo'lib qolaveradi:

```typescript
@Injectable() // Scope.DEFAULT (Singleton)
export class OrdersService {
  constructor(private readonly cls: ClsService) {}

  async findAll() {
    const tenantId = this.cls.get<string>('tenantId');
    return this.repo.findByTenant(tenantId);
  }
}
```

### `Scope.REQUEST` qachon baribir kerak bo'lishi mumkin?

Faqat request boshida o'zgaradigan murakkab tashqi SDK yoki DB transaction/connection obyektini DI orqali bog'lash kerak bo'lsa va uni `nestjs-cls` bilan boshqarish qiyin bo'lsa. Aksariyat hollarda `nestjs-cls` ham tezlik, ham arxitektura jihatdan ustun.

---

Keyingi bo'lim: [Bo'lim 5: Execution Order: Middleware, Guards, Interceptors, Pipes, Filters](05-request-lifecycle.md)
