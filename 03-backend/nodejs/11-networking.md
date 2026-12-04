# Bo'lim 11: HTTP, TCP/UDP va TLS/HTTPS Ichidan

Node.js dagi barcha web frameworklar (Express, Fastify, NestJS) tagida `node:net` va `node:http` modullari turadi. Tarmoq qatlamining ichki sozlamalarini bilmaslik productionda 502 Bad Gateway xatolari va soket tugashiga olib keladi.

---

## 1. `node:net` (TCP Sockets) va `node:http`

- **`node:net`**: Xom TCP oqimlari bilan ishlaydi. `net.Socket` klassi `Duplex` stream hisoblanadi.
- **`node:http`**: `net.Server` ustida qurilgan bo'lib, kelgan TCP baytlarini C++ da yozilgan tez HTTP parser (`llhttp`) orqali ajratadi va ikkita obyekt yaratadi:
  - `req` (`http.IncomingMessage`): `Readable` stream.
  - `res` (`http.ServerResponse`): `Writable` stream.

```ts
import http from 'node:http';

const server = http.createServer((req, res) => {
  res.writeHead(200, { 'content-type': 'application/json' });
  res.end(JSON.stringify({ status: 'ok' }));
});
```

---

## 2. HTTP Keep-Alive, `http.Agent` va Timeoutlar

Har bir HTTP so'rov uchun yangi TCP ulanish (3-way handshake) va TLS handshake ochish juda qimmat (50-150ms kechikish). **HTTP Keep-Alive** bitta TCP soketni ochiq qoldirib, keyingi so'rovlarni shu soket orqali yuboradi.

Node.js 19+ dan boshlab `http.globalAgent` da `keepAlive: true` default yoqilgan.

### Production muammosi: `502 Bad Gateway` (Keep-Alive Race Condition)
Node.js `http.Server` ning default `server.keepAliveTimeout` qiymati **5 soniya** (5000 ms). Agar oldinda turgan Reverse Proxy (Nginx, AWS ALB) ning idle timeouti 60 soniya bo'lsa, Node.js 5-soniyada soketni yopadi, lekin Nginx aynan shu millisekundda o'sha soketga yangi so'rov yuborishi mumkin. Natijada mijozga `502 Bad Gateway` qaytadi.

**Qoida:** Node.js `server.keepAliveTimeout` har doim Load Balancer / Nginx idle timeoutidan **kattaroq** bo'lishi kerak, va `server.headersTimeout` esa `keepAliveTimeout` dan kattaroq bo'lishi shart:

```ts
const server = http.createServer(app);
server.keepAliveTimeout = 65_000; // Nginx/ALB (60s) dan katta
server.headersTimeout = 66_000;   // keepAliveTimeout dan katta
server.requestTimeout = 30_000;   // Slowloris hujumlaridan himoya
```

---

## 3. HTTP/2 Multiplexing va `undici` (`fetch`)

- **HTTP/1.1** da bitta TCP ulanishda bir vaqtning o'zida faqat 1 ta so'rov-javob ketadi (Head-of-Line blocking).
- **HTTP/2** (`node:http2`) bitta TCP ulanish ichida bir nechta mustaqil streamlarni parallel (multiplexing) uzatadi va headerlarni HPACK bilan siqadi.
- **`undici`**: Node.js ning zamonaviy, noldan yozilgan HTTP/1.1 va HTTP/2 klienti. Node 18+ dagi global `fetch()` aynan `undici` ustida ishlaydi. U eski `node:http.request` dan ancha tez, chunki soket pooling va pipelining ni samarali boshqaradi.

---

## 4. TLS Handshake, mTLS va Sertifikat Boshqaruvi

`node:tls` (va `node:https`) OpenSSL kutubxonasidan foydalanadi.
- **TLS**: Server o'z sertifikatini ko'rsatadi, mijoz uni tekshiradi va shifrlangan kanal ochiladi.
- **mTLS (Mutual TLS)**: Mikroservislar o'rtasidagi nol-ishonch (Zero Trust) tarmog'ida ham server, ham mijoz o'z sertifikatini taqdim etadi (`requestCert: true`, `rejectUnauthorized: true`).

### Production xatosi: `NODE_TLS_REJECT_UNAUTHORIZED=0`
Ishlab chiqish jarayonida self-signed sertifikat xatosini aylanib o'tish uchun `NODE_TLS_REJECT_UNAUTHORIZED=0` qo'yish va uni productionda qoldirish barcha HTTPS ulanishlarni Man-in-the-Middle (MITM) hujumiga ochiq qiladi. Buning o'rniga `NODE_EXTRA_CA_CERTS=/path/to/ca.pem` ishlating.

---

**Keyingi bo'lim:** [12-error-handling.md](12-error-handling.md) — Operational vs Programmer xatolar va Graceful Shutdown.
