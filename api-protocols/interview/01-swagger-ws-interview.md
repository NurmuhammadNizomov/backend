# Interview Savollari: OpenAPI, WebSockets, SSE, gRPC & GraphQL

### 1. `[Junior+]` OpenAPI da Contract-First va Code-First yondashuvlarining farqi nimada?
**Javob:**
- **Contract-First**: Avval `openapi.yaml` spetsifikatsiyasi yoziladi. Frontend va backend jamoalar shartnomani kelishib, parallel ishlaydi (frontend mock serverdan foydalanadi). Kamchiligi — kod va YAML ni sinxron ushlab turish kerak.
- **Code-First**: Avval backend kodi (`@nestjs/swagger` dekoratorlari yoki `@fastify/swagger` JSON schemalari) yoziladi, OpenAPI hujjati avtomatik generatsiya qilinadi. Tezroq start beradi va kod bilan hujjat ajralib ketmaydi.

### 2. `[Middle]` WebSocket ulanishi qanday boshlanadi va nega u `101` status qaytaradi?
**Javob:** WebSocket oddiy HTTP/1.1 so'rovi bilan boshlanadi: mijoz `Upgrade: websocket`, `Connection: Upgrade` va `Sec-WebSocket-Key` headerlarini yuboradi. Server kalitga standart GUID qo'shib SHA-1 + Base64 hisoblaydi va `101 Switching Protocols` javobini beradi. Shundan keyin HTTP protokoli to'xtaydi va ayni o'sha TCP socket ustida binar WebSocket frame'lari almashinuvi boshlanadi.

### 3. `[Middle+]` WebSocket serverlarni horizontal scaling qilganda qanday muammo chiqadi va uni qanday hal qilasiz?
**Javob:** WebSocket stateful — har bir mijoz aniq bitta server RAM'iga ulangan. Agar Load Balancer orqasida bir nechta server bo'lsa, Server 1 dagi broadcast Server 2 ga ulangan mijozlarga yetib bormaydi.
**Yechim:**
1. **Sticky Sessions**: Handshake (ayniqsa Socket.IO polling -> upgrade bosqichi) bitta serverga tushishi uchun Load Balancer'da sticky session yoqish.
2. **Redis Pub/Sub Adapter** (`@socket.io/redis-adapter`): Serverlar xabarni Redis Pub/Sub orqali bir-biriga tarqatadi, shunda har bir server o'ziga ulangan mijozlarga yetkazadi.

### 4. `[Senior]` WebSocket da Backpressure va Half-open connection muammolari qanday hal qilinadi?
**Javob:**
- **Half-open connection**: Mijoz interneti to'satdan uzilsa TCP `FIN` kelmaydi va server ulanishni xotirada ushlab qoladi. **Yechim:** Server tomonda davriy `Ping` (`0x9`) yuborib, `Pong` (`0xA`) kelmasa socketni majburiy yopish (`terminate()`).
- **Backpressure**: Sekin internetli mijozga tez xabar yuborilsa, RAM dagi send buffer to'lib OOM crash beradi. **Yechim:** Yuborishdan oldin `ws.bufferedAmount` ni tekshirish, limitdan oshsa xabarni drop qilish yoki mijozni uzish.

### 5. `[Middle]` Qachon WebSocket o'rniga SSE (Server-Sent Events) tanlanadi va Nginx da qanday pitfall bor?
**Javob:** Faqat serverdan mijozga bir tomonlama oqim kerak bo'lganda (AI streaming, notification, live feed). SSE oddiy HTTP ustida ishlaydi va `EventSource` da `Last-Event-ID` bilan avtomatik reconnect bor.
**Nginx pitfall:** Nginx default holatda `proxy_buffering on` qiladi, natijada SSE eventlari buffer to'lmaguncha mijozga bormaydi va `proxy_read_timeout` (60s) ulanishni uzadi. SSE endpointi uchun `proxy_buffering off;`, `proxy_cache off;` va uzun `proxy_read_timeout` qo'yish shart.

### 6. `[Middle+]` gRPC da Protobuf backward compatibility qanday saqlanadi?
**Javob:** Protobuf maydonlarni nomi bilan emas, raqami (**field tag**) bilan taniydi. Moslikni buzmaslik uchun mavjud maydon raqamini hech qachon o'zgartirmaslik, o'chirilgan maydon raqamini esa `reserved` qilib band qilish kerak. Yangi optional maydon qo'shish eski client/serverlarni buzmaydi.

### 7. `[Senior]` GraphQL da N+1 muammosi qanday paydo bo'ladi va `DataLoader` ishlatishda qanday xato qilish mumkin?
**Javob:** Ro'yxat (masalan, 50 ta `User`) qaytarilganda har bir elementning ichki maydoni (`User.orders`) uchun resolver alohida chaqiriladi va `1 + 50` ta DB so'rov ketadi.
`DataLoader` bitta event loop tick ichidagi barcha ID larni yig'ib (`batching`) bitta `WHERE user_id IN (...)` so'roviga birlashtiradi.
**Eng ko'p uchraydigan xato:** `DataLoader` ni global singleton qilish. U per-request kesh saqlaydi; global bo'lsa bir foydalanuvchi boshqasining ma'lumotini ko'rib qoladi. Har bir HTTP request `context` ida yangi `DataLoader` yaratish shart.
