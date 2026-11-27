# Bo'lim 5: libuv Thread Pool va Async I/O

Node.js da hamma asinxron operatsiyalar ham bir xil mexanizm bilan bajarilmaydi. Qaysi operatsiya OS kerneliga, qaysi biri `libuv` thread pooliga tushishini bilish highload ilovalarda bottlenecklarni topish uchun hal qiluvchi ahamiyatga ega.

---

## 1. Network I/O vs Thread Pool Operatsiyalari

- **OS Kernel Async Primitives (`epoll`, `kqueue`, `IOCP`)**:
  TCP/UDP soketlar, HTTP server/klient so'rovlari, pipe'lar. Bular thread poolni **band qilmaydi**. Minglab parallel tarmoq so'rovlari bitta thread va OS kernel hodisalari orqali boshqariladi.
- **libuv Thread Pool**:
  OS kernellarida barcha fayl tizimi va CPU-intensiv C++ operatsiyalari uchun yagona non-blocking API yo'q. Shu sababli quyidagilar **libuv Thread Pool** da bajariladi:
  - `node:fs` (barcha asinxron fayl operatsiyalari, `fs.FSWatcher` dan tashqari).
  - `dns.lookup()` (OS ning `getaddrinfo` funksiyasini chaqiradi, u esa sinxron).
  - `node:crypto`: `crypto.pbkdf2()`, `crypto.scrypt()`, `crypto.randomBytes()` (asinxron varianti), `crypto.generateKeyPair()`.
  - `node:zlib`: barcha asinxron siqish/ochish amallari (`gzip`, `deflate`, `brotli`).

---

## 2. `UV_THREADPOOL_SIZE` va Tuning

Default holatda `libuv` thread poolida **4 ta thread** mavjud. Maksimal qiymat `1024` gacha ko'tarilishi mumkin.

```bash
UV_THREADPOOL_SIZE=16 node server.js
```

Muhim qoida: `process.env.UV_THREADPOOL_SIZE = '16'` ni JS kodi ichida yozsangiz, u **thread pool ishga tushishidan oldin** (birinchi `fs`, `crypto` yoki `dns.lookup` chaqirilishidan avval) bajarilishi shart. Eng ishonchli usul — shell yoki Docker env orqali berish.

### Production xatosi: Thread pool tiqilishi (Contention)
Tasavvur qiling, tizimda `scrypt` bilan parol tekshiruvchi login endpoint bor va parallel ravishda katta fayllar `fs.readFile` bilan o'qilyapti. Agar 4 ta foydalanuvchi bir vaqtda login qilsa, 4 ta `scrypt` vazifasi butun thread poolni band qiladi. Natijada hatto kichik konfiguratsiya faylini o'qish ham navbatda kutib qoladi. Bunday hollarda CPU yadrolar soniga moslab `UV_THREADPOOL_SIZE` ni oshirish yoki og'ir kriptografiyani `worker_threads` ga chiqarish kerak.

---

## 3. `dns.lookup()` vs `dns.resolve()`

Node.js da domen nomini IP manzilga aylantirishning ikki xil yo'li bor va ularning ichki ishlashi mutlaqo boshqacha:

| Xususiyat | `dns.lookup(host)` | `dns.resolve4(host)` |
|---|---|---|
| Ishlash mexanizmi | OS `getaddrinfo()` (C kutubxonasi) | To'g'ridan-to'g'ri UDP/TCP tarmoq so'rovi (c-ares) |
| Thread Pool band qiladimi? | **Ha** (libuv thread pool) | **Yo'q** (OS kernel network I/O) |
| `/etc/hosts` faylini o'qiydimi? | Ha | Yo'q |
| `http.request` / `fetch` nimani ishlatadi? | Default `dns.lookup()` | Custom `lookup` berilsa ishlatish mumkin |

Agar mikroservisingiz soniyasiga minglab tashqi HTTP so'rov yuborsa (masalan, `api.payment.uz` ga), har bir yangi TCP ulanish `dns.lookup()` orqali thread poolni band qiladi. Yechim: HTTP Keep-Alive yoqish (ulanishlarni qayta ishlatish) yoki DNS caching / `dns.resolve` ishlatish.

---

## 4. File System Operatsiyalari: `fs.promises` vs `fs.readFileSync`

- **`fs.readFileSync()`**: Asosiy threadni (Event Loop ni) to'liq bloklaydi. Faqat ilova ishga tushish (startup) paytida config o'qish uchun ruxsat etiladi, HTTP request handler ichida ishlatish taqiqlanadi.
- **`fs.promises.readFile()`**: Thread pooldan foydalanadi, Event Loop bloklanmaydi. Lekin butun faylni xotiraga (Buffer) yuklaydi.
- **`fs.createReadStream()`**: Katta fayllar uchun eng to'g'ri yo'l. Faylni bo'laklab (chunk, default 64KB) o'qiydi va xotirani to'ldirmaydi.

```ts
import fs from 'node:fs/promises';

// Yaxshi: startup da yoki kichik fayllar uchun
const config = JSON.parse(await fs.readFile('./config.json', 'utf-8'));
```

---

**Keyingi bo'lim:** [06-event-emitter.md](06-event-emitter.md) — `EventEmitter` ichki tuzilishi, `error` hodisasi va memory leaklar.
