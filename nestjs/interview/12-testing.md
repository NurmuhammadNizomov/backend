# Interview Savollari: Bo'lim 12 (Testing NestJS)

### 1. `[Junior+]` Unit testda har doim `Test.createTestingModule()` ishlatish shartmi?
**Javob:** Yo'q. Agar bitta servisning biznes mantiqini tekshirayotgan bo'lsangiz, `new OrdersService(mockRepo)` qilib to'g'ridan-to'g'ri instanciation qilish ancha tez va sodda. `Test.createTestingModule()` faqat DI bog'liqliklari, custom providerlar yoki modul integratsiyasini tekshirish kerak bo'lganda foydali.

### 2. `[Middle]` E2E testda tashqi API (masalan, Stripe) yoki Auth Guard ni qanday almashtirasiz?
**Javob:** `Test.createTestingModule({ imports: [AppModule] })` dan keyin `.overrideProvider(StripeClient).useValue(mockStripe)` va `.overrideGuard(JwtAuthGuard).useValue(mockGuard)` metodlari bilan. Shunda qolgan barcha qatlamlar (Controller, Pipe, Service, Repository, DB) real holatda test qilinadi.

### 3. `[Middle+]` Nega E2E testda `ValidationPipe` yoki `GlobalExceptionFilter` ishlamay qolishi mumkin?
**Javob:** Chunki `Test.createTestingModule()` `main.ts` ni ishga tushirmaydi. Agar `app.useGlobalPipes()` faqat `main.ts` da yozilgan bo'lsa, E2E testdagi `moduleFixture.createNestApplication()` da u bo'lmaydi. Yechim: global pipe/filterlarni `AppModule` da `APP_PIPE` / `APP_FILTER` tokeni bilan ulash yoki umumiy `configureApp(app)` funksiyasini ham `main.ts` da, ham E2E testda chaqirish.

### 4. `[Senior]` E2E testlarda SQLite in-memory o'rniga nega Testcontainers ishlatgan ma'qul?
**Javob:** SQLite PostgreSQL'ning `JSONB`, `ARRAY`, `RETURNING`, `FOR UPDATE`, partial index va constraint xatti-harakatlarini to'liq takrorlamaydi. Mock yoki SQLite'da o'tgan test production PostgreSQL da yiqilishi mumkin. `@testcontainers/postgresql` haqiqiy Postgres konteynerini ko'tarib, real migratsiyalar va SQL so'rovlarni tekshiradi. Test oxirida Jest osilib qolmasligi uchun `afterAll` da `await app.close()` va `await container.stop()` chaqirish shart.
