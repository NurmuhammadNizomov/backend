# Bo'lim 11: Connection Pooling: PgBouncer (Session vs Transaction Mode)

PostgreSQL process-per-connection modelida ishlaydi. Mikroservislar, Kubernetes podlari yoki serverless funksiyalar ko'payganda, bazaga to'g'ridan-to'g'ri minglab ulanish ochish PostgreSQL ni sekinlashtirib, oxiri ishdan chiqaradi. Buning yechimi **PgBouncer** kabi tashqi connection pooler ishlatishdir.

---

## 1. Nega Ko'p Connection PostgreSQL ni Sekinlashtiradi

1. **Xotira sarfi:** Har bir faol backend jarayoni (hatto `idle` turganda ham) katalog keshlari va ichki buferlar uchun taxminan **5-10 MB RAM** yeydi. 2,000 ta idle connection = 15-20 GB bekorga band qilingan RAM.
2. **OS Context Switching:** 16 yadroli CPU da 1,000 ta jarayon bir vaqtda ishga tushsa, operatsion tizim foydali SQL bajarish o'rniga vaqtining katta qismini jarayonlarni almashtirishga sarflaydi.
3. **Snapshot Contention (`ProcArrayLock`):** MVCC da har bir so'rov snapshot olayotganda `ProcArray` dagi barcha faol jarayonlar ro'yxatini ko'rib chiqadi. Connectionlar soni oshgani sari bu ichki lock uchun raqobat keskin o'sadi va umumiy throughput pasayadi.

Amaliy qoida: PostgreSQL serverida haqiqiy faol backendlar soni taxminan `(CPU cores * 2) + SSD_spindles` atrofida (odatda 30-100 ta) bo'lganda maksimal unumdorlikka erishiladi. Minglab ilova ulanishlarini shu 50 ta haqiqiy DB ulanishiga siqib berish vazifasini **PgBouncer** bajaradi.

```
[ App Pod 1 (50 conn) ] --\
[ App Pod 2 (50 conn) ] ---+---> [ PgBouncer ] ---> [ PostgreSQL (30-50 conn) ]
[ App Pod N (50 conn) ] --/      (Event-driven,
                                  bitta thread,
                                  ~2KB / conn)
```

---

## 2. PgBouncer Pooling Rejimlari

PgBouncer uch xil rejimda ishlaydi (`pool_mode`):

### 1. Session Pooling (Standart)
Mijoz PgBouncer ga ulanganda unga bitta PostgreSQL backend biriktiriladi va mijoz **ulanishni uzmaguncha** boshqa hech kimga berilmaydi.
- **Kamchiligi:** Agar ilova (Go/Java/Node.js) o'zida pool ochib ulanishlarni yopmay ushlab tursa, PgBouncer hech qanday foyda bermaydi: 1000 ta app connection = 1000 ta DB connection bo'lib qolaveradi.

### 2. Transaction Pooling (Production standarti)
PostgreSQL backend mijozga **faqat bitta tranzaksiya (`BEGIN` ... `COMMIT`) davomida** beriladi. Tranzaksiya tugashi bilan backend darhol pool ga qaytadi va boshqa mijozning so'rovini bajarishga o'tadi.
- 5,000 ta ilova ulanishi bemalol 50 ta PostgreSQL backend orqali xizmat ko'rsatishi mumkin.
- **Cheklovlari:** Bitta sessiya holatiga bog'liq buyruqlar Transaction mode da xavfli yoki ishlamaydi, chunki keyingi tranzaksiya umuman boshqa DB backendiga tushishi mumkin:
  - `SET timezone = ...` (buning o'rniga `SET LOCAL` ishlating).
  - `CREATE TEMP TABLE` (buning o'rniga `ON COMMIT DROP` ishlating).
  - `LISTEN / NOTIFY`.
  - Session-level `pg_advisory_lock` (buning o'rniga `pg_advisory_xact_lock` ishlating).

### 3. Statement Pooling
Backend har bir alohida SQL buyruqdan keyin pool ga qaytadi. Ko'p qatorli tranzaksiyalar (`BEGIN` ... `COMMIT`) umuman ishlamaydi. Kamdan-kam qo'llaniladi.

---

## 3. Prepared Statements Muammosi Transaction Pooling da

Dasturlash tillaridagi drayverlar (`pgx`, `lib/pq`, `JDBC`, `SQLAlchemy`) tezlik uchun SQL so'rovlarni **Prepared Statement** (`PARSE` -> `BIND` -> `EXECUTE`) sifatida tayyorlaydi.

Muammo shundaki, PostgreSQL da prepared statement **sessiya darajasida** saqlanadi:
1. Ilova 1-tranzaksiyada `Backend A` da `stmt_1` ni tayyorlaydi (`PARSE`).
2. Tranzaksiya tugaydi, `Backend A` pool ga qaytadi.
3. Keyingi so'rovda ilova `EXECUTE stmt_1` yuboradi, lekin PgBouncer unga `Backend B` ni beradi.
4. `Backend B` da `stmt_1` yo'q! Natija: `ERROR: prepared statement "stmt_1" does not exist`.

### Yechimlar
1. **PgBouncer 1.21+ (`max_prepared_statements`):** PgBouncer 1.21 versiyasidan boshlab Transaction mode da **protocol-level prepared statements** ni o'zi kuzatib, kerakli backendga qayta yuborishni qo'llab-quvvatlaydi (`max_prepared_statements = 100` qo'yish yetarli).
2. **Drayver darajasida:** Go `pgx/v5` da `QueryExecModeSimpleProtocol` yoki `QueryExecModeExec` (unnamed statements) ishlatish, JDBC da `prepareThreshold=0` qo'yish.

---

**Keyingi bo'lim:** [Bo'lim 12: Replication (Streaming, Logical), Failover va Sharding](12-replication-sharding.md) | [Mundarija](00-index.md)
