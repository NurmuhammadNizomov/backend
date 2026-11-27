# Bo'lim 7: Buffer va Binary Data

JavaScript dastlab faqat matn (UTF-16 string) bilan ishlash uchun yaratilgan. Node.js da esa TCP paketlari, fayllar va rasmlar kabi xom baytlar (raw binary data) bilan ishlash uchun `Buffer` klassi joriy etilgan.

---

## 1. `Buffer`, `ArrayBuffer`, `Uint8Array` va `DataView`

- **`ArrayBuffer`**: Xotiradan ajratilgan oddiy, qat'iy o'lchamli baytlar bloki. Unga to'g'ridan-to'g'ri murojaat qilib bo'lmaydi, buning uchun "view" kerak.
- **`Uint8Array`**: `ArrayBuffer` ustidagi view (har bir element 0..255 oralig'idagi 1 bayt).
- **`Buffer`**: Node.js ning `Uint8Array` dan meros olgan maxsus klassi. U V8 Heap dan tashqarida (C++ / external memory) joylashadi va tarmoq/fayl I/O uchun optimallashtirilgan qo'shimcha metodlarga (`toString('hex')`, `writeInt32BE`, `subarray`) ega.
- **`DataView`**: Bitta `ArrayBuffer` dan turli o'lchamdagi sonlarni (Int16, Float32) istalgan Endianness bilan o'qish/yozish imkonini beradi.

---

## 2. `Buffer.alloc()` vs `Buffer.allocUnsafe()` va 8KB Pool

- **`Buffer.alloc(size)`**: Ajratilgan xotirani darhol nollar (`0x00`) bilan to'ldiradi (zero-fill). Xavfsiz, lekin katta hajmlarda biroz sekinroq.
- **`Buffer.allocUnsafe(size)`**: Xotirani tozalamasdan ajratadi. Unda oldingi jarayonlardan qolgan tasodifiy yoki maxfiy ma'lumotlar (parollar, tokenlar) bo'lishi mumkin! Agar butun buferni darhol o'zingiz to'ldirmasangiz, xavfsizlik zaifligiga olib keladi.
- **`Buffer.from(data)`**: Berilgan string, massiv yoki `ArrayBuffer` dan nusxa olib yaratadi (xavfsiz).

### 8KB Internal Pool (`Buffer.poolSize = 8192`)
Kichik buferlar (`size <= 4096`, ya'ni `poolSize >>> 1`) uchun har safar OS dan C++ `malloc` so'rash qimmatga tushadi. Shuning uchun Node.js oldindan 8KB lik umumiy blok ajratadi (`slab allocation`) va `Buffer.allocUnsafe(100)` yoki `Buffer.from('hello')` chaqirilganda shu 8KB blokning bir qismini (`subarray`) beradi.

Muhim oqibat: Agar siz 8KB pool ichidan 10 baytli slice olib, uni uzoq vaqt xotirada ushlab tursangiz, qolgan 8182 bayt ham GC tomonidan tozalanmay qolishi mumkin (lekin bu faqat kichik pool uchun amal qiladi).

---

## 3. Endianness (LE vs BE) va Encoding

- **Encoding**: `Buffer.from('salom', 'utf8')`, `buf.toString('base64')`, `buf.toString('hex')`. Base64 hajmni ~33% ga oshiradi, Hex esa 2 barobar (har bir bayt 2 ta belgi).
- **Endianness**: Ko'p baytli sonlarni (masalan, 32-bit integer `0x12345678`) xotirada saqlash tartibi:
  - **Big-Endian (BE)**: Katta bayt birinchi keladi (`12 34 56 78`) — tarmoq protokollarida standart (Network Byte Order).
  - **Little-Endian (LE)**: Kichik bayt birinchi keladi (`78 56 34 12`) — x86/ARM protsessorlarda standart.

```ts
const buf = Buffer.alloc(4);
buf.writeUInt32BE(0x12345678, 0);
console.log(buf.toString('hex')); // '12345678'

buf.writeUInt32LE(0x12345678, 0);
console.log(buf.toString('hex')); // '78563412'
```

---

## 4. Zero-copy va Shared Memory

`buf.subarray(start, end)` yangi xotira ajratmaydi — u asl `Buffer` xotirasiga ko'rsatuvchi yangi view yaratadi (zero-copy). Agar `subarray` o'zgartirilsa, asl `Buffer` ham o'zgaradi. Nusxa olish kerak bo'lganda `Buffer.from(buf)` yoki `buf.copy()` ishlatiladi.

`Buffer` V8 Heap tashqarisida (`process.memoryUsage().arrayBuffers`) hisoblanadi. Shu sababli katta fayllarni `Buffer` ga yig'ib qo'yish `heapUsed` ni oshirmasa ham, containerning umumiy RAM (RSS) limitini oshirib OOM (Out of Memory) ga olib keladi.

---

**Keyingi bo'lim:** [08-streams.md](08-streams.md) — `Readable`, `Writable`, `Transform`, Backpressure va `stream.pipeline()`.
