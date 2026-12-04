# Bo'lim 7: Pino Logging va OpenTelemetry

High-throughput tizimlarda `console.log()` ishlatish event loop'ni bloklaydi, chunki `console.log` TTY yoki faylga sinxron/yarim-sinxron yozadi va JSON formatlash uchun vaqt sarflaydi. Fastify sukut bo'yicha **Pino** logger'i bilan birga keladi.

---

## Pino ichki mexanizmi: Worker Transport va Redaction

Pino'ning tezligi ikki narsaga asoslangan:
1. **Minimal serialization:** Pino xabarlarni imkon qadar tez JSON string'ga aylantiradi (`fast-safe-stringify` o'rniga maxsus serializerlar).
2. **Worker Thread Transport:** Pino v7+ dan boshlab loglarni formatlash (`pino-pretty`), faylga yozish yoki Elastic/Loki ga jo'natish asosiy Node.js event loop'idan ajratilib, alohida `Worker` thread'ga ko'chirilgan. Asosiy thread faqat xom JSON'ni worker'ga uzatadi.

### Maxfiy maydonlarni yashirish (`redact`)

Production loglarida parollar, JWT tokenlar, karta raqamlari yoki `Authorization` header'lari hech qachon ochiq ko'rinmasligi kerak. Pino'ning `redact` opsiyasi buni compile-time'da tez path funksiya sifatida bajaradi:

```typescript
import Fastify from 'fastify'

const fastify = Fastify({
  logger: {
    level: process.env.LOG_LEVEL || 'info',
    redact: {
      paths: [
        'req.headers.authorization',
        'req.headers.cookie',
        'body.password',
        'body.cardNumber',
        '*.pinCode'
      ],
      censor: '[REDACTED]'
    }
  }
})
```

### Production Pitfall: `pino-pretty` ni Production'da yoqish

`pino-pretty` loglarni chiroyli rangli ko'rinishga keltiradi, lekin u CPU'ni ko'p yeydi va Kubernetes/Datadog/ELK log parserlari uchun yaroqsiz (chunki ular JSON kutadi). `pino-pretty` ni faqat `NODE_ENV === 'development'` da ishlating, production'da esa faqat toza JSON stdout'ga chiqsin.

---

## `req.id` (`genReqId`) va `AsyncLocalStorage`

Har bir so'rovga noyob `reqId` berish xatolarni trace qilishda juda muhim. Fastify sukut bo'yicha `req-1`, `req-2` kabi oddiy hisoblagich ishlatadi. Lekin mikroservislar yoki load balancer (Nginx/Cloudflare) ortida `X-Request-Id` header'ini saqlab qolish kerak bo'ladi.

```typescript
import { randomUUID } from 'node:crypto'

const fastify = Fastify({
  logger: true,
  requestIdHeader: 'x-request-id',
  genReqId(req) {
    // Agar Nginx/Gateway x-request-id yuborgan bo'lsa shuni olamiz, aks holda UUID
    const headerId = req.headers['x-request-id']
    if (typeof headerId === 'string' && headerId.length > 0) {
      return headerId
    }
    return randomUUID()
  }
})
```

### `AsyncLocalStorage` bilan har qanday qatlamda `req.log` ga chiqish

Clean Architecture'da biznes logika (`Domain` yoki `Service` qatlami) `FastifyRequest` obyektini bilmasligi kerak. Lekin servis ichida log yozganda `reqId` va `userId` logga tushishi shart. Har bir funksiyaga `logger` parametrini uzatib yurish (`prop drilling`) o'rniga Node.js'ning `AsyncLocalStorage` mexanizmidan foydalanamiz:

```typescript
import { AsyncLocalStorage } from 'node:async_hooks'
import { FastifyBaseLogger } from 'fastify'

export const requestContext = new AsyncLocalStorage<{
  reqId: string
  log: FastifyBaseLogger
}>()

// Hook orqali kontekstni bog'lash
fastify.addHook('onRequest', (request, reply, done) => {
  requestContext.run({ reqId: request.id, log: request.log }, done)
})

// Servis qatlamida (Fastify'dan mustaqil faylda) ishlatish:
export function processPayment(orderId: string) {
  const ctx = requestContext.getStore()
  ctx?.log.info({ orderId }, 'Payment processing started')
}
```

E'tibor bering: `requestContext.run(..., done)` callback hook bilan ishlatilgan, chunki `AsyncLocalStorage.run()` callback ichidagi butun asinxron zanjirni qamrab oladi. Agar `async` hook ishlatsangiz, `enterWith()` ishlatishga to'g'ri keladi, lekin `run(..., done)` xavfsizroq va kontekst sizib chiqishini (leak) oldini oladi.

---

## OpenTelemetry Auto-Instrumentation

Mikroservislarda bitta so'rov bir nechta servisdan o'tganda Pino loglarining o'zi yetarli bo'lmaydi. Distributed tracing uchun **OpenTelemetry** ishlatiladi.

`@opentelemetry/instrumentation-fastify` plagini Fastify'ning `onRequest`, hook'lar va `handler` bajarilishini avtomatik ravishda **Span** sifatida o'lchaydi.

### Muhim qoida: Instrumentation tartibi

OpenTelemetry SDK ilovadagi `fastify`, `pg`, `http` kabi kutubxonalar `import` qilinishidan **oldin** ishga tushishi shart (odatda `node --import ./tracing.mjs dist/server.js` orqali). Aks holda OpenTelemetry modullarni patch qila olmaydi.

```typescript
// tracing.ts (alohida fayl, serverdan oldin yuklanadi)
import { NodeSDK } from '@opentelemetry/sdk-node'
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node'
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http'

const sdk = new NodeSDK({
  serviceName: 'taxi-orders-api',
  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT
  }),
  instrumentations: [getNodeAutoInstrumentations()]
})

sdk.start()
```

Shuningdek, `@opentelemetry/instrumentation-pino` ulansa, Pino har bir log qatoriga avtomatik `trace_id` va `span_id` ni qo'shib yuboradi. Natijada Grafana/Datadog'da logdan to'g'ridan-to'g'ri trace'ga o'tish mumkin bo'ladi.

---

**Keyingi bo'lim:** [Bo'lim 8: Auth, Rate Limiting va Security](08-security.md)
