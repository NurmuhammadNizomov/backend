# Bo'lim 5: PostgreSQL → OpenSearch Sinxronizatsiyasi (Outbox & Bulk API)

OpenSearch primary database emas. Asosiy ma'lumotlar PostgreSQL'da saqlanadi, OpenSearch esa qidiruv indeksini ushlab turadi. Bu ikki tizimni sinxron holda saqlashda **Dual Write** xatosidan qochish kerak.

---

## 1. Nima Uchun Dual Write Ishlamaydi?

Agar backend endpoint ichida shunday kod yozsangiz:
```text
1. PostgreSQL: UPDATE products SET price = 500 WHERE id = 10; (COMMIT)
2. OpenSearch: POST /products/_doc/10 { price: 500 }
```
Muammolar:
- PostgreSQL commit bo'lgandan keyin OpenSearch'ga tarmoq uzilsa yoki timeout bo'lsa, bazada narx 500, qidiruvda esa eski narx qolib ketadi.
- Bir vaqtda ikkita request kelsa (`price = 500` va `price = 600`), PostgreSQL'da 600 saqlanib, tarmoq kechikishi tufayli OpenSearch'ga oxirgi bo'lib 500 yetib borishi mumkin (race condition).

---

## 2. Outbox Pattern + Kafka Worker Orqali Sinxronizatsiya

Ishonchli yechim — **Transactional Outbox** (yoki Debezium CDC):

1. PostgreSQL tranzaksiyasi ichida asosiy jadval bilan birga `outbox_events` jadvaliga ham yoziladi (bitta atomik tranzaksiya).
2. Alohida worker (yoki Debezium → Kafka → Consumer) `outbox_events` dan o'qiydi va OpenSearch'ga yuboradi.
3. OpenSearch'ga yozishda **external versioning** yoki PostgreSQL `updated_at` / `version` maydonidan foydalansangiz, eski xabar kechikib kelsa ham yangi ma'lumotni ustidan yozib yubormaydi (`version_type=external`).

```text
[App] --(TX)--> [PostgreSQL: products + outbox] --> [Debezium / Poller] --> [Kafka] --> [OS Sync Worker (_bulk)]
```

---

## 3. `_bulk` API bilan Batch Yozish va Partial Failure

OpenSearch'ga har bir hujjat uchun alohida HTTP so'rov yuborish juda sekin. Buning o'rniga `_bulk` API orqali bir so'rovda **500 – 5000 ta** hujjat (yoki ~5–15 MB payload) yuboriladi.

`_bulk` so'rovi **NDJSON** (har bir JSON yangi qatordan, oxirida ham bo'sh `\n` bo'lishi shart) formatida yuboriladi:

```json
POST /_bulk
{ "index": { "_index": "products", "_id": "101" } }
{ "title": "iPhone 15", "price": 999, "in_stock": true }
{ "update": { "_index": "products", "_id": "102" } }
{ "doc": { "price": 850 } }
{ "delete": { "_index": "products", "_id": "103" } }
```

### Partial Failure (Qisman Xatolik) ni Qayta Ishlash

**Juda muhim jihat:** `_bulk` so'rovida 1000 ta hujjatdan 5 tasi xato bersa ham (masalan, mapping conflict yoki `429 Too Many Requests`), HTTP javob statusi baribir **`200 OK`** bo'ladi!

Shuning uchun worker HTTP status kodiga emas, javob tanasidagi `"errors": true` maydoniga qarashi shart:

```json
{
  "took": 45,
  "errors": true,
  "items": [
    {
      "index": {
        "_index": "products",
        "_id": "101",
        "status": 201,
        "result": "created"
      }
    },
    {
      "index": {
        "_index": "products",
        "_id": "102",
        "status": 429,
        "error": {
          "type": "es_rejected_execution_exception",
          "reason": "rejected execution of coordinating operation..."
        }
      }
    }
  ]
}
```

Worker qilishi kerak bo'lgan ishlar:
1. `response.errors === true` bo'lsa, `items` massivini aylanib chiqish.
2. `status == 429` (yoki `503`) bo'lgan elementlarni ajratib olib, **exponential backoff** bilan qayta yuborish (retry).
3. `status == 400` (`mapper_parsing_exception`) bo'lgan elementlarni qayta urinmasdan **Dead Letter Queue (DLQ)** ga tashlash va alert berish (chunki ma'lumot formati xato, retry foydasiz).

---

Oldingi bo'lim: [Bo'lim 4: Aggregations, Highlighting va Relevance Tuning](04-aggregations-relevance.md)  
Keyingi bo'lim: [Bo'lim 6: Index Alias, Zero-Downtime Reindex va ILM/ISM](06-reindex-ism.md)
