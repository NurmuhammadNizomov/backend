# Interview Savollari: Bo'lim 1-3 (Architecture, Data Structures & RDB/AOF)

### 1. `[Junior+]` Redis bitta oqimda (single-threaded) ishlab turib qanday qilib sekundiga 100 000+ so'rovga javob beradi?
**Javob:**
1. Barcha ma'lumotlar RAM'da saqlanadi (disk seek yo'q, xotira murojaati ~100 nanosekund).
2. I/O multiplexing (`epoll` / `kqueue`) yordamida minglab socketlarni bitta thread bilan bloklamasdan kuzatadi.
3. Threadlar orasida lock/mutex va context switching xarajatlari yo'q.
4. Oddiy va samarali ma'lumot tuzilmalari (SDS, listpack, hash table) ishlatiladi.

### 2. `[Middle]` Redis 6+ da `io-threads` nima qiladi? Endi Redis to'liq multi-threaded bo'ldimi?
**Javob:** Yo'q, buyruqlarni bajarish (command execution) hanuz bitta main thread'da ketma-ket bajariladi (shuning uchun atomiklik saqlanib qolgan). `io-threads` faqat tarmoq socketidan baytlarni o'qish, RESP protokoli parsing qilish va javoblarni socketga yozishni bir nechta threadga bo'ladi. Bu tarmoq I/O ko'p bo'lgan paytda CPU yuklamasini tushiradi.

### 3. `[Junior+]` Nega production'da `KEYS *` ishlatish taqiqlangan va o'rniga nima ishlatiladi?
**Javob:** `KEYS *` `O(N)` murakkablikda ishlaydi va barcha kalitlarni tekshirib bo'lmaguncha main thread'ni to'liq bloklaydi. Millionlab kalit bo'lsa, server bir necha soniya qotib qoladi, health check va Sentinel heartbeat'lar timeout beradi.
**Alternativa:** `SCAN cursor MATCH pattern COUNT 100`. `SCAN` cursor orqali kichik qismlarga bo'lib aylanadi va har chaqiruv orasida boshqa buyruqlar bajarilishiga yo'l qo'yadi.

### 4. `[Middle]` Pipelining va `MULTI/EXEC` ning farqi nimada?
**Javob:**
- **Pipelining**: Tarmoq RTT (Round-Trip Time) ni kamaytirish uchun bir nechta buyruqni bitta batchda yuborish. Buyruqlar atomik emas, orasiga boshqa mijoz buyruqlari tushishi mumkin.
- **`MULTI/EXEC`**: Buyruqlarni atomik ketma-ketlikda bajarish (orasiga hech kim aralasha olmaydi). Lekin rollback yo'q — bitta buyruq xato bersa ham qolganlari bajariladi.

### 5. `[Middle+]` Redis Sorted Set (ZSET) ichida qaysi ma'lumot tuzilmalari bor va nega Skip List ishlatilgan?
**Javob:** ZSET ichida ikkita struktura birga ishlaydi: `Hash Table` (`member -> score` ni `O(1)` da topish uchun) va `Skip List` (`score` bo'yicha tartiblangan `O(log N)` qidiruv va `ZRANGEBYSCORE` uchun).
Red-Black Tree o'rniga Skip List tanlanishining sababi: range query (`ZRANGE`) qilish oson, balanslash algoritmi murakkab emas va xotira sarfini nazorat qilish qulay.

### 6. `[Middle]` RDB `BGSAVE` paytida Redis xotirasi qanday qilib 2 baravargacha oshib ketishi mumkin?
**Javob:** `BGSAVE` `fork()` chaqiradi va OS Copy-on-Write (CoW) mexanizmini ishlatadi. Boshida parent va child process bitta RAM sahifalarini bo'lishadi. Agar snapshot yozilayotgan paytda Redis'ga ko'p write so'rovlari kelsa, main thread o'zgartirgan har bir 4 KB xotira sahifasi OS tomonidan nusxalanadi. Eng yomon holatda RAM sarfi 2x ga yetib, OOM Killer ishga tushishi mumkin.

### 7. `[Senior]` RDB va AOF ning farqi nimada? Production'da qaysi birini tanlaysiz?
**Javob:**
- **RDB**: Vaqti-vaqti bilan olinadigan snapshot (`dump.rdb`). Fayl ixcham, restart tez, lekin oxirgi snapshotdan keyingi bir necha daqiqalik ma'lumot yo'qolishi mumkin.
- **AOF**: Har bir write buyrug'ini logga yozadi (`appendfsync everysec`). Ma'lumot yo'qolishi maksimal 1 sekund, lekin fayl kattaroq va restart sekinroq.
**Production tanlovi:** Agar Redis faqat kesh bo'lsa — ikkalasini ham o'chirish mumkin. Agar persistence kerak bo'lsa — **RDB + AOF Hybrid (`aof-use-rdb-preamble yes`)** bilan `appendfsync everysec` yoqiladi.
