# Bo'lim 3: Server-Sent Events (SSE) va Long Polling

Agar sizga faqat **serverdan mijozga** bir tomonlama real-time yangilanishlar kerak bo'lsa (masalan: AI chat streaming, yangiliklar lentasi, to'lov statusi, notification), WebSocket ortiqcha murakkablik olib keladi. Bunday hollarda **SSE (Server-Sent Events)** oddiyroq va barqarorroq yechim.

---

## 1. Short Polling vs Long Polling vs SSE

- **Short Polling**: Mijoz har 2 sekundda `GET /status` yuboradi. Ko'p bo'sh so'rovlar, server CPU va tarmoq isrofi.
- **Long Polling**: Mijoz `GET /status` yuboradi, server yangi ma'lumot chiqmaguncha javobni ushlab turadi (masalan, 30s gacha). Ma'lumot chiqqanda javob qaytaradi va mijoz darhol yangi so'rov ochadi.
- **SSE**: Mijoz bitta HTTP so'rov ochadi, server esa ulanishni yopmasdan `text/event-stream` oqimi orqali xabarlarni yuborib turadi.

---

## 2. SSE Protokoli (`text/event-stream`)

SSE oddiy HTTP ustida ishlaydi, alohida protokol upgrade talab qilmaydi:

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

id: 42
event: order_updated
retry: 3000
data: {"orderId": 991, "status": "DRIVER_ARRIVED"}

```
*(Har bir event bo'sh qator `\n\n` bilan tugaydi).*

### Brauzer `EventSource` API va `Last-Event-ID`
Brauzerning native `new EventSource('/events')` API si ulanish uzilganda **avtomatik reconnect** qiladi va oxirgi olgan `id` ni `Last-Event-ID: 42` headerida serverga yuboradi. Server shu ID dan keyingi o'tkazib yuborilgan eventlarni qayta yuborishi mumkin.

*Eslatma:* Native `EventSource` custom HTTP headerlar (masalan, `Authorization: Bearer ...`) qo'yishni qo'llamaydi. Auth uchun cookie yoki `fetch()` + `ReadableStream` (`@microsoft/fetch-event-source`) ishlatiladi.

---

## 3. Production Pitfalls

### 1. HTTP/1.1 6-Connection Limiti
Brauzerlar HTTP/1.1 da bitta domen uchun maksimal **6 ta** parallel TCP ulanish ochishga ruxsat beradi. Agar foydalanuvchi 6 ta tab ochsa va har birida SSE bo'lsa, 7-tabdagi oddiy API so'rovlar ham bloklanib qoladi!
**Yechim:** Serverda **HTTP/2** yoqish (HTTP/2 bitta TCP ulanish ichida 100+ streamni multiplex qiladi) yoki `BroadcastChannel` API orqali tablar orasida bitta SSE ulanishni bo'lishish.

### 2. Nginx `proxy_buffering` Muammosi
Nginx default holatda backenddan kelgan javobni 4 KB/8 KB buffer to'lmaguncha mijozga yubormaydi. Natijada SSE eventlari real-time emas, bir necha daqiqadan keyin to'planib keladi yoki Nginx timeout (`proxy_read_timeout` default 60s) bilan ulanishni uzadi.

Nginx sozlamasi:
```nginx
location /api/events {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Connection '';
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    chunked_transfer_encoding off;
}
```
Shuningdek, backend har 15-30 sekundda kommentariya (`: keepalive\n\n`) yuborib turishi load balancerlar idle connection'ni yopmasligini ta'minlaydi.

---

Keyingi bo'lim: [Bo'lim 4: gRPC va Protocol Buffers — HTTP/2 Multiplexing, Streaming va NestJS gRPC](04-grpc-protobuf.md)
