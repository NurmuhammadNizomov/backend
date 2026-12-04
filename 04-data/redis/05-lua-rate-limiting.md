# Bo'lim 5: Atomicity: Transactions (`MULTI/EXEC`), Lua Scripting va Rate Limiting

Redis bitta oqimda ishlashi har bir alohida buyruqni atomik qiladi. Lekin "o'qish -> tekshirish -> yozish" (read-modify-write) kabi bir nechta buyruqdan iborat operatsiyalarda race condition yuz beradi.

---

## 1. `MULTI / EXEC` va `WATCH`

`MULTI` buyrug'i tranzaksiyani boshlaydi. Keyingi buyruqlar darhol bajarilmaydi, navbatga (`QUEUED`) yig'iladi va `EXEC` chaqirilganda barchasi ketma-ket uzluksiz bajariladi.

Muhim farq: **Redis tranzaksiyasida rollback yo'q!** Agar `EXEC` ichidagi 3-buyruq runtime xato bersa (masalan, string ustida `INCR`), 1, 2 va 4-buyruqlar baribir bajariladi.

### Optimistic Locking (`WATCH`)
Agar siz balansni tekshirib pul yechmoqchi bo'lsangiz:

```text
WATCH balance:user1
val = GET balance:user1
# Ilova kodida tekshiramiz: val >= 100
MULTI
DECRBY balance:user1 100
EXEC
```

Agar `WATCH` va `EXEC` orasida boshqa mijoz `balance:user1` ni o'zgartirsa, `EXEC` `nil` qaytaradi (tranzaksiya bekor qilinadi) va ilova qayta urinishi (retry) kerak bo'ladi. Yuqori raqobat (high contention) paytida `WATCH` ko'p retry keltirib chiqaradi.

---

## 2. Lua Scripting (`EVAL`, `EVALSHA`)

Lua skripti Redis serverining o'zida main thread ichida bajariladi. Skript ishlayotgan paytda boshqa hech qanday buyruq aralasha olmaydi. Bu uni `MULTI/EXEC` + `WATCH` dan kuchliroq qiladi:
- Shartli mantiq (`if/else`), sikllar yozish mumkin.
- Tarmoq RTT bir martagacha qisqaradi.
- Retry kerak emas, chunki to'liq atomik.

### `EVALSHA` va Skript Keshlash
Har safar katta Lua matnini tarmoqdan yuborish o'rniga, `SCRIPT LOAD` bilan skript serverga yuklanadi va SHA1 hash olinadi. Keyin `EVALSHA <sha1> <numkeys> ...` chaqiriladi (`ioredis` dagi `defineCommand` buni avtomatik qiladi).

**Muhim qoida:** Barcha ishlatiladigan kalitlarni `KEYS[1]`, `KEYS[2]` orqali uzating, Lua ichida kalit nomini hardcode qilmang. Redis Cluster kalitlar qaysi slotda ekanini aynan `KEYS` massividan aniqlaydi.
Shuningdek, Lua skripti uzoq ishlamasligi kerak (`lua-time-limit` default 5000ms), aks holda butun Redis qotib qoladi.

---

## 3. Production Misol: Sliding Window Rate Limiter (Lua)

Fixed Window (`INCR` + `EXPIRE`) muammosi: 59-sekundda 100 ta so'rov, 01-sekundda yana 100 ta so'rov kelib, 2 sekundda 200 ta so'rov o'tib ketishi mumkin.

**Sliding Window Log** (`ZSET` + Lua) bu muammoni hal qiladi:

```lua
-- KEYS[1]: rate_limit:user:42
-- ARGV[1]: joriy vaqt (ms)
-- ARGV[2]: oyna davomiyligi (ms), masalan 60000
-- ARGV[3]: limit, masalan 100
-- ARGV[4]: unikal request ID (masalan UUID yoki timestamp-rand)

local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local member = ARGV[4]

-- 1. Oynadan chiqib ketgan eski yozuvlarni o'chirish
redis.call('ZREMRANGEBYSCORE', key, 0, now - window)

-- 2. Joriy oynadagi so'rovlar sonini sanash
local count = redis.call('ZCARD', key)

if count < limit then
  redis.call('ZADD', key, now, member)
  redis.call('PEXPIRE', key, window)
  return 1 -- Ruxsat berildi
else
  return 0 -- Limit oshdi (429 Too Many Requests)
end
```

### Token Bucket vs Sliding Window Log
- **Sliding Window Log** (`ZSET`): Har bir so'rovni saqlaydi. Agar limit sekundiga 10 000 bo'lsa, ZSET xotirani ko'p yeydi.
- **Token Bucket** (Hash + Lua): Faqat `tokens` va `last_refill` nomli 2 ta sonni saqlaydi (`O(1)` xotira), burst trafikka moslashuvchan. Yuqori limitlarda Token Bucket afzal.

---

Keyingi bo'lim: [Bo'lim 6: Distributed Locks (`SET NX PX`, Redlock) va Pub/Sub vs Redis Streams](06-locks-streams.md)
