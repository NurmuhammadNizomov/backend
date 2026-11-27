# Bo'lim 12: Replication (Streaming, Logical), Failover va Sharding

Bitta PostgreSQL serveri o'chsa butun tizim to'xtaydi (Single Point of Failure), yoki o'qish (`SELECT`) yuklamasi bitta server CPU siga sig'may qolishi mumkin. Yuqori mavjudlik (High Availability) va gorizontal kengayish uchun Replication va Sharding qo'llaniladi.

---

## 1. Physical Streaming Replication

Physical replication da **Primary** serverda sodir bo'layotgan barcha bayt-darajadagi o'zgarishlar (WAL yozuvlari) real vaqtda **Standby** (Replica) serverga oqib boradi. Standby server butunlay Primary ning aniq fizik nusxasi bo'ladi va unda faqat `SELECT` (read-only) so'rovlarni bajarish mumkin.

```
[ Primary Server ]                                [ Standby Server ]
   WAL Writer                                        WAL Receiver
       |                                                  |
       v                                                  v
   WAL Sender  ======= TCP (WAL stream) ==========>  Startup Process
                                                     (Replay WAL -> Data files)
```

### Sync vs Async Replication
- **Asynchronous (Standart):** Primary `COMMIT` qilgan zahoti mijozga javob qaytaradi, WAL esa fonda Standby ga ketadi. Tez, lekin Primary to'liq yonib ketsa oxirgi bir necha millisekundlik ma'lumot yo'qolishi mumkin (Replication Lag).
- **Synchronous (`synchronous_standby_names`):** Primary `COMMIT` javobini qaytarishdan oldin kamida bitta Standby WAL ni qabul qilib diskka yozganini (`fsync`) tasdiqlashini kutadi. Ma'lumot yo'qolmaydi, lekin har bir yozish tarmoq kechikishi (RTT) hisobiga sekinlashadi.

### Replication Slots Xavfi
Standby ma'lum vaqt uzilib qolsa, Primary o'sha WAL fayllarini o'chirib yubormasligi uchun **Replication Slot** ishlatiladi.
- **Xavfli tomoni:** Agar Standby o'chib qolsa va uzoq vaqt yoqilmasa, Primary o'chgan Standby kutayotgan WAL fayllarini o'chirmay yig'ib boraveradi. Natijada bir necha soatda Primary serverning diski 100% to'lib, **Primary ning o'zi qulab tushadi**.
- **Himoya:** `max_slot_wal_keep_size` parametrini (masalan, `50GB`) albatta belgilab qo'yish kerak.

---

## 2. Logical Replication (Publication / Subscription)

Physical replication da butun PostgreSQL klasteri (barcha bazalar, jadvallar) bir xil versiyada nusxalanadi. **Logical Replication** esa WAL yozuvlarini mantiqiy SQL o'zgarishlarga (`INSERT`, `UPDATE`, `DELETE`) dekodlab uzatadi.

Afzalliklari:
1. Faqat tanlangan jadvallarni (`CREATE PUBLICATION pub1 FOR TABLE orders, users;`) replikatsiya qilish mumkin.
2. Replica tomonda qo'shimcha indekslar yaratish yoki boshqa ma'lumotlarni ham yozish mumkin.
3. **Zero-Downtime Major Version Upgrade:** Masalan, PostgreSQL 14 dan PostgreSQL 17 ga o'tishda Physical replication ishlamaydi. Logical replication orqali 17-versiyani parallel ko'tarib, barcha ma'lumot sinxronlangach ilovani bir necha sekundlik oynada yangi bazaga o'tkazish mumkin.

---

## 3. Failover va Split-Brain Oldini Olish

Primary server ishdan chiqqanda Standby ni yangi Primary ga aylantirish **Failover** deyiladi. Buni qo'lda qilish sekin va xatoli, shuning uchun production da **Patroni** (yoki Cloud RDS Multi-AZ) ishlatiladi.

Patroni tarqatilgan konsensus ombori (**etcd** yoki **Consul**) yordamida "Leader Lock" ushlab turadi:
- Primary har 10 sekundda etcd dagi lock ni yangilab turadi.
- Agar Primary o'lsa, lock muddati tugaydi. Standby lar orasidan WAL LSN bo'yicha eng oldinda turgani (eng kam ma'lumot yo'qotadigani) saylovda yutib, `pg_ctl promote` orqali yangi Primary bo'ladi.
- **Split-Brain** (ikki serverning bir vaqtda o'zini Primary deb o'ylab, har xil ma'lumot yozishi) oldini olish uchun eski Primary tarmoqdan uzilib qolgan bo'lsa, lock ni yangilay olmagani zahoti o'zini majburan `read-only` holatga tushiradi.

---

## 4. Read/Write Splitting va Sharding

### Read/Write Splitting
O'qish yuklamasi yozishdan 10-50 barobar ko'p bo'lsa, barcha `INSERT`/`UPDATE`/`DELETE` lar Primary ga, hisobotlar va og'ir `SELECT` lar esa bir nechta Read Replica larga yuboriladi.
- **Muhim eslatma (Replication Lag):** Foydalanuvchi yangi buyurtma yaratib (`Primary`), darhol sahifani yangilaganda (`Replica`), buyurtma hali Replicaga yetib bormagan bo'lishi mumkin ("Read-your-own-writes" muammosi). Bunday tanqidiy o'qishlarni qisqa vaqt Primary dan o'qish kerak.

### Sharding
Agar bitta Primary serverning **yozish (Write)** quvvati va disk hajmi yetmay qolsa, ma'lumotlar bir nechta mustaqil PostgreSQL tugunlariga (Shardlarga) bo'linadi (masalan, `tenant_id` yoki `user_id` hash bo'yicha).
- **Citus** kengaytmasi PostgreSQL ga sharding qo'shadi: coordinator node so'rovni qabul qilib, mos worker shardlarga yo'naltiradi.
- **Application-level Sharding:** Ilova o'zi `hash(user_id) % N` orqali qaysi DB serverga ulanishni tanlaydi. Murakkab cross-shard JOIN va distributed tranzaksiyalar bo'lmagan tizimlarda eng sodda va ishonchli yo'l hisoblanadi.

---

**Keyingi bo'lim:** [Bo'lim 13: Schema Design, Migrations (Zero-Downtime) va `psql` Mastery](13-migrations-psql.md) | [Mundarija](00-index.md)
