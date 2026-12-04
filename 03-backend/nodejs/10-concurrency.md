# Bo'lim 10: Child Process, Cluster va Worker Threads

Bitta Node.js jarayoni faqat 1 ta CPU yadrosidan foydalanadi. 8 yadroli serverda bitta `node` jarayonini ishlatish resursning 87.5% ini bo'sh qoldirish demakdir. Ko'p yadrodan foydalanish uchun 3 xil mexanizm mavjud.

---

## 1. `child_process` (`spawn`, `exec`, `execFile`, `fork`)

Tashqi OS buyruqlari yoki alohida Node jarayonini ishga tushirish uchun ishlatiladi:

| Metod | Shell ishga tushiradimi? | Ma'lumot qaytarishi | Qachon ishlatiladi |
|---|---|---|---|
| `spawn(cmd, args)` | Yo'q (default) | Stream (`stdout`, `stderr`) | Katta chiqishli jarayonlar (`ffmpeg`, `tar`) |
| `exec(cmd)` | **Ha** (`/bin/sh`) | Buffer (default max 1MB) | Qisqa shell buyruqlari (Command Injection xavfi bor!) |
| `execFile(file, args)` | Yo'q | Buffer | Aniq binary faylni xavfsiz ishga tushirish |
| `fork(modulePath)` | Yo'q | IPC kanal (`send`/`message`) | Alohida Node.js skriptini ishga tushirish |

---

## 2. `cluster` Moduli (I/O Scaling)

`cluster` bitta server portini (masalan, `:3000`) bir nechta mustaqil Node.js jarayonlari (workerlar) o'rtasida taqsimlaydi.
- **Master (Primary) process**: Portni tinglaydi va kiruvchi TCP ulanishlarni workerlarga **Round-Robin** algoritmi bilan tarqatadi (Linux/macOS da default).
- **Worker processlar**: Har biri o'zining alohida V8 Heap va Event Loop iga ega mustaqil OS jarayoni.

```ts
import cluster from 'node:cluster';
import os from 'node:os';
import http from 'node:http';

if (cluster.isPrimary) {
  const cpus = os.availableParallelism();
  for (let i = 0; i < cpus; i++) cluster.fork();

  cluster.on('exit', (worker) => {
    console.log(`Worker ${worker.process.pid} to'xtadi, yangisi ochilmoqda...`);
    cluster.fork();
  });
} else {
  http.createServer((_req, res) => res.end('OK')).listen(3000);
}
```

Eslatma: Docker/Kubernetes muhitida odatda `cluster` o'rniga har bir containerda 1 ta Node jarayoni ishlatiladi va scaling K8s ReplicaSet orqali qilinadi. PM2 (`pm2 start -i max`) esa aynan `cluster` modulidan foydalanadi.

---

## 3. `worker_threads` (CPU-bound Tasks)

`cluster` dan farqli o'laroq, `worker_threads` yangi OS jarayoni ochmaydi — u **bitta jarayon ichida** yangi thread (va yangi V8 Isolate + Event Loop) yaratadi. Bu xotira jihatidan ancha yengil va threadlar o'rtasida tezkor aloqa qilish imkonini beradi:

- **`MessageChannel` / `parentPort`**: Ma'lumot structured clone algoritmi bilan nusxalanadi yoki `transferList` (zero-copy `ArrayBuffer` transfer) orqali uzatiladi.
- **`SharedArrayBuffer` va `Atomics`**: Bir xil xotira blokini bir nechta threadlar o'rtasida nusxalamasdan ulashish va race condition oldini olish uchun atomik operatsiyalar (`Atomics.add`, `Atomics.wait`).

```ts
import { Worker, isMainThread, parentPort, workerData } from 'node:worker_threads';

if (isMainThread) {
  const worker = new Worker(__filename, { workerData: { n: 40 } });
  worker.on('message', (result) => console.log('Natija:', result));
} else {
  // Og'ir CPU hisoblash asosiy Event Loopni bloklamaydi
  const result = heavyCompute(workerData.n);
  parentPort?.postMessage(result);
}
```

### Production xatosi: Har bir so'rovda `new Worker()` yaratish
Har bir `new Worker()` chaqiruvi yangi V8 Isolate yaratadi (bu ~30-50ms va bir necha MB xotira oladi). Productionda har doim oldindan yaratilgan **Worker Pool** (masalan, `piscina` kutubxonasi) ishlatish kerak.

---

## 4. Qachon qaysi biri?

- **`cluster` (yoki K8s replicas)**: HTTP server throughputini oshirish, barcha CPU yadrolarida web so'rovlarni qabul qilish (I/O scaling).
- **`worker_threads`**: Rasm/video resize, PDF generatsiya, og'ir shifrlash, katta ma'lumot parse qilish kabi CPU-bound vazifalar.
- **`child_process`**: Python skripti, `ffmpeg` yoki `wkhtmltopdf` kabi tashqi dasturlarni ishga tushirish.

---

**Keyingi bo'lim:** [11-networking.md](11-networking.md) — `node:net`, `http.Agent`, Keep-Alive timeoutlar, `undici` va TLS.
