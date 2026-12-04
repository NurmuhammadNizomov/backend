# Bo'lim 2: Data Modeling: Embedding vs Referencing va Transactions

NoSQL da eng katta xato — SQL jadval strukturasi (3-Normal Form) ni to'g'ridan-to'g'ri MongoDB ga ko'chirish. Document bazada ma'lumotlar **"birga o'qiladigan ma'lumotlar birga saqlanadi"** tamoyili asosida modellashtiriladi.

---

## 1. Embedding (Ichiga joylash) vs Referencing (Bog'lash)

### Embedding (Denormalization)
Bitta hujjat ichida sub-document yoki array saqlash:
```json
{
  "_id": "ord_101",
  "userId": "usr_42",
  "shippingAddress": { "city": "Tashkent", "street": "Amir Temur 10" },
  "items": [
    { "sku": "BOOK-1", "title": "Clean Code", "qty": 2, "price": 120000 }
  ]
}
```
**Qachon ishlatiladi?**
- 1:1 yoki 1:Few (bir nechta, chegaralangan) bog'lanishlarda.
- Child ma'lumot parent'siz mustaqil ma'noga ega bo'lmasa (buyurtma ichidagi itemlar, foydalanuvchi manzillari).
- Bitta atomik so'rovda hammasini o'qish yoki yozish kerak bo'lganda.

### Referencing (Normalization)
Boshqa collection'dagi `_id` ni saqlash:
**Qachon ishlatiladi?**
- 1:Many (cheksiz o'suvchi) yoki Many:Many bog'lanishlarda (masalan, Post va millionlab Commentlar, User va Buyurtmalar).
- Bog'langan obyekt tez-tez alohida yangilansa (masalan, mahsulot narxi o'zgarganda 10 000 ta savatchani yangilash o'rniga referens qo'yiladi).
- Hujjat hajmi 16 MB limitiga yaqinlashish xavfi bo'lsa.

---

## 2. Unbounded Arrays Muammosi va Patternlar

Agar `BlogPost` hujjati ichida `comments: [...]` arrayi saqlansa va postga 50 000 ta izoh yozilsa:
1. Hujjat 16 MB dan oshib yozish rad etiladi.
2. Har safar yangi izoh qo'shilganda WiredTiger butun katta hujjatni diskda boshqa joyga ko'chirishi (padding/rewrite) va Multikey indexni qayta hisoblashi kerak bo'ladi.

### Patternlar
- **Subset Pattern**: Hujjat ichida faqat oxirgi 10 ta izoh (yoki eng ko'p kerakli maydonlar) saqlanadi, qolganlari `comments` collection'ida turadi.
- **Bucket Pattern** (IoT / Time-series / Loglar): Har bir sensor o'lchovi uchun alohida hujjat emas, balki 1 soatlik (yoki 100 ta o'lchovlik) bitta bucket hujjat yaratiladi. Bu index hajmini 100 baravar kamaytiradi.
- **Extended Reference Pattern**: Buyurtma ichida faqat `userId` emas, balki `user: { id: "u1", name: "Aziz" }` kabi tez-tez o'qiladigan maydonlarni nusxalab saqlash (shunda `$lookup` shart bo'lmaydi).

---

## 3. Multi-Document ACID Transactions

MongoDB da **bitta hujjat** ichidagi har qanday o'zgarish doim **atomik** (hatto ichida 10 ta array bo'lsa ham). Shuning uchun to'g'ri modellashtirilgan ilovalarda ko'pincha ko'p hujjatli tranzaksiya kerak bo'lmaydi.

Lekin bir nechta hujjatni (masalan, A hisobdan pul yechib, B hisobga o'tkazish) bir vaqtda o'zgartirish kerak bo'lsa, MongoDB 4.0+ (Replica Set'da) va 4.2+ (Sharded Cluster'da) **Multi-Document ACID Transactions** mavjud:

```typescript
const session = client.startSession();
try {
  await session.withTransaction(async () => {
    await accounts.updateOne(
      { _id: fromId, balance: { $gte: amount } },
      { $inc: { balance: -amount } },
      { session }
    );
    await accounts.updateOne(
      { _id: toId },
      { $inc: { balance: amount } },
      { session }
    );
  });
} finally {
  await session.endSession();
}
```

### Muhim Cheklovlar
1. **Standalone serverda ishlamaydi**: Kamida Replica Set bo'lishi shart (tranzaksiya oplog ga tayanadi).
2. **Performance penalty**: Tranzaksiya WiredTiger cache va locklarni uzoqroq ushlab turadi. Ikki tranzaksiya bir hujjatga urilsa `WriteConflict` beradi va `withTransaction` uni avtomatik retry qiladi.
3. **Vaqt limiti**: Default 60 sekund (`transactionLifetimeLimitSeconds`), uzoq tranzaksiyalar abort qilinadi.

---

Keyingi bo'lim: [Bo'lim 3: DynamoDB — Partition Key, Sort Key, GSI/LSI va Single-Table Design](03-key-value-dynamodb.md)
