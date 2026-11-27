# Bo'lim 9: Resilience Patterns — Circuit Breaker, Retry with Jitter & Bulkhead

Taqsimlangan tizimda bitta quyi servisning sekinlashishi butun platformani qulatib yuborishi mumkin. Resilience patternlari nosozliklarni izolyatsiya qilish uchun ishlatiladi.

---

## 1. Cascading Failures va Thundering Herd

- **Cascading Failure (Kaskadli qulash)**: Payment servisi sekinlashib, javobni 30 soniyada bera boshladi. Order servisi timeout qo'ymagani uchun barcha thread/ulanishlarini kutishga sarflaydi va u ham qulaydi. Natijada API Gateway ham to'lib, butun sayt ishdan chiqadi.
- **Thundering Herd (Yopirilib kelish)**: Kesh (Redis) muddati bir vaqtda tugasa yoki servis qayta yonsa, minglab mijozlar bir soniyada bir xil so'rovni DB ga yuborib, DB ni qulatadi.

---

## 2. Timeout, Exponential Backoff + Full Jitter

1. **Timeout**: Har bir tashqi tarmoq chaqiruvida (HTTP, gRPC, DB, Redis) majburiy connect va read timeout bo'lishi shart. Cheksiz kutish eng katta dushman.
2. **Exponential Backoff**: Xatodan keyin qayta urinish vaqtini oshirib borish (`100ms -> 200ms -> 400ms -> 800ms`).
3. **Full Jitter**: Agar 10,000 ta klient bir vaqtda xato olsa va hammasi bir xil `200ms`, `400ms` da retry qilsa, serverga yana to'lqin bo'lib uriladi. Shuning uchun kutish vaqtiga tasodifiy kechikish (**Jitter**) qo'shiladi: `random(0, min(cap, base * 2^attempt))`.

**Muhim:** Retry faqat vaqtinchalik xatolarda (`502`, `503`, `504`, `ECONNRESET`) va **idempotent** amallarda qilinadi (`400 Bad Request` yoki `401` da retry qilinmaydi).

---

## 3. Circuit Breaker (O'chirgich)

Elektr tarmog'idagi avtomat kabi ishlaydi — agar qo'shni servis allaqachon o'lik bo'lsa, unga so'rov yuborib resurs sarflamasdan darhol xato (yoki fallback) qaytaradi:

1. **Closed (Normal)**: Barcha so'rovlar o'tadi. Agar oxirgi 20 ta so'rovdan >50% i xato bersa, `Open` holatiga o'tadi.
2. **Open (Uzilgan)**: Belgilangan vaqt (masalan, 30 soniya) davomida so'rovlar tashqi servisga yuborilmaydi, darhol `503` yoki keshlangan javob (Fallback) qaytadi. Bu qo'shni servisga tiklanish uchun nafas beradi.
3. **Half-Open (Sinov)**: 30 soniyadan keyin 1-3 ta sinov so'rovini o'tkazadi. Agar muvaffaqiyatli bo'lsa `Closed` ga qaytadi, yana xato bersa `Open` ga tushadi.

---

## 4. Bulkhead va Load Shedding

- **Bulkhead (Kema bo'linmalari)**: Kema bir joyidan teshilsa, hamma bo'linmaga suv kirmasligi uchun to'siqlar qo'yiladi. Backendda ham tashqi servislar uchun alohida connection poollar ajratiladi: masalan, sekin "Report API" uchun max 10 ta soket, muhim "Auth API" uchun alohida 50 ta soket. Report API qotib qolsa ham, Auth API ishlashda davom etadi.
- **Backpressure & Load Shedding**: Navbatlar to'lib ketganda tizim hamma so'rovni qabul qilib sekinlashish o'rniga, yangi kam ahamiyatli so'rovlarni `429 Too Many Requests` / `503` bilan rad etadi (Load Shedding), shunda tizim tirik qoladi.

---

**Keyingi bo'lim:** [10-case-studies.md](10-case-studies.md) — Real System Design Case Studies: URL Shortener, Taxi Dispatch va Payment Ledger.
