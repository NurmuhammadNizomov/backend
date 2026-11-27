# Bo'lim 2: WebSockets Ichidan: Handshake, Frames, Scaling va Backpressure

HTTP request-response modeli mijoz so'rov yubormaguncha server javob bera olmasligi bilan cheklangan. WebSocket (RFC 6455) bitta TCP ulanish ustida **full-duplex** (bir vaqtda ikki tomonlama) aloqa o'rnatadi.

---

## 1. HTTP Upgrade Handshake

WebSocket alohida port ochmaydi, balki oddiy HTTP/1.1 so'rovi bilan boshlanadi (`80` yoki `443` port).

Mijoz so'rovi:
```http
GET /chat HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

Server `Sec-WebSocket-Key` ga standart GUID (`258EAFA5-E914-47DA-95CA-C5AB0DC85B11`) qo'shib SHA-1 hash oladi, Base64 ga o'giradi va **101 Switching Protocols** qaytaradi:
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

Shu nuqtadan boshlab HTTP protokoli tugaydi va ayni o'sha TCP socket ustida WebSocket binar frame'lari yurishni boshlaydi.

---

## 2. WebSocket Frames (Ichki Tuzilishi)

WebSocket xabarlari **Frame** larda uzatiladi. Har bir frame header'i atigi 2-14 bayt (HTTP headerlardek yuzlab bayt emas):
- `FIN` (1 bit): Bu xabarning oxirgi bo'lagimi?
- `Opcode` (4 bit): `0x1` (Text/UTF-8), `0x2` (Binary), `0x8` (Close), `0x9` (Ping), `0xA` (Pong).
- `Mask` (1 bit): Mijozdan serverga boradigan frame'lar majburiy ravishda XOR maskalanadi (oraliq eski proxy keshlarini zaharlamaslik uchun). Serverdan mijozga esa maskalanmaydi.
- `Payload length` va `Payload data`.

---

## 3. Raw `ws` vs `Socket.IO` va Horizontal Scaling

### `ws` (Node.js)
Toza RFC 6455 implementatsiyasi. Minimal overhead, tez, lekin auto-reconnect, rooms, broadcast yoki HTTP fallback yo'q — hammasini o'zingiz yozasiz.

### `Socket.IO`
WebSocket ustiga qurilgan kutubxona (o'zining Engine.IO protokoli bor):
- Rooms (`socket.join('order:123')`), Namespaces (`/admin`, `/chat`).
- Avtomatik reconnect (exponential backoff + jitter).
- Agar korporativ firewall WebSocket'ni bloklasa, HTTP Long Polling'ga fallback qiladi.

### Scaling Muammosi va Redis Pub/Sub Adapter
WebSocket **stateful** (ulanish aniq bitta server RAM'ida saqlanadi). Agar Load Balancer orqasida 3 ta Node.js server bo'lsa:
- User A Server 1 ga ulangan.
- User B Server 2 ga ulangan.
Server 1 da `io.to('room:1').emit(...)` chaqirilsa, Server 2 dagi User B xabarni olmaydi.

**Yechim 1 (Sticky Sessions)**: Socket.IO handshake paytida bir nechta HTTP so'rov yuboradi (polling -> upgrade). Load Balancer (Nginx/ALB) bir mijozning so'rovlarini ayni bitta serverga yo'naltirishi shart (`ip_hash` yoki cookie).
**Yechim 2 (Redis Pub/Sub Adapter)**: `@socket.io/redis-adapter` ulansa, Server 1 xabarni Redis'ga `PUBLISH` qiladi, Server 2 va Server 3 esa Redis'dan olib o'ziga ulangan mijozlarga tarqatadi.

---

## 4. Heartbeat va Backpressure

### Heartbeat (O'lik ulanishlarni aniqlash)
Mijoz metroga kirib interneti uzilsa, TCP `FIN` paketi serverga yetib kelmasligi mumkin (half-open connection). Server esa ulanish hali tirik deb xotirada ushlab turaveradi.
**Yechim:** Server har 25-30 sekundda `Ping` (`0x9`) yuboradi; mijoz `Pong` (`0xA`) qaytarmasa, server `socket.terminate()` qilib xotirani bo'shatadi.

### Backpressure (`ws.bufferedAmount`)
Agar server sekundiga 1000 ta narx yangilanishini (stock/crypto ticker) yuborayotgan bo'lsa, lekin mijozning 3G interneti buni tortolmasa, chiqish bufferi RAM'ni to'ldirib OOM crash keltirib chiqaradi.
Yuborishdan oldin `socket.bufferedAmount` ni tekshirish shart: agar buffer belgilangan chegaradan (masalan, 1 MB) oshsa, eski xabarlarni tashlab yuborish (drop) yoki sekin mijozni uzish kerak.

---

Keyingi bo'lim: [Bo'lim 3: Server-Sent Events (SSE) va Long Polling — `text/event-stream`, `Last-Event-ID` va Nginx Pitfalls](03-sse-long-polling.md)
