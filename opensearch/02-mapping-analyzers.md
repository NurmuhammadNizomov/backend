# Bo'lim 2: Mapping, Analyzers va Tokenizers (Lotin/Kirill/Autocomplete)

OpenSearch'da jadval sxemasi **Mapping** deyiladi. Agar mapping'ni oldindan belgilamasangiz, OpenSearch birinchi kelgan hujjatga qarab maydon turlarini o'zi taxmin qiladi (Dynamic Mapping). Production'da bu xavfli, chunki bitta noto'g'ri tip butun indeksni buzishi mumkin.

---

## 1. `text` vs `keyword` Maydonlari

String qiymatlar OpenSearch'da ikki xil saqlanishi mumkin:

- **`text`:** Matn analyzer'dan o'tadi (kichik harfga tushiriladi, so'zlarga bo'linadi). Full-text qidiruv (`match`) uchun ishlatiladi. `sort` yoki `aggs` (agregatsiya) uchun **ishlatilmaydi**.
- **`keyword`:** Matn bo'linmasdan, boricha bitta token sifatida saqlanadi. Aniq filtr (`term`), saralash (`sort`) va agregatsiyalar (`terms`) uchun ishlatiladi.

Ko'pincha bitta maydon uchun ikkalasi ham kerak bo'ladi (multi-fields):

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      },
      "category": { "type": "keyword" },
      "price": { "type": "integer" }
    }
  }
}
```
Endi qidiruvda `title` maydonidan, aniq saralash yoki exact match uchun `title.keyword` dan foydalanish mumkin.

---

## 2. Analyzer Zanjiri: Character Filter → Tokenizer → Token Filter

Matn indeksga yozilayotganda ham, qidiruv so'rovi kelganda ham **Analyzer** dan o'tadi. Analyzer 3 bosqichdan iborat:

1. **Character Filter** (matnni tokenlarga bo'lishdan oldin tozalaydi): masalan, `html_strip` HTML teglarni olib tashlaydi, `mapping` esa belgilarni almashtiradi (masalan, o'zbekcha `o'` va `oʻ` ni bir xil ko'rinishga keltirish).
2. **Tokenizer** (matnni bo'laklarga ajratadi): masalan, `standard` bo'shliq va tinish belgilari bo'yicha so'zlarga bo'ladi.
3. **Token Filter** (har bir tokenni o'zgartiradi): `lowercase`, `asciifolding`, `stop` (artikl/bog'lovchilarni olib tashlash), `edge_ngram`.

```text
"<b>Oʻzbekiston</b> — Toshkent"
   | (char_filter: html_strip + apostrophe normalize)
"O'zbekiston — Toshkent"
   | (tokenizer: standard)
["O'zbekiston", "Toshkent"]
   | (token_filter: lowercase)
["o'zbekiston", "toshkent"]
```

### Lotin va Kirill (yoki har xil apostrof) muammosini hal qilish

O'zbek tilidagi qidiruvda foydalanuvchilar `o'`, `oʻ`, `o‘`, `o’` kabi har xil apostrof belgilarini yozishadi. `char_filter` da `mapping` ishlatib barchasini yagona belgiga (yoki bo'sh joyga) keltirish mumkin. Agar Lotin va Kirill aralash bo'lsa, maxsus synonym yoki transliteratsiya filtri qo'yiladi.

---

## 3. Edge N-gram bilan Tezkor Autocomplete Qurish

Foydalanuvchi qidiruv satriga `"iph"` yozganda `"iPhone 15"` chiqishi uchun oddiy `standard` analyzer yetarli emas, chunki indeksda `"iphone"` butun so'z bo'lib turibdi. `wildcard` (`*iph*`) esa juda sekin.

To'g'ri yechim — **Edge N-gram** token filtri:
- **Index analyzer:** so'zni prefikslarga bo'ladi (`"iphone"` -> `"i"`, `"ip"`, `"iph"`, `"ipho"`, `"iphon"`, `"iphone"`).
- **Search analyzer:** `standard` qoladi! Agar qidiruvda ham edge_ngram ishlatsangiz, `"iph"` so'zi `"i"`, `"ip"`, `"iph"` ga bo'linib, `"i"` harfi bilan boshlanadigan hamma narsani topib keladi.

```json
PUT /autocomplete_products
{
  "settings": {
    "analysis": {
      "filter": {
        "autocomplete_filter": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 15
        }
      },
      "analyzer": {
        "autocomplete_index": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "autocomplete_filter"]
        },
        "autocomplete_search": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "autocomplete_index",
        "search_analyzer": "autocomplete_search"
      }
    }
  }
}
```

### Tekshirish uchun `_analyze` API

Mapping yaratishdan oldin analyzer qanday tokenlar chiqarishini tekshirib olish mumkin:

```json
POST /autocomplete_products/_analyze
{
  "analyzer": "autocomplete_index",
  "text": "iPhone 15"
}
```

---

Oldingi bo'lim: [Bo'lim 1: Inverted Index, Shardlar va Replikalar](01-inverted-index-shards.md)  
Keyingi bo'lim: [Bo'lim 3: Query DSL — match, term, bool, fuzzy va Pagination](03-query-dsl.md)
