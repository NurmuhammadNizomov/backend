# API Protocols Course — Mavzular Ro'yxati

---

### `01-rest-openapi-swagger.md` — REST va OpenAPI/Swagger
**Sub-sectionlar:**
- OpenAPI 3.0 vs 3.1 (JSON Schema 2020-12 mosligi)
- Contract-First (YAML -> Server/Client codegen) vs Code-First (`@nestjs/swagger`, `@fastify/swagger`)
- TypeScript SDK va client generatsiya (`openapi-typescript`, `orval`)
- Production'da Swagger UI ni yopish va versioning

### `02-websockets.md` — WebSockets
**Sub-sectionlar:**
- HTTP/1.1 `101 Switching Protocols` Upgrade Handshake (`Sec-WebSocket-Key/Accept`)
- WebSocket Binary/Text Frames (Opcode, Masking, Ping/Pong)
- `ws` (raw) vs `Socket.IO` (Rooms, Namespaces, Fallbacks, Redis Pub/Sub Adapter)
- Heartbeat, Reconnect Jitter va Backpressure (`bufferedAmount`)

### `03-sse-long-polling.md` — SSE va Long Polling
**Sub-sectionlar:**
- Short Polling vs Long Polling vs SSE
- `Content-Type: text/event-stream`, `EventSource` API, `id:`, `retry:`, `Last-Event-ID`
- HTTP/1.1 6-connection limiti (HTTP/2 yechimi)
- Nginx `proxy_buffering off` va timeout muammolari

### `04-grpc-protobuf.md` — gRPC va Protobuf
**Sub-sectionlar:**
- HTTP/2 (Binary framing, Multiplexing, HPACK header compression)
- `.proto` schema, field numbers, backward/forward compatibility
- 4 xil aloqa turi: Unary, Server Streaming, Client Streaming, Bidirectional Streaming
- NestJS gRPC microservice va Deadline/Timeout propagation

### `05-graphql.md` — GraphQL
**Sub-sectionlar:**
- SDL Schema, Query, Mutation, Subscription, Resolvers
- N+1 muammosi va `DataLoader` (batching + per-request caching)
- Xavfsizlik: Query Depth Limit, Complexity Analysis, Persisted Queries, Introspection'ni o'chirish

### `06-choosing-protocol.md` — Protokol Tanlash
**Sub-sectionlar:**
- Taqqoslash matritsasi (REST vs GraphQL vs gRPC vs WebSockets vs SSE)
- Real-world senariylar bo'yicha qaror qabul qilish
