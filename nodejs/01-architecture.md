# Bo'lim 1: Node.js Arxitekturasi: V8, libuv va C++ Bindings

Node.js JavaScript tilini brauzerdan tashqarida ishlatish uchun yaratilgan runtime muhitidir. U ikkita asosiy komponentga tayanadi: JavaScript kodini mashina kodiga aylantiruvchi **V8 Engine** va operatsion tizim bilan asinxron I/O amallarini bajaruvchi **libuv** kutubxonasi.

---

## 1. Node.js qaysi muammoni hal qiladi (C10K muammosi)

An'anaviy ko'p oqimli (multi-threaded) serverlarda (masalan, eski Apache HTTP Server) har bir mijoz ulanishi uchun alohida OS thread ajratiladi. Bir vaqtning o'zida 10,000 ta faol ulanishni (C10K muammosi) ushlab turish uchun:
- Har bir thread o'rtacha 1-2 MB stack xotira band qiladi (10,000 thread ~ 10-20 GB faqat stack uchun).
- OS kernel threadlar orasida context switching qilishga katta CPU vaqtini sarflaydi.
- Aksariyat web so'rovlar CPU hisoblashdan ko'ra tarmoq yoki disk javobini kutishda (I/O wait) bo'sh turadi.

Node.js **Event-Driven, Non-Blocking I/O** modelini tanlaydi. Bitta asosiy thread (Event Loop) minglab ulanishlarni qabul qiladi va I/O amallarini OS kerneliga topshiradi. Natija tayyor bo'lganda callback navbatga tushadi va asosiy thread uni bajaradi.

---

## 2. V8 Engine: Ignition va TurboFan

V8 Google tomonidan C++ da yozilgan JavaScript dvigateli. U kodni quyidagi bosqichlarda bajaradi:

1. **Parser**: JS matnini Abstract Syntax Tree (AST) ga aylantiradi.
2. **Ignition (Interpreter)**: AST dan tezda **Bytecode** generatsiya qiladi va bajarishni boshlaydi. Bu ilovaning tez start olishini ta'minlaydi.
3. **Profiling Feedback**: Ignition kod bajarilishi davomida qaysi funksiyalar ko'p chaqirilayotganini ("hot functions") va ularning argument turlarini kuzatib boradi.
4. **Sparkplug / Maglev / TurboFan (JIT Compilers)**: Ko'p chaqiriladigan funksiyalar V8 ning optimallashtiruvchi kompilyatoriga (TurboFan) yuboriladi. U turlar barqaror bo'lsa, to'g'ridan-to'g'ri tez **Machine Code** yaratadi.
5. **Deoptimization (Bailout)**: Agar funksiya avval faqat `number` qabul qilib, keyin kutilmaganda `string` olsa, TurboFan optimizatsiyasi bekor qilinadi va kod qayta Ignition bytecode ga tushiriladi.

```ts
// Tez (monomorphic): V8 inline cache va TurboFan barqaror ishlaydi
function add(a: number, b: number): number {
  return a + b;
}

// Sekinlashuv (polymorphic/megamorphic): har xil shakldagi obyektlar
function getX(obj: { x: number; [key: string]: unknown }) {
  return obj.x; // Hidden Class (Map) tez-tez o'zgarsa V8 optimizatsiyasi pasayadi
}
```

### Production xatosi: Hidden Class va dinamik property qo'shish
Obyekt yaratilgandan keyin unga tartibsiz ravishda yangi maydonlar qo'shish yoki `delete obj.prop` ishlatish V8 ning Hidden Class (Shape/Map) mexanizmini buzadi. Barcha maydonlarni konstruktor yoki obyekt literalida bir xil tartibda e'lon qiling.

---

## 3. libuv: Cross-platform Async I/O

JavaScript ning o'zida fayl tizimi, tarmoq soketlari yoki taymerlar yo'q. Bularning barchasini C da yozilgan **libuv** kutubxonasi ta'minlaydi.

