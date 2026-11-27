# Interview: Bo'lim 11 — Networking va HTTP

---

### 1. Node.js + Nginx (yoki AWS ALB) arxitekturasida nega vaqti-vaqti bilan `502 Bad Gateway` chiqadi? `[Senior]`

**Javob:**
Sababi **Keep-Alive Race Condition**. Node.js `http.Server` ning default `keepAliveTimeout` qiymati **5 soniya**. Agar Nginx/ALB idle timeouti 60 soniya bo'lsa, Node.js 5-soniyada TCP soketni yopadi, lekin Nginx aynan o'sha lahzada shu soketga yangi so'rov yuborishi mumkin va ulanish uzilib `502` qaytadi.
**Yechim:** `server.keepAliveTimeout` ni Load Balancer timeoutidan kattaroq (masalan `65_000` ms), `server.headersTimeout` ni esa undan ham kattaroq (`66_000` ms) qilib belgilash.

---

### 2. Node 18+ dagi `fetch()` (`undici`) eski `http.request` dan nimasi bilan farq qiladi? `[Middle]`

**Javob:**
Global `fetch()` ichkarida **`undici`** kutubxonasidan foydalanadi. `undici` Node.js ning eski `http.request` qatlamini chetlab o'tib, to'g'ridan-to'g'ri `node:net` soketlari ustida yozilgan, connection pooling va HTTP pipelining ni samarali boshqaradi, shu sababli ancha tez va kam xotira sarflaydi.

---

### 3. `NODE_TLS_REJECT_UNAUTHORIZED=0` nima uchun xavfli? `[Junior+]`

**Javob:**
U TLS sertifikatlarini tekshirishni butun jarayon bo'ylab o'chiradi. Natijada ilova soxta sertifikatli serverlarga ham ishonaveradi va Man-in-the-Middle (MITM) hujumiga ochiq bo'ladi. Ichki CA sertifikati kerak bo'lsa `NODE_EXTRA_CA_CERTS` env o'zgaruvchisidan foydalanish kerak.
