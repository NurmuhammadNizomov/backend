# Bo'lim 8: Configuration, Logging (Pino) va Health Checks (Terminus)

Production'da ilova ishlashi uchun uchta asosiy tayanch kerak: noto'g'ri env bilan ilovani yoqmaslik (fail-fast config), so'rovlarni kuzatish (structured logging) va orchestrator (Kubernetes) ilova tirikligini tekshirishi (health checks).

---

## 1. `@nestjs/config` + `zod` bilan Startup Validation (Fail-Fast)

`process.env.JWT_SECRET` ni ilova o'rtasida o'qib, keyin `undefined` ekanini bilish xavfli. Ilova start olayotgan paytdayoq barcha muhit o'zgaruvchilari (environment variables) tekshirilishi va agar bittasi yetishmasa, jarayon darhol xato bilan to'xtashi kerak.

```typescript
// config/env.schema.ts
import { z } from 'zod';

export const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'production', 'test']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
});

export type Env = z.infer<typeof envSchema>;

export function validateEnv(config: Record<string, unknown>): Env {
  const parsed = envSchema.safeParse(config);
  if (!parsed.success) {
    console.error('Invalid environment variables:', parsed.error.flatten().fieldErrors);
    process.exit(1);
  }
  return parsed.data;
}
```

`AppModule` ichida ulash:

```typescript
@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      validate: validateEnv,
      cache: true, // process.env ga har safar murojaat qilmaslik uchun
    }),
  ],
})
export class AppModule {}
```

Servislarda `configService.getOrThrow<string>('JWT_SECRET')` ishlatilsa, agar kalit topilmasa TypeScript ham, runtime ham kafolat beradi.

---

## 2. `nestjs-pino` va Correlation ID (`x-request-id`)

NestJS'ning o'rnatilgan `Logger` klassi oddiy matn (plain text) chiqaradi va sinxron `console.log` ga tayanadi. Yuqori yuklamada bu event loop'ni sekinlashtiradi va ELK, Datadog, Grafana Loki kabi tizimlarda qidirishni qiyinlashtiradi.

`nestjs-pino` (Pino logger ustida) JSON formatida asinxron log yozadi va har bir HTTP so'rovga avtomatik `req.id` (Correlation ID) biriktiradi.

```typescript
// app.module.ts
import { randomUUID } from 'node:crypto';
import { LoggerModule } from 'nestjs-pino';

@Module({
  imports: [
    LoggerModule.forRoot({
      pinoHttp: {
        level: process.env.NODE_ENV === 'production' ? 'info' : 'debug',
        genReqId: (req) =>
          (req.headers['x-request-id'] as string) ?? randomUUID(),
        redact: ['req.headers.authorization', 'req.body.password'], // Maxfiy maydonlarni yashirish
        transport:
          process.env.NODE_ENV !== 'production'
            ? { target: 'pino-pretty', options: { singleLine: true } }
            : undefined,
      },
    }),
  ],
})
export class AppModule {}
```

`main.ts` da NestJS ichki loggerini ham Pino'ga almashtiramiz:

```typescript
const app = await NestFactory.create(AppModule, { bufferLogs: true });
app.useLogger(app.get(Logger));
```

`bufferLogs: true` muhim: Pino tayyor bo'lguncha bootstrap loglarini buferda ushlab turadi, keyin hammasini JSON formatda chiqaradi.

### Production Pitfall: `redact` ni unutish

`pinoHttp` default holatda request headerlarini logga yozadi. Agar `redact: ['req.headers.authorization', 'req.headers.cookie']` qo'yilmasa, foydalanuvchilarning JWT tokenlari va sessiya cookie'lari log tizimiga ochiq matn sifatida tushib qoladi.

---

## 3. `@nestjs/terminus` bilan Health Checks

Kubernetes'da ikki xil tekshiruv bor:
- **Liveness (`/health/live`)**: Ilova jarayoni tirikmi, event loop qotib qolmadimi? (Odatda tashqi DB ni tekshirmaydi, aks holda DB 5 soniya o'chsa Kubernetes hamma podlarni restart qilib yuboradi).
- **Readiness (`/health/ready`)**: Ilova trafik qabul qilishga tayyormi? (DB, Redis, Disk, Memory ni tekshiradi).

```typescript
// health/health.controller.ts
import { Controller, Get } from '@nestjs/common';
import {
  HealthCheckService,
  HealthCheck,
  MemoryHealthIndicator,
  DiskHealthIndicator,
  HealthIndicatorService,
} from '@nestjs/terminus';
import { Pool } from 'pg';

@Controller('health')
export class HealthController {
  constructor(
    private readonly health: HealthCheckService,
    private readonly memory: MemoryHealthIndicator,
    private readonly disk: DiskHealthIndicator,
    private readonly indicator: HealthIndicatorService,
    private readonly pgPool: Pool,
  ) {}

  @Get('live')
  @HealthCheck()
  checkLive() {
    return this.health.check([
      // Heap 512MB dan oshib ketmasligini tekshirish
      () => this.memory.checkHeap('memory_heap', 512 * 1024 * 1024),
    ]);
  }

  @Get('ready')
  @HealthCheck()
  checkReady() {
    return this.health.check([
      async () => {
        const check = this.indicator.check('postgres');
        try {
          await this.pgPool.query('SELECT 1');
          return check.up();
        } catch (err) {
          return check.down({ message: (err as Error).message });
        }
      },
      () =>
        this.disk.checkStorage('storage', {
          path: '/',
          thresholdPercent: 0.9,
        }),
    ]);
  }
}
```

Agar tekshiruvlardan biri yiqilsa, `@HealthCheck()` avtomatik `503 Service Unavailable` statusi bilan batafsil JSON qaytaradi.

---

Keyingi bo'lim: [Bo'lim 9: Clean Architecture, DDD va CQRS (@nestjs/cqrs)](09-ddd-cqrs.md)
