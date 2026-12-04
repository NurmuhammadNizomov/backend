# Bo'lim 4: Aggregations, Highlighting va Relevance Tuning

Qidiruv tizimida natijalarni topishning o'zi yetarli emas: eng to'g'ri mahsulot yoki maqola birinchi o'rinda chiqishi, yonida esa foydalanuvchi uchun filtrlar (facetlar: brendlar, narx diapazonlari) ko'rinishi kerak.

---

## 1. BM25 Scoring Formulasi va `boost` Berish

OpenSearch'da relevance score (`_score`) default holatda **BM25** (Best Matching 25) algoritmi bilan hisoblanadi. BM25 uchta asosiy omilga tayanadi:

1. **Term Frequency (TF):** Qidirilgan so'z hujjat ichida necha marta uchragan (lekin ma'lum chegaradan keyin ta'siri to'yinadi — 100 marta yozilgan so'z 10 marta yozilganidan 10 barobar muhim bo'lib ketmaydi).
2. **Inverse Document Frequency (IDF):** So'z butun indeks bo'yicha qanchalik kamyob? Masalan, `"telefon"` so'zi minglab mahsulotda bor (IDF past), `"magsafe"` esa kam (IDF yuqori), shuning uchun `"magsafe"` topilgan hujjat yuqoriroq ball oladi.
3. **Field Length Norm:** Qisqa maydonda topilgan so'z uzun maydondagidan qimmatroq. Masalan, 3 ta so'zli `title` da `"iphone"` uchrashi 500 ta so'zli `description` da uchrashidan yuqori baholanadi.

### Field Boosting (`^`)

Ko'pincha mahsulot nomi (`title`) tavsifidan (`description`) muhimroq bo'lishi kerak. `multi_match` da `^` orqali vazn (boost) beriladi:

```json
GET /products/_search
{
  "query": {
    "multi_match": {
      "query": "simsiz quloqchin",
      "fields": ["title^3", "brand^2", "description"]
    }
  }
}
```
Bu yerda `title` dan topilgan moslik `description` dagiga nisbatan 3 barobar kuchliroq ta'sir qiladi.

Agar yangi mahsulotlarni yoki reytingi balandlarini yuqoriga chiqarish kerak bo'lsa, **`function_score`** ishlatiladi (masalan, `rating` yoki `sales_count` ni `_score` ga qo'shish).

---

## 2. Highlighting (Qidirilgan So'zni Ajratib Ko'rsatish)

Foydalanuvchiga so'z matnning qaysi qismidan topilganini ko'rsatish uchun `highlight` qo'shiladi:

```json
GET /articles/_search
{
  "query": {
    "match": { "body": "opensearch index" }
  },
  "highlight": {
    "pre_tags": ["<mark>"],
    "post_tags": ["</mark>"],
    "fields": {
      "body": {
        "fragment_size": 150,
        "number_of_fragments": 2
      }
    }
  }
}
```

---

## 3. Bucket va Metric Aggregations

OpenSearch qidiruv natijalari bilan bir vaqtning o'zida SQL'dagi `GROUP BY`, `SUM`, `AVG` kabi agregatsiyalarni ham hisoblab bera oladi.

- **Bucket aggregations:** Hujjatlarni guruhlarga bo'ladi (`terms`, `date_histogram`, `range`).
- **Metric aggregations:** Guruh ichidagi sonli qiymatlarni hisoblaydi (`avg`, `min`, `max`, `sum`, `cardinality`).

### Misol: E-commerce Faceted Search (Filtrlar paneli)

`"smartfon"` qidiruvi bilan birga: har bir brendda nechta mahsulot borligi va o'rtacha narxi, hamda kunlik qo'shilganlar statistikasi:

```json
GET /products/_search
{
  "size": 20,
  "query": {
    "match": { "title": "smartfon" }
  },
  "aggs": {
    "by_brand": {
      "terms": {
        "field": "brand.keyword",
        "size": 10
      },
      "aggs": {
        "avg_price": {
          "avg": { "field": "price" }
        }
      }
    },
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          { "to": 300 },
          { "from": 300, "to": 800 },
          { "from": 800 }
        ]
      }
    },
    "daily_added": {
      "date_histogram": {
        "field": "created_at",
        "calendar_interval": "day"
      }
    }
  }
}
```

**Diqqat:** Agar sizga faqat agregatsiya kerak bo'lib, hujjatlarning o'zi kerak bo'lmasa, `"size": 0` qo'ying. Aks holda OpenSearch bekorga top 10 hujjatning `_source` qismini ham yig'ib qaytaradi.

Shuningdek, `terms` agregatsiyasida `shard_size` tushunchasi bor: har bir shard o'zining top N natijasini yuboradi. Agar ma'lumotlar shardlar orasida notekis taqsimlangan bo'lsa, umumiy top 10 da kichik xatolik (`doc_count_error_upper_bound`) bo'lishi mumkin. Aniqlik kerak bo'lganda `shard_size` ni oshirish mumkin.

---

Oldingi bo'lim: [Bo'lim 3: Query DSL — match, term, bool, fuzzy va Pagination](03-query-dsl.md)  
Keyingi bo'lim: [Bo'lim 5: PostgreSQL → OpenSearch Sinxronizatsiyasi (Outbox & Bulk API)](05-sync-bulk.md)
