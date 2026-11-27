# Interview Savollari: Bo'lim 1-2 (Architecture & IoC Container)

### 1. `[Junior+]` `NestFactory.create` qaysi HTTP serverni ishlatadi va Fastify'ga o'tish nima beradi?
**Javob:** Default holatda `@nestjs/platform-express` (`ExpressAdapter`) ishlatiladi. Agar `new FastifyAdapter()` uzatilsa, server Fastify ustida ishlaydi. Fastify JSON schema serialization va pastroq memory/CPU overhead tufayli yuqori RPS beradi. Lekin Express ekotizimidagi hamma middleware'lar (ayniqsa `multer` ga tayanadigan fayl yuklash) Fastify'da to'g'ridan-to'g'ri ishlamaydi, Fastify pluginlarini (`@fastify/multipart`) ulash talab qilinadi.

### 2. `[Middle]` `HttpAdapterHost` nima uchun kerak va `@Res()` ishlatganda qanday xato bo'ladi?
**Javob:** `HttpAdapterHost` ilova Express yoki Fastify'da ekanidan qat'i nazar, umumiy `httpAdapter` (`reply`, `getRequestUrl`) API beradi. Bu ayniqsa global exception filterlarda muhim.
`@Res()` (masalan, `@Res() res: Response`) ishlatsangiz, NestJS shu endpoint uchun o'zining standart response handler'ini o'chiradi: `@HttpCode()`, `ClassSerializerInterceptor` va `return { ... }` ishlamay qoladi, javobni qo'lda `res.json()` qilish kerak bo'ladi. Agar faqat cookie yoki header qo'yish kerak bo'lsa, `@Res({ passthrough: true })` ishlatish shart.

### 3. `[Middle]` NestJS Dependency Injection runtime'da TypeScript tiplarini qayerdan biladi?
**Javob:** `tsconfig.json` dagi `experimentalDecorators: true` va `emitDecoratorMetadata: true` orqali. Kompilator har bir `@Injectable()` klass uchun `design:paramtypes` metadatasini `reflect-metadata` ga yozadi. NestJS `Injector` ishga tushganda `Reflect.getMetadata('design:paramtypes', TargetClass)` ni o'qib, konstruktor parametrlarini aniqlaydi.

### 4. `[Middle+]` Nega konstruktorda TypeScript `interface` ishlatsak `Nest can't resolve dependencies` xatosi chiqadi?
**Javob:** TypeScript interface'lari kompilyatsiya paytida o'chib ketadi (JavaScript'da mavjud emas). Natijada `design:paramtypes` massiviga `Object` tushib qoladi va DI container qaysi klassni berishni bilmaydi.
**Yechim:**
1. `@Inject('TOKEN')` yoki `@Inject(SYMBOL_TOKEN)` ishlatish.
2. Interface o'rniga `abstract class` ishlatish (chunki `abstract class` JS runtime'da saqlanib qoladi).

### 5. `[Senior]` `ModulesContainer`, `InstanceLoader` va `Injector` ilova startida qanday ishlaydi?
**Javob:**
1. `DependenciesScanner` `AppModule` dan boshlab `@Module()` larni rekursiv aylanib, barcha provider va controllerlarni `InstanceWrapper` ko'rinishida `ModulesContainer` ga yig'adi.
2. `InstanceLoader` har bir modul bo'ylab yurib, `Injector` ni chaqiradi.
3. `Injector` topological sort (rekursiv DFS) yordamida avval eng chuqur bog'liqliklarni yaratadi, `isResolved = true` qiladi va keyin yuqoridagi klass konstruktoriga uzatadi.
**Pitfall:** Agar `useFactory` async bo'lsa va tashqi tarmoqqa bog'lansa, o'sha `Promise` hal bo'lmaguncha butun ilova start olmaydi.

### 6. `[Middle]` `NestFactory.createApplicationContext` qachon ishlatiladi?
**Javob:** HTTP server ochmasdan faqat DI container, modullar va servislarni ishga tushirish uchun (CLI skriptlar, cron joblar, queue workerlar). Jarayon osilib qolmasligi uchun ish tugagach `await app.close()` chaqirish shart.
