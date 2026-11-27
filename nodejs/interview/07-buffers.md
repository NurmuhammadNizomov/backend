# Interview: Bo'lim 7 — Buffers

---

### 1. `Buffer.alloc()` va `Buffer.allocUnsafe()` farqi nimada? `[Middle]`

**Javob:**
- `Buffer.alloc(n)`: Ajratilgan xotirani darhol nollar (`0x00`) bilan to'ldiradi. Xavfsiz, lekin biroz sekinroq.
- `Buffer.allocUnsafe(n)`: Xotirani tozalamasdan ajratadi. Unda oldingi operatsiyalardan qolgan maxfiy ma'lumotlar (token, parol qismlari) bo'lishi mumkin. Agar darhol butun buferni o'zingiz yozib to'ldirmasangiz, ma'lumot sizib chiqishi (data leak) mumkin.

---

### 2. Node.js da 8KB Buffer Pool (`Buffer.poolSize`) qanday ishlaydi? `[Senior]`

**Javob:**
Kichik buferlar (`<= 4KB`) uchun har safar C++ `malloc` chaqirish qimmat. Node.js oldindan 8KB (`8192` bayt) umumiy slab ajratadi va `Buffer.allocUnsafe` yoki `Buffer.from` orqali kichik bufer so'ralganda shu pool ichidan slice qaytaradi. `Buffer.alloc(n)` esa pool dan foydalanmaydi (yoki zero-fill qiladi).

---

### 3. `Buffer` xotirasi V8 Heap ichida saqlanadimi? `[Middle+]`

**Javob:**
Yo'q. `Buffer` `Uint8Array` dan meros oladi va uning haqiqiy baytlari V8 Heap dan **tashqarida** (C++ / external memory) saqlanadi. `process.memoryUsage()` da bu `arrayBuffers` va `rss` ko'rsatkichlarida aks etadi, `heapUsed` da esa ko'rinmaydi.
