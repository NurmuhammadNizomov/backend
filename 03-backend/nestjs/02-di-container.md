# Bo'lim 2: IoC Container va Dependency Injection Ichidan

NestJS'ning markazida Inversion of Control (IoC) container turadi. Siz klasslarni `new OrdersService(...)` deb qo'lda yaratmaysiz, aksincha qaysi klass nimaga muhtojligini e'lon qilasiz, qolganini container hal qiladi.

---

## 1. `ModulesContainer`, `InstanceLoader`, `Injector`

Ilova bootstrap bo'layotganda (`NestFactory.create` yoki `createApplicationContext`), `@nestjs/core` ichidagi `NestContainer` bir nechta ichki mexanizmlarni ketma-ket ishga tushiradi:

1. **`DependenciesScanner`**: `AppModule` dan boshlab barcha `@Module()` decoratorlarini rekursiv aylanib chiqadi. Har bir modul uchun `Module` wrapper obyektini yaratadi va uni `ModulesContainer` (aslida `Map<string, Module>`) ichiga saqlaydi. Har bir modulning `providers`, `controllers`, `imports`, `exports` ro'yxatlari `InstanceWrapper` obyektlariga o'raladi.
2. **`InstanceLoader`**: `ModulesContainer` dagi barcha modullarni aylanib, har bir provider va controllerning haqiqiy nusxasini (instance) yaratishni boshlaydi.
3. **`Injector`**: Bitta `InstanceWrapper` ni olib, uning konstruktor parametrlarini (`design:paramtypes` va `@Inject()` metadatasi) va property injection (`@Optional()`, `@Inject()`) maydonlarini tekshiradi. Kerakli bog'liqliklarni avval topadi yoki yaratadi, keyin `new TargetClass(...args)` qilib instanciation bajaradi.

```
AppModule
   │
   ▼
DependenciesScanner ──► ModulesContainer (Map<token, Module>)
   │
   ▼
InstanceLoader ──► Har bir modul bo'yicha iteratsiya
   │
   ▼
Injector ──► Konstruktor + Property metadatasini o'qish ──► Instance yaratish
```

### `InstanceWrapper` nima?

NestJS providerlarni to'g'ridan-to'g'ri saqlamaydi. Har bir provider `InstanceWrapper` ichida turadi. Unda quyidagi ma'lumotlar bo'ladi:
- `token`: provider kaliti (klass, string yoki symbol).
- `metatype`: klass konstruktori.
- `instance`: yaratilgan obyekt (agar `Scope.DEFAULT` bo'lsa).
- `scope`: `DEFAULT`, `REQUEST` yoki `TRANSIENT`.
- `isResolved`: instanciation tugaganmi yoki yo'q.

---

## 2. Dependency Graph va Topological Sort

Agar `A` servisi `B` ga, `B` servisi `C` ga bog'liq bo'lsa, container avval `C` ni, keyin `B` ni, oxirida `A` ni yaratishi shart. Bu yo'naltirilgan asiklik graf (DAG) ustida topologik tartiblash (topological sort) orqali bajariladi.

NestJS `Injector.loadInstance()` ichida chuqurlik bo'yicha qidiruv (DFS) ga o'xshash rekursiv mexanizmdan foydalanadi:
1. `A` ni yaratish boshlanadi. `Injector` `A` ning parametrlarida `B` ni ko'radi.
2. `A` kutib turadi, `B` ni resolve qilishga o'tadi.
3. `B` ning parametrlarida `C` bor. `B` kutadi, `C` ni resolve qiladi.
4. `C` ning bog'liqligi yo'q -> `new C()` yaratiladi va `InstanceWrapper.isResolved = true` belgilanadi.
5. Endi `B` ga `C` uzatilib `new B(c)` yaratiladi.
6. Oxirida `A` ga `B` uzatilib `new A(b)` yaratiladi.

Modullar orasidagi bog'liqlikda ham `Module.distance` hisoblanadi. Bu masofa global modullar yoki bir nechta moduldan kelayotgan providerlarning ustuvorligini va lifecycle hooklar (`onModuleInit` / `onModuleDestroy`) qaysi tartibda chaqirilishini belgilaydi: avval ichki (chuqurroq) modullar init bo'ladi, keyin ularni import qilgan modullar.

### Production Pitfall: Async Factory Providerlar va Bootstrap Vaqti

Agar `useFactory` asinxron (`async`) bo'lsa (masalan, DB yoki vault'dan maxfiy kalit olib kelish):

