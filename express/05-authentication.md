# Bo'lim 5: Authentication — JWT, Refresh Token Rotation, Sessions

Autentifikatsiya foydalanuvchining kimligini tasdiqlaydi ("Sen kimsan?"). Production tizimlarda ikki asosiy yondashuv bor: Session-based va Token-based (JWT).

---

## 1. Session-based (Cookie + Store) vs Stateless JWT

| Jihat | Session-based (Stateful) | Stateless JWT |
|---|---|---|
| Saqlash joyi | Serverda (Redis / PostgreSQL) + Cookie da `sessionId` | Faqat client da (imzolangan token) |
| Revocation (bekor qilish) | Darhol (store dan o'chirish kifoya) | Qiyin (muddati tugamaguncha ishlaydi) |
| Tarmoq hajmi | Cookie kichik (faqat ID) | JWT katta (header + payload + signature har so'rovda ketadi) |
| DB/Redis yuki | Har so'rovda store ga murojaat | Imzo tekshirish CPU da, DB ga murojaat yo'q |
| Mos holatlar | Web ilovalar, admin panellar, bank tizimlari | Mobil ilovalar, microservice lar, uchinchi tomon API lari |

**Amaliy haqiqat:** Toza "stateless" JWT ko'p loyihalarda yetarli bo'lmaydi, chunki foydalanuvchi parolini almashtirganda yoki akkaunt bloklanganda tokenni darhol bekor qilish kerak bo'ladi. Shuning uchun Access Token (qisqa umrli JWT, 5-15 daqiqa) + Refresh Token (uzoq umrli, DB/Redis da saqlanadigan) gibrid modeli ishlatiladi.

---

## 2. Refresh Token Rotation, Reuse Detection va Token Revocation

Agar Refresh Token uzoq vaqt (masalan 30 kun) yashasa va o'g'irlansa, hujumchi doimiy Access Token olishi mumkin. Buning oldini olish uchun **Refresh Token Rotation** ishlatiladi:

1. Mijoz `/auth/refresh` ga `refreshToken_1` ni yuboradi.
2. Server `refreshToken_1` ni tekshiradi, uni bazada **"ishlatilgan" (revoked/used)** deb belgilaydi.
3. Server yangi `accessToken_2` va yangi `refreshToken_2` yaratib qaytaradi (ikkalasi bitta `familyId` ga bog'lanadi).

### Reuse Detection (Qayta ishlatishni aniqlash)
Agar `refreshToken_1` allaqachon ishlatilgan bo'lsa va kimdir uni yana yuborsa, demak token o'g'irlangan (yoki hujumchi, yoki haqiqiy foydalanuvchi eski tokenni ishlatyapti). Bunday holda server o'sha `familyId` ga tegishli **barcha** refresh tokenlarni darhol bekor qiladi va foydalanuvchini qaytadan login qilishga majbur qiladi.

```ts
import crypto from 'node:crypto';
import jwt from 'jsonwebtoken';

interface RefreshRecord {
  id: string;
  userId: string;
  familyId: string;
  tokenHash: string;
  isUsed: boolean;
  isRevoked: boolean;
  expiresAt: Date;
}

function hashToken(token: string): string {
  return crypto.createHash('sha256').update(token).digest('hex');
}

export async function rotateRefreshToken(rawToken: string, repo: RefreshRepo) {
  const tokenHash = hashToken(rawToken);
  const record = await repo.findByHash(tokenHash);

  if (!record) {
    throw new UnauthorizedError('Invalid refresh token');
  }

  // Reuse Detection: allaqachon ishlatilgan token qayta keldi!
  if (record.isUsed || record.isRevoked) {
    await repo.revokeFamily(record.familyId);
    throw new UnauthorizedError('Token reuse detected, session terminated');
  }

  if (record.expiresAt < new Date()) {
    throw new UnauthorizedError('Refresh token expired');
  }

  // Eski tokenni ishlatilgan deb belgilash
  await repo.markUsed(record.id);

  // Yangi juftlik yaratish
  const newRawRefresh = crypto.randomBytes(48).toString('base64url');
  await repo.create({
    userId: record.userId,
    familyId: record.familyId,
    tokenHash: hashToken(newRawRefresh),
    expiresAt: new Date(Date.now() + 30 * 24 * 3600 * 1000),
  });

  const accessToken = jwt.sign({ sub: record.userId }, process.env.JWT_SECRET!, {
    expiresIn: '15m',
    algorithm: 'HS256',
  });

  return { accessToken, refreshToken: newRawRefresh };
}
```

### Muhim qoida: Refresh tokenni bazada ochiq saqlamang
Xuddi parollar kabi, agar baza sizib chiqsa, hujumchi barcha faol refresh tokenlarni olmasligi uchun bazada `sha256` hash saqlanadi.

---

## 3. Cookie bayroqlari: `httpOnly`, `Secure`, `SameSite`

Web ilovalarda tokenni `localStorage` da saqlash XSS hujumiga ochiq (har qanday JS skript `localStorage.getItem` qila oladi). Tokenni cookie da saqlash xavfsizroq, agar quyidagi bayroqlar to'g'ri qo'yilsa:

```ts
res.cookie('refreshToken', refreshToken, {
  httpOnly: true,   // JavaScript (document.cookie) orqali o'qib bo'lmaydi -> XSS himoyasi
  secure: process.env.NODE_ENV === 'production', // Faqat HTTPS orqali yuboriladi
  sameSite: 'lax',  // CSRF himoyasi: 'strict', 'lax' yoki 'none' (none bo'lsa secure: true shart)
  path: '/api/auth/refresh', // Cookie faqat kerakli endpoint ga yuboriladi
  maxAge: 30 * 24 * 60 * 60 * 1000,
});
```

- `sameSite: 'strict'`: Boshqa saytdan kelgan link bosilganda ham cookie yuborilmaydi.
- `sameSite: 'lax'`: Oddiy `GET` navigatsiyada yuboriladi, lekin tashqi saytdan `POST` form/fetch yuborilganda ketmaydi (ko'p hollarda optimal tanlov).
- `sameSite: 'none'`: Cross-domain API lar uchun, lekin `secure: true` majburiy.

---

## 4. Password Hashing: `argon2` vs `bcrypt`

Parollarni hech qachon `SHA-256` yoki `MD5` bilan hash qilmang. Ular GPU da soniyasiga milliardlab marta hisoblanadi. Parol uchun sekin va tuzli (salted) KDF (Key Derivation Function) kerak.

- **`bcrypt`**: Ko'p yillik standart, faqat CPU ga bog'liq, maksimal parol uzunligi 72 bayt (undan uzuni kesib tashlanadi!).
- **`argon2` (xususan `argon2id`)**: Password Hashing Competition g'olibi, OWASP tavsiyasi. CPU bilan birga xotirani ham band qiladi (memory-hard), bu esa GPU/ASIC hujumlarini juda qimmatlashtiradi.

```ts
import argon2 from 'argon2';

// Hash yaratish
const hash = await argon2.hash(plainPassword, {
  type: argon2.argon2id,
  memoryCost: 65536, // 64 MiB
  timeCost: 3,       // 3 iteratsiya
  parallelism: 1,
});

// Tekshirish
const isValid = await argon2.verify(hash, inputPassword);
```

### Production xatosi: JWT verification da `algorithms` ni ko'rsatmaslik
`jwt.verify(token, secret)` chaqirganda `{ algorithms: ['HS256'] }` ni aniq ko'rsating. Aks holda eski kutubxonalarda `alg: none` yoki `RS256` o'rniga public key bilan `HS256` imzolash (algorithm confusion) hujumi mumkin.

---

**Keyingi bo'lim:** [06-authorization.md](06-authorization.md) — RBAC, ABAC va IDOR himoyasi.
