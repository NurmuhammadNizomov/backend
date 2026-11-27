# Interview: Bo'lim 4 — Request Validation

---

### 1. Nima uchun global `express.json({ limit: '50mb' })` qo'yish xavfli? `[Middle]`

**Javob:**
`express.json()` kiruvchi JSON ni to'liq RAM ga yig'ib, keyin `JSON.parse()` qiladi. `JSON.parse()` sinxron va CPU-intensive operatsiya. Hujumchi bir nechta 50 MB lik chuqur ichma-ich JSON yuborsa, Event Loop qotadi va Node.js xotira yetishmasligidan (OOM) qulaydi.

**Yechim:** Global limitni kichik (`100kb`) qoldirib, faqat katta JSON kutadigan aniq route ga alohida `express.json({ limit: '5mb' })` qo'yish kerak.

---

### 2. Mass Assignment zaifligi nima va `Zod` bilan qanday oldi olinadi? `[Middle]`

**Javob:**
Mijoz profilni yangilash so'rovida ruxsat etilmagan maydonlarni ham yuboradi, masalan `{ "name": "Ali", "role": "admin", "balance": 10000 }`. Agar backend `req.body` ni to'g'ridan-to'g'ri DB update funksiyasiga uzatsa, foydalanuvchi o'z rolini yoki balansini o'zgartirib oladi.

`Zod` da `z.object({ name: z.string() })` sxemasi default holatda noma'lum maydonlarni olib tashlaydi (`strip`), `.strict()` qo'yilsa esa 400 xato qaytaradi.

---

### 3. Express 5 da validation middleware yozganda `req.query` bilan qanday muammo chiqadi? `[Middle+]`

**Javob:**
Express 4 da `req.query = await schema.parseAsync(req.query)` ishlardi. Express 5 da `req.query` read-only getter sifatida belgilangan, shuning uchun unga qayta qiymat berish `TypeError: Cannot set property query` xatosini chiqaradi.

**Yechim:** Validatsiyadan o'tgan va tipi o'zgartirilgan (`coerce`) query obyektini `res.locals.query` (yoki custom `req.validatedQuery`) ga saqlash kerak.

---

### 4. Webhook imzosini tekshirish uchun `req.body` dan `JSON.stringify(req.body)` qilish nima uchun noto'g'ri? `[Senior]`

**Javob:**
Webhook provider (Stripe, Payme va h.k.) HMAC imzoni tarmoqdan kelgan asl baytlar (raw body) asosida hisoblaydi. `express.json()` parse qilib, keyin `JSON.stringify()` qilinganda bo'sh joylar, qator tashlashlar yoki kalitlar tartibi o'zgarishi mumkin va imzo mos kelmay qoladi.

**Yechim:** `express.json({ verify: (req, _res, buf) => { req.rawBody = buf; } })` orqali asl `Buffer` ni saqlab qolish kerak.
