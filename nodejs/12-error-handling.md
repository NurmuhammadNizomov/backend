# Bo'lim 12: Error Handling va Graceful Shutdown

Production backendda xatolar chiqishi muqarrar. Muhimi qaysi xatodan keyin ilova ishlashda davom etishi mumkinligini, qaysi birida esa jarayonni darhol qayta ishga tushirish kerakligini ajratishdir.

---

## 1. Operational Errors vs Programmer Errors

1. **Operational Errors (Ishlash jarayonidagi xatolar)**:
   - Kutilgan tashqi muammolar: foydalanuvchi noto'g'ri JSON yubordi (`400`), DB ulanishi vaqtincha uzildi, tashqi API timeout berdi, fayl topilmadi (`ENOENT`).
   - **Yechim**: Xatoni tutib olish, logga yozish, mijozga tushunarli javob (`4xx`/`5xx`) qaytarish va ilovani ishlashda davom ettirish.
2. **Programmer Errors (Dasturchi xatolari / Buglar)**:
   - `TypeError: Cannot read properties of undefined`, noto'g'ri argument turi, mantiqiy buglar.
   - **Yechim**: Ilova holati (in-memory state) buzilgan bo'lishi mumkin. Bunday xatodan keyin ilovani saqlab qolishga urinish xavfli; uni loglab, jarayonni to'xtatish va K8s/PM2 orqali toza holatda qayta ishga tushirish kerak.

---

## 2. `uncaughtException` va `unhandledRejection`

- **`unhandledRejection`**: `.catch()` yozilmagan Promise rad etilganda ishga tushadi. Node 15+ dan boshlab bu avtomatik ravishda jarayonni crash qiladi (`--unhandled-rejections=throw`).
- **`uncaughtException`**: Hech qayerda `try/catch` bilan ushlanmagan sinxron xato chiqqanda ishga tushadi.

### Production xatosi: `process.on('uncaughtException', () => {})` bilan xatoni yutib yuborish
Agar siz `uncaughtException` ni ushlab, jarayonni to'xtatmasdan ishlashda davom etsangiz, V8 va Node.js ichki resurslari (ochiq fayllar, yarim qolgan streamlar) noaniq holatda qolib ketadi va memory leak yoki ma'lumot buzilishiga olib keladi.

To'g'ri yondashuv: xatoni sinxron logga yozish, metrics/Sentry ga jo'natish va **jarayonni yopish** (`process.exit(1)`).

---

## 3. Graceful Shutdown

Kubernetes podni yangilayotganda (`rolling update`) yoki Docker to'xtayotganda avval `SIGTERM` yuboradi va default 30 soniya (`terminationGracePeriodSeconds`) kutadi. Agar server darhol to'xtasa, o'sha onda bajarilayotgan to'lov yoki buyurtma so'rovlari uzilib qoladi.

To'g'ri Graceful Shutdown ketma-ketligi:
1. `SIGTERM` yoki `SIGINT` signalini ushlash.
2. Readiness probe (`/health/ready`) ga `503` qaytarishni boshlash (Load Balancer yangi trafik yubormasligi uchun).
3. `server.close()` chaqirish: yangi TCP ulanishlarni rad etadi, lekin hozir ishlayotgan so'rovlar javob berib bo'lishini kutadi.
4. Barcha HTTP so'rovlar tugagach, DB pool (`pool.end()`), Redis (`redis.quit()`), Kafka/RabbitMQ ulanishlarini yopish.
5. Agar belgilangan vaqt (masalan, 15 soniya) ichida tugamasa, `setTimeout(...).unref()` bilan majburiy `process.exit(1)` qilish.

```ts
let isShuttingDown = false;

async function shutdown(signal: string) {
  if (isShuttingDown) return;
  isShuttingDown = true;
  console.log(`${signal} qabul qilindi. Graceful shutdown boshlandi...`);

  const forceExitTimer = setTimeout(() => {
    console.error('Shutdown timeout, majburiy to\'xtatish');
    process.exit(1);
  }, 15_000);
  forceExitTimer.unref(); // Agar hamma narsa tez yopilsa, timer jarayonni ushlab turmaydi

  server.close(async () => {
    await dbPool.end();
    await redisClient.quit();
    console.log('Barcha ulanishlar yopildi.');
    process.exit(0);
  });
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

---

**Keyingi bo'lim:** [13-security.md](13-security.md) — Prototype Pollution, ReDoS, `--permission` modeli va Supply Chain xavfsizligi.
