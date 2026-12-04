# Bo'lim 4: Transactions, Isolation Levels va Anomalies

Tranzaksiya: bu barcha amallar birgalikda muvaffaqiyatli yakunlanadigan (`COMMIT`) yoki butunlay bekor qilinadigan (`ROLLBACK`) mantiqiy birlik. Bir vaqtda yuzlab tranzaksiyalar bitta jadvalga murojaat qilganda, ularning bir-biriga ta'sirini **Isolation Levels** (izolyatsiya darajalari) boshqaradi.

---

## 1. Anomaliyalar (Concurrency Anomalies)

Izolyatsiya darajalarini tushunish uchun avval parallel tranzaksiyalarda uchraydigan 4 ta asosiy muammoni ko'rib chiqish kerak:

1. **Dirty Read**: Boshqa tranzaksiya hali `COMMIT` qilmagan (keyin `ROLLBACK` bo'lishi mumkin bo'lgan) o'zgarishni o'qib olish.
2. **Non-Repeatable Read**: Bitta tranzaksiya ichida ayni bir qatorni ikki marta `SELECT` qilganda, o'rtada boshqa tranzaksiya uni `UPDATE` qilib commit qilgani sababli har xil qiymat chiqishi.
3. **Phantom Read**: Bitta tranzaksiya ichida `WHERE` sharti bilan ikki marta `SELECT` qilganda, o'rtada boshqa tranzaksiya yangi qator `INSERT` qilib commit qilgani uchun ikkinchi safar yangi qatorlar paydo bo'lishi.
4. **Write Skew**: Ikki tranzaksiya bir xil snapshotdan o'qiydi, bir-biridan mustaqil ravishda *har xil* qatorlarni yangilaydi va commit qiladi. Natijada umumiy biznes qoidasi buziladi.

### Write Skew misoli
Navbatchi shifokorlar jadvalida kamida 1 ta shifokor navbatda qolishi shart. Hozir Ali va Vali navbatda (`on_call = true`). Ikkalasi ham bir vaqtda dam olishga ariza beradi:
- **Tx 1 (Ali):** `SELECT count(*) FROM doctors WHERE on_call = true;` -> `2` ta bor. Demak men chiqsam bo'ladi. `UPDATE doctors SET on_call = false WHERE name = 'Ali'; COMMIT;`
- **Tx 2 (Vali):** `SELECT count(*) FROM doctors WHERE on_call = true;` -> `2` ta bor. Demak men chiqsam bo'ladi. `UPDATE doctors SET on_call = false WHERE name = 'Vali'; COMMIT;`

Ikkala tranzaksiya har xil qatorlarni yangilagani uchun oddiy row lock to'qnashuvi bo'lmaydi. Natijada esa navbatda **0 ta** shifokor qoladi.

---

## 2. PostgreSQL Isolation Darajalari

SQL standartida 4 ta daraja bor, lekin PostgreSQL MVCC arxitekturasi tufayli ularni o'ziga xos tarzda amalga oshiradi:

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew |
| :--- | :--- | :--- | :--- | :--- |
| **Read Uncommitted** | Yo'q (PG da Read Committed kabi) | Mumkin | Mumkin | Mumkin |
| **Read Committed** (Default) | Yo'q | Mumkin | Mumkin | Mumkin |
| **Repeatable Read** | Yo'q | Yo'q | **Yo'q** (PG da!) | Mumkin |
| **Serializable** | Yo'q | Yo'q | Yo'q | **Yo'q** |

### Read Uncommitted
PostgreSQL da `READ UNCOMMITTED` tanlansa ham, u ichki tomondan `READ COMMITTED` sifatida ishlaydi. MVCC da commit bo'lmagan ma'lumotni o'qishning iloji yo'q.

### Read Committed (Standart)
Har bir alohida SQL buyruq (`SELECT`, `UPDATE`, `DELETE`) boshlanishidan oldin **yangi snapshot** olinadi.
- Bir tranzaksiya ichida `SELECT` dan keyin boshqa tranzaksiya commit qilsa, keyingi `SELECT` yangi ma'lumotni ko'radi.
- Agar `UPDATE ... WHERE balance > 0` ishlayotgan paytda qator boshqa tranzaksiya tomonidan lock qilingan bo'lsa, PostgreSQL kutadi. Lock bo'shagach, qatorni qayta tekshiradi (**EPQ: EvalPlanQual**): agar shart hamon to'g'ri bo'lsa yangilaydi, o'zgargan bo'lsa tashlab ketadi.

