# Bo'lim 6: Qaysi Protokolni Tanlash Kerak?

Bitta tizim ichida hamma joyda faqat bitta protokolni ishlatish shart emas. Har bir protokol ma'lum bir muammo uchun eng yaxshi natijani beradi.

---

## 1. Taqqoslash Matritsasi

| Mezon | REST (OpenAPI) | GraphQL | gRPC | WebSockets | SSE |
|---|---|---|---|---|---|
| **Transport** | HTTP/1.1, HTTP/2 | HTTP (`POST`) | HTTP/2 (majburiy) | TCP (HTTP Upgrade) | HTTP/1.1, HTTP/2 |
| **Format** | JSON (matn) | JSON (matn) | Protobuf (binar) | Text / Binary | `text/event-stream` |
| **Yo'nalish** | Request-Response | Request-Response (+Sub) | Unary + Bidirectional | Full-duplex | Server -> Client |
| **Browser qo'llashi** | Native (`fetch`) | Native (`fetch`) | Proxy kerak (`gRPC-Web`) | Native (`WebSocket`) | Native (`EventSource`) |
| **CDN / HTTP Cache** | Oson (`GET` + ETag) | Qiyin (`POST` default) | Yo'q | Yo'q | Yo'q |
| **Schema / Contract** | OpenAPI (ixtiyoriy) | SDL (majburiy) | `.proto` (majburiy) | Yo'q (o'zingiz yozasiz) | Yo'q |
| **Throughput / Latency** | O'rtacha | O'rtacha | Juda yuqori / Past latency | Yuqori / Past latency | Yuqori |

---

## 2. Amaliy Tanlov Senariylari

### 1. Public API va Oddiy CRUD Ilovalar -> **REST + OpenAPI 3.1**
- Tashqi hamkorlar, uchinchi tomon dasturchilar, oddiy web/mobile ilovalar.
- HTTP status kodlari, CDN caching (`Cache-Control`, `ETag`), rate limiting va debugging (`curl`) eng sodda.

### 2. Murakkab Dashboard, Mobile + Web BFF (Backend-for-Frontend) -> **GraphQL**
- Bitta ekranda 6-7 xil resursdan qisman ma'lumot kerak bo'lsa (masalan, admin panel yoki mobile ilova trafikni tejashi kerak).
- Bir nechta mikroservis ma'lumotini bitta API Gateway da birlashtirish (Federation).

### 3. Ichki Mikroservislar Aloqasi -> **gRPC**
- Yuqori yuklama ostidagi ichki servislar (Auth <-> Billing <-> Orders).
- Qat'iy `.proto` shartnoma, kichik payload, HTTP/2 multiplexing va Go/Node.js/Python/Java servislar orasida avtomatik kod generatsiya.

### 4. Real-Time Ikki Tomonlama Aloqa -> **WebSockets**
- Chat ilovalari, multiplayer o'yinlar, birgalikda hujjat tahrirlash (collaborative editing), haydovchi GPS koordinatasini tinimsiz serverga yuborishi va buyurtma olishi.

### 5. Real-Time Bir Tomonlama Oqim -> **SSE (Server-Sent Events)**
- LLM / AI javoblarini so'zma-so'z stream qilish (ChatGPT style).
- Live bildirishnomalar (notifications), to'lov holatini kutish, real-time loglar yoki dashboard metrikalari.
- Oddiy HTTP infratuzilmasi bilan ishlaydi, auto-reconnect tayyor.

---

Keyingi bo'lim: [Interview Savollari](interview/00-index.md)
