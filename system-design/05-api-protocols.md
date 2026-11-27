# Bo'lim 5: API Design: REST, GraphQL, gRPC, WebSockets & SSE

To'g'ri API protokolini tanlash tizim unumdorligi, mijoz bilan integratsiya qulayligi va tarmoq trafigiga bevosita ta'sir qiladi.

---

## 1. REST (HTTP Semantics & Versioning)

REST resurslarga asoslanadi (`/orders/{id}`) va HTTP metodlari (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) hamda status kodlaridan (`200`, `201`, `400`, `404`, `409`, `429`) foydalanadi.
- **Afzalligi**: HTTP keshlash (`ETag`, `Cache-Control`), hamma tilda/brauzerda tayyor qo'llab-quvvatlash, CDN bilan moslik.
- **Kamchiligi**: **Over-fetching** (keraksiz maydonlar ham keladi) va **Under-fetching** (bitta ekran uchun 4 ta endpointga so'rov).
- **Versioning**: Odatda URL orqali (`/api/v1/users`) yoki `Accept` headeri orqali qilinadi.

---

## 2. GraphQL (N+1 Muammosi va DataLoader)

GraphQL mijozga aynan o'ziga kerakli maydonlarni bitta so'rovda olish imkonini beradi (ayniqsa Mobile va murakkab BFF larda qulay).

**Asosiy xavf: N+1 Query muammosi**
Agar 50 ta post va har birining muallifini so'rasangiz, GraphQL resolveri 1 ta `SELECT * FROM posts` va keyin 50 ta alohida `SELECT * FROM users WHERE id = ?` bajaradi.
**Yechim: DataLoader**: Bitta Event Loop ticki ichidagi barcha `userId` so'rovlarini yig'ib (batching), bitta `WHERE id IN (...)` so'roviga birlashtiradi va request davomida keshlaydi.

Shuningdek, GraphQL da chuqur ichma-ich so'rovlarni (**Query Depth Limiting** va **Complexity Analysis**) cheklash shart, aks holda bitta so'rov DB ni qulatishi mumkin.

---

## 3. gRPC (HTTP/2 + Protobuf)

gRPC Google tomonidan yaratilgan yuqori unumdorlikka ega RPC freymvork.
- **Transport**: HTTP/2 (multiplexing, bi-directional streaming).
- **Serialization**: JSON o'rniga ikkilik **Protocol Buffers (Protobuf)** — hajmi 3-10 barobar kichik, parse qilish esa bir necha barobar tez.
- **Qachon ishlatiladi?**: Ichki mikroservislar o'rtasidagi sinxron aloqada (Internal service-to-service), qat'iy kontrakt (`.proto`) va past latency kerak bo'lganda. Brauzerlardan to'g'ridan-to'g'ri chaqirish uchun `gRPC-Web` proxy kerak bo'ladi.

---

## 4. Real-Time: Polling vs SSE vs WebSockets

| Usul | Yo'nalish | Protokol | Qachon ishlatiladi? |
|---|---|---|---|
| **Short Polling** | Client -> Server | HTTP | Har 5-10 sek da so'rash. Oddiy, lekin tarmoq va serverga ortiqcha yuk |
| **Long Polling** | Client -> Server | HTTP | Server javob tayyor bo'lguncha ulanishni ushlab turadi |
| **SSE (Server-Sent Events)** | Server -> Client (1 tomonlama) | Oddiy HTTP | AI streaming (ChatGPT), live bildirishnomalar, narx/kurs yangilanishi. Avtomatik reconnect bor |
| **WebSockets** | Ikki tomonlama (Full-duplex) | `ws://` / `wss://` | Chatlar, multiplayer o'yinlar, jonli taksi xaritasi (haydovchi lokatsiyasi) |

### WebSockets Horizontal Scaling muammosi
Agar 3 ta WebSocket serveringiz bo'lsa, User A 1-serverga, User B esa 2-serverga ulanadi. User A xabar yuborganda 1-server User B ni topa olmaydi.
**Yechim**: Serverlar orasiga **Redis Pub/Sub** (yoki NATS/Kafka) qo'yiladi. 1-server xabarni Redis kanaliga publish qiladi, 2-server esa obunachi sifatida qabul qilib User B ga soket orqali uzatadi.

---

**Keyingi bo'lim:** [06-api-patterns.md](06-api-patterns.md) — Idempotency Keys, Offset vs Cursor Pagination va Rate Limiting.
