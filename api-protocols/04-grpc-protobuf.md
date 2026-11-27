# Bo'lim 4: gRPC va Protocol Buffers: HTTP/2, Schema va Streaming

Mikroservislar orasida ichki aloqa (service-to-service) uchun JSON + HTTP/1.1 ko'p CPU va tarmoq sarflaydi. **gRPC** Google tomonidan yaratilgan yuqori unumdorlikli RPC framework bo'lib, **HTTP/2** va **Protocol Buffers (Protobuf)** ustiga qurilgan.

---

## 1. HTTP/2 Afzalliklari

gRPC HTTP/2 ning uchta asosiy imkoniyatidan foydalanadi:
1. **Multiplexing**: Bitta TCP ulanish ichida yuzlab parallel so'rov va javoblar (streams) bir-birini kutmasdan (head-of-line blocking siz) o'tadi.
2. **Binary Framing**: Matnli parsing o'rniga ixcham binar paketlar.
3. **HPACK Header Compression**: Takrorlanuvchi headerlarni (`Authorization`, `User-Agent`) siqadi va jadvalda keshlaydi.

---

## 2. Protocol Buffers (`.proto` Schema)

JSON da maydon nomlari har bir xabarda takrorlanadi (`{"userId": 10, "amount": 500}`). Protobuf da esa har bir maydonga raqam (**field tag**) beriladi va tarmoqda faqat raqam + binar qiymat ketadi. Payload hajmi JSON dan 3-10 baravar kichik va serialize/deserialize qilish 5-10 baravar tez.

```protobuf
syntax = "proto3";
package billing;

service BillingService {
  rpc ChargeUser (ChargeRequest) returns (ChargeResponse);
  rpc StreamTransactions (TxFilter) returns (stream TransactionEvent);
}

message ChargeRequest {
  string user_id = 1;
  int64 amount_tiyin = 2;
  string idempotency_key = 3;
}

message ChargeResponse {
  bool success = 1;
  string transaction_id = 2;
}
```

### Backward va Forward Compatibility Qoidalari
1. **Hech qachon mavjud field raqamini (`= 1`, `= 2`) o'zgartirmang va qayta ishlatmang!**
2. O'chirilgan maydon raqamini `reserved 4;` qilib band qiling, aks holda eski client eski ma'no bilan yangi maydonga yozib yuboradi.
3. Yangi maydon qo'shish xavfsiz — eski server uni shunchaki e'tiborsiz qoldiradi (ignore).

---

## 3. 4 xil Aloqa Turi va NestJS gRPC

1. **Unary RPC**: Oddiy request -> response (`ChargeUser`).
2. **Server Streaming RPC**: Bitta request -> server oqim qaytaradi (real-time narxlar, loglar).
3. **Client Streaming RPC**: Mijoz oqim yuboradi -> server bitta javob qaytaradi (katta fayl upload, telemetriya yig'ish).
4. **Bidirectional Streaming RPC**: Ikkala tomon mustaqil ravishda bir vaqtda oqim yuboradi.

### NestJS da gRPC
NestJS `@nestjs/microservices` orqali `Transport.GRPC` ni qo'llaydi:
- Server tomonida `@GrpcMethod('BillingService', 'ChargeUser')` dekoratori ishlatiladi.
- Streaming uchun RxJS `Observable` qaytariladi.

---

## 4. Production Pitfalls

1. **Load Balancing muammosi**: HTTP/2 da bitta TCP ulanish uzoq ochiq turadi. Oddiy L4 (TCP) Load Balancer barcha so'rovlarni bitta backend podga yuborib qo'yadi. Shuning uchun **L7 Load Balancer** (Envoy, Linkerd, Istio, Nginx gRPC) yoki client-side load balancing kerak.
2. **Deadlines (Timeout Propagation)**: A servis B ni, B esa C ni chaqirganda, agar C osilib qolsa, A ning resurslari ham band bo'ladi. gRPC da `deadline` metadata orqali zanjir bo'ylab uzatiladi — vaqt tugasa butun zanjir avtomatik bekor qilinadi (`DEADLINE_EXCEEDED`).
3. **Brauzerdan to'g'ridan-to'g'ri chaqirib bo'lmaydi**: Brauzerlar HTTP/2 frame'larga to'liq nazorat bermaydi, shuning uchun frontend uchun **gRPC-Web** (Envoy proxy orqali) yoki REST/GraphQL gateway ishlatiladi.

---

Keyingi bo'lim: [Bo'lim 5: GraphQL — Schema, Resolvers, N+1 Muammosi (`DataLoader`) va Complexity Limits](05-graphql.md)
