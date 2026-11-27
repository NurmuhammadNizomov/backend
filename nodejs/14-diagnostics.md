# Bo'lim 14: Profiling, Diagnostics va OpenTelemetry

Productiondagi sekinlashuv (high p99 latency) yoki CPU 100% ga chiqishi sababini taxmin qilish o'rniga, Node.js ning o'rnatilgan diagnostika vositalari bilan aniq o'lchash kerak.

---

## 1. CPU Profiling (`--cpu-prof`) va Flamegraphs

Agar serverda CPU yuklamasi oshib ketsa, qaysi funksiya eng ko'p protsessor vaqtini olayotganini bilish uchun CPU profil olinadi:

```bash
node --cpu-prof --cpu-prof-dir=./profiles dist/main.js
```

Jarayon to'xtaganda (yoki `node:inspector` orqali runtime paytida to'xtatilganda) `.cpuprofile` fayli yaratiladi. Uni Chrome DevTools -> **Performance** tabiga yuklab ko'rish mumkin.

Kattaroq tahlil uchun **Flamegraph** vositalari (`0x` yoki `clinic.js`) ishlatiladi:
- `npx clinic doctor -- node server.js`: Event Loop delay, CPU, memory va active handles ni birgalikda diagnostika qiladi.
- `npx clinic flame -- node server.js`: Qaysi funksiya stackida vaqt ko'p ketayotganini olovli grafik (Flamegraph) da ko'rsatadi. Keng gorizontal bloklar — bottleneck funksiyalar.

---

## 2. `perf_hooks` va Event Loop Utilization (ELU)

CPU % ko'rsatkichi har doim ham Node.js ilovasi qanchalik band ekanini to'g'ri ko'rsatmaydi (masalan, GC yoki OS jarayonlari tufayli). **Event Loop Utilization (ELU)** — Event Loopning vaqtning necha foizida haqiqatan ish bajarganini (idle kutishdan tashqari) o'lchaydigan eng aniq metrika.

```ts
import { performance, monitorEventLoopDelay } from 'node:perf_hooks';

// 1. Event Loop Utilization (0.0 dan 1.0 gacha)
const elu1 = performance.eventLoopUtilization();
// ... biroz vaqt o'tgach:
const elu2 = performance.eventLoopUtilization(elu1);
console.log('ELU:', (elu2.utilization * 100).toFixed(2) + '%');

// 2. Event Loop Delay (p99 kechikish)
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => {
  console.log(`EL Delay p99: ${(h.percentile(99) / 1e6).toFixed(2)} ms`);
  h.reset();
}, 10_000).unref();
```

Agar ELU > 0.75 (75%) yoki EL Delay p99 > 50ms bo'lsa, Event Loop haddan tashqari yuklangan va yangi so'rovlarga javob berish kechikmoqda.

---

## 3. `diagnostics_channel`

`node:diagnostics_channel` — kutubxonalar (masalan, `undici`, `pg`, `fastify`) ichidan nol-overhead bilan hodisalarni tinglash uchun yaratilgan pub/sub mexanizmi. Agar hech kim kanalga obuna bo'lmagan bo'lsa, `channel.hasSubscribers` `false` bo'ladi va hech qanday xarajat ketmaydi. OpenTelemetry kabi APM vositalari aynan shu kanal orqali ilova kodiga tegmasdan metrika va trace yig'adi.

---

## 4. Structured Logging (`pino`) va OpenTelemetry

Productionda `console.log('User logged in:', id)` ishlatilmaydi, chunki:
1. Oddiy matnni log tizimlarida (ELK, Loki, Datadog) filtrlash qiyin.
2. `console.log` ba'zan sinxron/sekin ishlaydi.

**Structured JSON Logging (`pino`)**:
`pino` JSON formatida log yozadi va iloji boricha tez ishlash uchun alohida worker thread (transport) da formatlashni bajaradi. `AsyncLocalStorage` dagi `requestId` ni har bir logga avtomatik qo'shish (mixin) standart amaliyotdir.

**OpenTelemetry (OTel)**:
Mikroservislarda bitta so'rov 5 ta servisdan o'tadi. OpenTelemetry har bir HTTP so'rovga `traceparent` headerini qo'shadi, DB va Redis chaqiruvlarini **Span** sifatida o'lchaydi va Jaeger/Tempo/Grafana ga yuboradi. Shunda qaysi servis yoki SQL so'rov so'rovni sekinlashtirganini aniq ko'rish mumkin.

---

**Keyingi bo'lim:** [Interview Savollari](interview/00-index.md) — Node.js bo'yicha Junior+ dan Senior darajagacha suhbat savollari.
