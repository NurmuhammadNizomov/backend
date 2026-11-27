# Interview: Bo'lim 4-6 — Clean Architecture, DDD, gRPC/REST & Idempotency

---

### 1. Clean Architecture dagi Dependency Rule nima? `[Middle]`

**Javob:**
Bog'liqliklar faqat tashqaridan ichkariga qarab yo'nalishi kerak: `Presentation -> Application -> Domain`. Ichki qatlamlar (Domain va Application) tashqi qatlamlarni (PostgreSQL, Express, Redis) umuman bilmasligi va import qilmasligi shart. Infrastructure qatlami Application da e'lon qilingan interfeyslarni (Portlarni) implementatsiya qiladi (Dependency Inversion).

---

### 2. Anemic va Rich Domain Model farqi nimada? `[Middle+]`

**Javob:**
- **Anemic**: Entity faqat ma'lumot saqlovchi struktura (`getter`/`setter`), barcha biznes mantiq servislarda yoziladi.
- **Rich**: Biznes qoidalari va holat o'zgarishlari (`order.cancel()`, `trip.complete()`) Entity metodlari ichida bo'ladi, bu esa noqonuniy holatga o'tishni (invariant buzilishini) Domain darajasida bloklaydi.

---

### 3. GraphQL dagi N+1 muammosi nima va DataLoader uni qanday hal qiladi? `[Middle+]`

**Javob:**
50 ta post va har birining muallifini so'raganda resolver 1 ta `posts` so'rovi va 50 ta alohida `SELECT * FROM users WHERE id = ?` so'rovi yuboradi. **DataLoader** bitta Event Loop ticki ichidagi barcha `userId` so'rovlarini yig'ib, bitta `WHERE id IN (...)` batch so'roviga aylantiradi va request davomida keshlaydi.

---

### 4. To'lov API larida `Idempotency-Key` qanday ishlaydi? `[Senior]`

**Javob:**
Mijoz `POST /payments` ga unikal `Idempotency-Key: <uuid>` yuboradi. Server avval Redis/DB da kalitni tekshiradi:
1. Topilmasa: `IN_PROGRESS` lock qo'yadi, to'lovni bajaradi, javobni saqlaydi va qaytaradi.
2. `IN_PROGRESS` bo'lsa: parallel kelgan ikkinchi so'rovga `409 Conflict` beradi.
3. `COMPLETED` bo'lsa: to'lovni qayta bajarmasdan avvalgi saqlangan javobni qaytaradi (agar request body boshqa bo'lsa `422` qaytaradi).

---

### 5. `OFFSET/LIMIT` pagination katta jadvallarda nega sekinlashadi va alternativi nima? `[Middle]`

**Javob:**
`OFFSET 100000` da DB baribir 100,020 ta qatorni o'qib, 100,000 tasini tashlab yuboradi (`O(N)`). Shuningdek, yangi qatorlar qo'shilsa sahifalar orasida dublikat chiqadi. Alternativi **Keyset / Cursor Pagination** (`WHERE (created_at, id) < (:ts, :id) ORDER BY created_at DESC, id DESC LIMIT 20`), u B-Tree indeks bo'yicha `O(log N)` da ishlaydi.
