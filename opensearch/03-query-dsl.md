# Bo'lim 3: Query DSL — match, term, bool, fuzzy va Pagination

OpenSearch so'rov tili JSON formatidagi **Query DSL** ga asoslanadi. So'rovlar tez ishlashi uchun **Query Context** va **Filter Context** farqini aniq tushunish shart.

---

## 1. Query Context vs Filter Context

- **Query Context** (`must`, `should`): "Bu hujjat so'rovga qanchalik mos keladi?" degan savolga javob beradi. Har bir hujjat uchun **relevance score (`_score`)** hisoblanadi. Keshlanmaydi.
- **Filter Context** (`filter`, `must_not`): "Bu hujjat shartga mos keladimi (ha/yo'q)?" degan savolga javob beradi. `_score` hisoblanmaydi (`0` qaytadi) va natijalar bitset ko'rinishida avtomatik **keshlanadi** (Node Query Cache).

**Qoida:** Aniq shartlarni (`status = 'active'`, `price >= 100`, `in_stock = true`) har doim `filter` blokiga yozing, `must` ga emas.

---

## 2. `match`, `term`, `bool` va `fuzziness`

- **`match`:** Full-text qidiruv. Kiritilgan matnni analyzer'dan o'tkazib qidiradi (`"iPhone 15"` -> `"iphone"`, `"15"`).
- **`term`:** Analyzer ishlatmaydi, aniq tokenni qidiradi. `keyword`, `boolean`, `integer` maydonlari uchun. (Agar `text` maydonga `term` bersangiz va katta harf ishlatsangiz, topilmaydi, chunki indeksda kichik harfda saqlangan).

### `bool` Query Misoli

```json
GET /products/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "title": {
              "query": "ifone 15",
              "fuzziness": "AUTO"
            }
          }
        }
      ],
      "filter": [
        { "term": { "in_stock": true } },
        { "term": { "category": "smartphones" } },
        { "range": { "price": { "gte": 500, "lte": 1500 } } }
      ],
      "should": [
        { "term": { "is_promoted": true } }
      ],
      "must_not": [
        { "term": { "status": "archived" } }
      ]
    }
  }
}
```

- `fuzziness: "AUTO"` — Levenshtein masofasiga asoslanib imlo xatolarini (`ifone` -> `iphone`) kechiradi:
  - 1-2 harfli so'zlar: 0 xato (aniq moslik).
  - 3-5 harfli so'zlar: maksimal 1 ta harf xatosi.
  - 5+ harfli so'zlar: maksimal 2 ta harf xatosi.
- `should` — agar `must` yoki `filter` bor bo'lsa, `should` majburiy emas, lekin mos kelgan hujjatning `_score` qiymatini oshiradi (yuqoriga chiqaradi).

---

## 3. Pagination: `from/size` vs `search_after`

### `from / size` muammosi (Chuqur pagination)

Oddiy pagination:
```json
GET /products/_search
{
  "from": 20,
  "size": 10
}
```

Agar siz `from: 10000, size: 10` so'rasangiz va indeksda 5 ta shard bo'lsa:
1. Har bir shard o'zidan **10,010 ta** eng mos hujjatni saralab, coordinator node'ga yuboradi.
2. Coordinator node jami `5 * 10,010 = 50,050` ta hujjatni RAM'da birlashtirib saralaydi va oxirgi 10 tasini qaytaradi.

Bu CPU va RAM ni tezda tugatadi. Shu sababli OpenSearch default holatda `index.max_result_window = 10000` limitini qo'ygan (`from + size > 10000` bo'lsa xato beradi). Bu limitni shunchaki oshirib qo'yish klasterda OutOfMemory (OOM) keltirib chiqaradi.

### Yechim: `search_after` (Cursor-based Pagination)

Chuqur sahifalash yoki cheksiz skroll (infinite scroll) uchun `search_after` ishlatiladi. U oldingi sahifadagi oxirgi hujjatning `sort` qiymatlaridan foydalanadi.

**Muhim:** `sort` ichida albatta unikal maydon (masalan, `_id` yoki `id`) bo'lishi shart, aks holda bir xil `price` yoki `created_at` ga ega hujjatlar sahifalar orasida tushib qolishi yoki takrorlanishi mumkin.

1-so'rov:
```json
GET /products/_search
{
  "size": 20,
  "sort": [
    { "created_at": "desc" },
    { "_id": "asc" }
  ]
}
```
Oxirgi hujjatning javobidagi `sort` qiymati: `[1714521600000, "prod_981"]`.

2-so'rov:
```json
GET /products/_search
{
  "size": 20,
  "search_after": [1714521600000, "prod_981"],
  "sort": [
    { "created_at": "desc" },
    { "_id": "asc" }
  ]
}
```

Agar sahifalash paytida indeksga yangi hujjatlar qo'shilib tursa va natija siljib ketmasligi kerak bo'lsa, **Point in Time (PIT)** bilan `search_after` ishlatiladi. Katta hajmdagi eksportlar uchun esa `scroll` API o'rniga ham aynan `PIT + search_after` tavsiya etiladi.

---

Oldingi bo'lim: [Bo'lim 2: Mapping, Analyzers va Tokenizers (Lotin/Kirill/Autocomplete)](02-mapping-analyzers.md)  
Keyingi bo'lim: [Bo'lim 4: Aggregations, Highlighting va Relevance Tuning](04-aggregations-relevance.md)
