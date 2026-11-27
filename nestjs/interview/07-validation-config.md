# Interview Savollari: Bo'lim 7-8 (Validation, Filters & Observability)

### 1. `[Junior+]` `ValidationPipe` da `whitelist: true` va `forbidNonWhitelisted: true` nima qiladi?
**Javob:** `whitelist: true` DTO da validator decoratori (`@IsString()` va h.k.) bo'lmagan barcha ortiqcha maydonlarni request body dan o'chirib tashlaydi (Mass Assignment himoyasi). `forbidNonWhitelisted: true` esa bunday ortiqcha maydonlar kelganda so'rovni o'tkazib yubormasdan `400 Bad Request` qaytaradi.

### 2. `[Middle]` `class-validator` / `class-transformer` o'rniga `zod` (`nestjs-zod`) ishlatishning qanday afzalliklari bor?
**Javob:**
- `zod` reflection va dekorator metadata ishlatmagani uchun tezroq va kamroq CPU yeydi.
- `z.infer<typeof Schema>` orqali validation schema va TypeScript tipi bitta joyda bo'ladi, sinxronizatsiya xatosi bo'lmaydi.
- Zod schemalarni monorepo'da frontend bilan bemalol bo'lishish mumkin.

### 3. `[Middle]` Nega `ClassSerializerInterceptor` ishlatganda `@Exclude()` ba'zan ishlamay qoladi?
**Javob:** `ClassSerializerInterceptor` faqat DTO klassining haqiqiy instance'lari ustida ishlaydi. Agar controller ORM/SQL dan qaytgan oddiy plain JS obyektini to'g'ridan-to'g'ri qaytarsa (`return user`), `@Exclude()` ishlamaydi va `passwordHash` klientga ketib qoladi. Har doim `return new UserResponseDto(user)` qilib klass instance'ini qaytarish kerak.

### 4. `[Middle+]` `@Catch()` argumentisiz yozilgan Exception Filter va `@Catch(HttpException)` birga ishlatilsa tartib qanday bo'lishi kerak?
**Javob:** NestJS ro'yxatga olingan filterlarni oxiridan boshiga qarab tekshiradi. Shuning uchun eng umumiy (`@Catch()`) filter birinchi, xususiy (`@Catch(HttpException)`) filter undan keyin ro'yxatga olinishi kerak. Shunda `HttpException` xususiy filterga tushadi, qolgan noma'lum xatolar esa umumiy filterga boradi.

### 5. `[Senior]` Kubernetes Liveness (`/health/live`) va Readiness (`/health/ready`) tekshiruvlarida `@nestjs/terminus` qanday sozlanadi?
**Javob:** Liveness probe faqat jarayon va event loop tirikligini (`MemoryHealthIndicator`) tekshirishi kerak. Agar Liveness ichiga PostgreSQL tekshiruvi qo'yilsa, DB 5 soniyaga uzilganda Kubernetes barcha podlarni qayta-qayta restart qilib yuboradi (cascading failure). DB, Redis va Disk tekshiruvlari faqat **Readiness** probe'da turishi kerak, shunda DB o'chsa pod restart bo'lmaydi, faqat unga trafik yuborilmay turadi.
