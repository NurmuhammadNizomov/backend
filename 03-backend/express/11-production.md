# Bo'lim 11: Performance, Compression, Caching va Graceful Shutdown

Ilova funksional jihatdan tayyor bo'lgach, production da uning tezligi, resurs sarfi va zero-downtime deploy jarayonida barqaror ishlashi muhim.

---

## 1. `compression` (gzip/brotli) — Express'da yoki Nginx'da?

`compression` middleware javobni (`res.send`, `res.json`) siqib yuboradi va tarmoq trafigini 60-80% kamaytiradi.

**Qayerda siqish kerak?**
- **Nginx / Cloudflare / CDN bor bo'lsa**: Siqishni Express da **o'chiring** va Nginx/CDN ga bering. Nginx C tilida yozilgan, `brotli` va `gzip` ni Event Loop ni band qilmasdan ancha tez bajaradi.
- **Express to'g'ridan-to'g'ri tashqariga ochiq bo'lsa**: `compression()` ishlating, lekin kichik javoblar (1 KB dan kichik) uchun siqish foydasiz (`threshold: 1024`).

```ts
import compression from 'compression';

app.use(
  compression({
    threshold: 1024, // 1 KB dan kichik javoblarni siqmaydi
    filter: (req, res) => {
      if (req.headers['x-no-compression']) return false;
      return compression.filter(req, res);
    },
  })
);
```

**Muhim eslatma (SSE / Streaming):** Server-Sent Events (SSE) ishlatganda `compression` javobni buferlab, eventlarni real vaqtda yubormay qo'yishi mumkin. SSE endpointlarida siqishni o'chirish kerak.

---

## 2. `ETag` va `Cache-Control` headerlari

Express default holatda `GET` va `HEAD` javoblariga **Weak ETag** (`W/"..."`) qo'shadi (`app.enable('etag')`).

Agar mijoz keyingi safar `If-None-Match` headeri bilan o'sha `ETag` ni yuborsa va ma'lumot o'zgarmagan bo'lsa, Express tarmoqdan JSON yubormasdan `304 Not Modified` qaytaradi. Lekin **e'tibor bering**: Express `ETag` ni hisoblash uchun baribir JSON ni tayyorlaydi va hash qiladi (CPU va DB yuki saqlanib qoladi, faqat tarmoq trafiki tejaladi).

Haqiqiy keshlash uchun `Cache-Control` ishlatiladi:

```ts
// O'zgarmaydigan statik fayllar (masalan, hashlangan JS/CSS)
app.use(
  '/assets',
  express.static('public/assets', {
    maxAge: '1y',
    immutable: true,
  })
);

// Shaxsiy/dinamik API ma'lumotlari hech qachon CDN da keshlanmasligi kerak
app.get('/api/me', requireAuth, (req, res) => {
  res.set('Cache-Control', 'private, no-store');
  res.json(req.user);
});

// Umumiy katalog (CDN 60 soniya keshlashi mumkin)
app.get('/api/categories', async (_req, res) => {
  const categories = await categoryService.list();
  res.set('Cache-Control', 'public, max-age=60, s-maxage=300');
  res.json(categories);
});
```

---

## 3. Graceful Shutdown va `/health` (Liveness vs Readiness)

Deploy paytida Kubernetes yoki Docker konteynerga `SIGTERM` signalini yuboradi. Agar jarayon darhol to'xtasa, o'sha soniyada bajarilayotgan to'lov yoki DB tranzaksiyasi yarmida uzilib qoladi.

### Graceful Shutdown tartibi:
1. `SIGTERM` yoki `SIGINT` signalini ushlash.
2. Readiness flagni `false` qilish (yangi trafik kelmasligi uchun).
3. `server.close()` chaqirish: yangi ulanishlarni rad etadi, lekin faol so'rovlar tugashini kutadi.
4. Faol so'rovlar tugagach, DB pool va boshqa resurslarni yopish (`await pool.end()`).
5. Agar belgilangan vaqtda (masalan 10 soniya) tugamasa, `process.exit(1)` bilan majburan chiqish (`.unref()` timer bilan).

```ts
let isShuttingDown = false;

// Liveness: jarayon tirikmi? (Event Loop qotib qolmaganmi?)
app.get('/health/live', (_req, res) => {
  res.status(200).json({ status: 'ok' });
});

// Readiness: ilova trafik qabul qilishga tayyormi? (DB ulanganmi? Shutdown ketmayaptimi?)
app.get('/health/ready', async (_req, res) => {
  if (isShuttingDown) {
    res.status(503).json({ status: 'shutting_down' });
    return;
  }
  try {
    await dbPool.query('SELECT 1');
    res.status(200).json({ status: 'ready' });
  } catch {
    res.status(503).json({ status: 'db_unavailable' });
  }
});

const server = app.listen(3000);

function shutdown(signal: string) {
  console.log(`Received ${signal}, starting graceful shutdown...`);
  isShuttingDown = true;

  const forceExitTimer = setTimeout(() => {
    console.error('Forced shutdown after timeout');
    process.exit(1);
  }, 10_000);
  forceExitTimer.unref();

  server.close(async () => {
    await dbPool.end();
    console.log('HTTP server and DB pool closed');
    process.exit(0);
  });
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

### Production xatosi: Liveness probe da DB ni tekshirish
Agar `/health/live` ichida `SELECT 1` qilsangiz va DB 5 soniyaga uzilib qolsa, Kubernetes barcha podlarni "o'lgan" deb o'ylab qayta ishga tushiradi (restart loop). DB tekshiruvi faqat **Readiness** probe (`/health/ready`) da bo'lishi kerak: pod o'chirilmaydi, shunchaki unga trafik yuborish vaqtincha to'xtatiladi.

---

**Keyingi qadam:** [Interview Savollari](interview/00-index.md) bo'limiga o'ting.
