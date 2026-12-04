# Bo'lim 3: WAL (Write-Ahead Logging), Checkpoints va Crash Recovery

Ma'lumotlar bazasi `COMMIT` qilgan ma'lumot elektr o'chib qolsa ham yo'qolmasligi (Durability) shart. Buning uchun har bir o'zgarishda 8KB lik jadval va indeks sahifalarini diskning turli joylariga yozib chiqish (Random I/O) tizimni o'ta sekinlashtirib yuborar edi. PostgreSQL bu muammoni **Write-Ahead Logging (WAL)** orqali hal qiladi.

---

## 1. Write-Ahead Log (`pg_wal`) Nima Uchun Kerak

WAL qoidasi oddiy: **ma'lumot sahifasi (`shared_buffers` dagi data page) diskka yozilishidan oldin, bu o'zgarish haqidagi log yozuvi diskdagi WAL fayliga yozilishi va `fsync` qilinishi shart.**

```
[ Backend Process ]
       |
       +---> 1. shared_buffers dagi sahifani o'zgartiradi (RAM)
       |
       +---> 2. wal_buffers ga WAL yozuvini qo'shadi (RAM)
       |
       v (COMMIT paytida)
[ pg_wal/00000001000000000000000A ]  <-- Sequential I/O (Juda tez)
       |
  (Keyinroq: bgwriter / checkpointer)
       |
       v
[ base/16384/16390 (Data files) ]    <-- Random I/O (Orqa fonda)
```

### Sequential I/O vs Random I/O
- Ma'lumot fayllari diskning minglab turli joylarida sochilgan (Random I/O). Har bir `COMMIT` da jadval + 4 ta indeks sahifasini diskka yozish minglab IOPS talab qiladi.
- WAL fayllari (`pg_wal/` papkasidagi 16MB lik segmentlar) esa faqat oxiridan ketma-ket qo'shib boriladi (Append-only Sequential I/O). Disk boshi yoki SSD kontrolleri uchun ketma-ket yozish tasodifiy yozishdan bir necha barobar tezroq.

---

## 2. LSN, `wal_buffers` va `synchronous_commit`

### LSN (Log Sequence Number)
Har bir WAL yozuvining log oqimidagi aniq bayt manzili bor: bu **LSN**. U 64-bitli son bo'lib, ikkita 32-bitli hex son ko'rinishida yoziladi, masalan: `0/16B4A20`.
- Har bir 8KB data sahifaning headerida `pd_lsn` saqlanadi: bu sahifani oxirgi marta o'zgartirgan WAL yozuvining LSN i.
- Joriy WAL LSN ni `SELECT pg_current_wal_lsn();` bilan ko'rish mumkin.

### `wal_buffers`
WAL yozuvlari diskka tushishidan oldin xotirada `wal_buffers` da turadi. Odatda `-1` (avtomatik: `shared_buffers` ning 1/32 qismi, maksimal 16MB) ga qo'yiladi. Katta hajmli yozish yuklamasida `16MB` yoki `64MB` yetarli bo'ladi.

### `synchronous_commit`
Tranzaksiya `COMMIT` qilganda mijozga javob qaytarishdan oldin PostgreSQL WAL ni diskka (`fsync`) tushirishni kutadimi yoki yo'qmi, shuni belgilaydi:

| Qiymat | Xatti-harakati | Yo'qotish xavfi (Crash bo'lsa) |
| :--- | :--- | :--- |
| **`on`** (default) | Primary diskka `fsync` bo'lishini kutadi (va sync standby bo'lsa, uni ham). | Ma'lumot yo'qolmaydi (Zero data loss). |
| **`local`** | Faqat Primary diskka `fsync` bo'lishini kutadi, sync standby ni kutmaydi. | Primary o'lsa, standby da oxirgi tranzaksiyalar bo'lmasligi mumkin. |
| **`remote_write`** | Standby OS xotirasiga yetib borishini kutadi (standby da `fsync` kutmaydi). | Ikkala server bir vaqtda o'chsa yo'qoladi. |
| **`off`** | Diskka `fsync` bo'lishini kutmaydi, darhol javob qaytaradi. WAL Writer 200ms (`wal_writer_delay`) ichida yozadi. | Server qulasa, oxirgi ~200-600ms lik commitlar yo'qoladi, lekin baza buzilmaydi. |

Analytics, loglar yoki qayta tiklasa bo'ladigan kesh yozuvlarida tranzaksiya darajasida `SET LOCAL synchronous_commit = off;` ishlatish yozish tezligini 3-5 barobar oshirishi mumkin.