```typescript
{
  provide: 'DB_CONFIG',
  useFactory: async (config: ConfigService) => {
    const secret = await fetchVaultSecret(config.get('VAULT_URL'));
    return { secret };
  },
  inject: [ConfigService],
}
```

`Injector` shu provider resolve bo'lguncha `await` qiladi. Unga bog'liq bo'lgan barcha servislar va butun ilova starti shu `Promise` tugashini kutadi. Agar tashqi tarmoq javob bermasa, ilova umuman start olmaydi va Kubernetes `startupProbe` / `livenessProbe` dan yiqiladi. Shuning uchun `useFactory` ichiga timeout qo'yish yoki tarmoqqa bog'liq bo'lmagan ulanishlarni `onModuleInit` ga olish xavfsizroq.

---

## 3. Token Turlari: Class, String/Symbol, InjectionToken

NestJS DI container'ida har bir provider unikal token bilan ro'yxatdan o'tadi.

### 1. Class Token (Eng ko'p ishlatiladigan)

```typescript
@Injectable()
export class UsersRepository {}

// Modulda:
providers: [UsersRepository]
// Bu qisqartma aslida quyidagiga teng:
// { provide: UsersRepository, useClass: UsersRepository }
```

Bu yerda token ham `UsersRepository` klassi, implementatsiya ham `UsersRepository`.

### 2. String yoki Symbol Token

Interface, konfiguratsiya obyekti yoki oddiy qiymatlar uchun ishlatiladi:

```typescript
export const PAYMENT_GATEWAY = Symbol('PAYMENT_GATEWAY');

// Modulda:
providers: [
  {
    provide: PAYMENT_GATEWAY,
    useClass: StripeGateway,
  },
]

// Servisda:
@Injectable()
export class BillingService {
  constructor(
    @Inject(PAYMENT_GATEWAY) private readonly gateway: PaymentGateway,
  ) {}
}
```

String tokenlar (`'PAYMENT_GATEWAY'`) katta loyihalarda nom to'qnashuviga (collision) olib kelishi mumkin. `Symbol('PAYMENT_GATEWAY')` yoki maxsus token obyekti ishlatish xavfsizroq.

### 3. `InjectionToken` / `Abstract Class`

TypeScript'da `abstract class` runtime'da ham JS klass sifatida saqlanib qoladi. Shu sababli `@Inject()` yozmasdan ham polimorfizm qilish mumkin:

```typescript
export abstract class MailerPort {
  abstract send(to: string, body: string): Promise<void>;
}

@Injectable()
export class SesMailerAdapter extends MailerPort {
  async send(to: string, body: string) { /* AWS SES */ }
}

// Modulda:
providers: [
  {
    provide: MailerPort,
    useClass: SesMailerAdapter,
  },
]

// Servisda (@Inject kerak emas!):
@Injectable()
export class AuthService {
  constructor(private readonly mailer: MailerPort) {}
}
```

### Production Pitfall: `UnknownDependenciesException` sabablari

NestJS ishga tushayotganda eng ko'p uchraydigan xato:
`Nest can't resolve dependencies of the OrdersService (?). Please make sure that the argument ... at index [0] is available in the OrdersModule context.`

Buning 4 ta asosiy sababi bor:
1. Kerakli provider boshqa modulda, lekin o'sha modul `exports` qilmagan yoki joriy modul uni `imports` qilmagan.
2. Circular dependency tufayli `design:paramtypes` ichiga `undefined` tushib qolgan (`?` belgisi aynan shuni anglatadi).
3. Konstruktorda oddiy TypeScript `interface` ishlatilgan va `@Inject()` qo'yilmagan.
4. Modulning `providers` massiviga klassni qo'shish esdan chiqqan.

---

Keyingi bo'lim: [Bo'lim 3: Modules: Dynamic Modules, Global, ForwardRef va Circular Dependencies](03-modules.md)
