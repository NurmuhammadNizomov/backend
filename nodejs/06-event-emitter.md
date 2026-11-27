# Bo'lim 6: EventEmitter va Observer Pattern

Node.js ning ko'plab asosiy modullari (`http.Server`, `fs.ReadStream`, `process`, `net.Socket`) `node:events` modulidagi `EventEmitter` klassidan meros oladi. U Observer (Publish/Subscribe) patternining Node.js dagi asosiy implementatsiyasidir.

---

## 1. `EventEmitter` ichki tuzilishi

`EventEmitter` ichkarida oddiy lug'at (map: `_events`) saqlaydi. Kalit sifatida hodisa nomi (string yoki Symbol), qiymat sifatida esa:
- 1 ta listener bo'lsa: to'g'ridan-to'g'ri funksiya reference (massiv yaratish xarajatidan qochish uchun).
- 2 va undan ko'p listener bo'lsa: funksiyalar massivi (`Function[]`).

Asosiy metodlar:
- `on(event, fn)` / `addListener`: Listener ro'yxat oxiriga qo'shiladi.
- `prependListener(event, fn)`: Listener ro'yxat boshiga qo'shiladi.
- `once(event, fn)`: Bir marta ishlagandan so'ng o'zini avtomatik `off` qiladigan wrapper funksiya qo'shadi.
- `emit(event, ...args)`: Ro'yxatdagi barcha listenerlarni ketma-ket chaqiradi.
- `off(event, fn)` / `removeListener`: Aniq bir listener funksiyani olib tashlaydi.

---

## 2. Sinxron vs Asinxron `emit()`

Keng tarqalgan xato tushuncha: "`EventEmitter` asinxron ishlaydi". Aslida **`emit()` mutlaqo sinxron ishlaydi**. `emitter.emit('data', payload)` chaqirilganda, barcha ro'yxatdan o'tgan listenerlar shu zahoti, birin-ketin (registration tartibida) bajariladi va faqat ular tugagandan keyingina `emit()` dan keyingi qatorga o'tiladi.

```ts
import { EventEmitter } from 'node:events';

const bus = new EventEmitter();

bus.on('order:created', (id: string) => {
  console.log('1. Listener:', id);
});

console.log('0. Emitdan oldin');
bus.emit('order:created', 'ORD-101');
console.log('2. Emitdan keyin');

// Tartib: 0 -> 1 -> 2
```

Agar listener ichida og'ir sinxron kod bo'lsa, `emit()` chaqirgan joy ham kutib qoladi. Listenerni asinxron qilish uchun uning ichida `setImmediate()` yoki `queueMicrotask()` ishlatish kerak.

---

## 3. `error` hodisasi va Crash mexanizmi

`EventEmitter` da `'error'` nomli hodisa alohida qoidaga bo'ysunadi. Agar `emitter.emit('error', new Error('fail'))` chaqirilsa va `'error'` hodisasi uchun birorta ham listener ro'yxatdan o'tmagan bo'lsa, Node.js xatoni `throw` qiladi (stack trace chiqarib jarayonni to'xtatadi).

```ts
const emitter = new EventEmitter();

// HAR DOIM error listener qo'shing
emitter.on('error', (err) => {
  console.error('Emitter xatosi ushlandi:', err.message);
});

emitter.emit('error', new Error('Tarmoq uzildi'));
```

Node 12+ dan boshlab `events.captureRejections = true` opsiyasi ham mavjud: u `async` listenerlar qaytargan rejected Promise larni avtomatik `'error'` hodisasiga yo'naltiradi.

---

## 4. `MaxListenersExceededWarning` va Memory Leaklar

Default holatda bitta hodisaga 10 tadan ko'p listener biriktirilsa, Node.js konsolga `MaxListenersExceededWarning` ogohlantirishini chiqaradi. Bu xato emas, balki potensial **memory leak** signali.

### Production xatosi: Request handler ichida `on()` chaqirish
Agar har bir HTTP so'rov kelganda global `db` yoki `redis` obyektiga `redis.on('message', handler)` qo'shilsa va so'rov tugaganda `off()` qilinmasa, har so'rovda yangi closure xotirada qolib ketadi.

Yechim:
1. Vaqtinchalik tinglash uchun `once()` yoki `events.once(emitter, 'ready', { signal })` (AbortSignal bilan) ishlating.
2. Komponent yopilganda `emitter.off(event, fn)` bilan tozalang (`once` ishlatganda ham agar hodisa hech qachon kelmasa, AbortController orqali bekor qiling).
3. Haqiqatan ham 10 tadan ko'p doimiy listener kerak bo'lsa, `emitter.setMaxListeners(50)` bilan cheklovni oshiring.

---

**Keyingi bo'lim:** [07-buffers.md](07-buffers.md) — `Buffer`, `ArrayBuffer`, 8KB pool va binary ma'lumotlar.
