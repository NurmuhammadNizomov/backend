# Bo'lim 6: Distributed Locks (`SET NX PX`, Redlock) va Pub/Sub vs Streams

Bir nechta microservice instance'lari umumiy resursga (masalan, bitta buyurtmani to'lash yoki cron jobni faqat bitta podda ishlatish) murojaat qilganda **Distributed Lock** kerak bo'ladi.

---

## 1. Bitta Redis Node bilan Distributed Lock (`SET NX PX`)

Lock olish atomik bo'lishi shart (`SETNX` + `EXPIRE` ni alohida chaqirish xato, chunki orasida jarayon o'lsa lock abadiy qolib ketadi).

```bash
SET lock:order:991 "worker-uuid-123" NX PX 30000
```
- `NX`: Faqat kalit mavjud bo'lmasa yozadi.
- `PX 30000`: 30 sekunddan keyin avtomatik o'chadi (deadlock oldini olish).
- Qiymat (`"worker-uuid-123"`): Har bir worker uchun unikal tasodifiy token.

### Xavfsiz Unlock (Lua)
Nega oddiy `DEL lock:order:991` qilish xavfli?
Tasavvur qiling:
1. Worker A lock oldi (TTL 30s).
2. Worker A da GC pause yoki sekin tarmoq tufayli ish 35s cho'zildi.
3. 30-sekundda lock TTL tugadi, Worker B lock oldi.
4. 35-sekundda Worker A ishini tugatib `DEL lock:order:991` qilsa, u Worker B ning lockini o'chirib yuboradi!

Shuning uchun unlock faqat token mos kelsagina Lua orqali atomik bajariladi:
```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
  return redis.call("DEL", KEYS[1])
else
  return 0
end
```

---

## 2. Redlock Algoritmi va Martin Kleppmann Tanqidi

Bitta Redis node o'lsa (yoki Master->Replica async replication paytida lock hali replica'ga yetib bormagan bo'lsa), ikkita mijoz bir vaqtda lock olib qolishi mumkin.

**Redlock** (Antirez taklif qilgan):
- 5 ta mustaqil Redis Master node olinadi (replication yo'q).
- Mijoz bir xil token va TTL bilan barcha 5 node'dan ketma-ket lock so'raydi.
- Agar kamida `N/2 + 1` (ya'ni 3 ta) node'dan lock olinsa va ketgan vaqt TTL dan kichik bo'lsa, lock muvaffaqiyatli hisoblanadi.

### Martin Kleppmann tanqidi va Fencing Tokens
Distributed systems tadqiqotchisi Martin Kleppmann Redlock'ni tanqid qilgan:
1. Agar mijozda **GC Pause** (Stop-The-World) yoki OS scheduling kechikishi bo'lsa, lock muddati tugab boshqa mijoz lock oladi, birinchi mijoz esa uyg'onib hali o'zini lock egasi deb o'ylab bazaga yozaveradi.
2. Redlock tizim soatlariga (`clock drift`) tayanadi.

**Yechim: Fencing Token**
Lock servisi har bir lock berishda monotonik oshib boruvchi son (**fencing token**: 33, 34, 35...) berishi kerak. Asosiy baza (PostgreSQL yoki Storage) esa oxirgi ko'rilgan tokenni saqlaydi (`WHERE last_token < 34`) va eski token (33) bilan kelgan so'rovni rad etadi.
**Qoida:** Agar lock faqat samaradorlik (efficiency — bir ishni ikki marta qilmaslik) uchun bo'lsa, bitta Redis `SET NX PX` yetarli. Agar qat'iy correctness (masalan, ikki marta pul yechmaslik) kerak bo'lsa, DB transactions / idempotency key / etcd / ZooKeeper fencing bilan ishlatiladi.

---

## 3. Pub/Sub vs Redis Streams

### Redis Pub/Sub (`PUBLISH`, `SUBSCRIBE`)
"Fire-and-forget" modeli:
- Xabar yuborilgan paytda ulangan barcha subscriberlar xabarni oladi.
- **Saqlanmaydi**: Subscriber 1 sekundga uzilib qolsa, shu vaqtdagi xabarlar abadiy yo'qoladi.
- **Fan-out**: Bitta xabarni barcha subscriberlar oladi (load balancing qilib bo'lmaydi).
- Ishlatilishi: real-time chat, WebSocket serverlar orasida xabar tarqatish (Socket.IO Redis adapter), kesh invalidatsiya signali.

### Redis Streams (`XADD`, `XREADGROUP`)
- Xabarlar xotirada saqlanadi (`MAXLEN ~ 100000` bilan cheklash mumkin).
- Consumer Group orqali bitta xabarni faqat bitta worker oladi (load balancing).
- `XACK` bilan tasdiqlash va crash bo'lgan worker xabarlarini `XAUTOCLAIM` bilan qayta ishlash bor.
- Ishlatilishi: engil task queue, event sourcing, notification pipeline.

---

Keyingi bo'lim: [Bo'lim 7: Replication, Redis Sentinel va Redis Cluster (Hash Slots 16384)](07-sentinel-cluster.md)
