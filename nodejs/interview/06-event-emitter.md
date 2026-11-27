# Interview: Bo'lim 6 — EventEmitter

---

### 1. `EventEmitter.emit()` sinxron ishlaydimi yoki asinxron? `[Middle]`

**Javob:**
`emit()` **mutlaqo sinxron** ishlaydi. U hodisaga biriktirilgan barcha listenerlarni ro'yxatdan o'tgan tartibda darhol va ketma-ket chaqiradi. Listenerlar tugagandan keyingina `emit()` dan keyingi qator bajariladi.

---

### 2. Agar `EventEmitter` da `'error'` hodisasi emit qilinsa va listener bo'lmasa nima bo'ladi? `[Junior+]`

**Javob:**
`'error'` maxsus hodisa hisoblanadi. Agar birorta ham `'error'` listener bo'lmasa, Node.js xatoni `throw` qiladi va jarayon crash bo'lib to'xtaydi. Shuning uchun har qanday `EventEmitter` (jumladan streamlar) uchun `.on('error', ...)` qo'shish shart.

---

### 3. `MaxListenersExceededWarning` nimani anglatadi? `[Middle]`

**Javob:**
Bitta hodisaga default limit (10 ta) dan ko'p listener biriktirilganini bildiradi. Bu odatda memory leak belgisi (masalan, har bir HTTP request ichida global emitterga `.on()` qo'shib, `.off()` qilmaslik). Yechim: vaqtinchalik listenerlar uchun `once()` ishlating yoki `off()` bilan tozalang; agar rostdan 10+ doimiy listener kerak bo'lsa `setMaxListeners(n)` bering.
