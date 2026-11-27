# Bo'lim 4: Event Loop — 6 Faza va Microtasks

Event Loop Node.js ning yuragi hisoblanadi. U bitta asosiy thread ichida asinxron callbacklarni qanday tartibda va qachon bajarishni belgilaydi.

---

## 1. Event Loopning 6 ta fazasi

Har bir iteratsiya (tick) quyidagi fazalardan ketma-ket o'tadi. Har bir fazada o'ziga tegishli FIFO navbat (queue) mavjud:

```text
   ┌───────────────────────────┐
┌─>│           timers          │  setTimeout, setInterval callbacklari
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks     │  Tizim xatolari (masalan, TCP ECONNREFUSED)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare       │  libuv ichki tayyorgarlik ishlari
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           poll            │  Yangi I/O hodisalarini kutish va I/O callbacklar
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │           check           │  setImmediate() callbacklari
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │      close callbacks      │  socket.on('close', ...) va boshqalar
│  └─────────────┬─────────────┘
└────────────────┘
```

1. **Timers**: Vaqti kelgan `setTimeout` va `setInterval` callbacklari bajariladi. Vaqt aniq emas, bu **minimal kutish vaqti** (agar asosiy thread band bo'lsa, kechikadi).
2. **Pending Callbacks**: Oldingi sikldan qolgan tizim darajasidagi I/O callbacklar (masalan, ba'zi TCP xatoliklari).
3. **Idle, Prepare**: Faqat libuv ning ichki ehtiyojlari uchun.
4. **Poll**: Eng muhim faza. Tayyor I/O callbacklarni (fayl o'qish, HTTP so'rov ma'lumotlari) bajaradi. Agar navbat bo'sh bo'lsa va `setImmediate` rejalashtirilgan bo'lsa, darhol **Check** fazasiga o'tadi. Aks holda, keyingi timer vaqtigacha I/O hodisalarini kutib turadi.
5. **Check**: `setImmediate()` callbacklari aynan shu fazada bajariladi.
6. **Close Callbacks**: `socket.destroy()` yoki `stream.close()` natijasidagi `'close'` hodisalari.

---

## 2. Microtasks: `process.nextTick()` vs `queueMicrotask()` vs `Promise.then()`

Microtasklar Event Loop fazalari qatoriga kirmaydi. Ular **har bir faza tugagandan keyin** (va har bir callback bajarilgandan so'ng, Node 11+ dan beri) Event Loop keyingi bosqichga o'tishidan oldin **to'liq bo'shatiladi**.

Ustuvorlik tartibi:
1. **`process.nextTick()` navbati** (eng yuqori ustuvorlik — birinchi bo'lib oxirigacha tozalanadi).
2. **Microtask navbati** (`Promise.then/catch/finally`, `queueMicrotask()`, `async/await` davomi).

```ts
setTimeout(() => console.log('1. setTimeout'), 0);
setImmediate(() => console.log('2. setImmediate'));
Promise.resolve().then(() => console.log('3. Promise'));
process.nextTick(() => console.log('4. nextTick'));
console.log('5. sync');
```

Chiqish tartibi:
`5. sync` -> `4. nextTick` -> `3. Promise` -> (`1. setTimeout` va `2. setImmediate` tartibi CPU tezligiga bog'liq).

---

## 3. `setTimeout(fn, 0)` vs `setImmediate(fn)`

Top-level modulda `setTimeout(fn, 0)` aslida `setTimeout(fn, 1)` sifatida ishlaydi (1ms minimal chegara). Agar Event Loop boshlanganda 1ms o'tib bo'lgan bo'lsa, `Timers` fazasida `setTimeout` birinchi ishlaydi; ulgurmagan bo'lsa `Poll` dan o'tib `Check` fazasida `setImmediate` birinchi ishlaydi. Shuning uchun ularning tartibi **noaniq (non-deterministic)**.

Lekin I/O callback (masalan, `fs.readFile`) ichida ular **Poll** fazasida ro'yxatga olinadi. Poll fazasidan keyin har doim **Check** fazasi kelgani uchun, I/O ichida **`setImmediate` har doim `setTimeout(..., 0)` dan oldin ishlaydi**.

```ts
import fs from 'node:fs';

fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
});
// Natija har doim:
// immediate
// timeout
```

---

## 4. Event Loop Blocking va Starvation

### Blocking (Bloklash)
Agar sinxron kod (masalan, 10 million elementli massivni saralash, `JSON.parse` 50MB fayl uchun, yoki katta `RegExp`) 500ms davomida ishlasa, Event Loop shu 500ms ichida na yangi HTTP so'rovlarni qabul qiladi, na tayyor I/O javoblarini qaytaradi.

### Starvation (Och qolish)
Agar `process.nextTick()` ichida rekursiv ravishda yana `process.nextTick()` chaqirilsa, `nextTick` navbati hech qachon tugamaydi. Event Loop `Poll` fazasiga o'ta olmaydi va I/O to'liq to'xtab qoladi.

```ts
// XAVFLI: Event Loop I/O starvation
function recursiveNextTick() {
  process.nextTick(recursiveNextTick);
}

// XAVFSIZ: setImmediate keyingi Event Loop iteratsiyasiga o'tkazadi, I/O ishlayveradi
function recursiveImmediate() {
  setImmediate(recursiveImmediate);
}
```

---

**Keyingi bo'lim:** [05-libuv-threadpool.md](05-libuv-threadpool.md) — `UV_THREADPOOL_SIZE`, `dns.lookup` vs `dns.resolve` va file system I/O.
