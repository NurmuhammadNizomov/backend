# Interview: Bo'lim 13 — Security

---

### 1. Prototype Pollution nima va undan qanday himoyalaniladi? `[Middle+]`

**Javob:**
Foydalanuvchi yuborgan JSON ichidagi `__proto__`, `constructor` yoki `prototype` kalitlari tekshirilmasdan obyektlarga merge qilinsa, global `Object.prototype` o'zgarib ketadi. Natijada tizimdagi barcha obyektlarda kutilmagan maydonlar (masalan, `isAdmin: true`) paydo bo'ladi.
**Himoya:** `zod`/`ajv` bilan qat'iy schema validatsiya (`additionalProperties: false`), `Map` yoki `Object.create(null)` ishlatish, `--disable-proto=throw` bayrog'i.

---

### 2. ReDoS (Regular Expression Denial of Service) nima? `[Middle+]`

**Javob:**
JS `RegExp` dvigateli backtracking ishlatadi. Murakkab regexga (masalan `(a+)+`) maxsus uzun string tushsa, hisoblash eksponensial vaqt olib Event Loopni daqiqalab qotirib qo'yadi. Himoya: foydalanuvchi matnidan dinamik `RegExp` yasamaslik, input uzunligini cheklash yoki chiziqli vaqtda ishlaydigan `re2` kutubxonasidan foydalanish.

---

### 3. Token yoki HMAC imzolarini solishtirganda nega `===` o'rniga `crypto.timingSafeEqual` ishlatiladi? `[Senior]`

**Javob:**
Oddiy `===` belgisi stringlarni chapdan o'ngga solishtirib, birinchi farqli bayt topilishi bilan `false` qaytaradi. Hujumchi javob vaqtini mikrosekundlarda o'lchab (**Timing Attack**), to'g'ri tokenni baytma-bayt topib olishi mumkin. `crypto.timingSafeEqual()` esa ikkala buferni har doim bir xil doimiy vaqtda (constant-time) solishtiradi.
