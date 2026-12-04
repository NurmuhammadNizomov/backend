# Bo'lim 2: Load Balancing (L4 vs L7), Reverse Proxy, CDN va Consistent Hashing

Bir nechta serverlar oldida trafikni aqlli taqsimlash tizimning chidamliligi va tezligini belgilaydi.

---

## 1. L4 vs L7 Load Balancing

OSI modeliga ko'ra Load Balancerlar ikki xil darajada ishlaydi:

| Xususiyat | L4 (Transport Layer: TCP/UDP) | L7 (Application Layer: HTTP/gRPC) |
|---|---|---|
| Nimalarni ko'radi? | Faqat IP manzil va Port | HTTP URL, Headers, Cookies, Body |
| TLS Termination | Odatda passthrough (shifrlangan oqim) | TLS ni ochib, backendga HTTP uzatadi |
| Tezlik | Juda tez (paket darajasida NAT/routing) | Biroz sekinroq (HTTP parse qiladi) |
| Aqlli routing | Yo'q | Ha (`/api/v1` -> Service A, `/auth` -> Service B) |
| Misollar | AWS NLB, IPVS, HAProxy (TCP mode) | Nginx, Envoy, AWS ALB, Cloudflare |

---

## 2. Reverse Proxy (Nginx) va CDN

- **Reverse Proxy**: Mijoz va backend serverlar orasida turib TLS termination, rate limiting, gzip/brotli compression, static fayllarni berish va Keep-Alive boshqaruvini bajaradi.
- **CDN (Content Delivery Network)**: Statik resurslarni (rasmlar, JS/CSS, video) va keshlanadigan API javoblarini foydalanuvchiga geografik jihatdan eng yaqin Edge serverlarda saqlaydi. Bu origin serverga tushadigan yukni 80-95% ga kamaytiradi va tarmoq kechikishini qisqartiradi.

---

## 3. Load Balancing Algoritmlari

1. **Round Robin**: So'rovlarni navbatma-navbat (`1 -> 2 -> 3 -> 1`) yuboradi. Serverlar bir xil quvvatli bo'lganda yaxshi.
2. **Weighted Round Robin**: Kuchliroq serverga ko'proq og'irlik (masalan, 3x) beriladi.
3. **Least Connections**: Hozir eng kam faol ulanishga ega serverga yuboradi. So'rovlar bajarilish vaqti turlicha bo'lganda (masalan, og'ir hisobotlar vs tez ping) eng samarali.
4. **IP Hash**: Mijoz IP manzilidan hash olib, doim bitta serverga yo'naltiradi (Sticky Session kerak bo'lganda).

---

## 4. Consistent Hashing va Virtual Nodes

Oddiy `hash(key) % N` formulasi kesh serverlari (masalan, Redis shardlar) yoki Stateful nodelar uchun **juda xavfli**: agar `N` (serverlar soni) 4 tadan 5 taga o'zgarsa yoki 1 ta server o'chsa, deyarli **barcha kalitlarning** manzili o'zgarib ketadi va keshdan foyda qolmaydi (Cache Stampede).

**Consistent Hashing** buni hal qiladi:
1. Hash qiymatlari `0` dan `2^32 - 1` gacha bo'lgan aylana (**Hash Ring**) ga joylashtiriladi.
2. Serverlar ham (IP/nomi hash qilinib), ma'lumot kalitlari ham shu aylanaga qo'yiladi.
3. Kalit o'zidan soat strelkasi bo'yicha keyingi turgan birinchi serverga tushadi.
4. Server qo'shilsa yoki o'chsa, faqat qo'shni serverdagi kalitlarning kichik qismi (`1/N`) ko'chadi, qolganlari joyida qoladi.

**Virtual Nodes (Vnodes)**: Agar serverlar soni kam bo'lsa (3-4 ta), ular aylanada notekis joylashib, bitta serverga 60% yuk tushishi mumkin. Har bir fizik server uchun aylanada 100-200 ta virtual nuqta (`server1#1`, `server1#2`...) yaratilsa, yuklama deyarli teng taqsimlanadi.

---

**Keyingi bo'lim:** [03-consistency-consensus.md](03-consistency-consensus.md) — Consistency modellari, Clock Skew va Distributed ID generatsiyasi.
