# Bo'lim 2: Data Structures: Ichki Tuzilishi va Time Complexity

Redis oddiy kalit-qiymat ombori emas, balki ma'lumotlar tuzilmalari serveri (data structures server). Har bir tur xotira va tezlik o'rtasidagi balans uchun bir nechta ichki encoding'larga ega.

---

## 1. String va SDS (Simple Dynamic String)

C tilidagi oddiy string (`char*`) `\0` (null terminator) bilan tugaydi, uzunlikni bilish `O(N)` va binary ma'lumot (masalan, JPEG yoki Protobuf) saqlay olmaydi. Redis o'zining **SDS** tuzilmasini ishlatadi:
- Uzunlik (`len`) alohida maydonda saqlanadi (`STRLEN` operatsiyasi `O(1)`).
- Binary-safe: ichida `\0` bayti bo'lishi mumkin (maksimal hajm 512 MB).
- Buffer overflow'dan himoyalangan va xotirani oldindan ajratadi (pre-allocation).

Encoding'lar (`OBJECT ENCODING key` bilan ko'rish mumkin):
- `int`: Agar qiymat 64-bitli butun son bo'lsa (`SET counter 100`).
- `embstr`: 44 baytgacha bo'lgan qisqa stringlar (bitta `malloc` bilan metadata va qiymat yonma-yon yotadi, CPU cache friendly).
- `raw`: 44 baytdan katta stringlar.

---

## 2. Hash (`listpack` vs `hashtable`)

Hash bitta kalit ostida ko'p field-value juftliklarini saqlaydi (masalan, foydalanuvchi profili).

- Kichik Hash'lar (`hash-max-listpack-entries 512`, `hash-max-listpack-value 64`) **listpack** (avvalgi Redis versiyalarida `ziplist`) ko'rinishida ketma-ket xotira blokida saqlanadi. Bu pointer xotirasini keskin tejaydi.
- Chegaradan oshganda avtomatik **hashtable** (`O(1)` lookup) ga o'tadi.

```bash
HSET user:42 name "Sardor" role "admin" login_count 5
HINCRBY user:42 login_count 1
HGETALL user:42
```

Agar millionlab kichik obyektlarni JSON string qilib saqlash o'rniga Hash (yoki 1000 tadan bucket Hash) qilib saqlasangiz, RAM sarfi 2-4 baravar kamayishi mumkin.

---

## 3. List, Set va Sorted Set (ZSET)

### List (`listpack` / `quicklist`)
Ikki tomonlama bog'langan ro'yxat (doubly-linked list) va listpack gibridi (`quicklist`).
- `LPUSH`, `RPUSH`, `LPOP`, `RPOP`: `O(1)`
- `LRANGE key 0 50`: `O(S+N)` (boshidan yoki oxiridan yaqin bo'lsa tez, o'rtadan `LINDEX` sekin `O(N)`).
- Ishlatilishi: oddiy navbatlar (queue), oxirgi 100 ta faoliyat lenti (`LPUSH` + `LTRIM 0 99`).

### Set (`intset` / `listpack` / `hashtable`)
Unikal elementlar to'plami.
- Agar barcha elementlar butun son bo'lsa (masalan, ID lar), `intset` ishlatiladi — xotirani juda kam yeydi.
- `SADD`, `SREM`, `SISMEMBER`: `O(1)`
- `SINTER`, `SUNION`, `SDIFF`: `O(N*M)` — katta setlarda ehtiyot bo'lish kerak.

### Sorted Set (ZSET) va Skip List
Har bir unikal elementga `score` (float64) biriktiriladi va elementlar `score` bo'yicha tartiblanadi.
Ichki tuzilishi ikki strukturadan iborat:
1. **Hash Table**: `member -> score` ni `O(1)` da topish uchun (`ZSCORE`).
2. **Skip List**: Ko'p qavatli bog'langan ro'yxat. Qidiruv, qo'shish (`ZADD`) va o'chirish (`ZREM`) o'rtacha `O(log N)` vaqt oladi. Range query (`ZRANGEBYSCORE`) ham `O(log N + M)` da ishlaydi.

Nega B-Tree yoki Red-Black Tree emas, aynan Skip List?
- Range query (`ZRANGE`) qilish B-Tree/Skip List'da oson, Red-Black Tree'ga qaraganda balanslash kodi sodda va lock-free/concurrent o'qishlarga moslashishi oson.

Ishlatilishi: Leaderboard, Delayed Queue (score = unix timestamp), Sliding Window Rate Limiter.

---

## 4. HyperLogLog, Bitmap va Geospatial

### HyperLogLog (`PFADD`, `PFCOUNT`)
Unikal elementlar sonini (cardinality) taxminiy hisoblash uchun probabilistik struktura.
- Xotira hajmi qat'iy **12 KB** (hatto milliardlab unikal element uchun ham).
- Standart xatolik darajasi ~0.81%.
- `PFADD` va `PFCOUNT` `O(1)` (bir nechta HLL ni `PFMERGE` qilish mumkin).
- Kunlik unikal tashrif buyuruvchilarni (`DAU`) hisoblash uchun ideal.

### Bitmap (`SETBIT`, `GETBIT`, `BITCOUNT`, `BITOP`)
String ustidagi bit darajasidagi operatsiyalar.
Agar 10 million foydalanuvchi bor bo'lsa, ularning "bugun online bo'ldi" bayrog'ini saqlash uchun `10_000_000 / 8 = 1.25 MB` xotira yetadi.

```bash
# User ID 1042 bugun kirdi
SETBIT dau:2026-11-27 1042 1
# Jami kirganlar soni
BITCOUNT dau:2026-11-27
```

### Geospatial (`GEOADD`, `GEOSEARCH`)
Aslida ZSET ustiga qurilgan (koordinatalar 52-bitli **Geohash** ga aylantirilib `score` sifatida saqlanadi).
Taksi ilovalarida haydovchining joriy koordinatasini yangilash va 3 km radiusdagi bo'sh haydovchilarni topish uchun ishlatiladi:

```bash
GEOADD drivers:tashkent 69.2401 41.2995 driver:101
GEOSEARCH drivers:tashkent FROMLONLAT 69.2450 41.3000 BYRADIUS 3 km ASC COUNT 10
```

---

## 5. Redis Streams (`XADD`, `XREADGROUP`)

Redis 5.0 da qo'shilgan append-only log strukturasi (Kafka'ga o'xshash g'oya, lekin RAM ichida).
Oddiy Pub/Sub dan farqi: xabarlar xotirada saqlanadi, consumer uzilib qolsa ham keyin o'qib oladi va **Consumer Group** orqali yukni workerlar orasida taqsimlash mumkin.

```bash
# Xabar qo'shish (* — avtomatik timestamp-seq ID beradi)
XADD orders:stream * order_id "991" amount "150000"

# Consumer group yaratish
XGROUP CREATE orders:stream billing_group $ MKSTREAM

# Group ichidagi worker xabar olishi (>) — faqat yangi yetkazilmagan xabarlar
XREADGROUP GROUP billing_group worker-1 COUNT 10 BLOCK 5000 STREAMS orders:stream >

# Qayta ishlangandan keyin tasdiqlash (ACK)
XACK orders:stream billing_group 1732700000000-0
```

Agar worker xabarni olib crash bo'lsa, xabar **PEL (Pending Entries List)** da qoladi. Boshqa worker `XAUTOCLAIM` orqali uni olib qayta ishlashi mumkin.

---

Keyingi bo'lim: [Bo'lim 3: Persistence (RDB vs AOF), Eviction Policies va Memory Optimizatsiya](03-persistence-eviction.md)
