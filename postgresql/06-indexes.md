# Bo'lim 6: Index Turlari: B-Tree, Hash, GIN, GiST, BRIN

Indeks: bu jadvalning barcha sahifalarini ketma-ket o'qib chiqmasdan (Sequential Scan) kerakli qatorlarni tez topish uchun alohida saqlanadigan ma'lumot strukturasi. PostgreSQL da vazifaga qarab bir nechta turdagi indekslar mavjud. Noto'g'ri indeks turi tanlansa, u umuman ishlamaydi yoki yozishni sekinlashtiradi.

---

## 1. B-Tree (Standart Index)

`CREATE INDEX` yozilganda sukut bo'yicha **B-Tree** (Balanced Tree, aslida Lehman-Yao B+-Tree) yaratiladi. Barcha ma'lumotlar saralangan holda **Leaf** (barg) sahifalarida saqlanadi, **Root** va **Branch** sahifalari esa yo'naltiruvchi sifatida ishlaydi.

```
                  [ Root Page ]
                 /      |      \
         [Branch 1] [Branch 2] [Branch 3]
          /     \
    [Leaf 1] <-> [Leaf 2] <-> [Leaf 3]  (Ikki tomonlama bog'langan)
       |
       v
    Heap Table (ctid orqali)
```

- **Qidiruv murakkabligi:** $O(\log N)$. 100 million qatorli jadvalda daraxt balandligi odatda 3-4 qatlam bo'ladi. Ya'ni istalgan qatorni topish uchun bor-yo'g'i 3-4 ta indeks sahifasini o'qish yetarli.
- **Qo'llab-quvvatlaydigan operatorlar:** `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `IN`, `IS NULL`, `IS NOT NULL`.
- **Saralash (`ORDER BY`):** Barg sahifalari o'zaro ikki tomonlama bog'langan (doubly linked list) bo'lgani uchun `ORDER BY col ASC/DESC` da qo'shimcha sort qilish shart bo'lmaydi.
- **Matn qidiruvi:** `LIKE 'abc%'` (boshidan boshlansa) ishlaydi, agar `text_pattern_ops` operatori bilan yoki `C` locale da yaratilgan bo'lsa. `LIKE '%abc%'` da esa B-Tree ishlamaydi.

---

## 2. Hash Index

Faqat tenglik (`=`) operatorini qo'llab-quvvatlaydi. Qiymatdan 32-bitli hash hisoblab, mos bucket ga yozadi ($O(1)$ qidiruv).
- PostgreSQL 10 gacha Hash indekslar WAL ga yozilmagan (crash-safe emas edi). **PostgreSQL 10+ dan boshlab to'liq WAL-logged** va xavfsiz.
- Uzun `UUID` yoki `URL` kabi ustunlarda tenglik qidiruvi uchun Hash indeks B-Tree dan kichikroq bo'lishi mumkin.
- Kamchiligi: Range (`>`, `<`) va `ORDER BY` ni qo'llab-quvvatlamaydi, shuningdek `UNIQUE` cheklov qo'yib bo'lmaydi.

```sql
CREATE INDEX idx_sessions_token_hash ON sessions USING hash (token);
```

---

## 3. GIN (Generalized Inverted Index)

