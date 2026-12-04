# Interview Savollari: Bo'lim 4-6 (Partitioning, Materialized Views & Kafka Ingest)

### 1. `[Middle]` ClickHouse'da `PARTITION BY user_id` qilish nima uchun tizimni qulatadi?
**Javob:** Har bir `INSERT` ichidagi har bir unikal partitsiya qiymati uchun alohida papka (part) yaratiladi. Agar bitta batchda 5000 ta turli `user_id` bo'lsa, 5000 ta kichik part hosil bo'ladi. ClickHouse background merge jarayoni ulgurmaydi va partlar soni limitdan (`parts_to_throw_insert = 3000`) oshib, **"Too many parts"** xatosi bilan barcha insertlarni to'xtatib qo'yadi. `PARTITION BY` faqat past kardinalli vaqt birliklari (`toYYYYMM(ts)` yoki `toYYYYMMDD(ts)`) uchun ishlatilishi kerak.

### 2. `[Middle+]` ClickHouse Materialized View PostgreSQL'dagidan nimasi bilan farq qiladi?
**Javob:** PostgreSQL'da Materialized View bu — `REFRESH MATERIALIZED VIEW` chaqirilganda butun manba jadvalni qayta hisoblab saqlaydigan snapshot. ClickHouse'da esa u **`INSERT` trigger**idir: manba jadvalga yangi batch kelganda faqat o'sha batch ustida `SELECT` bajarib, natijani maqsadli jadvalga qo'shib boradi.
**Muhim oqibati:** Manba jadvaldan ma'lumot `DELETE` yoki `TTL` bilan o'chirilsa, ClickHouse Materialized View o'zgarmaydi.

### 3. `[Senior]` Dashboardda soatlik unikal foydalanuvchilar sonini (`DAU/HAU`) saqlash uchun nega oddiy `SummingMergeTree` da `uniq(user_id)` natijasini qo'shib bo'lmaydi?
**Javob:** Ikki xil soatdagi unikal foydalanuvchilar to'plamida kesishish (overlap) bo'ladi. Soat 10:00 da 100 ta, soat 11:00 da 120 ta unikal foydalanuvchi kirgan bo'lsa, ularning yig'indisi 220 emas, chunki 50 tasi ikkala soatda ham kirgan bo'lishi mumkin.
**Yechim:** `AggregatingMergeTree` ishlatib, `MV` da `uniqState(user_id)` (HyperLogLog holati) saqlanadi, o'qishda esa `uniqMerge(state)` chaqiriladi.

### 4. `[Middle]` Kafka Engine bilan ClickHouse'ga ma'lumot yozishda bitta buzuq JSON xabar kelsa nima bo'ladi?
**Javob:** Default holatda (`kafka_handle_error_mode = 'default'`) ClickHouse butun batchni parse qila olmay xato beradi va Kafka offsetni commit qilmaydi. Natijada consumer o'sha xabar ustida cheksiz aylanib (infinite retry loop) to'xtab qoladi.
**Yechim:** `kafka_handle_error_mode = 'stream'` (yoki `'dead_letter_queue'`) yoqib, xato xabarlarni `_error` va `_raw_message` virtual ustunlari orqali alohida DLQ jadvaliga yozib qo'yish kerak.

### 5. `[Middle+]` Ilova sekundiga 5000 ta alohida `INSERT` yuboryapti. Ilova kodini o'zgartirmasdan "Too many parts" muammosini qanday hal qilish mumkin?
**Javob:** ClickHouse'ning **Async Inserts** mexanizmini yoqish kerak (`async_insert = 1`). Bu rejimda ClickHouse kichik insertlarni xotiradagi buferga yig'adi va ma'lum hajm (`async_insert_max_data_size`) yoki vaqt (`async_insert_busy_timeout_ms`) to'lganda bitta katta part qilib diskka yozadi. Agar mijoz yozilishini kutishi shart bo'lsa `wait_for_async_insert = 1`, aks holda `0` qo'yiladi.

### 6. `[Senior]` `SELECT ... FROM big_table JOIN another_table` so'rovida `Memory limit exceeded` chiqmoqda. Birinchi nimani tekshirasiz?
**Javob:**
1. `JOIN` tartibini: ClickHouse o'ng tarafdagi jadvalni (`another_table`) to'liq RAM'ga yuklab hash-table quradi. Katta jadval o'ng tarafga tushib qolgan bo'lsa, jadvallar o'rnini almashtirish kerak (`small_table` o'ngda bo'lishi shart).
2. `JOIN` shartidan oldin o'ng jadvalni subquery orqali filtrlash (`WHERE` ni ichkariga kiritish), shunda RAM'ga kamroq qator yuklanadi.
3. Agar ikkala jadval ham juda katta bo'lsa, `join_algorithm = 'grace_hash'` (yoki `'partial_merge'`) ishlatib, RAM o'rniga diskdan foydalanish yoki ma'lumotni ingest paytida denormalizatsiya qilish.
