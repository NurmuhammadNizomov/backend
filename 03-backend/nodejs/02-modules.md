# Bo'lim 2: Module Systems: CommonJS vs ESM

Node.js ikkita modul tizimini qo'llab-quvvatlaydi: tarixiy **CommonJS (CJS)** va rasmiy standart **ECMAScript Modules (ESM)**. Ikkalasining yuklanish vaqti, keshlanishi va o'zaro mosligi tubdan farq qiladi.

---

## 1. CommonJS (`require`, `module.exports`, `exports`)

CommonJS modullari **sinxron** tarzda, runtime vaqtida (`require()` chaqirilgan joyda) yuklanadi. Node.js har bir CJS faylni bajarishdan oldin uni maxsus funksiyaga (IIFE wrapper) o'raydi:

```js
(function (exports, require, module, __filename, __dirname) {
  // Sizning kodingiz shu yerda bajariladi
});
```

Shu wrapper tufayli `__dirname`, `__filename`, `module`, `exports` va `require` global o'zgaruvchi emas, har bir modul uchun lokal argument hisoblanadi.

### `exports` vs `module.exports` farqi
Boshida `exports = module.exports` (ikkalasi bitta obyektga havola qiladi). Agar `exports = { a: 1 }` deb qayta tayinlasangiz, `exports` o'zgaruvchisining havolasi uziladi, lekin `require()` baribir `module.exports` ni qaytaradi.

```js
// XATO: bo'sh obyekt {} qaytadi
exports = function hello() { return 'hi'; };

// TO'G'RI:
module.exports = function hello() { return 'hi'; };
```

---

## 2. `require.cache` va Circular Dependencies

Modul birinchi marta `require()` qilinganda, Node.js uning `module.exports` natijasini `require.cache` obyektiga (kalit sifatida faylning to'liq yo'li) saqlab qo'yadi. Keyingi `require()` chaqiruvlari diskdan o'qimasdan keshdagi o'sha obyektni qaytaradi (singleton xatti-harakati).

### Circular Dependency qanday hal qilinadi?
`a.js` fayli `b.js` ni, `b.js` esa `a.js` ni chaqirsa, cheksiz sikl bo'lmasligi uchun Node.js `a.js` bajarilishi tugamasidan oldin `require.cache` ga uning **hozirgacha shakllangan (incomplete) `exports`** obyektini qo'yadi. `b.js` yuklanganda `a.js` ning to'liq bo'lmagan nusxasini oladi. Shu sabab circular dependency da `module.exports` ni oxirida butunlay almashtirish (`module.exports = ...`) xatoga olib kelishi mumkin.

---

## 3. ES Modules (`import`/`export`) va 3-fazali yuklash

ESM (`import` / `export`) statik tahlilga asoslanadi va **asinxron** tarzda uch fazada yuklanadi:

1. **Construction (Parsing)**: Barcha `import` bog'liqliklari rekursiv ravishda topiladi, fayllar o'qiladi va Module Record ga parse qilinadi. Bu bosqichda kod bajarilmaydi.
2. **Instantiation (Linking)**: Xotirada export va importlar uchun bo'sh joylar ajratiladi va ular bir-biriga bog'lanadi (Live Bindings).
3. **Evaluation**: Kod bajariladi va ajratilgan joylarga haqiqiy qiymatlar yoziladi.

### Live Bindings farqi
CommonJS da qiymat nusxalanadi (`const { count } = require('./counter')` qiymatni o'sha onda ko'chiradi). ESM da esa `import { count } from './counter.js'` asl o'zgaruvchiga jonli havola (read-only live binding) beradi: eksport qiluvchi modul `count` ni o'zgartirsa, import qilgan joyda ham yangi qiymat ko'rinadi.

| Xususiyat | CommonJS (CJS) | ES Modules (ESM) |
|---|---|---|
| Yuklash turi | Sinxron, runtime | Asinxron, 3-fazali |
| Top-level `await` | Yo'q | Bor |
| `__dirname`, `__filename` | Mavjud | Yo'q (`import.meta.dirname` Node 20.11+ yoki `import.meta.url`) |
| Tree-shaking | Qiyin (dinamik `require`) | Oson (statik `import`) |
| `JSON` import | `require('./data.json')` ishlaydi | `import data from './data.json' with { type: 'json' }` |

---

## 4. `package.json`: `"type"`, `"exports"` va Dual-Package Hazard

- **`"type": "module"`**: Loyihadagi barcha `.js` fayllarni ESM deb hisoblaydi. CJS fayl kerak bo'lsa `.cjs` kengaytmasi ishlatiladi.
- **`"type": "commonjs"`** (yoki ko'rsatilmagan): `.js` fayllar CJS, ESM uchun `.mjs` ishlatiladi.
- **`"exports"` maydoni**: Paketning tashqariga ochiq endpointlarini qat'iy belgilaydi. Ichki fayllarga (`pkg/src/internal.js`) to'g'ridan-to'g'ri kirishni bloklaydi.

```json
{
  "name": "my-lib",
  "type": "module",
  "exports": {
    ".": {
      "import": "./dist/esm/index.js",
      "require": "./dist/cjs/index.cjs"
    }
  }
}
```

### Dual-Package Hazard
Agar bir xil kutubxona ham CJS, ham ESM ko'rinishida (`import` va `require` orqali) bitta ilova ichida yuklansa, Node.js ularni ikkita alohida modul sifatida keshlaydi. Natijada kutubxonadagi singleton state (masalan, DB pool yoki `instanceof` tekshiruvi) ikkiga bo'linib ketadi va buziladi. Yechim: iloji boricha bitta modul tizimini tanlash yoki holatni alohida CJS wrapper orqali ulashish.

---

## 5. Module Resolution Algoritmi

`require('express')` chaqirilganda Node.js quyidagi tartibda qidiradi:
1. **Core modules**: `node:fs`, `node:http` kabi o'rnatilgan modullar.
2. **Relative/Absolute path** (`./`, `../`, `/`): Fayl (`x.js`, `x.json`, `x.node`) yoki papka (`x/package.json` -> `main` yoki `x/index.js`).
3. **`node_modules` qidiruvi**: Joriy papkadagi `node_modules` dan boshlab, fayl tizimi ildizigacha (`/node_modules`) yuqoriga ko'tarilib qidiradi.

ESM da fayl kengaytmasini ko'rsatish (`import './utils.js'`) majburiy, papka ichidagi `index.js` ham avtomatik qidirilmaydi.

---

**Keyingi bo'lim:** [03-process-globals.md](03-process-globals.md) — `process`, POSIX signallari, standart oqimlar va `AsyncLocalStorage`.
