# Interview: Bo'lim 12 — Graceful Shutdown

---

### 1. Operational Error va Programmer Error farqi nimada? `[Middle]`

**Javob:**
- **Operational Error**: Kutilgan tashqi xato (tarmoq uzilishi, noto'g'ri input `400`, DB timeout). Buni ushlab, loglab, foydalanuvchiga javob qaytarib ishlashda davom etish kerak.
- **Programmer Error**: Dasturchi bugi (`TypeError`, `undefined` dan o'qish). Ilova holati buzilgan bo'lishi mumkin, shuning uchun loglab jarayonni toza qayta ishga tushirish kerak.

---

### 2. `uncaughtException` hodisasini ushlab, jarayonni yopmasdan ishlashda davom etish mumkinmi? `[Middle+]`

**Javob:**
Yo'q. `uncaughtException` chiqqanda V8 va Node.js ichki resurslari (ochiq streamlar, locklar, yarim qolgan obyektlar) noaniq holatda qoladi. Jarayonni davom ettirish memory leak yoki ma'lumot buzilishiga olib keladi. Xatoni sinxron loglab, resurslarni yopib `process.exit(1)` qilish kerak.

---

### 3. Kubernetesda Node.js ilovasi uchun Graceful Shutdown qanday amalga oshiriladi? `[Senior]`

**Javob:**
1. `SIGTERM` signalini tinglash.
2. Readiness endpoint (`/health/ready`) ga `503` qaytarishni boshlash (K8s Service endi yangi trafik yubormaydi).
3. `server.close()` chaqirib, yangi TCP ulanishlarni to'xtatish va joriy so'rovlar tugashini kutish.
4. So'rovlar tugagach `db.end()`, `redis.quit()`, `kafka.disconnect()` bajarish.
5. Xavfsizlik uchun `setTimeout(..., 15000).unref()` qo'yib, osilib qolsa majburiy chiqish.
