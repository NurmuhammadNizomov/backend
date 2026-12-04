# Interview: Bo'lim 4 — Event Loop va Microtasks

---

### 1. Event Loop fazalarini sanab bering. `[Middle]`

**Javob:**
6 ta faza ketma-ket aylanadi:
1. **Timers**: `setTimeout` va `setInterval` callbacklari.
2. **Pending Callbacks**: Tizim darajasidagi kechiktirilgan I/O callbacklar.
3. **Idle, Prepare**: libuv ichki fazasi.
4. **Poll**: Yangi I/O hodisalarini kutish va tayyor I/O callbacklarni bajarish.
5. **Check**: `setImmediate()` callbacklari.
6. **Close Callbacks**: `socket.on('close', ...)` kabi yopilish hodisalari.

---

### 2. `process.nextTick()` va `Promise.then()` (microtask) qaysi biri birinchi ishlaydi? `[Middle+]`

**Javob:**
Har bir faza va callback tugagandan so'ng, avval **`process.nextTick()`** navbati to'liq bo'shatiladi, shundan keyingina **Microtask (`Promise.then`, `queueMicrotask`)** navbati bajariladi. Ikkalasi ham Event Loop keyingi fazaga o'tishidan oldin tozalanadi.

---

### 3. `setTimeout(fn, 0)` va `setImmediate(fn)` qachon qaysi biri birinchi ishlaydi? `[Middle+]`

**Javob:**
- **Top-level modulda**: Tartib noaniq (CPU tezligiga bog'liq, chunki `setTimeout(fn, 0)` aslida 1ms kutadi).
- **I/O callback ichida** (masalan, `fs.readFile` ichida): **`setImmediate` har doim birinchi ishlaydi**, chunki I/O callback **Poll** fazasida bajariladi va undan keyin bevosita **Check** (`setImmediate`) fazasi keladi; `Timers` esa keyingi siklda keladi.

---

### 4. Event Loop Starvation nima va qanday yuzaga keladi? `[Senior]`

**Javob:**
Agar rekursiv ravishda `process.nextTick()` yoki `Promise.resolve().then(...)` chaqirilsa, microtask navbati hech qachon bo'shamaydi. Event Loop `Poll` fazasiga o'ta olmaydi va server yangi tarmoq so'rovlarini qabul qila olmay qotib qoladi (I/O starvation). Bunday rekursiv vazifalarni keyingi iteratsiyaga o'tkazish uchun `setImmediate()` ishlatish kerak.
