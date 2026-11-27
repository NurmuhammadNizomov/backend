# Interview: Bo'lim 8 — Security Hardening

---

### 1. CORS da `origin: true` (yoki so'rovning `Origin` headerini aks ettirish) + `credentials: true` nima uchun xavfli? `[Senior]`

**Javob:**
CORS `origin: '*'` va `credentials: true` ni birga ishlatishga ruxsat bermaydi. Shuning uchun ba'zilar `req.headers.origin` ni olib `Access-Control-Allow-Origin` ga qaytarib qo'yishadi. Natijada **istalgan** zararli sayt foydalanuvchining brauzeridagi faol cookie lar bilan sizning API ga so'rov yubora oladi va javobni o'qiy oladi. Har doim qat'iy whitelist (`Set` yoki massiv) ishlatish shart.

---

### 2. Reverse proxy (Nginx) ortida `app.set('trust proxy', 1)` yoqilmasa nima bo'ladi? `[Middle]`

**Javob:**
Express `req.ip` sifatida to'g'ridan-to'g'ri TCP ulanish IP sini (`127.0.0.1`, ya'ni Nginx ning IP sini) oladi. Natijada `express-rate-limit` barcha foydalanuvchilarni bitta IP deb hisoblaydi va bir kishi limitdan oshsa, hamma foydalanuvchilar uchun sayt 429 qaytarib bloklanadi.

**Nima uchun `trust proxy: true` qo'ymaslik kerak?** `true` bo'lsa, Express har qanday `X-Forwarded-For` headeriga ishonadi va hujumchi soxta IP yozib rate limiter ni osongina aylanib o'tadi.

---

### 3. `helmet` ning asosiy vazifasi nima? U XSS dan to'liq himoya qiladimi? `[Junior+]`

**Javob:**
`helmet` HTTP xavfsizlik headerlarini (`CSP`, `HSTS`, `X-Content-Type-Options: nosniff`, `X-Frame-Options` va b.) sozlaydi va `X-Powered-By` ni yashiradi.

U XSS ga qarshi `Content-Security-Policy` orqali kuchli to'siq qo'yadi (tashqi yoki inline skriptlar ishlashini cheklaydi), lekin XSS dan **to'liq** himoya qilish uchun kiruvchi ma'lumotlarni validatsiya/sanitizatsiya qilish ham shart.

---

### 4. Bir nechta Docker konteynerda ishlayotgan Express ilovada `express-rate-limit` nima uchun noto'g'ri ishlashi mumkin? `[Middle+]`

**Javob:**
Default holatda `express-rate-limit` hisoblagichni jarayon xotirasida (`MemoryStore`) saqlaydi. Agar 4 ta replica bo'lsa, har bir replica alohida hisoblaydi va foydalanuvchi 4 barobar ko'p so'rov yubora oladi. Cluster/multi-instance muhitda umumiy Redis store (`rate-limit-redis`) ishlatish kerak.
