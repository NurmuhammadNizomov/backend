# Bo'lim 6: Schema Registry (Avro/Protobuf) va Schema Evolution

Kafka xabarlarni shunchaki xom baytlar (`byte[]`) sifatida ko'radi — uning ichida JSON bormi, matnmi yoki buzilgan ma'lumotmi, broker tekshirmaydi. Katta jamoada Producer kutilmaganda bir maydon nomini o'zgartirsa yoki tipini `int` dan `string` ga aylantirsa, barcha Consumerlar ishdan chiqadi.

---

## 6.1. Avro / Protobuf va Schema ID qanday ishlaydi?

JSON har bir xabarning ichida maydon nomlarini (`"user_id": 123, "created_at": ...`) takrorlab yuboradi, bu esa tarmoq va disk hajmini bekorga kattalashtiradi.
**Apache Avro** yoki **Protobuf** + **Schema Registry** bu ikkala muammoni hal qiladi:

1. Producer ma'lumot sxemasini (masalan, `OrderCreated.avsc`) Schema Registry ga ro'yxatdan o'tkazadi va unga **4 baytli unikal `Schema ID`** (masalan, `42`) oladi.
2. Producer xabarni binar formatda (maydon nomlarisiz, juda ixcham) serializatsiya qiladi va boshiga `[0x00 (magic byte) + 4-byte Schema ID (42)]` qo'shib Kafka ga yuboradi.
3. Consumer xabarni olganda boshidagi `Schema ID = 42` ni o'qiydi, Schema Registry dan `42`-sxemani bir marta olib keshlaydi va xabarni dekodlaydi.

Natija: Xabar hajmi JSON ga nisbatan **3-5 barobar kichik**, va schema buzilishi publish paytidayoq bloklanadi.

---

## 6.2. Schema Evolution va Compatibility turlari

Productiondagi tizimni to'xtatmasdan sxemani yangilash (yangi maydon qo'shish yoki eskini o'chirish) **Schema Evolution** deyiladi. Schema Registry yangi sxema versiyasi eskisi bilan mos kelishini (**Compatibility**) tekshiradi:

| Compatibility turi | Ma'nosi | Qaysi tartibda deploy qilinadi? |
| :--- | :--- | :--- |
| **`BACKWARD`** *(standart)* | Yangi sxemali Consumer eski sxemali xabarlarni o'qiy oladi | Avval Consumerlarni yangilang, keyin Producerni |
| **`FORWARD`** | Eski sxemali Consumer yangi sxemali xabarlarni o'qiy oladi | Avval Producerni yangilang, keyin Consumerlarni |
| **`FULL`** | Ham Backward, ham Forward (ikkalasi ham mos) | Istalgan tartibda deploy qilish mumkin |
| **`NONE`** | Tekshiruv yo'q (xavfli, faqat dev uchun) | Moslik kafolatlanmaydi |

### Amaliy qoidalar (Safe Evolution):
- **Yangi maydon qo'shganda** unga har doim **default qiymat** (`"default": null` yoki `"default": ""`) bering — shunda `BACKWARD` moslik saqlanadi.
- **Maydonni o'chirishda** faqat oldin default qiymati bo'lgan maydonni o'chiring (`FORWARD` moslik uchun).
- **Hech qachon** mavjud maydonning tipini (`int` -> `string`) yoki nomini to'g'ridan-to'g'ri o'zgartirmang. Yangi maydon qo'shib, eskini asta-sekin deprecate qiling.

---

## Keyingi bo'lim
→ [Bo'lim 7: Dead Letter Topics (DLT), Error Handling va Retry Strategies](07-error-handling-dlt.md) — Kafka da poison pill va non-blocking retry qanday qurilishini ko'ramiz.
