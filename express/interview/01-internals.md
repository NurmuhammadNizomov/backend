# Interview: Bo'lim 1 — Express Ichki Tuzilishi

---

### 1. `const app = express()` chaqirilganda qanday obyekt qaytadi va `http.createServer(app)` qanday ishlaydi? `[Middle]`

**Javob:**
`express()` funksiyasi oddiy request listener funksiyani (`(req, res, next) => app.handle(req, res, next)`) qaytaradi, lekin unga `mixin` orqali `EventEmitter.prototype` va `application` metodlari (`app.get`, `app.use`, `app.listen`) biriktirilgan bo'ladi.

Shu sabab `app` ham funksiya (shuning uchun `http.createServer(app)` ga to'g'ridan-to'g'ri callback sifatida uzatish mumkin), ham obyektdir. `app.listen()` chaqirilganda ham ichkarida aynan `http.createServer(this)` yaratiladi.

**Production misol:** Bir vaqtning o'zida ham HTTP, ham HTTPS (yoki Socket.io) ishlatish kerak bo'lganda `app.listen()` o'rniga `const server = http.createServer(app)` ishlatiladi.

---

### 2. Express `req` va `res` obyektlariga `res.json()` kabi metodlarni qanday qo'shadi? Nima uchun global `http.ServerResponse.prototype` o'zgartirilmaydi? `[Senior]`

**Javob:**
Har bir Express ilovasi yaratilganda `Object.create(http.IncomingMessage.prototype)` va `Object.create(http.ServerResponse.prototype)` orqali o'zining `app.request` va `app.response` obyektlarini yasaydi.

Birinchi ichki middleware (`expressInit`) ishga tushganda:
```js
Object.setPrototypeOf(req, app.request);
Object.setPrototypeOf(res, app.response);
```
orqali joriy so'rovning prototip zanjirini almashtiradi.

Agar global `http.ServerResponse.prototype` o'zgartirilsa, bitta Node.js jarayonidagi bir nechta Express sub-app lar (yoki boshqa frameworklar) bir-birining custom metodlari bilan to'qnashib qoladi. Alohida prototip har bir `app` ni izolyatsiya qiladi.

---

### 3. Express 4 va Express 5 o'rtasidagi eng muhim 3 ta farq nima? `[Middle+]`

**Javob:**
1. **Async error handling:** Express 4 da `async` handler ichida tashlangan xato (`throw` yoki rejected `Promise`) ushlanmaydi va so'rov osilib qoladi (`asyncHandler` wrapper shart). Express 5 da rejected Promise avtomatik `next(err)` ga uzatiladi.
2. **`path-to-regexp` v8:** Express 5 da wildcard `*` o'rniga nomlangan wildcard `/{*splat}` ishlatilishi shart. Shuningdek, ReDoS xavfini yo'qotish uchun route string ichida ixtiyoriy regex guruhlari olib tashlangan.
3. **`req.query` va eskirgan API lar:** Express 5 da `req.query` default `simple` parserdan foydalanadi (nested obyektlar parse qilinmaydi) va read-only getter ga aylangan. `app.del()`, `res.send(status)`, `req.param()` kabi eskirgan metodlar olib tashlangan.

---

### 4. Express 4 da `app.listen(3000)` natijasini saqlamaslik qanday muammo keltirib chiqaradi? `[Junior+]`

**Javob:**
`app.listen()` `http.Server` instansiyasini qaytaradi. Agar u o'zgaruvchiga olinmasa, server to'xtatilayotganda (`SIGTERM`) `server.close()` chaqirib bo'lmaydi. Natijada faol HTTP so'rovlar va DB tranzaksiyalar javob qaytarmasdan uzilib qoladi.
