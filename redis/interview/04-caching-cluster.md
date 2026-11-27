# Interview Savollari: Bo'lim 4-7 (Caching, Distributed Locks, Lua & Cluster)

### 1. `[Middle]` Cache Stampede, Cache Penetration va Cache Avalanche farqi va yechimlari?
**Javob:**
- **Cache Stampede (Thundering Herd)**: Mashhur bitta kalit TTL'i tugaganda minglab so'rovlar bir vaqtda bazaga uriladi. **Yechim:** Distributed mutex lock (`SET NX PX`), Probabilistic Early Expiration yoki background refresh.
- **Cache Penetration**: Bazada ham, keshda ham yo'q ID lar bilan tinimsiz so'rov yuborish. **Yechim:** Null caching (qisqa TTL bilan `__NULL__` saqlash) yoki Bloom Filter.
- **Cache Avalanche**: Ko'p kalitlarning TTL'i bir vaqtda tugashi yoki Redis qulashi. **Yechim:** TTL Jitter (`base_ttl + random`), Sentinel/Cluster, Circuit Breaker.

### 2. `[Middle+]` `MULTI/EXEC` + `WATCH` o'rniga qachon Lua Script ishlatish kerak?
**Javob:** `WATCH` optimistic locking ishlatadi: agar kalit orada o'zgarsa, tranzaksiya bekor bo'ladi va client retry qilishi kerak bo'ladi. Yuqori raqobat (high contention) da retry ko'payadi. Shuningdek, `MULTI/EXEC` ichida avvalgi buyruq natijasiga qarab `if/else` yozib bo'lmaydi. Lua skripti server ichida main thread'da to'liq atomik ishlaydi, `if/else` qo'llaydi va bitta RTT da tugaydi.

### 3. `[Senior]` Redis bilan Distributed Lock yozganda qanday 3 ta asosiy xato uchraydi va ularni qanday yechasiz?
**Javob:**
1. **`SETNX` va `EXPIRE` ni alohida chaqirish**: Orada client o'lsa lock abadiy qoladi. **Yechim:** `SET key token NX PX 30000`.
2. **Boshqa worker'ning lockini o'chirib yuborish**: Worker A sekin ishlab TTL tugagach, Worker B lock oladi, keyin A `DEL` qilib B ning lockini o'chiradi. **Yechim:** Unikal `token` yozish va unlock'da Lua bilan tokenni tekshirib keyin `DEL` qilish.
3. **GC Pause / Async replication tufayli ikkita worker bir vaqtda kritik seksiyaga kirishi**: **Yechim:** Agar qat'iy correctness kerak bo'lsa, **Fencing Token** (monoton oshuvchi raqam) ishlatish va storage qatlamida eski tokenni rad etish (yoki DB unique constraint / idempotency).

### 4. `[Middle]` Redis Pub/Sub va Redis Streams farqi nimada?
**Javob:**
- **Pub/Sub**: Fire-and-forget. Xabar saqlanmaydi, offline subscriber xabarni yo'qotadi, barcha subscriberlar bir xil xabarni oladi (fan-out).
- **Streams**: Append-only log, xabarlar xotirada saqlanadi. Consumer Groups orqali yukni workerlarga taqsimlash, `XACK` bilan tasdiqlash va crash bo'lgan worker xabarini `XAUTOCLAIM` bilan olish mumkin.

### 5. `[Middle+]` Redis Sentinel'da `SDOWN` va `ODOWN` nima? Nega kamida 3 ta Sentinel kerak?
**Javob:**
- **SDOWN (Subjectively Down)**: Bitta Sentinel Master'dan javob ololmasa qo'yadigan holat.
- **ODOWN (Objectively Down)**: `quorum` ta Sentinel Master'ni ishlamayapti deb tasdiqlaganda qo'yiladigan holat, shundan keyin failover boshlanadi.
Kamida 3 ta Sentinel kerak, chunki 2 ta bo'lsa va bittasi o'lsa, `quorum = 2` ga yetib bo'lmaydi; `quorum = 1` qo'yilsa esa tarmoq uzilganda split-brain bo'ladi.

### 6. `[Senior]` Redis Cluster'da `CROSSSLOT` xatosi qachon chiqadi va Hash Tags nima uchun kerak?
**Javob:** Redis Cluster kalitlarni `CRC16(key) % 16384` formula bilan 16384 ta slotga taqsimlaydi. `MGET`, `MULTI/EXEC` yoki Lua skriptda bir nechta kalit har xil slotlarga (demak, har xil node'larga) tushsa, Redis `CROSSSLOT` xatosi qaytaradi.
**Yechim:** Hash Tags (`{...}`). Masalan, `{user:42}:cart` va `{user:42}:balance` kalitlarida `CRC16` faqat `user:42` qismidan hisoblanadi va ikkalasi ham bitta slotga tushadi.
