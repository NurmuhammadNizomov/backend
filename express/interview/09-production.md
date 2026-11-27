# Interview: Bo'lim 9-11 — Uploads, Architecture & Production

---

### 1. Katta fayl yuklashda `multer.memoryStorage()` nima uchun xavfli va `busboy` / Presigned URL qachon ishlatiladi? `[Middle+]`

**Javob:**
`memoryStorage()` faylni to'liq RAM ga `Buffer` qilib yuklaydi. Bir nechta foydalanuvchi bir vaqtda katta fayl yuklasa, Node.js jarayoni Out-Of-Memory (OOM) bilan qulaydi.

- Faylni server orqali o'tkazish shart bo'lsa (masalan, shifrlash yoki virus skanerlash), `busboy` bilan chunk-by-chunk stream qilish kerak.
- Eng yaxshi yechim esa **S3 Presigned URL**: Express faqat ruxsatni tekshirib imzolangan URL beradi, fayl esa to'g'ridan-to'g'ri mijozdan S3 ga yuklanadi.

---

### 2. Fayl turini tekshirishda `file.mimetype` ga ishonish nima uchun yetarli emas? `[Middle]`

**Javob:**
`file.mimetype` va fayl kengaytmasi (`.jpg`) mijoz yuborgan HTTP header va nomga asoslanadi, ularni oddiy `curl` bilan soxtalashtirish mumkin. Haqiqiy turni bilish uchun fayl boshidagi **magic bytes** (fayl signaturasi) ni `file-type` kutubxonasi bilan tekshirish kerak.

---

### 3. `AsyncLocalStorage` Express loyihalarida nima muammoni hal qiladi? `[Senior]`

**Javob:**
Har bir HTTP so'rovga berilgan `requestId` (yoki `userId`) ni Controller -> Service -> Repository zanjiridagi barcha funksiyalarga qo'lda parametr qilib uzatish kodni murakkablashtiradi. `AsyncLocalStorage` asinxron chaqiruvlar zanjiri davomida request kontekstini saqlab turadi, natijada istalgan qatlamda `pino` logger joriy `requestId` ni avtomatik logga qo'shadi.

---

### 4. Express ilovasida `compression` middleware ni qachon o'chirish kerak? `[Middle+]`

**Javob:**
1. Oldinda Nginx, Cloudflare yoki CDN turgan bo'lsa (ular C/native darajada gzip/brotli ni Event Loop ni band qilmasdan tezroq bajaradi).
2. Server-Sent Events (SSE) yoki real-time streaming endpointlarida (siqish buferlashga sabab bo'lib, eventlarni kechiktiradi).

---

### 5. Kubernetes da `/health/live` va `/health/ready` endpointlari nima uchun ajratiladi? `[Senior]`

**Javob:**
- **Liveness (`/health/live`)**: Jarayon va Event Loop tirikligini tekshiradi. Unda DB ga so'rov yuborilmaydi. Agar DB vaqtincha uzilib qolsa va liveness 503 qaytarsa, Kubernetes barcha podlarni qayta ishga tushirib yuboradi (restart loop).
- **Readiness (`/health/ready`)**: Ilova trafik qabul qilishga tayyorligini (DB ulangan, graceful shutdown boshlanmagan) tekshiradi. 503 qaytarsa, pod o'chirilmaydi, unga yangi trafik yuborish vaqtincha to'xtatiladi.

---

### 6. Graceful shutdown da `server.close()` qanday ishlaydi? `[Middle+]`

**Javob:**
`SIGTERM` kelganda `server.close(callback)` yangi TCP ulanishlarni qabul qilishni to'xtatadi, lekin allaqachon bajarilayotgan HTTP so'rovlar tugashini kutadi. Barcha faol so'rovlar javobini olgach `callback` ishlaydi va unda DB pool (`pool.end()`) xavfsiz yopiladi. Keep-alive ulanishlar osilib qolmasligi uchun timeout bilan majburiy `process.exit(1)` qo'yish ham shart.
