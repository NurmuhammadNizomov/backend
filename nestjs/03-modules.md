# Bo'lim 3: Modules: Dynamic Modules, Global, ForwardRef va Circular Dependencies

NestJS da modullar (`@Module()`) faqat fayllarni papkalarga ajratish uchun emas, balki DI container chegaralarini (encapsulation) belgilash uchun ishlatiladi.

---

## 1. Encapsulation (`exports`, `imports`) va `@Global()`

Har bir modul o'zining `providers` ro'yxatini tashqi dunyodan yopib turadi. Agar `UsersModule` ichida `UsersService` bo'lsa, boshqa modul (`OrdersModule`) uni to'g'ridan-to'g'ri inject qila olmaydi.

Buning uchun ikkita shart bajarilishi kerak:
1. `UsersModule` o'zining `exports: [UsersService]` massivida uni ochib berishi kerak.
2. `OrdersModule` o'zining `imports: [UsersModule]` massiviga uni qo'shishi kerak.

### `@Global()` va uning zararlari

```typescript
@Global()
@Module({
  providers: [PrismaService],
  exports: [PrismaService],
})
export class DatabaseModule {}
```

`@Global()` qo'yilgan modul `AppModule` da bir marta import qilinsa, uning `exports` qilingan providerlari hamma modullarda `imports` siz ko'rinadi.

**Qachon ishlatish mumkin:** `ConfigModule`, `DatabaseModule`, `LoggerModule` kabi haqiqatan ham ilovaning 90% qismida ishlatiladigan infratuzilma modullari uchun.

**Nega biznes modullarda zararli:**
- Modullar orasidagi bog'liqlik grafigi yashirinib qoladi. Qaysi modul nimaga bog'liqligini `@Module` dekoratoriga qarab bilib bo'lmaydi.
- Unit va integration testlarda bitta modulni alohida ko'tarish qiyinlashadi, chunki u yashirin ravishda global providerlarga bog'lanib qolgan bo'ladi.

---

## 2. Dynamic Modules: `forRoot`, `forRootAsync`, `forFeature`, `ConfigurableModuleBuilder`

Statik modullar konfiguratsiya qabul qila olmaydi. Masalan, `CacheModule` ga Redis URL berish yoki `JwtModule` ga `ConfigService` dan secret olish uchun Dynamic Module kerak bo'ladi.

NestJS da uchta konvensiya bor:
- `forRoot(options)`: butun ilova uchun bir marta (`AppModule` da) konfiguratsiya qilinadi.
- `forRootAsync(options)`: konfiguratsiya boshqa async servis (`ConfigService`) dan olinishi kerak bo'lganda.
- `forFeature(options)`: `forRoot` da ulangan resursning bir qismini (masalan, `TypeOrmModule.forFeature([Order])` yoki `BullModule.registerQueue()`) aniq bir modulga ochib berish uchun.

### `ConfigurableModuleBuilder` (Zamonaviy usul)

Oldin `forRoot` va `forRootAsync` ni qo'lda yozish uchun 50-60 qator boilerplate kod (`ASYNC_OPTIONS_TYPE`, `useFactory`, `useExisting`) kerak edi. NestJS v9+ da `ConfigurableModuleBuilder` bu ishni avtomatlashtiradi.

```typescript
// mail/mail.module-definition.ts
import { ConfigurableModuleBuilder } from '@nestjs/common';

export interface MailModuleOptions {
  apiKey: string;
  fromAddress: string;
}

export const { ConfigurableModuleClass, MODULE_OPTIONS_TOKEN } =
  new ConfigurableModuleBuilder<MailModuleOptions>()
    .setClassMethodName('forRoot') // default 'register', biz 'forRoot' qildik
    .setExtras(
      { isGlobal: false },
      (definition, extras) => ({
        ...definition,
        global: extras.isGlobal,
      }),
    )
    .build();
```

Endi `MailModule` va `MailService` juda ixcham bo'ladi:

```typescript
// mail/mail.module.ts
import { Module } from '@nestjs/common';
import { ConfigurableModuleClass } from './mail.module-definition';
import { MailService } from './mail.service';

@Module({
  providers: [MailService],
  exports: [MailService],
})
export class MailModule extends ConfigurableModuleClass {}
```

```typescript
// mail/mail.service.ts
import { Inject, Injectable } from '@nestjs/common';
import {
  MailModuleOptions,
  MODULE_OPTIONS_TOKEN,
} from './mail.module-definition';

@Injectable()
export class MailService {
  constructor(
    @Inject(MODULE_OPTIONS_TOKEN)
    private readonly options: MailModuleOptions,
  ) {}
}
```

`ConfigurableModuleBuilder` avtomatik ravishda `MailModule.forRoot(...)` va `MailModule.forRootAsync({ imports: [ConfigModule], inject: [ConfigService], useFactory: ... })` metodlarini TypeScript tiplari bilan yaratib beradi.

---

## 3. Circular Dependencies (`forwardRef()`)

`OrdersModule` `PaymentsModule` ni import qiladi, `PaymentsModule` esa `OrdersModule` ni import qiladi. Yoki `OrdersService` konstruktorida `PaymentsService` bor, `PaymentsService` da esa `OrdersService` bor.

Bu holatda TypeScript/Node.js modul yuklanayotganda fayllardan biri hali to'liq baholanmagan (`undefined`) bo'ladi. NestJS buni hal qilish uchun `forwardRef()` beradi:

```typescript
// orders.service.ts
@Injectable()
export class OrdersService {
  constructor(
    @Inject(forwardRef(() => PaymentsService))
    private readonly paymentsService: PaymentsService,
  ) {}
}

// orders.module.ts
@Module({
  imports: [forwardRef(() => PaymentsModule)],
  providers: [OrdersService],
  exports: [OrdersService],
})
export class OrdersModule {}
```

### Nega `forwardRef()` aslida arxitektura xatosi?

`forwardRef()` muammoni yashiradi, lekin hal qilmaydi:
1. Ikkita modul bir-biridan ajralmas bo'lib qoladi (tight coupling). Birini o'zgartirish ikkinchisini sindiradi.
2. `forwardRef()` ishlatilgan providerlar `Scope.REQUEST` bo'lsa yoki murakkab factory'larda NestJS runtime xato berishi mumkin.
3. Kodni o'qish va test qilish qiyinlashadi.

### To'g'ri yechimlar

1. **Umumiy qatlam ajratish (Shared / Mediator Service):**
   Agar `OrdersService` va `PaymentsService` umumiy mantiqqa muhtoj bo'lsa, uchinchi servis (`OrderPaymentCoordinator` yoki `SharedModule`) chiqariladi. Ikkalasi ham uchinchi servisga bog'lanadi, lekin bir-biriga emas.
2. **EventEmitter bilan ajratish:**
   `OrdersService` to'lovni to'g'ridan-to'g'ri chaqirish o'rniga `order.created` event chiqaradi. `PaymentsService` esa `@OnEvent('order.created')` orqali uni tinglaydi. `PaymentsService` buyurtmani yangilashi kerak bo'lsa, `payment.succeeded` event chiqaradi. Natijada `OrdersModule` va `PaymentsModule` bir-birini umuman tanimaydi.

---

Keyingi bo'lim: [Bo'lim 4: Custom Providers, Scopes (DEFAULT, REQUEST, TRANSIENT) va Injection Pitfalls](04-providers-scopes.md)