Oddiy B-Tree bitta katakdagi bitta qiymatga mos keladi. Agar bitta qator ichida ko'plab elementlar bo'lsa (masalan: `TEXT[]` massiv, `JSONB` obyekt yoki katta matndagi so'zlar), **GIN** ishlatiladi. U har bir ichki elementni alohida kalit qilib, shu element uchragan qatorlar ro'yxatini (posting list) saqlaydi.

### Qo'llanilish sohalari
1. **JSONB:** `@>`, `?`, `?&`, `?|` operatorlari uchun.
   ```sql
   CREATE INDEX idx_events_payload ON events USING gin (payload);
   -- Yoki kichikroq va tezroq variant (faqat @> operatori uchun):
   CREATE INDEX idx_events_payload_ops ON events USING gin (payload jsonb_path_ops);
   ```
2. **Array:** `tags @> ARRAY['go', 'postgres']` yoki `tags && ARRAY['sql']`.
3. **Full-Text Search:** `tsvector @@ tsquery`.
4. **Fuzzy / `LIKE '%abc%'` qidiruv:** `pg_trgm` kengaytmasi bilan birga trigram GIN indeksi (`gin_trgm_ops`) yaratilsa, `ILIKE '%tashkent%'` ham indeksdan foydalanadi.

### GIN ning yashirin narxi (`fastupdate`)
GIN indeksini har bir `INSERT` da yangilash qimmat, chunki bitta JSONB da 50 ta kalit bo'lsa, daraxtning 50 ta joyini yangilashga to'g'ri keladi. Shuning uchun GIN sukut bo'yicha `fastupdate = on` rejimida ishlaydi: yangi yozuvlarni vaqtinchalik **Pending List** ga tashlaydi va list to'lganda (`gin_pending_list_limit`, default 4MB) hammasini birdan asosiy daraxtga qo'shadi. Bu ba'zida aynan list to'lgan paytdagi `INSERT` so'rovida kutilmagan sekinlashuv (latency spike) berishi mumkin.

---

## 4. GiST (Generalized Search Tree)

GiST: bu muvozanatli daraxt strukturasi bo'lib, qiymatlarni "o'rab turuvchi qutilar" (bounding boxes) orqali guruhlaydi. Bitta qiymat bir nechta shoxlarga tushishi mumkin (lossy index: topilgan nomzodlar heap dan qayta tekshiriladi).

### Qo'llanilish sohalari
1. **Geospatial (PostGIS):** Koordinatalar (`geometry`, `geography`) bilan "5 km radiusdagi haydovchilarni topish" (`ST_DWithin`).
2. **Range Types (`int4range`, `tstzrange`):** Vaqt oraliqlari kesishishini tekshirish (`&&`, `@>`).
3. **Exclusion Constraints:** Ikki bron (booking) vaqti bir xonada kesishib qolmasligini DB darajasida kafolatlash:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_bookings (
    room_id INT,
    during TSTZRANGE,
    EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
```

Bu cheklov tufayli bir xil `room_id` uchun kesishadigan vaqt oralig'ini `INSERT` qilishga urinish DB xatosi bilan to'xtatiladi.

---

## 5. BRIN (Block Range Index)

Juda katta (terabaytli) append-only jadvallarda (loglar, IoT sensorlar, tranzaksiyalar tarixi) B-Tree indeksi ham yuzlab gigabayt joy egallab, RAM ga sig'may qolishi mumkin.

**BRIN** har bir qatorni saqlamaydi. U jadvalning ketma-ket sahifalar blokini (standart `pages_per_range = 128`, ya'ni 1MB) olib, shu blokdagi faqat **`MIN` va `MAX`** qiymatni yozib qo'yadi.

```
Sahifa 0..127   -> min: 2026-01-01, max: 2026-01-02
Sahifa 128..255 -> min: 2026-01-02, max: 2026-01-03
Sahifa 256..383 -> min: 2026-01-03, max: 2026-01-05
```

- **Hajmi:** B-Tree dan **100-1000 barobar kichik**. 100GB lik jadval uchun BRIN indeksi bir necha megabayt bo'ladi.
- **Sharti:** Ma'lumotlar diskda **fizik tartibda (correlation ≈ 1.0)** joylashgan bo'lishi shart (masalan, `created_at` vaqt o'tishi bilan o'sib boradi). Agar `user_id` kabi tasodifiy qiymatga BRIN qo'yilsa, har bir blokda `min = 1, max = 1000000` bo'lib qoladi va indeks foydasiz bo'ladi.

```sql
CREATE INDEX idx_logs_created_brin ON audit_logs USING brin (created_at);
```

---

**Qisqacha tanlash jadvali:**

| Vazifa | Indeks turi |
| :--- | :--- |
| Oddiy qidiruv (`=`, `>`, `<`, `ORDER BY`) | **B-Tree** |
| JSONB, Array, Full-Text, `ILIKE '%x%'` | **GIN** |
| Geo-koordinatalar (PostGIS), Range overlap | **GiST** |
| Milliardlab qatorli log/vaqt jadvallari (`created_at`) | **BRIN** |

---

**Keyingi bo'lim:** [Bo'lim 7: Composite, Partial, Covering va Expression Indexes](07-advanced-indexes.md) | [Mundarija](00-index.md)