### Repeatable Read
Snapshot **tranzaksiyaning birinchi SQL buyrug'ida** bir marta olinadi va tranzaksiya oxirigacha o'zgarmaydi.
- SQL standartidan farqli ravishda, PostgreSQL ning `REPEATABLE READ` darajasi **Phantom Read ga ham yo'l qo'ymaydi**, chunki snapshot o'zgarmasdir.
- Agar siz o'zgartirmoqchi bo'lgan qatorni sizning snapshotizdan keyin boshqa tranzaksiya yangilab commit qilgan bo'lsa, PostgreSQL xato tashlaydi:
  `ERROR: could not serialize access due to concurrent update` (SQLSTATE `40001`).

### Serializable (SSI: Serializable Snapshot Isolation)
PostgreSQL da `SERIALIZABLE` darajasi barcha tranzaksiyalarni navbatma-navbat bajarish (global lock) orqali emas, balki **SSI** algoritmi orqali ishlaydi:
- O'qish va yozish bir-birini bloklamaydi.
- PostgreSQL `SIREAD` (predicate lock) orqali tranzaksiyalar orasidagi o'qish-yozish bog'liqliklarini (rw-antidependency) kuzatib boradi.
- Agar Write Skew kabi ketma-ketlashtirib bo'lmaydigan sikl aniqlansa, tranzaksiyalardan birini bekor qiladi: `ERROR: could not serialize access due to read/write dependencies among transactions` (SQLSTATE `40001`).

**Muhim qoida:** `REPEATABLE READ` yoki `SERIALIZABLE` ishlatganda ilova (backend code) `40001` xatosini ushlab, tranzaksiyani boshidan qayta urinib ko'rishi (**retry loop**) shart.

```go
// Go da 40001 xatosi uchun retry namunasi
for attempt := 0; attempt < 3; attempt++ {
    err := runTransaction(ctx, db)
    if isSerializationFailure(err) { // pgerr.Code == "40001"
        continue
    }
    return err
}
```

---

## 3. Optimistic vs Pessimistic Locking

Bir xil ma'lumotni ikki foydalanuvchi bir vaqtda o'zgartirishini boshqarishning ikki usuli bor:

### Pessimistic Locking (Oldindan qulflash)
To'qnashuv ehtimoli yuqori bo'lgan joylarda (masalan, bank hisobidan pul yechish, ombordagi oxirgi mahsulotni sotish) qatorni o'qish paytidayoq qulflab olinadi:

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 42 FOR UPDATE;
-- Boshqa tranzaksiya shu qatorni FOR UPDATE yoki UPDATE qila olmaydi, kutib turadi
UPDATE accounts SET balance = balance - 10000 WHERE id = 42;
COMMIT;
```

### Optimistic Locking (Versiya bilan tekshirish)
Qator o'qilayotganda hech qanday DB lock olinmaydi. Jadvalga `version` (yoki `updated_at`) ustuni qo'shiladi. Yangilash paytida versiya o'zgarmaganligi tekshiriladi:

```sql
-- 1. O'qish (locksiz)
SELECT id, title, version FROM orders WHERE id = 10; -- version = 5

-- 2. Foydalanuvchi formani to'ldiradi (sekundlar yoki daqiqalar o'tadi)

-- 3. Yangilash
UPDATE orders
SET status = 'confirmed', version = version + 1
WHERE id = 10 AND version = 5;
```

Agar `UPDATE` `0 rows affected` qaytarsa, demak bu orada boshqa birov qatorni o'zgartirib bo'lgan. Ilova foydalanuvchiga "Ma'lumot yangilangan, sahifani yangilang" degan xabar beradi. Uzoq davom etadigan foydalanuvchi amallarida DB connection va locklarni band qilmaslik uchun Optimistic Locking to'g'ri keladi.

---

**Keyingi bo'lim:** [Bo'lim 5: Locks, Deadlocks va `SELECT FOR UPDATE SKIP LOCKED`](05-locking.md) | [Mundarija](00-index.md)
