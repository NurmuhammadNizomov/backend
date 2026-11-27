# Interview: Bo'lim 8 — Streams va Backpressure

---

### 1. Backpressure nima va u qanday ishlaydi? `[Middle+]`

**Javob:**
`Readable` stream `Writable` stream qabul qila oladigan tezlikdan tezroq ma'lumot yuborganda xotira to'lib ketishining oldini oluvchi mexanizm.
1. `writable.write(chunk)` chaqirilganda ichki bufer `highWaterMark` dan oshsa, u `false` qaytaradi.
2. Producer o'qishni to'xtatishi (`pause()`) kerak.
3. Consumer buferni bo'shatgach `'drain'` hodisasini chiqaradi va shundan keyingina yozish davom ettiriladi.

---

### 2. Nima uchun `.pipe()` o'rniga `stream.pipeline()` ishlatish kerak? `[Middle+]`

**Javob:**
`.pipe()` xatolarni keyingi streamlarga uzatmaydi (error propagation yo'q) va bitta stream qulaganda qolganlarini avtomatik yopmaydi, bu esa File Descriptor (FD) va memory leak ga olib keladi. `stream.pipeline()` esa xato chiqqanda zanjirdagi barcha streamlarni avtomatik `destroy()` qiladi va Promise orqali bitta joyda xatoni qaytaradi.

---

### 3. `highWaterMark` nima? `objectMode: true` da u nimani anglatadi? `[Senior]`

**Javob:**
`highWaterMark` streamning ichki bufer chegarasi. Oddiy binary streamda bu **baytlar soni** (default 16KB, `fs` da 64KB). `objectMode: true` yoqilganda esa stream bayt o'rniga JS obyektlarini uzatadi va `highWaterMark` **obyektlar sonini** (default 16 ta) bildiradi.
