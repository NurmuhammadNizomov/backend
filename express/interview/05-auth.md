# Interview: Bo'lim 5-6 — Authentication & Authorization

---

### 1. Refresh Token Rotation va Reuse Detection nima uchun kerak? `[Senior]`

**Javob:**
Agar bitta Refresh Token 30 kun davomida qayta-qayta ishlatilaversa va u o'g'irlansa, hujumchi 30 kun davomida yangi Access Token olaveradi.

**Rotation:** Har safar `/auth/refresh` chaqirilganda eski refresh token bazada "ishlatilgan" deb belgilanadi va o'rniga yangisi beriladi (barcha tokenlar bitta `familyId` ga bog'lanadi).

**Reuse Detection:** Agar allaqachon ishlatilgan refresh token yana kelib tushsa, bu token o'g'irlanganini bildiradi (haqiqiy foydalanuvchi yoki hujumchi eski tokenni ishlatgan). Server darhol o'sha `familyId` dagi barcha tokenlarni bekor qiladi (`revokeFamily`), natijada ikkala tomon ham sessiyadan chiqariladi.

---

### 2. Cookie da `httpOnly`, `Secure` va `SameSite` bayroqlari nimadan himoya qiladi? `[Middle]`

**Javob:**
- `httpOnly: true`: `document.cookie` orqali JS skriptlar cookie ni o'qiy olmaydi (XSS orqali token o'g'irlanishidan himoya).
- `Secure: true`: Cookie faqat shifrlangan HTTPS ulanishda yuboriladi (MITM orqali ochiq tarmoqda o'qilishidan himoya).
- `SameSite: 'lax' | 'strict'`: Boshqa domenlardan kelgan so'rovlarda cookie yuborilishini cheklaydi (CSRF hujumidan himoya).

---

### 3. Parol saqlashda `argon2id` nima uchun `bcrypt` dan ustun ko'riladi? `[Middle+]`

**Javob:**
`bcrypt` faqat CPU ga bog'liq va 72 baytdan uzun parollarni kesib tashlaydi. `argon2id` esa **memory-hard** algoritm: u CPU dan tashqari sezilarli darajada RAM (masalan 64 MiB) talab qiladi. Bu GPU va ASIC larda parallel brute-force qilish narxini keskin oshiradi.

---

### 4. IDOR (Insecure Direct Object Reference) zaifligi nima va qanday tuzatiladi? `[Middle]`

**Javob:**
Foydalanuvchi tizimga kirgan (`401` yo'q), lekin boshqa foydalanuvchiga tegishli resurs ID sini (`GET /orders/999`) yuborib, uning ma'lumotini o'qiy olishi yoki o'zgartira olishi.

**Tuzatish:** Har bir resurs so'rovida ownership tekshiruvi bo'lishi shart: SQL so'roviga `AND user_id = $2` qo'shish yoki obyektni olib `if (order.userId !== req.user.id && req.user.role !== 'admin') return 403` tekshirish. Resurs mavjudligini yashirish kerak bo'lsa `403` o'rniga `404` qaytariladi.

---

### 5. RBAC qachon yetarli bo'lmaydi va ABAC ga o'tiladi? `[Middle+]`

**Javob:**
Ruxsat faqat rolga emas, resurs holati yoki atributlariga bog'liq bo'lganda. Masalan: "Menejer faqat o'z filialidagi va summasi 10 mln dan oshmagan buyurtmani tasdiqlay oladi". Buni RBAC da rollar bilan yasash rol portlashiga olib keladi; ABAC da esa bu oddiy policy funksiyasi (`subject`, `resource`, `environment` atributlari asosida) bilan hal qilinadi.
