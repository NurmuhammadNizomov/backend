# Bo'lim 5: GraphQL: Schema, Resolvers, N+1 (`DataLoader`) va Xavfsizlik

REST da ikkita muammo tez-tez uchraydi: **Over-fetching** (mijozga faqat `name` kerak, lekin endpoint 30 ta maydon qaytaradi) va **Under-fetching** (bitta sahifa uchun 5 ta alohida `GET` so'rov yuborish). GraphQL mijozga aynan o'zi xohlagan ma'lumot strukturasini bitta so'rovda olish imkonini beradi.

---

## 1. Schema (SDL) va Resolvers

GraphQL qat'iy tiplangan **SDL (Schema Definition Language)** ga asoslanadi:
- `Query`: O'qish operatsiyalari.
- `Mutation`: Yozish/o'zgartirish operatsiyalari.
- `Subscription`: Real-time eventlar (odatda WebSocket ustida).

```graphql
type User {
  id: ID!
  name: String!
  orders: [Order!]!
}

type Order {
  id: ID!
  total: Int!
}

type Query {
  users: [User!]!
}
```

Har bir maydon uchun **Resolver** funksiyasi ishlaydi: `(parent, args, context, info)`. Agar `Order.total` uchun maxsus resolver yozilmasa, GraphQL default resolver `parent.total` ni qaytaradi.

---

## 2. N+1 Muammosi va `DataLoader`

Yuqoridagi `users { id name orders { total } }` so'rovini ko'raylik:
1. `Query.users` resolveri bazadan 50 ta userni oladi (1 ta SQL so'rov: `SELECT * FROM users LIMIT 50`).
2. GraphQL har bir user uchun `User.orders` resolverini alohida chaqiradi!
3. Natijada **50 ta alohida SQL so'rov** ketadi: `SELECT * FROM orders WHERE user_id = 1`, `... = 2`, ... `= 50`. Jami `1 + N` ta so'rov!

### Yechim: `DataLoader`
`DataLoader` bitta event loop tick (mikrotask) ichida kelgan barcha `load(userId)` chaqiruvlarini bitta massivga yig'adi (**Batching**) va bitta funksiyaga beradi:

```typescript
// Har bir HTTP request uchun YANGI DataLoader instance yaratiladi (per-request!)
const createOrdersLoader = (ordersRepo: OrdersRepository) =>
  new DataLoader<string, Order[]>(async (userIds) => {
    // 50 ta so'rov o'rniga BITTA SQL so'rov:
    // SELECT * FROM orders WHERE user_id IN (...)
    const orders = await ordersRepo.findByUserIds([...userIds]);

    // Muhim: natija kiruvchi userIds tartibida va uzunligida qaytishi shart!
    const grouped = new Map<string, Order[]>();
    for (const o of orders) {
      const list = grouped.get(o.userId) ?? [];
      list.push(o);
      grouped.set(o.userId, list);
    }
    return userIds.map((id) => grouped.get(id) ?? []);
  });
```

**Muhim pitfall:** `DataLoader` natijalarni o'z ichida keshlaydi. Agar uni global singleton qilib qo'ysangiz, bir foydalanuvchi boshqasining eski keshlangan ma'lumotini ko'rib qoladi! Shuning uchun har bir HTTP request (`context` yaratilayotganda) yangi `DataLoader` yaratilishi shart.

---

## 3. GraphQL Xavfsizligi va Production Himoyasi

GraphQL da barcha so'rovlar bitta `POST /graphql` endpointiga keladi va doim `200 OK` qaytaradi (xato bo'lsa ham `errors` massivida). Bu bir nechta xavflarni keltirib chiqaradi:

1. **Deeply Nested Queries (DoS hujumi)**:
   ```graphql
   query { user { orders { user { orders { user { ... } } } } } }
   ```
   Bitta so'rov bazani va CPU ni qulatishi mumkin.
   **Yechim:** `graphql-depth-limit` (masalan, max depth = 5) va **Query Complexity** hisoblash (har bir maydonga vazn berib, limitdan oshsa bajarishdan oldin rad etish).
2. **Introspection'ni o'chirish**: Production'da `__schema` so'rovlari orqali butun API tuzilishini ko'rishni yopish (`introspection: false`).
3. **Persisted Queries (APQ)**: Mijoz arbitrary GraphQL matn yuborishi o'rniga, oldindan ro'yxatdan o'tgan so'rovning SHA-256 hashini yuboradi.
4. **HTTP Caching qiyinligi**: `POST` so'rovlari CDN (Cloudflare, Varnish) da keshlanmaydi. Keshlash uchun Persisted Queries bilan `GET` ishlatish yoki Apollo Client / Redis resolver cache qo'llash kerak.

---

Keyingi bo'lim: [Bo'lim 6: Qaysi Protokolni Tanlash Kerak? — REST vs GraphQL vs gRPC vs WebSockets vs SSE](06-choosing-protocol.md)
