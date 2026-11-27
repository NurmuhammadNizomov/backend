# Interview Savollari: Bo'lim 3-4 (Modules, Custom Providers & Scopes)

### 1. `[Junior+]` `@Global()` modulni hamma joyga qo'yish nega yomon amaliyot?
**Javob:** `@Global()` modul bog'liqlik grafini yashiradi. Modulning `imports` ro'yxatiga qarab uning aslida qaysi servislarga bog'liqligini bilib bo'lmaydi. Bu esa modulni alohida ajratib test qilishni (`Test.createTestingModule`) qiyinlashtiradi. `@Global()` faqat `ConfigModule`, `LoggerModule` yoki `DatabaseModule` kabi universal infratuzilma uchun ishlatilishi kerak.

### 2. `[Middle]` `ConfigurableModuleBuilder` nima muammoni hal qiladi?
**Javob:** Oldin `forRoot` va `forRootAsync` yozish uchun ko'p boilerplate kod (`ASYNC_OPTIONS_TYPE`, `useFactory`, `useExisting`) kerak edi. `ConfigurableModuleBuilder` bitta definition fayldan tayyor `ConfigurableModuleClass` va `MODULE_OPTIONS_TOKEN` generatsiya qilib, sinxron va asinxron konfiguratsiya metodlarini to'liq TypeScript tiplari bilan beradi.

### 3. `[Middle+]` `forwardRef()` nima va nega undan qochish kerak?
**Javob:** Ikkita modul yoki servis bir-birini o'zaro import qilganda (circular dependency), fayllardan biri hali baholanmagani uchun `design:paramtypes` ga `undefined` tushadi. `forwardRef(() => OtherService)` bu bog'liqlikni kechiktirib resolve qiladi. Lekin bu tight coupling belgisi, testlashni qiyinlashtiradi va `REQUEST` scope bilan muammo chiqaradi. To'g'ri yechim: umumiy mantiqni uchinchi mediator servisga chiqarish yoki `@nestjs/event-emitter` bilan ajratish.

### 4. `[Middle]` `useClass` va `useExisting` orasidagi farq nima?
**Javob:**
- `{ provide: 'TOKEN', useClass: MyService }`: DI container `MyService` dan alohida nusxa yaratib `'TOKEN'` ga bog'laydi. Agar `MyService` o'zi ham `providers` da bo'lsa, xotirada ikkita nusxa bo'ladi.
- `{ provide: 'TOKEN', useExisting: MyService }`: Yangi nusxa yaratmaydi, konteynerdagi mavjud `MyService` singleton nusxasiga alias (yo'llanma) beradi.

### 5. `[Senior]` Scope Bubbling nima va `Scope.REQUEST` qanday xavf tug'diradi?
**Javob:** Agar `TenantService` ga `Scope.REQUEST` berilsa, uni inject qilgan `OrdersRepository`, `OrdersService` va `OrdersController` ham avtomatik `Scope.REQUEST` ga aylanadi (yuqoriga bubbladi). Natijada har bir HTTP so'rovda butun zanjir noldan `new` qilinadi, RPS tushadi, GC yuklamasi ortadi. Bundan tashqari, `REQUEST` scope'dagi klasslarda `onModuleInit` va `@OnEvent()` listenerlari ishlamaydi.
**Yechim:** Servislarni `Scope.DEFAULT` (singleton) qoldirib, so'rov kontekstini (`tenantId`, `userId`, `requestId`) Node.js `AsyncLocalStorage` asosidagi `nestjs-cls` orqali uzatish.
