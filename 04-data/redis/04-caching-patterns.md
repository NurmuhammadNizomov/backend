# Bo'lim 4: Caching Patterns va Production Muammolari

Redis'ni kesh sifatida ishlatish oson ko'rinadi, lekin yuqori yuklamada (high load) kesh ishlamay qolsa yoki bir vaqtda o'chsa, asosiy ma'lumotlar bazasi (PostgreSQL) qulashi mumkin.

---

## 1. Asosiy Caching Patternlar

### Cache-Aside (Lazy Loading)
Eng ko'p ishlatiladigan pattern. Ilova kesh va bazani o'zi boshqaradi:
1. Ilova Redis'dan o'qiydi (`GET product:42`).
2. Cache Hit bo'lsa, darhol qaytaradi.
3. Cache Miss bo'lsa, PostgreSQL'dan o'qiydi, Redis'ga TTL bilan yozadi (`SET product:42 ... EX 300`) va javob beradi.

Write paytida odatda bazaga yoziladi va kesh o'chiriladi (`DEL product:42`). Nega keshni yangilash o'rniga o'chirish (`DEL`) afzal? Ikki parallel so'rov kelganda keshga eski qiymat yozilib qolishi (race condition) ehtimolini kamaytiradi.

### Read-Through / Write-Through
Ilova faqat kesh qatlamiga murojaat qiladi, kesh kutubxonasi yoki servisi bazadan o'qish/yozishni o'zi bajaradi. Redis o'zi avtomatik PostgreSQL ga ulana olmaydi, shuning uchun bu mantiq ilova ichidagi repository/cache wrapper'da yoziladi.

### Write-Behind (Write-Back)
Yozishlar avval Redis'ga tushadi va foydalanuvchiga darhol "OK" qaytariladi. Background worker esa ma'lumotlarni batch qilib keyinroq PostgreSQL'ga saqlaydi.
- Afzalligi: juda yuqori write throughput (masalan, view counter, like).
- Kamchiligi: Redis crash bo'lsa, hali bazaga yozilmagan ma'lumot yo'qolishi mumkin.

---

## 2. Cache Stampede (Thundering Herd)

Juda mashhur kalitning (masalan, bosh sahifadagi aksiyalar ro'yxati) TTL'i tugadi. Ayni shu millisekundda 5000 ta foydalanuvchi so'rov yubordi. Barchasi Cache Miss oladi va 5000 ta so'rov bir vaqtda PostgreSQL'ga og'ir `SELECT` yuboradi. Baza CPU 100% ga chiqib qulashi mumkin.

### Yechim 1: Distributed Mutex Lock
Cache Miss olgan faqat bitta so'rov lock oladi (`SET lock:home 1 NX PX 5000`), bazadan o'qiydi va keshni to'ldiradi. Qolgan 4999 ta so'rov qisqa kutib (`sleep 50ms`) qayta keshdan o'qiydi (yoki stale ma'lumotni oladi).

### Yechim 2: Probabilistic Early Expiration (XFetch)
Kalitning TTL'i tugashiga oz qolganda, so'rovlarning kichik qismi ehtimollik asosida keshni oldindan background'da yangilab qo'yadi. Shunda kesh hech qachon bo'sh qolmaydi.

### Yechim 3: Background Refresh (Cron / Worker)
Issiq (hot) kalitlar uchun TTL tugashini kutmasdan, alohida worker har 4 daqiqada 5 daqiqalik TTL ni yangilab turadi.

---

## 3. Cache Penetration

Foydalanuvchi (yoki hujumchi) bazada umuman mavjud bo'lmagan ID lar bilan so'rov yuboradi (masalan, `GET /users/-1` yoki tasodifiy UUID).
Keshda bunday kalit yo'q -> bazaga boradi -> bazada ham yo'q -> keshga ham hech narsa yozilmaydi. Natijada har bir so'rov to'g'ridan-to'g'ri bazaga uriladi.

### Yechim 1: Null Caching
Bazada topilmagan natija uchun ham Redis'ga qisqa TTL bilan maxsus belgi yozib qo'yish:
```typescript
await redis.set(`user:${id}`, '__NULL__', 'EX', 60);
```

### Yechim 2: Bloom Filter
Barcha mavjud ID lar xotirada ixcham Bloom Filter'da saqlanadi (Redis Stack'da `BF.EXISTS` bor yoki ilova xotirasida). Agar Bloom Filter "bu ID yo'q" desa, u 100% yo'q va bazaga umuman so'rov yuborilmaydi.

---

## 4. Cache Avalanche

Ikki holatda yuz beradi:
1. Tizim startida 100 000 ta kalitga bir xil `EX 3600` TTL berilgan. 1 soatdan keyin barchasi bir sekundda o'chadi va barcha trafik bazaga tushadi.
2. Redis serveri butunlay ishdan chiqadi (yoki restart bo'ladi).

### Yechimlar
1. **TTL Jitter**: Asosiy TTL ustiga tasodifiy son qo'shish (`3600 + random(0, 300)`). Shunda kalitlar bir vaqtda emas, 5 daqiqa davomida sekin-asta yangilanadi.
2. **High Availability**: Redis Sentinel yoki Cluster ishlatish.
3. **Circuit Breaker + Local Cache**: Redis javob bermasa, ilova ichidagi kichik in-memory kesh (LRU) yoki fallback javob berish.

---

Keyingi bo'lim: [Bo'lim 5: Atomicity — Transactions (`MULTI/EXEC`), Lua Scripting va Rate Limiting](05-lua-rate-limiting.md)
