# Interview: Bo'lim 3 — Process va AsyncLocalStorage

---

### 1. `SIGTERM` va `SIGKILL` farqi nimada? `[Junior+]`

**Javob:**
- **`SIGTERM`**: Dasturni xushmuomala to'xtatish signali (Docker/K8s pod o'chirilayotganda yuboradi). Uni `process.on('SIGTERM', ...)` bilan ushlab, faol so'rovlarni tugatish va DB ulanishlarini yopish mumkin.
- **`SIGKILL`** (`kill -9`): Operatsion tizim darhol jarayonni to'xtatadi. Uni kod orqali ushlab qolish yoki bekor qilish imkonsiz.

---

### 2. Nima uchun `process.exit(1)` ni to'g'ridan-to'g'ri chaqirish tavsiya etilmaydi? `[Middle]`

**Javob:**
`process.exit()` Event Loop dagi kutilayotgan asinxron amallarni (`stdout` ga log yozish, HTTP javobini yuborish, DB tranzaksiyasini yopish) tugatmasdan jarayonni uzib qo'yadi. Buning o'rniga `process.exitCode = 1` belgilab, ochiq resurslarni (`server.close()`, `db.end()`) yopish kerak.

---

### 3. `AsyncLocalStorage` qanday ishlaydi va productionda nima uchun kerak? `[Middle+]`

**Javob:**
`AsyncLocalStorage` (`node:async_hooks`) asinxron zanjir (`Promise`, `async/await`, `setTimeout`) davomida kontekstni (`requestId`, `userId`, `traceId`) har bir funksiyaga parametr sifatida uzatmasdan saqlab turadi.

**Production misol:** HTTP middleware ichida `als.run({ requestId }, next)` chaqiriladi. Shundan keyin istalgan chuqurlikdagi service yoki repository loggeri `als.getStore()?.requestId` ni o'qib, barcha loglarni bitta so'rovga bog'laydi.

---

### 4. Node.js da asosiy Exit Code lar nimani anglatadi (`1`, `4`, `5`, `7`, `137`, `143`)? `[Middle]`

**Javob:**
- `0`: Normal chiqish.
- `1`: Uncaught Fatal Exception (ushlanmagan xato).
- `4`: Internal JS Evaluation Failure (bootstrap ichki funksiyasi xatosi).
- `5`: Fatal V8 Error (masalan, V8 Heap xotira yetishmasligi).
- `7`: Internal Exception Handler Run-time Failure (`uncaughtException` handlerining o'zida xato).
- `137` (`128 + 9`): `SIGKILL` (ko'pincha Docker/K8s OOMKill).
- `143` (`128 + 15`): `SIGTERM` (graceful shutdown signali).
