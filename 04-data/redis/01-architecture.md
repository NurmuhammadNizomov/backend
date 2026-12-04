# Bo'lim 1: Redis Ichidan: Single-Threaded Model, RESP va Pipelining

Redis ko'pincha oddiy "in-memory key-value store" sifatida ko'riladi, lekin uning tezligi tasodifiy emas. Redis sekundiga yuz minglab so'rovlarni bitta asosiy oqim (main thread) orqali bajaradi, chunki operatsiyalar RAM ichida kechadi va kontekst almashinuvi (context switch) hamda lock xarajatlari yo'q.

---

## 1. Single-Threaded Event Loop va I/O Multiplexing

Redis'ning buyruqlarni bajaruvchi qismi (command execution engine) bitta oqimda ishlaydi. Bitta CPU yadrosi sekundiga millionlab oddiy RAM operatsiyalarini bajara oladi. Asosiy to'siq CPU emas, tarmoq I/O (network socket o'qish va yozish) hisoblanadi.

Redis bir vaqtning o'zida minglab TCP ulanishlarni kutish uchun OS darajasidagi I/O multiplexing mexanizmlaridan foydalanadi:
- Linux'da `epoll`
- macOS / BSD'da `kqueue`
- Solaris'da `evport`

Ishlash tartibi:
1. Mijozlar socket orqali so'rov yuboradi.
2. `aeEventLoop` (Redis'ning ichki event loop'i) `epoll_wait()` orqali o'qishga tayyor socketlarni yig'adi.
3. Har bir tayyor socketdan buyruq o'qiladi va bitta navbatga qo'yiladi.
4. Main thread buyruqlarni ketma-ket (sequential) bajaradi.
5. Javob socket write buffer'iga yoziladi.

Bitta oqim bo'lgani uchun:
- `INCR`, `HSET`, `LPUSH` kabi buyruqlar tabiiy ravishda atomik bajariladi.
- Mutex, spinlock yoki deadlock muammolari bo'lmaydi.
- Har qanday sekin buyruq (`O(N)` operatsiya katta to'plamda) butun serverni to'xtatib (block) qo'yadi.

### Redis 6+ Threaded I/O (Multi-threaded Network I/O)

Redis 6.0 dan boshlab tarmoqdan baytlarni o'qish va socketga yozish (socket read/write hamda RESP parsing) alohida I/O threadlarga berilishi mumkin (`io-threads 4`). Lekin buyruqlarni bajarish (execution) baribir bitta main thread'da qoladi.

```
[Client Sockets] ---> [I/O Threads: read & parse] ---> [Main Thread: Execute Commands] ---> [I/O Threads: write response]
```

`redis.conf` sozlamasi:
```conf
# Odatda CPU yadrolari sonidan kichik qo'yiladi (masalan 4 yadroda 2 yoki 3)
io-threads 4
# Default holatda faqat write multi-threaded bo'ladi; read uchun ham yoqish:
io-threads-do-reads yes
```

Agar serveringizda CPU 100% ga chiqayotgan bo'lsa va slowlog bo'sh bo'lsa (ya'ni sekin buyruqlar yo'q, shunchaki tarmoq paketlari ko'p), `io-threads` yordam beradi.

---

## 2. RESP (REdis Serialization Protocol)

Redis mijoz va server o'rtasida RESP (hozir RESP2 va Redis 6+ da RESP3) matnli-binar gibrid protokolidan foydalanadi. U TCP ustida ishlaydi va parsing qilish oson.

RESP2 da birinchi bayt ma'lumot turini bildiradi:
- `+` Simple String (`+OK\r\n`)
- `-` Error (`-ERR unknown command\r\n`)
- `:` Integer (`:1000\r\n`)
- `$` Bulk String (`$5\r\nhello\r\n`)
- `*` Array (`*2\r\n$3\r\nGET\r\n$3\r\nkey\r\n`)

Masalan, `SET user:1 "Ali"` buyrug'i tarmoqda shunday ko'rinadi:
```text
*3\r\n
$3\r\nSET\r\n
$6\r\nuser:1\r\n
$3\r\nAli\r\n
```

RESP3 da `Map` (`%`), `Set` (`~`), `Boolean` (`#`), `Double` (`,`) kabi qo'shimcha tiplar qo'shilgan.

---

## 3. `KEYS *` nega production'da taqiqlangan va `SCAN` alternativasi

`KEYS pattern` buyrug'i Redis ma'lumotlar bazasidagi barcha kalitlarni (keyspace) bitta bloklovchi siklda aylanib chiqadi. Uning vaqt murakkabligi `O(N)`, bu yerda `N` bazadagi jami kalitlar soni.

Agar bazada 10 millionta kalit bo'lsa, `KEYS user:*` bajarilishi 1-2 soniya vaqt olishi mumkin. Bu vaqt davomida main thread band bo'lgani uchun:
- Boshqa barcha so'rovlar (login, session, rate limit, cache) kutib qoladi.
- Health check'lar timeout berib, orchestrator (Kubernetes) Redis podini restart qilishi mumkin.
- Sentinel yoki Cluster heartbeat'ga javob ololmay, soxta failover boshlashi mumkin.

### Yechim: `SCAN`

`SCAN` cursor-based iterator bo'lib, har safar kichik qismni (default `COUNT 10` atrofida) tekshiradi va cursor qaytaradi. Main thread har chaqiruv orasida boshqa mijozlarga xizmat ko'rsata oladi.

```bash
# 0 cursordan boshlash, taxminan 100 ta element tekshirish
SCAN 0 MATCH user:* COUNT 100
```

`SCAN` kafolatlari va cheklovlari:
- Serverni bloklamaydi.
- Cursor `0` qaytmaguncha takrorlanadi.
- Iteratsiya davomida ma'lumot o'zgarsa, bir xil kalit ikki marta qaytishi mumkin (mijoz tomonda deduplikatsiya kerak) yoki yangi qo'shilgan kalit tushib qolishi mumkin.
- Hash uchun `HSCAN`, Set uchun `SSCAN`, Sorted Set uchun `ZSCAN` mavjud.

Production'da `redis.conf` orqali `KEYS` va `FLUSHALL` ni butunlay o'chirish yoki nomini o'zgartirish (Redis 6+ ACL orqali) tavsiya etiladi:
```conf
# Redis 6+ ACL misoli
user default on nopass ~* &* +@all -KEYS -FLUSHALL -FLUSHDB
```

---

## 4. Pipelining (RTT kamaytirish)

Redis'da har bir buyruq uchun tarmoq bo'ylab borib-kelish vaqti — **RTT (Round-Trip Time)** ketadi. Agar bitta data center ichida RTT 0.5 ms bo'lsa ham, 1000 ta `GET` buyrug'ini ketma-ket yuborish:
`1000 * 0.5 ms = 500 ms` vaqt oladi. Bu vaqtning 99% i tarmoq kutishiga ketadi.

**Pipelining** yordamida mijoz javobni kutmasdan 1000 ta buyruqni bitta TCP paket (yoki paketlar oqimi) ichida yuboradi va barcha javoblarni birdan o'qiydi.

Node.js (`ioredis`) misoli:
```typescript
const pipeline = redis.pipeline();
for (const id of userIds) {
  pipeline.get(`user:${id}`);
}
// Bitta RTT da barcha natijalar qaytadi
const results = await pipeline.exec();
```

### Pipelining qoidalari
1. **Atomik emas**: Pipeline ichidagi buyruqlar orasiga boshqa mijozning buyruqlari tushishi mumkin. Atomiklik kerak bo'lsa `MULTI/EXEC` yoki Lua ishlatiladi.
2. **Batch hajmi**: Bitta pipeline'ga 100 000 ta buyruq tiqib qo'ymang. Redis barcha javoblarni RAM'dagi output buffer'da ushlab turadi; katta batch xotirani to'ldirib yuborishi mumkin. Odatda 500-2000 ta buyruqdan bo'lib yuborish xavfsiz.

---

Keyingi bo'lim: [Bo'lim 2: Data Structures — String, Hash, List, Set, ZSET, HyperLogLog, Streams](02-data-structures.md)
