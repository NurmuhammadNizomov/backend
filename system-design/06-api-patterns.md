# Bo'lim 6: Idempotency Keys, Pagination (Offset vs Cursor) va Rate Limiting

Production API lar tarmoq uzilishlari, foydalanuvchining "To'lash" tugmasini ikki marta bosishi va millionlab qatorli jadvallar bilan ishlashga tayyor bo'lishi kerak.

---

## 1. Idempotency Keys

**Idempotency** — bitta amalni bir marta yoki o'n marta bajarganda ham tizim holati bir xil qolishi (`GET`, `PUT`, `DELETE` tabiatiga ko'ra idempotent, `POST` esa idempotent emas).

**Muammo:** Mijoz `POST /payments` yubordi. Server to'lovni yechdi, lekin javob qaytayotganda tarmoq uzildi. Mijoz ilovasi javob olmagach so'rovni qayta yuboradi (retry). Idempotency bo'lmasa, pul **ikki marta** yechiladi.

**Yechim (`Idempotency-Key` headeri):**
1. Mijoz har bir noyob operatsiya uchun UUID generatsiya qiladi va `Idempotency-Key: <uuid>` headerida yuboradi.
2. Server avval Redis yoki DB dagi `idempotency_keys` jadvalidan bu kalitni tekshiradi (`SELECT ...` yoki `SET key IN_PROGRESS NX EX 60`):
   - **Kalit topilmasa**: Qulf (lock) qo'yadi (`IN_PROGRESS`), biznes mantiqni bajaradi, natijani (status + JSON body) DB/Redis ga saqlaydi va javob qaytaradi.
   - **Kalit `IN_PROGRESS` bo'lsa**: Parallel kelgan ikkinchi so'rovga `409 Conflict` (yoki `425 Too Early`) qaytaradi.
   - **Kalit `COMPLETED` bo'lsa**: Biznes mantiqni qayta bajarmasdan, saqlangan eski javobni qaytaradi.
3. Agar mijoz bir xil `Idempotency-Key` bilan **boshqa body** yuborsa (payload hash mos kelmasa), `422 Unprocessable Entity` qaytarish kerak.

---

## 2. Pagination: Offset vs Cursor (Keyset)

### Offset Pagination (`LIMIT 20 OFFSET 100000`)
- **Kamchilik 1 (Sekinlik)**: PostgreSQL `OFFSET 100000` ni bajarish uchun baribir 100,020 ta qatorni o'qib, dastlabki 100,000 tasini tashlab yuboradi. Sahifa raqami oshgan sari so'rov `O(N)` ga sekinlashadi.
- **Kamchilik 2 (Drift / Dublikat)**: Foydalanuvchi 1-sahifani ko'rib turganda tepaga 2 ta yangi post qo'shilsa, 2-sahifaga o'tganda 1-sahifadagi oxirgi 2 ta post yana takrorlanib qoladi.

### Cursor / Keyset Pagination (`WHERE id < last_id ORDER BY id DESC LIMIT 20`)
- **Afzalligi**: B-Tree indeks bo'yicha to'g'ridan-to'g'ri kerakli nuqtaga sakraydi — 1-sahifa ham, 10,000-sahifa ham bir xil `O(log N)` tezlikda ishlaydi. Yangi yozuvlar qo'shilganda dublikat chiqmaydi.
- **Kamchiligi**: To'g'ridan-to'g'ri "45-sahifaga o'tish" imkonsiz ("Keyingi" / Infinite Scroll uchun mo'ljallangan). Agar saralash ustuni unikal bo'lmasa (masalan `created_at`), juft kursor `(created_at, id)` ishlatish shart.

---

## 3. Rate Limiting Algoritmlari

DDoS, brute-force va API suiiste'mollaridan himoyalanish uchun ishlatiladi:

1. **Fixed Window Counter**: Har 1 daqiqalik oynada max 100 ta so'rov. Kamchiligi: oyna chegarasida (masalan, `00:59` da 100 ta va `01:01` da 100 ta) 2 soniya ichida 200 ta so'rov o'tib ketishi mumkin.
2. **Sliding Window Log / Counter**: Oxirgi 60 soniya ichidagi so'rovlarni aniq hisoblaydi. Chegara sakrashini bartaraf etadi.
3. **Token Bucket**: Chelakda max `N` ta token bor va har soniyada `R` ta token qo'shiladi. Qisqa muddatli **burst** (birdaniga ko'p so'rov) ga ruxsat beradi, lekin o'rtacha tezlikni cheklaydi. (AWS, Stripe shu algoritmdan foydalanadi).
4. **Leaky Bucket**: So'rovlar chelakka tushib, pastdan qat'iy bir xil tezlikda chiqadi (trafikni tekislash — smoothing).

Distributed tizimda Rate Limiter **Redis + Lua Script** (yoki Redis `INCR` + `EXPIRE` atomik komandasi) orqali barcha API nodelar o'rtasida umumiy holatda saqlanadi.

---

**Keyingi bo'lim:** [07-monolith-microservices.md](07-monolith-microservices.md) — Modular Monolith vs Microservices, API Gateway va Service Discovery.