libuv operatsion tizimning tayyor kernel mexanizmlaridan foydalanadi:
- **Linux**: `epoll`
- **macOS / BSD**: `kqueue`
- **Windows**: `IOCP` (I/O Completion Ports)

Tarmoq I/O (TCP/UDP, HTTP) to'g'ridan-to'g'ri OS kernelining `epoll`/`kqueue` mexanizmi orqali thread ishlatmasdan bajariladi. Kernelda asinxron interfeysi barqaror bo'lmagan operatsiyalar (fayl tizimi, `dns.lookup`, ba'zi `crypto` va `zlib` amallari) uchun esa libuv ichki **Worker Thread Pool** dan foydalanadi.

---

## 4. C++ Bindings va N-API (`node-addon-api`)

Node.js standart kutubxonasi (masalan, `node:fs`, `node:crypto`, `node:net`) ikki qatlamdan iborat:
- Yuqori qatlam: JS API (`lib/fs.js`).
- Quyi qatlam: C++ bindings (`src/node_file.cc`).

JS kodi `fs.readFile` ni chaqirganda, binding qatlami V8 obyektlarini (`v8::Local<v8::Value>`) C++ ma'lumot turlariga o'girib, `libuv` ga uzatadi.

Agar tashqi C/C++/Rust kutubxonasini Node.js ga ulash kerak bo'lsa, to'g'ridan-to'g'ri V8 API o'rniga **Node-API (N-API)** ishlatiladi:
- V8 API har bir Node.js major versiyasida o'zgarib turadi, shuning uchun addonni qayta kompilyatsiya qilishga to'g'ri keladi.
- **N-API** ABI (Application Binary Interface) barqarorligini kafolatlaydi: bir marta kompilyatsiya qilingan addon Node.js ning keyingi versiyalarida ham qayta build qilmasdan ishlaydi.

---

## 5. Single-threaded JS vs Multi-threaded Runtime

"Node.js bir oqimli (single-threaded)" degan gap faqat **JavaScript bajariladigan asosiy thread** ga tegishli. Aslida Node.js jarayoni ishga tushganda bir nechta thread yaratadi:

| Thread nomi | Vazifasi |
|---|---|
| Main Thread | V8 JS kodini va Event Loop ni bajaradi |
| libuv Thread Pool | Default 4 ta thread (fs, dns.lookup, crypto, zlib) |
| V8 Background Threads | Garbage Collection (marking/sweeping), TurboFan JIT kompilyatsiyasi |
| Inspector Thread | `--inspect` debugging protokoli uchun |

Shu sababli Node.js da I/O kutishlar asosiy threadni band qilmaydi, lekin og'ir sinxron JS hisoblashlar (katta JSON parse, sikllar, sinxron kriptografiya) asosiy threadni to'xtatib qo'yadi va barcha mijozlar javob kutib qoladi.

---

## 6. Reactor Pattern, REPL va WASI

- **Reactor Pattern**: Node.js ning bloklamaydigan I/O arxitektura modeli ikki qismdan iborat:
  1. **Reactor (Event Demultiplexer / Event Loop)**: OS kernelidan (`epoll`/`kqueue`) I/O hodisalari tayyor bo'lganini qabul qilib, mos navbatga uzatadi.
  2. **Handler**: Hodisa tayyor bo'lganda chaqiriladigan callback funksiyasi.
- **REPL (Read, Eval, Print, Loop)**: Terminalda `node` buyrug'i orqali ochiladigan interaktiv muhit bo'lib, JS kodni darhol o'qib, bajarib, natijasini chop etadi va keyingi kiritishni kutadi.
- **WASI (WebAssembly System Interface)**: Node.js ichidagi `node:wasi` moduli WebAssembly dasturlariga brauzerdan tashqarida ham POSIX ga o'xshash tizim interfeyslari (fayl tizimi, env, standart oqimlar) bilan xavfsiz (sandboxed) ishlash imkonini beradi.

---

**Keyingi bo'lim:** [02-modules.md](02-modules.md) — CommonJS va ESM qanday yuklanadi, keshlanadi va farqlanadi.
