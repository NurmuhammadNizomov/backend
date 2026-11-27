# Bo'lim 8: Streams va Backpressure

Agar 2 GB lik video yoki CSV faylni `fs.readFile` bilan o'qib, keyin `res.send()` qilsangiz, serverning RAM xotirasi bir zumda to'lib OOM Kill ga uchraydi. Streams ma'lumotni kichik bo'laklarda (chunk) oqim sifatida qayta ishlash imkonini beradi.

---

## 1. 4 ta asosiy Stream turi

1. **`Readable`**: Ma'lumot o'qiladigan manba (`fs.createReadStream`, HTTP server `req`, `process.stdin`).
2. **`Writable`**: Ma'lumot yoziladigan manzil (`fs.createWriteStream`, HTTP server `res`, `process.stdout`).
3. **`Duplex`**: Ham o'qish, ham yozish mumkin bo'lgan mustaqil ikki tomonlama kanal (`net.Socket`).
4. **`Transform`**: Kiruvchi ma'lumotni o'zgartirib chiqaruvchi Duplex stream (`zlib.createGzip()`, `crypto.createCipheriv()`).

---

## 2. `highWaterMark`, `objectMode` va Internal Buffer

Har bir stream ichida kichik bufer (internal buffer) mavjud.
- **`highWaterMark`**: Buferning maksimal tavsiya etilgan hajmi. Default qiymat: oddiy bayt streamlar uchun **16 KB** (`16 * 1024`), `fs.createReadStream` uchun **64 KB**.
- **`objectMode: true`**: Stream baytlar (`Buffer`/`string`) o'rniga oddiy JS obyektlarini uzatadi (masalan, DB dan kelayotgan qatorlar). Bu rejimda `highWaterMark` bayt emas, **obyektlar soni** (default `16`) bo'ladi.

---

## 3. Backpressure Mexanizmi

Tasavvur qiling, siz SSD diskdan 500 MB/s tezlikda fayl o'qiyapsiz (`Readable`), lekin mijozga sekin 3G tarmoq orqali 1 MB/s tezlikda yuboryapsiz (`Writable`). Agar o'qishni to'xtatmasangiz, oradagi 499 MB/s farq RAM da to'planib serverni qulatadi.

**Backpressure** buni shunday hal qiladi:
1. `writable.write(chunk)` chaqirilganda, agar ichki bufer `highWaterMark` dan oshib ketsa, metod **`false`** qaytaradi.
2. `false` kelganda, `Readable` stream o'qishni vaqtincha to'xtatishi (`readable.pause()`) kerak.
3. `Writable` stream buferidagi ma'lumotlarni jo'natib bo'lgach, **`'drain'`** hodisasini chiqaradi (`emit('drain')`).
4. Shundan keyin `Readable` yana davom ettiriladi (`readable.resume()`).

```ts
function writeWithBackpressure(writable: NodeJS.WritableStream, chunks: Buffer[]) {
  let i = 0;
  function write() {
    let ok = true;
    while (i < chunks.length && ok) {
      ok = writable.write(chunks[i++]);
    }
    if (i < chunks.length) {
      writable.once('drain', write); // Bufer bo'shashini kutish
    }
  }
  write();
}
```

---

## 4. `.pipe()` vs `stream.pipeline()`

`.pipe()` backpressure ni avtomatik boshqaradi, lekin unda **jiddiy kamchilik** bor: **error propagation va cleanup qilmaydi**. Agar zanjirdagi o'rta stream xato bersa, boshqa streamlar avtomatik yopilmaydi va file descriptor leak (FD leak) yuzaga keladi.

Productionda har doim `node:stream/promises` dan **`pipeline()`** ishlating:
- Backpressure ni boshqaradi.
- Istalgan streamda xato chiqsa, qolgan barcha streamlarni avtomatik `destroy()` qiladi va xatoni `await` ga qaytaradi.

```ts
import { pipeline } from 'node:stream/promises';
import fs from 'node:fs';
import zlib from 'node:zlib';

await pipeline(
  fs.createReadStream('big-file.log'),
  zlib.createGzip(),
  fs.createWriteStream('big-file.log.gz')
);
```

---

## 5. Async Iterators va Web Streams API

`Readable` streamlar `Symbol.asyncIterator` ni qo'llab-quvvatlaydi, shu sabab ularni `for await...of` bilan o'qish juda qulay (va xato chiqqanda avtomatik tozalanadi):

```ts
for await (const chunk of fs.createReadStream('data.txt', { encoding: 'utf8' })) {
  processChunk(chunk);
}
```

Node 18+ dan boshlab standart **Web Streams API** (`ReadableStream`, `WritableStream`, `TransformStream`) ham global mavjud. `fetch()` javobi (`response.body`) aynan Web `ReadableStream` qaytaradi. Uni Node.js streamiga o'tkazish uchun `Readable.fromWeb(response.body)` ishlatiladi.

---

**Keyingi bo'lim:** [09-memory-gc.md](09-memory-gc.md) — V8 Heap tuzilishi, Garbage Collection va Memory Leak tahlili.
