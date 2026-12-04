# Bo'lim 3: Process, Globals va Environment

Node.js jarayoni (OS process) haqidagi ma'lumotlar, muhit o'zgaruvchilari, operatsion tizim signallari va request davomida kontekst uzatish mexanizmlari `process` hamda `node:async_hooks` orqali boshqariladi.

---

## 1. `process` obyekti, `argv`, `env`, `cwd()` va `exit()`

`process` — global obyekt bo'lib, `EventEmitter` dan meros oladi va joriy Node.js jarayoni bilan ishlash interfeysini beradi.

- **`process.argv`**: CLI argumentlar massivi. `argv[0]` — Node executable yo'li, `argv[1]` — ishga tushirilgan skript yo'li, `argv[2..]` — foydalanuvchi bergan argumentlar.
- **`process.env`**: Muhit o'zgaruvchilari (barcha qiymatlar `string` ko'rinishida saqlanadi, `PORT=3000` ham `"3000"` bo'ladi). Node 20.6+ dan boshlab `--env-file=.env` bayrog'i orqali tashqi kutubxonasiz `.env` faylni yuklash mumkin.
- **`process.cwd()`**: Jarayon ishga tushirilgan joriy ishchi papka (Current Working Directory). Bu `__dirname` (skript joylashgan papka) dan farq qiladi.
- **`process.exit(code)`**: Jarayonni darhol to'xtatadi. `0` — muvaffaqiyatli tugash, `1` (yoki `0` dan farqli son) — xatolik bilan tugash.

### Production xatosi: `process.exit()` ni to'g'ridan-to'g'ri chaqirish
`process.exit(1)` Event Loop da kutib turgan yozish amallarini (`stdout`, fayl loglari, DB so'rovlar) tugatmasdan jarayonni uzib qo'yadi. Buning o'rniga `process.exitCode = 1` o'rnatib, ochiq resurslarni (`server.close()`, `db.end()`) yopish kerak — shunda Event Loop bo'shagach jarayon o'zi to'xtaydi.

---

## 2. POSIX Signallari (`SIGINT`, `SIGTERM`, `SIGKILL`, `SIGHUP`)

Containerlar (Docker, Kubernetes) yoki process managerlar (PM2, systemd) ilovani boshqarish uchun POSIX signallarini yuboradi:

| Signal | Qachon yuboriladi | Tutib olish (`process.on`) mumkinmi? |
|---|---|---|
| `SIGINT` | Terminalda `Ctrl+C` bosilganda | Ha |
| `SIGTERM` | Docker/K8s podni to'xtatganda (Graceful shutdown) | Ha |
| `SIGHUP` | Terminal yopilganda yoki config reload uchun | Ha |
| `SIGKILL` | Majburiy o'ldirish (`kill -9`, timeout tugaganda) | **Yo'q** (OS darhol to'xtatadi) |

```ts
process.on('SIGTERM', () => {
  console.log('SIGTERM qabul qilindi, server yopilmoqda...');
  // Yangi ulanishlarni to'xtatish va faollarini tugatish
});
```

---

## 3. `stdin`, `stdout`, `stderr` — Standart Oqimlar

Linux/POSIX da har bir jarayonda 3 ta standart file descriptor mavjud:
- `process.stdin` (fd `0`): `Readable` stream (kiruvchi ma'lumot).
- `process.stdout` (fd `1`): `Writable` stream (`console.log` shu yerga yozadi).
- `process.stderr` (fd `2`): `Writable` stream (`console.error` shu yerga yozadi).

Muhim ichki detal: `process.stdout` terminalga ulanganda (TTY) **sinxron** (yoki qatorma-qator) ishlashi mumkin, lekin faylga yoki boshqa jarayonga pipe qilinganda (`node app.js > app.log`) **asinxron** va buferlangan bo'ladi. Shuning uchun `process.exit()` darhol chaqirilsa, oxirgi `console.log` lar faylga yozilmay qolishi mumkin.

---

## 4. `AsyncLocalStorage`: Request Context uzatish

Backend ilovalarda `requestId`, `userId` yoki `traceId` ni loglarga qo'shish uchun har bir funksiya va servis metodiga `ctx` parametrini qo'lda uzatib chiqish noqulay. `node:async_hooks` modulidagi `AsyncLocalStorage` (ALS) asinxron zanjir (`Promise`, `setTimeout`, callback) bo'ylab kontekstni avtomatik saqlab boradi.

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
import http from 'node:http';
import crypto from 'node:crypto';

interface RequestContext {
  requestId: string;
}

export const als = new AsyncLocalStorage<RequestContext>();

function log(message: string) {
  const store = als.getStore();
  console.log(`[${store?.requestId ?? 'system'}] ${message}`);
}

async function fetchUserFromDb() {
  await new Promise((r) => setTimeout(r, 20));
  log('Foydalanuvchi bazadan olindi'); // requestId ni avtomatik ko'radi
}

http.createServer((req, res) => {
  const requestId = req.headers['x-request-id']?.toString() ?? crypto.randomUUID();
  als.run({ requestId }, async () => {
    log('So\'rov boshlandi');
    await fetchUserFromDb();
    res.end('OK');
  });
}).listen(3000);
```

### Ehtiyot bo'lish kerak bo'lgan joylar
- `als.run()` callback ichidagi barcha asinxron amallar kontekstni ko'radi.
- Agar eski callback-asosli kutubxonalar ichki custom queue ishlatsa (masalan, `pg` yoki `redis` ba'zi eski versiyalarida pool navbati), kontekst uzilib qolishi mumkin. Bunday holatda `AsyncResource.bind()` ishlatiladi.
- `AsyncLocalStorage` Node 16+ da V8 `AsyncContextFrame` orqali juda tez ishlaydi (oldingi `async_hooks` API ga qaraganda overhead minimal).

---

## 5. Node.js Exit Codes (Chiqish Kodlari)

Jarayon to'xtaganda operatsion tizim va Kubernetes/Docker sababni `exit code` orqali aniqlaydi:

| Kod | Ma'nosi | Izoh |
|---|---|---|
| `0` | Muvaffaqiyatli tugash | Xatosiz chiqish |
| `1` | Uncaught Fatal Exception | Ushlanmagan istisno (`uncaughtException`) |
| `2` | Unused | Bash tomonidan shell buyruq xatosi uchun band |
| `3` | Internal JS Parse Error | Node.js ichki skriptini o'qishda sintaktik xato |
| `4` | Internal JS Evaluation Failure | Bootstrap bosqichida ichki funksiya qiymat qaytarmagan |
| `5` | Fatal Error | V8 dvigatelida tiklanmas xato (masalan, Heap OOM) |
| `7` | Internal Exception Handler Failure | `uncaughtException` handlerining o'zida xato chiqqan |
| `9` | Invalid Argument | Noto'g'ri CLI flag (`node --invalid-flag`) |
| `128 + N` | Signal Exits | `SIGTERM` (`128 + 15 = 143`), `SIGKILL` (`128 + 9 = 137`, OOMKilled) |

---

**Keyingi bo'lim:** [04-event-loop.md](04-event-loop.md) — Event Loop fazalari, `nextTick` vs `Promise` va starvation muammosi.
