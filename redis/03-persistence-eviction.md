# Bo'lim 3: Persistence (RDB vs AOF), Eviction Policies va Memory Optimizatsiya

Redis xotirada (RAM) ishlaydi, lekin server o'chib yonganda ma'lumotlar saqlanib qolishi uchun diskka yozish (persistence) mexanizmlari mavjud. Agar Redis faqat kesh sifatida ishlatilsa, persistence umuman o'chirilishi ham mumkin.

---

## 1. RDB (Redis Database Snapshot)

RDB belgilangan vaqt oralig'ida xotiradagi barcha ma'lumotlarning binar snapshotini diskka (`dump.rdb`) yozadi.

### `SAVE` vs `BGSAVE`
- `SAVE`: Main thread'da ishlaydi. Snapshot yozilib bo'lguncha Redis hech qanday so'rovga javob bermaydi. Production'da ishlatilmaydi.
- `BGSAVE`: Main thread `fork()` tizim chaqiruvini bajaradi va child process yaratadi. Child process `dump.rdb` ni diskka yozadi, main thread esa mijozlarga xizmat qilishda davom etadi.

### Copy-on-Write (CoW) mexanizmi va xotira xavfi
`fork()` qilinganda OS butun RAM'ni darhol nusxalamaydi. Parent va child process bitta fizik xotira sahifalarini (memory pages, odatda 4 KB) bo'lishadi. Agar main thread biror kalitni o'zgartirsa, OS faqat o'sha sahifaning nusxasini yaratadi (**Copy-on-Write**).

**Production pitfall:** Agar `BGSAVE` paytida write yuklama juda katta bo'lsa (masalan, barcha kalitlar yangilanayotgan bo'lsa), RAM sarfi **2 baravargacha** oshib, OS OOM Killer Redis'ni o'ldirishi mumkin. Shuning uchun Redis serverida umumiy RAM'ning kamida 40-50% i zaxira sifatida bo'sh qoldirilishi kerak (yoki `maxmemory` shunga mos cheklanadi).

---

## 2. AOF (Append-Only File)

AOF Redis'ga kelgan har bir write buyrug'ini (`SET`, `DEL`, `HSET`) ketma-ket log fayliga (`appendonly.aof`) yozib boradi. Server qayta yonganda shu buyruqlarni boshidan ijro etib xotirani tiklaydi.

`appendfsync` siyosatlari:
1. `always`: Har bir write buyrug'idan keyin `fsync()` chaqiriladi. Ma'lumot yo'qolmaydi, lekin disk I/O tufayli throughput keskin tushadi.
2. `everysec` (default va tavsiya etilgan): Har sekundda bir marta background thread `fsync()` qiladi. Eng ko'pi bilan 1 sekundlik ma'lumot yo'qolishi mumkin, tezligi yuqori.
3. `no`: `fsync()` ni OS ixtiyoriga tashlaydi (Linux odatda har 30 sekundda yozadi). Tez, lekin crash bo'lsa ko'p ma'lumot yo'qoladi.

### AOF Rewrite (`BGREWRITEAOF`)
Agar bitta `counter` kalitiga 1 million marta `INCR` qilinsa, AOF faylida 1 millionta qator bo'ladi. `BGREWRITEAOF` xotiradagi joriy holatdan minimal buyruqlar to'plamini (`SET counter 1000000`) qayta yozib faylni kichraytiradi. Bu ham `fork()` + CoW orqali bajariladi.

### RDB + AOF Hybrid (Redis 4+)
`aof-use-rdb-preamble yes` yoqilganda, AOF rewrite paytida boshiga RDB snapshot yoziladi, davomidan esa oxirgi buyruqlar AOF formatida qo'shiladi. Bu tiklanish (restart) vaqtini keskin tezlashtiradi va ma'lumot yo'qotishni kamaytiradi.

---

## 3. Eviction Policies (`maxmemory-policy`)

RAM cheklangan. `maxmemory 4gb` qo'yilganda xotira to'lsa, Redis `maxmemory-policy` ga qarab qaror qabul qiladi:

| Policy | Tavsifi | Qachon ishlatiladi? |
|---|---|---|
| `noeviction` (default) | Yangi write buyruqlariga xato (`OOM command not allowed`) qaytaradi, o'chirish yo'q | Redis primary store / queue / session bo'lsa (ma'lumot o'chib ketmasligi kerak) |
| `allkeys-lru` | Barcha kalitlar ichidan eng uzoq ishlatilmaganini (Least Recently Used) o'chiradi | Umumiy kesh (pure cache) uchun eng keng tarqalgan |
| `allkeys-lfu` | Eng kam chastota bilan ishlatilganini (Least Frequently Used) o'chiradi | Ba'zi kalitlar doimiy "hot", boshqalari bir martalik bo'lsa |
| `volatile-lru` | Faqat TTL (`EXPIRE`) qo'yilgan kalitlar ichidan LRU bo'yicha o'chiradi | Bir Redis'da ham kesh (TTL bilan), ham muhim ma'lumot (TTL siz) tursa |
| `volatile-ttl` | TTL tugashiga eng kam vaqt qolgan kalitlarni birinchi o'chiradi | Qisqa muddatli sessiyalar |

Eslatma: Redis haqiqiy global LRU ni saqlamaydi (bu ko'p xotira oladi), balki **approximated LRU** ishlatadi — tasodifiy `maxmemory-samples` (default 5) ta kalitni tanlab, eng eskisini o'chiradi.

---

## 4. Memory Optimizatsiya

1. **Key nomlarini ixcham saqlash**: `application:production:user_session_data:12345` o'rniga `us:12345`. Millionlab kalitda bu yuzlab MB tejaydi.
2. **Hash encoding**: Ko'p kichik maydonli obyektlarni alohida string kalitlar qilmasdan bitta Hash'da saqlash (`listpack` xotirani tejaydi).
3. **Katta kalitlardan (Big Keys) qochish**: Bitta key ichida 10 MB string yoki 1 million elementli List/ZSET saqlash tarmoqni va `DEL` operatsiyasini bloklaydi.
4. **Bloklamasdan o'chirish (`UNLINK`)**: Katta kalitni `DEL` bilan o'chirish main thread'ni to'xtatib qo'yadi. `UNLINK key` kalitni darhol keyspace'dan uzadi, xotirani tozalashni esa background thread'ga (`lazyfree`) topshiradi.

---

Keyingi bo'lim: [Bo'lim 4: Caching Patterns — Cache-Aside, Write-Through, Stampede, Penetration & Avalanche](04-caching-patterns.md)
