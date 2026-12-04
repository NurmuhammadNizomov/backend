# Bo'lim 1: PostgreSQL Arxitekturasi: Process Model, Shared Buffers va Pages

PostgreSQL bitta katta ko'p oqimli (multi-threaded) jarayon sifatida ishlamaydi. U klassik Unix process-per-connection modeliga qurilgan. Har bir yangi mijoz ulanishi (connection) operatsion tizim darajasida alohida jarayon (OS process) ochilishiga olib keladi. Bu arxitektura izolyatsiya va barqarorlik beradi (bitta backend jarayoni qulasa, qolganlari darhol o'lib ketmaydi), lekin xotira va CPU kontekst almashinuvida (context switching) o'z narxiga ega.

---

## 1. Process-per-Connection Modeli

PostgreSQL ishga tushganda birinchi bo'lib **Postmaster** (`postgres`) jarayoni ko'tariladi. U tarmoq portini (odatda `5432`) tinglaydi, umumiy xotirani (shared memory) ajratadi va fonda ishlaydigan yordamchi jarayonlarni (background workers) ishga tushiradi.

```
                     [ Client App ]
                           |
                    TCP / Unix Socket
                           |
                           v
                  +-----------------+
                  |   Postmaster    | (Port 5432, fork())
                  +-----------------+
                    /      |       \
                   v       v        v
          [Backend 1] [Backend 2]  [Background Workers]
               |           |         - Checkpointer
               |           |         - Background Writer
               |           |         - WAL Writer
               |           |         - Autovacuum Launcher/Workers
               |           |         - Logical Replication Launcher
               +-----+-----+
                     |
                     v
        +-------------------------+
        |     Shared Memory       |
        | (shared_buffers, WAL,   |
        |  CLOG, Lock tables)     |
        +-------------------------+
```

### Asosiy jarayonlar vazifasi

1. **Postmaster**: Kiruvchi ulanishlarni qabul qiladi, autentifikatsiyani tekshiradi va har bir mijoz uchun `fork()` orqali alohida **Backend Process** yaratadi. Shundan so'ng mijoz to'g'ridan-to'g'ri shu backend jarayoni bilan gaplashadi.
2. **Backend Process**: Mijozdan kelgan SQL so'rovlarni parse qiladi, reja tuzadi (plan), bajaradi va natijani qaytaradi. Ulanish yopilganda jarayon ham tugaydi.
3. **Background Writer (`bgwriter`)**: `shared_buffers` ichidagi o'zgargan sahifalarni (dirty pages) asta-sekin diskka yozib boradi. Maqsad, backend jarayonlariga bo'sh joy tayyorlab turish va checkpoint paytidagi keskin I/O yuklamasini kamaytirish.
4. **Checkpointer**: Ma'lum vaqt oralig'ida barcha dirty sahifalarni diskka majburan tushiradi (flush) va crash recovery uchun tayanch nuqta yaratadi.
5. **WAL Writer**: Xotiradagi `wal_buffers` ichida yig'ilgan tranzaksiya jurnallarini diskdagi `pg_wal` fayllariga yozadi.
6. **Autovacuum Launcher va Workers**: O'chirilgan yoki yangilangan qatorlardan qolgan bo'sh joyni tozalaydi, statistikani yangilaydi va Transaction ID wraparound oldini oladi.

Backend jarayonlari `ps aux | grep postgres` buyrug'i orqali Linux tizimida alohida-alohida ko'rinib turadi.

---

## 2. Xotira Arxitekturasi

PostgreSQL xotirasi ikki katta qismga bo'linadi: barcha jarayonlar uchun umumiy **Shared Memory** va har bir backend jarayonining shaxsiy **Local Memory** qismi.

### `shared_buffers` (Umumiy Kesh)

