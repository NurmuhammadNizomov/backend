# Interview Savollari: Bo'lim 5-6 (Request & Application Lifecycle)

### 1. `[Junior+]` NestJS da bitta HTTP so'rov qaysi ketma-ketlikda qatlamlardan o'tadi?
**Javob:**
`Middleware` -> `Guards` -> `Interceptors (Before)` -> `Pipes` -> `Route Handler` -> `Interceptors (After)` -> `Exception Filters` (xato chiqsa).

### 2. `[Middle]` Middleware va Guard orasidagi asosiy farq nima? Autentifikatsiyani qayerga qo'ygan ma'qul?
**Javob:** Middleware Express/Fastify darajasida (`req, res, next`) ishlaydi va `ExecutionContext` ga ega emas, ya'ni qaysi Controller/Method chaqirilayotganini bilmaydi va `@Public()` yoki `@Roles()` metadatasini `Reflector` bilan o'qiy olmaydi. Guard esa `ExecutionContext` oladi va `Reflector` bilan ishlaydi. Shuning uchun JWT/RBAC tekshiruvini har doim **Guard** da qilish kerak. Middleware faqat raw body, correlation ID, CORS va logging uchun mos.

### 3. `[Middle+]` `app.useGlobalGuards(new MyGuard())` va `APP_GUARD` tokeni orasidagi farq nima?
**Javob:** `main.ts` da `app.useGlobalGuards(new MyGuard())` yozilsa, obyekt DI containerdan tashqarida yaratiladi va uning konstruktoriga boshqa servislar (`Reflector`, `ConfigService`) avtomatik inject bo'lmaydi. `AppModule` da `{ provide: APP_GUARD, useClass: MyGuard }` ishlatilsa, Guard to'liq DI container ichida bo'ladi va barcha bog'liqliklarni oladi (hamda E2E testlarda ham avtomatik ishlaydi).

### 4. `[Middle+]` Interceptor ichida `next.handle()` chaqirilmasa nima bo'ladi?
**Javob:** Route Handler umuman ishga tushmaydi. Bu kesh (cache) interceptorlarda foydali: agar keshda javob bo'lsa, `return of(cachedValue)` qaytariladi va controller metodi chaqirilmaydi. Chiqishda esa interceptorlar teskari tartibda (`Route -> Controller -> Global`) ishlaydi.

### 5. `[Senior]` Kubernetes'da pod o'chirilayotganda (`SIGTERM`) Graceful Shutdown qanday ta'minlanadi?
**Javob:**
1. `main.ts` da `app.enableShutdownHooks()` chaqirilishi shart, aks holda NestJS `SIGTERM` ni eshitmaydi.
2. `Dockerfile` da `npm run start:prod` emas, to'g'ridan-to'g'ri `CMD ["node", "dist/main.js"]` ishlatilishi kerak, chunki `npm` signalni ichki jarayonga uzatmasligi mumkin.
3. `onApplicationShutdown(signal)` ichida HTTP server yopilib bo'lgandan keyin DB pool (`pool.end()`) va Redis/Kafka ulanishlari yopiladi.
4. `Scope.REQUEST` providerlarda lifecycle hooklar ishlamaydi, shuning uchun ulanishlarni boshqaruvchi servislar `Scope.DEFAULT` bo'lishi kerak.
