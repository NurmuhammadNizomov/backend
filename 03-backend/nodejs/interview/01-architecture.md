# Interview: Bo'lim 1 — V8, libuv va Runtime

---

### 1. "Node.js single-threaded" degani nima? Aslida nechta thread ishlaydi? `[Junior+]`

**Javob:**
Faqat JavaScript kodini bajaradigan asosiy thread (Event Loop) bitta. Aslida Node.js jarayoni ko'p oqimli:
- **Main Thread**: V8 JS bajarilishi va Event Loop.
- **libuv Thread Pool**: Default 4 ta thread (`fs`, `dns.lookup`, `crypto`, `zlib` uchun).
- **V8 Background Threads**: Garbage Collection va JIT kompilyatsiya.

**Production misol:** Shu sababli I/O kutishlar (DB so'rovi, HTTP call) serverni to'xtatmaydi, lekin og'ir sinxron JS hisoblash (`JSON.parse` 50MB fayl) asosiy threadni bloklab barcha foydalanuvchilarni kutishga majbur qiladi.

---

### 2. V8 Engine da Ignition va TurboFan nima vazifa bajaradi? Deoptimization qachon sodir bo'ladi? `[Senior]`

**Javob:**
- **Ignition** (Interpreter): JS AST dan tezda bytecode yaratadi va kodni darhol ishga tushiradi.
- **TurboFan** (JIT Compiler): Ko'p chaqiriladigan "hot" funksiyalarni profiling ma'lumotlari asosida to'g'ridan-to'g'ri mashina kodiga kompilyatsiya qiladi.
- **Deoptimization (Bailout)**: Agar funksiya avval faqat `number` bilan ishlab optimallashtirilgan bo'lsa va keyin kutilmaganda `string` yoki boshqa shakldagi (Hidden Class) obyekt olsa, TurboFan optimizatsiyasi bekor qilinib kod qayta Ignition bytecode ga tushiriladi.

---

### 3. N-API (Node-API) nima uchun kerak? Oddiy V8 C++ addondan farqi nimada? `[Middle+]`

**Javob:**
Oddiy V8 C++ addonlar bevosita V8 ichki API lariga bog'lanadi. Node.js ning har bir major versiyasida V8 API o'zgargani uchun bunday addonlarni qayta kompilyatsiya qilishga to'g'ri keladi. **N-API** ABI (Application Binary Interface) barqarorligini ta'minlaydi: bir marta kompilyatsiya qilingan C/C++/Rust moduli Node.js ning keyingi versiyalarida ham qayta build qilmasdan ishlaydi.

---

### 4. Reactor Pattern Node.js da qanday ishlaydi? `[Middle]`

**Javob:**
Node.js asinxron I/O ni Reactor Pattern orqali boshqaradi: dastur I/O so'rovini **Event Demultiplexer** (libuv / OS `epoll`/`kqueue`) ga topshiradi va unga **Handler** (callback) bog'laydi. OS amalni tugatgach hodisa Event Queue ga tushadi va **Event Loop** mos handlerlarni bitta asosiy threadda ketma-ket bajaradi.

---

### 5. WASI nima va Node.js da nima uchun qo'shilgan? `[Middle+]`

**Javob:**
**WASI (WebAssembly System Interface)** — WebAssembly (`.wasm`) modullariga brauzer sandboxidan tashqarida, server tomonda ham fayl tizimi, vaqt va muhit o'zgaruvchilari kabi POSIX-like OS resurslaridan ruxsatlangan chegarada xavfsiz foydalanish imkonini beruvchi standart interfeys (`node:wasi`).
