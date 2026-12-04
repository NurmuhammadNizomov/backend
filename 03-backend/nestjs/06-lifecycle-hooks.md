# Bo'lim 6: Application Lifecycle Hooks va Graceful Shutdown

Production muhitida (Docker, Kubernetes, ECS) konteyner qayta ishga tushganda yoki yangi versiya deploy bo'lganda jarayon to'g'ridan-to'g'ri `kill -9` bilan o'ldirilmasligi kerak. Aks holda, o'rtada turgan HTTP so'rovlar uzilib qoladi, database transactionlar chala tugaydi va message broker ulanishlari osilib qoladi.

---

## 1. Application Lifecycle Hooklari

NestJS ilova ishga tushayotganda va to'xtayotganda 5 ta asosiy lifecycle hookni ketma-ket chaqiradi:

### Ishga tushish (Startup) bosqichi
1. **`onModuleInit()`**: Barcha bog'liqliklari resolve bo'lgan host modul ishga tushganda chaqiriladi. Database pool, Redis client yoki tashqi SDK larni ulash uchun qulay joy.
2. **`onApplicationBootstrap()`**: Barcha modullar to'liq init bo'lgandan keyin, lekin HTTP/Microservice listenerlari portni tinglashni boshlashidan oldin chaqiriladi. Cache warm-up yoki boshlang'ich joblarni ishga tushirish uchun ishlatiladi.

### To'xtash (Shutdown) bosqichi
3. **`onModuleDestroy()`**: `app.close()` chaqirilganda yoki OS signali (`SIGTERM`, `SIGINT`) kelganda birinchi bo'lib ishlaydi.
4. **`beforeApplicationShutdown(signal?: string)`**: `onModuleDestroy()` dan keyin, barcha aktiv ulanishlar (`app.close()` ichidagi HTTP serverni yopish) tugashini kutishdan oldin yoki yopilish jarayonida signal nomini (`SIGTERM`) olib ishlaydi.
5. **`onApplicationShutdown(signal?: string)`**: Barcha HTTP/Microservice ulanishlar yopilgandan keyin eng oxirida chaqiriladi. Database pool (`pool.end()`), Kafka producer (`disconnect()`) larni yopish uchun eng to'g'ri joy.

```typescript
import {
  Injectable,
  OnModuleInit,
  OnApplicationBootstrap,
  OnModuleDestroy,
  BeforeApplicationShutdown,
  OnApplicationShutdown,
} from '@nestjs/common';
import { Pool } from 'pg';

@Injectable()
export class DatabaseService
  implements
    OnModuleInit,
    OnApplicationBootstrap,
    OnModuleDestroy,
    BeforeApplicationShutdown,
    OnApplicationShutdown
{
  private pool: Pool;

  async onModuleInit() {
    this.pool = new Pool({ connectionString: process.env.DATABASE_URL });
    await this.pool.query('SELECT 1');
  }

  onApplicationBootstrap() {
    // Barcha modullar tayyor
  }

  onModuleDestroy() {
    // Yangi internal background tasklarni to'xtatish
  }

  beforeApplicationShutdown(signal?: string) {
    console.log(`Shutdown boshlandi, signal: ${signal}`);
  }

  async onApplicationShutdown(signal?: string) {
    // Barcha HTTP so'rovlar tugagandan keyin DB poolni yopish
    await this.pool.end();
    console.log(`DB pool yopildi (${signal})`);
  }
}
```

### Muhim eslatma: Scope cheklovi

Lifecycle hooklar faqat **`Scope.DEFAULT` (singleton)** bo'lgan providerlar va controllerlarda ishlaydi. `Scope.REQUEST` yoki `Scope.TRANSIENT` providerlar uchun NestJS bu hooklarni chaqirmaydi.

---

## 2. `app.enableShutdownHooks()` va Kubernetes `SIGTERM`

Default holatda NestJS OS dan keladigan `SIGTERM` yoki `SIGINT` signallarini tinglamaydi. Ya'ni `docker stop` yoki Kubernetes pod o'chirilganda `onModuleDestroy` va `onApplicationShutdown` **umuman ishlamaydi**.

Buni yoqish uchun `main.ts` da shartli ravishda `app.enableShutdownHooks()` chaqirilishi kerak:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // OS signallarini (SIGTERM, SIGINT) ushlashni yoqish
  app.enableShutdownHooks();

  await app.listen(3000);
}
bootstrap();
```

### Docker / Kubernetes bilan ishlashda 4 ta real pitfall

1. **`npm run start:prod` muammosi (`package.json`):**
   Agar `Dockerfile` da `CMD ["npm", "run", "start:prod"]` yozilgan bo'lsa, `npm` PID 1 bo'ladi va ko'pincha `SIGTERM` signalini ichidagi `node dist/main` jarayoniga to'g'ri uzatmaydi. Natijada ilova 30 soniya kutib `SIGKILL` bilan o'ldiriladi.
   **Yechim:** `Dockerfile` da to'g'ridan-to'g'ri `CMD ["node", "dist/main.js"]` ishlating.

2. **`readinessProbe` va `preStop` kechikishi:**
   Kubernetes podga `SIGTERM` yuborganda, bir vaqtning o'zida EndpointSlice / LoadBalancer dan podni olib tashlaydi. Lekin tarmoq qoidalari (kube-proxy / iptables) yangilanishi 1-3 soniya olishi mumkin. Agar NestJS `SIGTERM` kelishi bilan HTTP serverni darhol yopsa, shu 1-3 soniya ichida kelgan so'rovlar `502 Bad Gateway` oladi.
   **Yechim:** Health check endpointini (`@nestjs/terminus`) darhol `503` qaytaradigan holatga o'tkazish yoki Kubernetes `lifecycle.preStop` da `sleep 5` qo'yish.

3. **`onModuleInit` da uzoq operatsiyalar:**
   `onModuleInit` ichida 50,000 qator ma'lumotni keshga yuklash kabi og'ir async operatsiya qilsangiz, `app.listen()` ishlamay turadi. Kubernetes `startupProbe` vaqti tugab, podni qayta-qayta restart qilishi (CrashLoopBackOff) mumkin. Bunday ishlarni background'da yoki alohida worker jobda bajarish kerak.

4. **Ochiq `Keep-Alive` ulanishlar:**
   Node.js HTTP serverda `keepAliveTimeout` default 5 soniya. `app.close()` barcha aktiv socketlar yopilishini kutadi. Agar klient keep-alive ulanishni ochiq ushlab tursa, shutdown kechikishi mumkin. Node.js 18.2+ da `server.closeIdleConnections()` mavjud va NestJS v10+ buni hisobga oladi, lekin uzoq davom etadigan SSE yoki WebSocket ulanishlarini `beforeApplicationShutdown` da qo'lda yopish kerak.

---

Keyingi bo'lim: [Bo'lim 7: Validation, DTO, Serialization va Exception Filters](07-validation-filters.md)