---

## 3. Checkpoints va Full Page Writes (FPW)

Agar crash recovery har safar bazaning birinchi kunidan boshlab barcha WAL fayllarini o'qib chiqishi kerak bo'lganida, tiklanish soatlab davom etardi. Shu sababli **Checkpoint** mexanizmi mavjud.

Checkpoint paytida:
1. `shared_buffers` dagi barcha dirty sahifalar diskdagi data fayllarga yoziladi (`fsync`).
2. `pg_control` fayliga yangi **REDO point** LSN yoziladi.
3. Shu nuqtadan oldingi eski WAL fayllari endi crash recovery uchun kerak emas: ularni o'chirish yoki qayta ishlatish (recycle) mumkin.

### Checkpoint sozlamalari
- **`checkpoint_timeout`** (default `5min`): Ikki checkpoint orasidagi maksimal vaqt. Production da odatda `15min - 30min` qo'yiladi.
- **`max_wal_size`** (default `1GB`): WAL hajmi shu chegaraga yetganda vaqt kutmasdan checkpoint boshlanadi. Katta yuklamali bazalarda `8GB - 32GB` gacha ko'tariladi, aks holda tez-tez checkpoint bo'lib disk I/O ni to'ldirib qo'yadi.
- **`checkpoint_completion_target`** (default `0.9`): Checkpoint paytida yig'ilgan dirty sahifalarni birdaniga emas, keyingi checkpoint gacha bo'lgan vaqtning 90% qismiga yoyib, sekin-asta diskka yozadi. Bu I/O sakrashlarini (spikes) tekislaydi.

### Full Page Writes (`full_page_writes = on`)

Nega checkpoint dan keyingi birinchi o'zgarishda PostgreSQL WAL ga kichik delta emas, butun 8KB sahifani yozadi?

Sababi **Torn Page** (yirtilgan sahifa) muammosi:
- PostgreSQL sahifasi **8KB**.
- Linux OS va ko'pchilik disk bloklari **4KB**.
- Agar PostgreSQL 8KB sahifani diskka yozayotgan paytda (birinchi 4KB yozilib, ikkinchi 4KB yozilmasdan) tok o'chib qolsa, diskda yarmi eski, yarmi yangi "yirtilgan" sahifa qoladi. Oddiy WAL delta yozuvini bunday buzilgan sahifaga qo'llab bo'lmaydi.

Shuning uchun `full_page_writes = on` bo'lganda, checkpoint dan keyin har bir sahifaga qilingan **birinchi o'zgarishda** PostgreSQL sahifaning to'liq 8KB nusxasini WAL ga yozadi. Crash recovery paytida buzilgan sahifa to'liq ustidan yozilib tiklanadi, keyingi delta o'zgarishlar esa toza sahifaga qo'llanadi.

Bu shuni anglatadiki: agar `checkpoint_timeout` juda qisqa (masalan, 1 daqiqa) bo'lsa, sahifalar tez-tez birinchi marta o'zgaradi va WAL hajmi keskin shishib ketadi (**WAL amplification**). `checkpoint_timeout` ni `15-30min` ga oshirish WAL hajmini sezilarli kamaytiradi.

---

## 4. Crash Recovery Jarayoni

PostgreSQL kutilmaganda o'chib, qayta ishga tushganda:
1. `global/pg_control` faylidan oxirgi muvaffaqiyatli **Checkpoint REDO point** LSN ini o'qiydi.
2. Shu LSN dan boshlab oxirgi yozilgan WAL yozuvigacha ketma-ket o'qib boradi.
3. Har bir WAL yozuvi uchun: agar ma'lumot sahifasidagi `pd_lsn < wal_record_lsn` bo'lsa (yoki FPW bo'lsa), o'zgarishni sahifaga qayta qo'llaydi (**REDO**).
4. Commit qilinmasdan qolib ketgan tranzaksiyalarga kelsak: PostgreSQL da UNDO log yo'q. Ularning yozuvlari heap da qolaveradi, lekin `pg_xact` (Commit Log) da commit belgisi bo'lmagani uchun MVCC ularni hech kimga ko'rsatmaydi. Keyinroq `VACUUM` ularni tozalaydi.

---

**Keyingi bo'lim:** [Bo'lim 4: Transactions, Isolation Levels va Anomalies](04-isolation-levels.md) | [Mundarija](00-index.md)
