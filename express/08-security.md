# Bo'lim 8: Security Hardening — Helmet, CORS, CSRF, Rate Limiting

Express default holatda xavfsizlik headerlarini qo'ymaydi va `X-Powered-By: Express` headerini yuboradi. Production da ilovani himoyalash uchun bir nechta qatlamli himoya o'rnatish shart.

---

## 1. `helmet` headerlari (CSP, HSTS, X-Frame-Options)

`helmet` 15 ga yaqin HTTP xavfsizlik headerlarini sozlaydi va `X-Powered-By` ni olib tashlaydi.

Asosiy headerlar:
- `Content-Security-Policy` (CSP): Brauzerga qaysi manbalardan skript, rasm, stil yuklash mumkinligini aytadi (XSS ga qarshi asosiy qalqon).
- `Strict-Transport-Security` (HSTS): Brauzerni saytga faqat HTTPS orqali kirishga majburlaydi.
- `X-Frame-Options` (`SAMEORIGIN`) / `frame-ancestors`: Clickjacking (saytni `<iframe>` ichiga joylash) hujumidan himoya.
- `X-Content-Type-Options: nosniff`: Brauzer fayl turini o'zicha taxmin qilishini (MIME sniffing) taqiqlaydi.

```ts
import helmet from 'helmet';

app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        imgSrc: ["'self'", 'data:', 'https://cdn.example.com'],
      },
    },
    hsts: {
      maxAge: 31536000, // 1 yil
      includeSubDomains: true,
    },
  })
);
```

Agar ilova faqat JSON API bo'lsa (HTML qaytarmasa), CSP ni o'chirish yoki minimal qoldirish mumkin, lekin `nosniff`, `hsts`, `hidePoweredBy` albatta qolishi kerak.

---

## 2. CORS: Preflight (`OPTIONS`), Whitelist va `credentials: true`

CORS serverni emas, **brauzerdagi foydalanuvchini** himoya qiladi (Same-Origin Policy).

Oddiy bo'lmagan so'rovlar (`Content-Type: application/json`, `Authorization` header, `PUT`/`DELETE` metodlari) oldidan brauzer avtomatik `OPTIONS` (preflight) so'rov yuboradi.

### Eng xavfli xato: `origin: '*'` + `credentials: true`
CORS spetsifikatsiyasi `Access-Control-Allow-Origin: *` bilan birga `Access-Control-Allow-Credentials: true` (cookie/auth header yuborish) ni taqiqlaydi. Ba'zi dasturchilar buni aylanib o'tish uchun so'rovning `Origin` headerini olib, to'g'ridan-to'g'ri qaytarib yuborishadi (`origin: true`). Bu har qanday zararli saytga foydalanuvchi cookie si bilan so'rov yuborish imkonini beradi!

To'g'ri yechim: aniq **whitelist**:

```ts
import cors from 'cors';

const allowedOrigins = new Set([
  'https://app.example.com',
  'https://admin.example.com',
]);

app.use(
  cors({
    origin(origin, callback) {
      // Mobil ilova yoki curl kabi Origin siz so'rovlarga ruxsat (agar kerak bo'lsa)
      if (!origin || allowedOrigins.has(origin)) {
        callback(null, true);
        return;
      }
      callback(new Error('CORS policy: Origin not allowed'));
    },
    credentials: true,
    methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
    allowedHeaders: ['Content-Type', 'Authorization'],
    maxAge: 86400, // Preflight natijasini brauzer 24 soat keshlaydi
  })
);
```

---

## 3. Rate Limiting va `app.set('trust proxy', 1)`

Brute-force (parol tanlash) va DDoS hujumlaridan himoyalanish uchun `express-rate-limit` ishlatiladi.

Asosiy algoritmlar:
- **Fixed Window**: Har daqiqada max 100 so'rov (chegara daqiqa almashganda birdan 200 so'rov o'tib ketishi mumkin).
- **Sliding Window**: Oxirgi 60 soniyadagi so'rovlar hisoblanadi (tekisroq himoya).
- **Token Bucket**: Mijozda token chelagi bo'ladi, qisqa burst larga ruxsat berib, o'rtacha tezlikni cheklaydi.

### `trust proxy` muammosi (Juda muhim!)
Production da Express odatda Nginx, Cloudflare yoki AWS ALB ortida turadi. Agar `app.set('trust proxy', 1)` yoqilmasa, Express uchun barcha so'rovlar Nginx ning IP manzilidan (`127.0.0.1`) kelayotgandek ko'rinadi. Natijada rate limiter bitta foydalanuvchi limiti tugaganda **butun saytni hamma uchun bloklab qo'yadi**.

```ts
import rateLimit from 'express-rate-limit';

// 1 ta reverse proxy (masalan, Nginx) ortida bo'lsa:
app.set('trust proxy', 1);

const authLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 daqiqa
  limit: 10, // Har bir IP dan max 10 urinish
  standardHeaders: 'draft-7', // RateLimit-* headerlarini qaytaradi
  legacyHeaders: false,
  message: { error: 'Too many login attempts, try again later.' },
});

app.post('/api/auth/login', authLimiter, loginHandler);
```

**Eslatma:** `app.set('trust proxy', true)` qo'ymang! `true` bo'lsa, hujumchi `X-Forwarded-For: 1.2.3.4` headerini soxtalashtirib rate limiter ni chetlab o'ta oladi. Nechta ishonchli proxy qatlami bo'lsa, aniq sonini (`1` yoki `2`) yoki IP subnet ni ko'rsating.

Agar ilova bir nechta worker/serverda (cluster yoki Kubernetes) ishlasa, `express-rate-limit` ning default MemoryStore i ishlamaydi: umumiy Redis store (`rate-limit-redis`) ulash shart.

---

**Keyingi bo'lim:** [09-file-uploads.md](09-file-uploads.md) — File Upload, Streaming, Multer vs Busboy va S3 Presigned URL.
