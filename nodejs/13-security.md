# Bo'lim 13: Node.js Security va Hardening

Node.js ilovalarida xavfsizlik faqat SQL Injection yoki XSS bilan cheklanmaydi. JavaScript tili va Node.js runtime'ning o'ziga xos zaifliklari ham mavjud.

---

## 1. Prototype Pollution

JavaScript da deyarli barcha obyektlar `Object.prototype` dan meros oladi. Agar foydalanuvchi yuborgan JSON ichida `__proto__`, `constructor` yoki `prototype` kalitlari tekshirilmasdan rekursiv merge (`deepMerge`) qilinsa, global `Object.prototype` o'zgarib ketadi.

```ts
// XAVFLI:
const payload = JSON.parse('{"__proto__": {"isAdmin": true}}');
unsafeMerge({}, payload);

// Endi istalgan yangi obyekt:
const user: any = {};
console.log(user.isAdmin); // true!
```

**Himoya:**
- `Object.create(null)` (prototipsiz lug'at) yoki `Map` ishlating.
- Kiruvchi ma'lumotlarni `zod`, `ajv` kabi schema validatorlardan o'tkazing va noma'lum maydonlarni olib tashlang (`additionalProperties: false`).
- `deepMerge` funksiyalarida `__proto__`, `constructor`, `prototype` kalitlarini bloklang.
- Node.js ni `--disable-proto=throw` (yoki `delete`) bayrog'i bilan ishga tushirish ham mumkin.

---

## 2. ReDoS (Regular Expression Denial of Service)

JavaScript ning `RegExp` dvigateli backtracking algoritmidan foydalanadi. Murakkab ichma-ich takrorlanuvchi (`(a+)+`) regexga maxsus yasalgan uzun matn berilsa, CPU 100% ga chiqib Event Loopni daqiqalab bloklab qo'yadi.

**Himoya:**
- Foydalanuvchi kiritgan stringni hech qachon `new RegExp(userInput)` ga bermang.
- Murakkab regexlar o'rniga `validator` kutubxonasi yoki chiziqli vaqtda ishlaydigan `re2` (Google RE2 binding) ishlating.
- Regex tekshiruvidan oldin string uzunligini cheklang.

---

## 3. Command Injection va Path Traversal

- **Command Injection**: `child_process.exec(\`ls \${userInput}\`)` hech qachon ishlatmang. Foydalanuvchi `; rm -rf /` yuborishi mumkin. Har doim **`execFile`** yoki **`spawn`** da argumentlarni massiv sifatida uzating (`spawn('ls', [userInput])`) — shunda shell ishga tushmaydi.
- **Path Traversal**: Fayl yuklash/o'qishda `path.join('/uploads', req.params.file)` ga `../../etc/passwd` kelishi mumkin. Har doim `path.resolve` qilib, natija ruxsat etilgan papka prefiksi bilan boshlanishini tekshiring:

```ts
import path from 'node:path';

const BASE_DIR = path.resolve('/app/uploads');
const targetPath = path.resolve(BASE_DIR, userFilename);

if (!targetPath.startsWith(BASE_DIR + path.sep)) {
  throw new Error('Ruxsat etilmagan fayl yo\'li');
}
```

---

## 4. Permission Model (Node 20+) va `node:crypto`

Node 20+ dan boshlab eksperimental (Node 22+ da barqarorlashayotgan) **Permission Model** mavjud. U jarayonning fayl tizimi, child process va worker threadlarga kirishini cheklaydi:

```bash
node --permission --allow-fs-read=/app/config --allow-fs-write=/app/logs server.js
```

### Parollar va Tokenlarni solishtirish (`node:crypto`)
- Parollarni xeshlash uchun `crypto.scrypt` yoki `argon2` ishlating (hech qachon oddiy `sha256` emas).
- Token yoki HMAC imzolarini solishtirganda oddiy `===` **Timing Attack** ga zaif (birinchi farqli baytda qaytib ketadi). Har doim **`crypto.timingSafeEqual(bufA, bufB)`** ishlating.

---

## 5. Supply Chain Xavfsizligi

`node_modules` ichidagi bitta zararli paket butun serverga kirish imkonini berishi mumkin:
- CI/CD da `npm install` o'rniga har doim **`npm ci`** ishlating (`package-lock.json` bilan qat'iy moslik).
- `npm audit --audit-level=high` ni CI pipeline ga qo'shing.
- Docker containerda ilovani `root` foydalanuvchi sifatida emas, `USER node` bilan ishga tushiring.

---

**Keyingi bo'lim:** [14-diagnostics.md](14-diagnostics.md) — CPU Profiling, Flamegraphs, `perf_hooks` (ELU) va OpenTelemetry.
