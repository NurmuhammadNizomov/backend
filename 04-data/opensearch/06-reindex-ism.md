# Bo'lim 6: Index Alias, Zero-Downtime Reindex va ILM/ISM

OpenSearch'da mavjud maydonning tipini (`text` → `keyword`), analyzer'ini yoki primary shardlar sonini o'zgartirib bo'lmaydi. Buning uchun yangi indeks yaratib, ma'lumotlarni ko'chirish (`_reindex`) kerak bo'ladi. Agar ilova to'g'ridan-to'g'ri indeks nomiga ulangan bo'lsa, bu jarayonda downtime yuzaga keladi.

---

## 1. Index Alias Orqali Zero-Downtime Reindex

**Index Alias** — indeksga beriladigan virtual nom (symlink ga o'xshash). Ilova kodida hech qachon aniq indeks nomi (`products_v1`) yozilmaydi, har doim alias nomi (`products`) ishlatiladi.

Zero-downtime migratsiya bosqichlari:

1. Dastlab `products` alias'i `products_v1` ga qaragan bo'ladi:
```json
POST /_aliases
{
  "actions": [
    { "add": { "index": "products_v1", "alias": "products" } }
  ]
}
```

2. Yangi mapping yoki shard sozlamalari bilan `products_v2` indeksi yaratiladi (bulk tezligi uchun `refresh_interval: "-1"` va `number_of_replicas: 0` qo'yish mumkin).

3. `_reindex` API orqali ma'lumot `v1` dan `v2` ga ko'chiriladi:
```json
POST /_reindex?wait_for_completion=false
{
  "source": { "index": "products_v1" },
  "dest": { "index": "products_v2" }
}
```
(`wait_for_completion=false` katta indekslarda HTTP timeout bo'lmasligi uchun task ID qaytaradi; jarayonni `GET /_tasks/<task_id>` orqali kuzatasiz.)

4. Ko'chirish tugagach, `products_v2` da `refresh_interval: "1s"` va `number_of_replicas: 1` tiklanadi.

5. Alias **bitta atomik so'rov**da `v1` dan `v2` ga o'tkaziladi:
```json
POST /_aliases
{
  "actions": [
    { "remove": { "index": "products_v1", "alias": "products" } },
    { "add": { "index": "products_v2", "alias": "products" } }
  ]
}
```
Bu operatsiya atomik bo'lgani uchun foydalanuvchilar bir millisekund ham xatolik yoki bo'sh natija ko'rishmaydi. Tekshiruvdan keyin `products_v1` ni o'chirish mumkin.

*Eslatma:* Agar reindex paytida `v1` ga yangi o'zgarishlar yozilib turgan bo'lsa, delta o'zgarishlarni `updated_at` bo'yicha qayta reindex qilish yoki dual-write davrida ikkalasiga yozib turish kerak.

---

## 2. Index State Management (ISM) — Loglarni Boshqarish

Loglar (`logs-2026.05.01`) va metrikalar cheksiz o'sib boradi. Ularni qo'lda o'chirish o'rniga OpenSearch'ning **ISM (Index State Management)** (Elasticsearch'da ILM) siyosati ishlatiladi.

Odatiy hayot sikli:
- **Hot:** Yangi loglar yoziladi (SSD node'larda). Indeks hajmi 50 GB ga yetganda yoki 1 kun o'tganda **Rollover** qilinib yangi indeks ochiladi (`logs-000001` -> `logs-000002`).
- **Warm / Cold:** Eski indekslar read-only qilinadi, segmentlar birlashtiriladi (`force_merge`), replikalar kamaytiriladi yoki arzon node'larga o'tkaziladi.
- **Delete:** 30 kundan keyin indeks avtomatik o'chiriladi.

### ISM Policy Misoli

```json
PUT _plugins/_ism/policies/logs_lifecycle
{
  "policy": {
    "description": "Log indekslarini 30 kundan keyin o'chirish",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "actions": [
          {
            "rollover": {
              "min_size": "50gb",
              "min_index_age": "1d"
            }
          }
        ],
        "transitions": [
          {
            "state_name": "warm",
            "conditions": { "min_index_age": "7d" }
          }
        ]
      },
      {
        "name": "warm",
        "actions": [
          { "read_only": {} },
          { "replica_count": { "number_of_replicas": 0 } }
        ],
        "transitions": [
          {
            "state_name": "delete",
            "conditions": { "min_index_age": "30d" }
          }
        ]
      },
      {
        "name": "delete",
        "actions": [
          { "delete": {} }
        ]
      }
    ]
  }
}
```

Shunday qilib, disk to'lib qolishi (cluster read-only block ga tushib qolishi) muammosi oldi olinadi.

---

Oldingi bo'lim: [Bo'lim 5: PostgreSQL → OpenSearch Sinxronizatsiyasi (Outbox & Bulk API)](05-sync-bulk.md)  
Keyingi qadam: [Interview Savollari](interview/00-index.md)
