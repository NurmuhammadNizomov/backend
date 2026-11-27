# Bo'lim 1: REST, OpenAPI 3.1 va Swagger: Contract-First vs Code-First

REST API yozish oson, lekin frontend, mobile (iOS/Android) va boshqa servislar bilan integratsiya boshlanganda hujjat (documentation) va tiplar sinxronizatsiyasi muammoga aylanadi. OpenAPI spetsifikatsiyasi bu muammoni mashina o'qiy oladigan shartnoma (contract) orqali hal qiladi.

---

## 1. OpenAPI 3.0 vs OpenAPI 3.1

OpenAPI (avval Swagger Specification deb atalgan) REST API ning barcha endpointlari, parametrlar, request/response body va xato kodlarini YAML yoki JSON formatida tasvirlaydigan standart.

OpenAPI 3.1 dagi asosiy yangilik:
- **JSON Schema 2020-12 bilan 100% moslik**: 3.0 da `nullable: true` kabi maxsus kalit so'zlar bor edi. 3.1 da oddiy JSON Schema kabi `type: ["string", "null"]` ishlatiladi.
- **Webhooks**: Endi API faqat kiruvchi so'rovlarni emas, serverdan tashqariga yuboriladigan webhook payload'larni ham `webhooks:` bo'limida tasvirlay oladi.

---

## 2. Contract-First vs Code-First

### Contract-First (Design-First)
Avval `openapi.yaml` fayli yoziladi (yoki Stoplight/SwaggerHub da chiziladi). Frontend va backend jamoalari shartnomani kelishib oladi, keyin ikkala tomon parallel ishlaydi (frontend mock serverdan foydalanadi).
- **Afzalligi**: API dizayni toza bo'ladi, backend framework'iga bog'lanib qolmaydi, parallel development tez.
- **Kamchiligi**: YAML faylini qo'lda yozish va backend kodi bilan sinxron ushlab turish qo'shimcha intizom talab qiladi (yoki server stub codegen ishlatiladi).

### Code-First
Avval backend kodi (DTO, schema, controller) yoziladi, framework esa runtime/build paytida OpenAPI JSON ni avtomatik generatsiya qiladi.

#### NestJS (`@nestjs/swagger`)
```typescript
export class CreateOrderDto {
  @ApiProperty({ example: 'book-123', description: 'Mahsulot ID si' })
  @IsString()
  productId: string;

  @ApiProperty({ minimum: 1, default: 1 })
  @IsInt()
  @Min(1)
  qty: number;
}
```
`@nestjs/swagger` CLI plugin yoqilsa (`nest-cli.json` da `"plugins": ["@nestjs/swagger"]`), TypeScript tiplaridan `@ApiProperty` ni avtomatik chiqarib beradi va boilerplate kamayadi.

#### Fastify (`@fastify/swagger`)
Fastify da JSON Schema allaqachon validation va serialization (`fast-json-stringify`) uchun ishlatiladi. `@fastify/swagger` aynan shu schemalarni olib, hech qanday qo'shimcha dekoratorsiz OpenAPI hujjatini chiqaradi.

---

## 3. Client SDK Generatsiya

OpenAPI ning eng katta foydasi — frontend va mobile uchun tiplarni qo'lda yozmaslik.
CI/CD bosqichida backend `openapi.json` ni eksport qiladi, frontend esa quyidagi vositalar bilan tayyor TypeScript client generatsiya qiladi:
- `openapi-typescript` + `openapi-fetch`: Yengil, faqat TypeScript tiplari va fetch wrapper.
- `orval`: React Query / TanStack Query hooklari bilan tayyor SDK yaratadi.

Agar backend API da biror maydon o'zgarsa (`qty` -> `quantity`), frontend build bosqichidayoq TypeScript compile error beradi.

---

## 4. Production Qoidalari

1. **Swagger UI ni production'da yoping** (yoki faqat VPN / Basic Auth ichida qoldiring): Ochiq `/docs` endpointi hujumchilarga barcha admin va ichki endpointlar xaritasini tayyor holda berib qo'yadi.
2. **Error Schema'larni standartlashtiring**: Faqat `200 OK` ni emas, `400`, `401`, `404`, `429` (RFC 9457 Problem Details formatida) javoblarni ham OpenAPI ga kiriting.

---

Keyingi bo'lim: [Bo'lim 2: WebSockets Ichidan — Upgrade Handshake, Frames, Socket.IO Redis Adapter va Backpressure](02-websockets.md)