PostgreSQL ma'lumotlarni to'g'ridan-to'g'ri diskdan o'qib-yozmaydi. Har qanday jadval yoki indeks sahifasi (8KB) avval `shared_buffers` ga yuklanadi.
- Odatda tizim umumiy RAM xotirasining **25%** qismi ajratiladi (masalan, 64GB RAM bo'lsa, `16GB`).
- Nega 80% emas? Chunki PostgreSQL operatsion tizimning **OS Page Cache** mexanizmiga ham tayanadi (Double Buffering). Agar `shared_buffers` juda katta qilinsa, OS keshiga joy kam qoladi va bir xil sahifa ikki joyda saqlanishi xotirani bekorga band qiladi.

```
[ Backend Process ]
       |
       v (1. Qidiruv)
[ shared_buffers ] ---> Topilsa: "Shared Hit" (eng tez)
       |
       | Topilmasa (miss)
       v
[ OS Page Cache ]  ---> Topilsa: OS RAM dan ko'chiradi (disk I/O yo'q)
       |
       | Topilmasa (miss)
       v
[ Disk / NVMe SSD ] --> Fizik o'qish ("Shared Read")
```

### `work_mem` (Jarayon ichki xotirasi)

Har bir `ORDER BY`, `DISTINCT`, `Hash Join`, `Merge Join` yoki `HashAggregate` amali bajarilayotganda backend jarayoni o'ziga `work_mem` hajmida xotira ajratadi. Agar ma'lumot bu hajmga sig'masa, PostgreSQL vaqtinchalik fayllarni diskka (`pgsql_tmp`) yozib saralashni boshlaydi (External Merge Sort). Bu so'rovni o'nlab barobar sekinlashtiradi.

Diqqat qilinadigan xavfli jihati: `work_mem` **har bir ulanish uchun emas, har bir amal (node) uchun** ajratiladi.
- Agar murakkab so'rovda 4 ta sort va hash join bo'lsa, bitta so'rov `4 * work_mem` yeydi.
- 200 ta faol ulanish bir vaqtda shunday so'rov yuborsa va `work_mem = 64MB` bo'lsa: `200 * 4 * 64MB = 51.2GB` RAM sarflanadi va OOM Killer PostgreSQL ni o'ldiradi.
- Shuning uchun global `work_mem` odatda `4MB - 16MB` atrofida saqlanadi, og'ir analitik so'rovlar uchun esa sessiya darajasida `SET LOCAL work_mem = '256MB';` ishlatiladi.

### `maintenance_work_mem` va `effective_cache_size`

- **`maintenance_work_mem`**: `VACUUM`, `CREATE INDEX`, `ALTER TABLE ADD FOREIGN KEY` kabi texnik amallar uchun ajratiladi. Bir vaqtda kam sonli jarayonlar ishlatgani uchun uni kattaroq (masalan, `512MB - 2GB`) qo'yish mumkin. `CREATE INDEX` tezligi bunga to'g'ridan-to'g'ri bog'liq.
- **`effective_cache_size`**: Bu haqiqiy ajratiladigan xotira emas, balki Query Planner uchun ishora (hint). U OS Page Cache + `shared_buffers` da taxminan qancha kesh borligini bildiradi (odatda umumiy RAM ning 50-75%). Planner shunga qarab Index Scan yoki Sequential Scan tanlaydi.

---

## 3. 8KB Heap Page Tuzilishi

PostgreSQL da jadvallar diskda **1GB** lik segment fayllar ko'rinishida saqlanadi (`base/<db_oid>/<relfilenode>`). Har bir fayl esa **8KB (8192 bayt)** o'lchamdagi sahifalarga (pages / blocks) bo'linadi. Barcha I/O amallari kamida bitta 8KB sahifa birligida yuradi.

```
+-------------------------------------------------------+ 0 bayt
| PageHeaderData (24 bayt)                              |
| (pd_lsn, pd_lower, pd_upper, pd_special, checksum)    |
+-------------------------------------------------------+ 24 bayt
| ItemIdData 1 | ItemIdData 2 | ItemIdData 3 | ...      | -> Line Pointers
| (offset, len)| (offset, len)| (offset, len)|          |    (pastga o'sadi)
+-------------------------------------------------------+ pd_lower
|                                                       |
|                    FREE SPACE                         |
|                                                       |
+-------------------------------------------------------+ pd_upper
|           ... | Tuple 3       | Tuple 2   | Tuple 1   | -> Haqiqiy qatorlar
|               |               |           |           |    (yuqoriga o'sadi)
+-------------------------------------------------------+ pd_special
| Special Space (faqat indekslar uchun, heap da 0 bayt) |
+-------------------------------------------------------+ 8192 bayt
```

### Sahifa qismlari

1. **PageHeaderData (24 bayt)**: Sahifa haqidagi metadata. `pd_lsn` oxirgi marta bu sahifani o'zgartirgan WAL yozuvining manzilini saqlaydi. `pd_lower` bo'sh joyning boshlanishini, `pd_upper` esa tugashini ko'rsatadi.
2. **Line Pointers (`ItemIdData`, har biri 4 bayt)**: Sahifa boshidan pastga qarab o'sadi. Har bir pointer haqiqiy qator (tuple) sahifaning qaysi baytida turganini (offset) va uzunligini saqlaydi. Indekslar to'g'ridan-to'g'ri tuple ning fizik bayt manziliga emas, balki `(page_number, line_pointer_index)` juftligiga (`ctid`) ishora qiladi. Natijada PostgreSQL sahifa ichida qatorlarni siqib joyini o'zgartirsa ham (defragmentation), indekslarni yangilash shart bo'lmaydi.
3. **Tuples (Heap Tuples)**: Sahifa oxiridan yuqoriga qarab yoziladi. Har bir qatorda 23 baytlik sarlavha (`xmin`, `xmax`, `ctid`, null bitmap) va ustun qiymatlari turadi.

### TOAST (The Oversized-Attribute Storage Technique)

PostgreSQL bitta qator (tuple) ni bir nechta 8KB sahifaga bo'lib yozishga ruxsat bermaydi. Agar `TEXT` yoki `JSONB` ustunida 50KB ma'lumot kelsa, u bitta 8KB sahifaga sig'maydi. Shu muammoni hal qilish uchun **TOAST** mexanizmi ishlaydi.

- Qator hajmi **~2KB** (`TOAST_TUPLE_THRESHOLD`) dan oshsa, PostgreSQL katta ustunlarni siqishga (LZ4 yoki PGLZ) harakat qiladi.
- Agar siqilgandan keyin ham qator sahifaga sig'masa, ustun qiymati alohida yordamchi TOAST jadvaliga (`pg_toast.pg_toast_<oid>`) 2KB bo'laklarga bo'linib ko'chiriladi.
- Asosiy jadvalda esa o'sha qiymat o'rniga 18 baytlik TOAST ko'rsatkichi (pointer) qoladi.

Ustunlar uchun TOAST strategiyalari (`ALTER TABLE ... ALTER COLUMN ... SET STORAGE ...`):
- **`EXTENDED`** (default): Avval siqadi, sig'masa tashqi TOAST jadvaliga ko'chiradi.
- **`EXTERNAL`**: Siqmaydi, to'g'ridan-to'g'ri tashqi TOAST jadvaliga ko'chiradi (allaqachon siqilgan rasm/fayl yoki `SUBSTRING()` amallari uchun tezroq).
- **`MAIN`**: Siqadi, lekin iloji boricha asosiy sahifada ushlab turishga harakat qiladi.
- **`PLAIN`**: Siqish va TOAST ga ko'chirishni taqiqlaydi (masalan, `integer` kabi kichik turlar uchun).

TOAST ning muhim afzalligi: agar siz `SELECT id, title FROM articles` qilib katta `body` ustunini so'ramasangiz, PostgreSQL umuman TOAST jadvaliga murojaat qilmaydi va I/O tejaladi.

---

**Keyingi bo'lim:** [Bo'lim 2: MVCC, Tuple Visibility va Vacuum](02-mvcc-vacuum.md) | [Mundarija](00-index.md)
