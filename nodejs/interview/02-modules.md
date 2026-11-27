# Interview: Bo'lim 2 — CommonJS vs ESM

---

### 1. CommonJS (`require`) va ES Modules (`import`) o'rtasidagi asosiy farqlar nima? `[Junior+]`

**Javob:**
1. **Yuklash usuli**: CommonJS sinxron va runtime paytida (`require()` chaqirilgan joyda) yuklanadi. ESM esa asinxron va 3 fazada (Construction -> Instantiation -> Evaluation) statik tahlil bilan yuklanadi.
2. **Qiymat uzatish**: CommonJS da `module.exports` qiymatining nusxasi (yoki obyekt havolasi) beriladi. ESM da **Live Bindings** ishlaydi: eksport qiluvchi modul o'zgaruvchini yangilasa, import qilgan modulda ham yangi qiymat ko'rinadi.
3. **Top-level `await`**: Faqat ESM da mavjud.

---

### 2. `exports = { a: 1 }` va `module.exports = { a: 1 }` farqi nimada? `[Junior+]`

**Javob:**
Node.js modulni IIFE wrapper bilan o'raganda `exports` parametri `module.exports` ga teng bo'ladi (`exports = module.exports`). Agar `exports = { ... }` deb qayta tayinlasangiz, lokal `exports` o'zgaruvchisi yangi obyektga qaraydi, lekin `require()` baribir `module.exports` ni qaytaradi. Natijada moduldan bo'sh obyekt `{}` qaytadi.

---

### 3. Circular Dependency (`A -> B -> A`) CommonJS da qanday hal qilinadi? `[Middle+]`

**Javob:**
Cheksiz siklga tushib qolmaslik uchun Node.js `A` modulini bajarishni tugatmasidan oldin `require.cache` ga uning **hozirgacha shakllangan `module.exports`** obyektini joylaydi. `B` moduli `A` ni `require` qilganda o'sha to'liq bo'lmagan (incomplete) obyektni oladi. Agar `A` modul oxirida `module.exports = NewClass` qilib almashtirsa, `B` dagi havola eskirib qoladi.

---

### 4. Dual-Package Hazard nima? `[Senior]`

**Javob:**
Bitta paket loyiha ichida ham `require()` (CJS), ham `import` (ESM) orqali yuklansa, Node.js ularni ikkita alohida modul sifatida keshlaydi. Natijada paket ichidagi singleton holat (DB pool, global cache) ikki nusxada yaratiladi va `instanceof` tekshiruvlari `false` qaytaradi. Yechim: state ni bitta CJS faylda saqlab, ESM wrapper orqali qayta eksport qilish yoki faqat bitta modul tizimidan foydalanish.
