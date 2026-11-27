# Bo'lim 7: Replication, Redis Sentinel va Redis Cluster

Bitta Redis serveri ham xotira hajmi (RAM), ham bitta yadro CPU bo'yicha chegaralangan. High Availability (HA) uchun Sentinel, gorizontal scaling (sharding) uchun Redis Cluster ishlatiladi.

---

## 1. Master-Replica Async Replication

Redis'da replication default holatda **asinxron** ishlaydi:
1. Mijoz Master'ga `SET a 1` yuboradi.
2. Master o'z xotirasiga yozadi va darhol mijozga `OK` qaytaradi.
3. Master fon rejimida buyruqni Replica (Slave) larga yuboradi.

Yangi Replica ulanganda **Full Resynchronization** (`PSYNC`) bo'ladi: Master `BGSAVE` bilan RDB snapshot yaratib Replica'ga uzatadi, keyin oraliqdagi buyruqlarni (`repl-backlog-size`) yuboradi. Qisqa uzilishdan keyin esa faqat o'tkazib yuborilgan offset'dan boshlab **Partial Resync** qilinadi.

**Xavf:** Async bo'lgani uchun Master to'satdan o'chsa, Replica'ga hali yetib bormagan oxirgi millisekundlardagi write'lar yo'qolishi mumkin. `min-replicas-to-write 1` va `min-replicas-max-lag 10` sozlamalari ma'lumot yo'qolish xavfini kamaytiradi.

---

## 2. Redis Sentinel (High Availability)

Sentinel — Redis master va replicalarni kuzatib turuvchi alohida jarayonlar guruhi (kamida 3 ta Sentinel toq sonda qo'yiladi).

Sentinel vazifalari:
1. **Monitoring**: Master va Replica'larga `PING` yuborib tirikligini tekshiradi.
2. **SDOWN (Subjectively Down)**: Bitta Sentinel Master'dan javob ololmasa, uni o'zi uchun SDOWN deb belgilaydi.
3. **ODOWN (Objectively Down)**: Agar `quorum` (masalan, 3 ta Sentinel'dan 2 tasi) Master'ni SDOWN desa, u ODOWN deb e'lon qilinadi.
4. **Automatic Failover**: Sentinel'lar orasidan Raft algoritmi orqali bitta Leader saylanadi. U eng yangi ma'lumotga ega Replica'ni tanlab, unga `REPLICAOF NO ONE` buyrug'ini beradi (yangi Master) va qolgan replicalarni unga ulaydi.
5. **Client Discovery**: Ilova (`ioredis`) to'g'ridan-to'g'ri IP ga emas, Sentinel'larga ulanib joriy Master manzilini so'raydi.

**Split-Brain xavfi:** Tarmoq ikkiga bo'linsa, eski Master o'zi bilmagan holda write qabul qilib turaverishi mumkin. Shuning uchun `min-replicas-to-write 1` qo'yilsa, tarmoqdan uzilgan eski Master hech qaysi replikani ko'rmaydi va write qabul qilishni to'xtatadi.

---

## 3. Redis Cluster (Sharding va Hash Slots)

Agar ma'lumotlar bitta server RAM'iga sig'masa (masalan, 200 GB) yoki write throughput bitta Master'dan oshib ketsa, **Redis Cluster** ishlatiladi.

### 16384 ta Hash Slot
Redis Cluster'da kalitlar **16384 ta hash slot** ga bo'linadi (`0` dan `16383` gacha).
Har bir Master node ma'lum bir slot diapazoniga javobgar bo'ladi (masalan, 3 ta Master: Node A `0-5460`, Node B `5461-10922`, Node C `10923-16383`).

Kalit qaysi slotga tushishi quyidagicha aniqlanadi:
```text
slot = CRC16(key) % 16384
```

Nega aynan 16384? Cluster node'lari bir-biriga heartbeat paketlarida qaysi slotlar o'zida ekanini `bitmap` sifatida yuboradi (`16384 bit = 2 KB`). 65536 bo'lganda har bir heartbeat 8 KB bo'lib, tarmoq trafigini oshirardi.

### `MOVED` va `ASK` Redirects
Agar mijoz `GET foo` ni Node A ga yuborsa, lekin `foo` Node B ga tegishli slotda bo'lsa, Node A `-MOVED 12182 10.0.0.2:6379` qaytaradi. Aqlli client (`ioredis`, `go-redis`) slot jadvalini keshlaydi va to'g'ri node'ga yuboradi.

### Hash Tags (`{...}`) va Multi-Key Operatsiyalar
Cluster'da `MGET`, `MULTI/EXEC` yoki Lua skript bitta node'da bajarilishi uchun barcha kalitlar **bitta slotda** bo'lishi shart, aks holda `CROSSSLOT Keys in request don't hash to the same slot` xatosi chiqadi.

Buni hal qilish uchun **Hash Tag** ishlatiladi. Agar kalit nomida `{...}` bo'lsa, `CRC16` faqat qavs ichidagi matndan hisoblanadi:
```bash
# Ikkala kalit ham "user:42" dan hash olinadi va bitta slotga tushadi
SET {user:42}:profile "..."
SET {user:42}:settings "..."
MGET {user:42}:profile {user:42}:settings
```

---

Keyingi bo'lim: [Interview Savollari](interview/00-index.md)
