# Interview: Plugins & Encapsulation

---

### 1. `avvio` nima va `fastify.register()` qanday ishlaydi? `[Middle]`

**Javob:**
`avvio` bu Fastify'ning ichki asinxron plugin yuklash mexanizmi. `fastify.register(plugin)` chaqirilganda plugin darhol ishga tushmaydi, balki `avvio` navbatiga (Directed Acyclic Graph, DAG) qo'shiladi.

Har bir plugin o'zining ichidagi asinxron ishlarni (`await db.connect()`) tugatmaguncha, keyingi sibling plugin yuklanmaydi. Bu server portni ochishidan oldin barcha bog'liqliklar ketma-ket va deterministik tarzda tayyor bo'lishini kafolatlaydi.

---

### 2. Fastify'da Encapsulation qanday ishlaydi? `[Middle]`

**Javob:**
Encapsulation pluginlarni izolyatsiya qiladi:
- **Parent-to-child:** Ota kontekstdagi decorator, hook, parser va schemalar bola pluginlarga o'tadi.
- **Sibling isolation:** Bir darajadagi ikkita plugin (`usersPlugin` va `ordersPlugin`) bir-birining hook yoki decorator'larini ko'rmaydi.
- **Child-to-parent isolation:** Bola plugin ichida qo'shilgan narsa ota kontekstga chiqmaydi.

```typescript
fastify.register(async (instance) => {
  instance.addHook('onRequest', authCheck) // Faqat shu blok ichida ishlaydi
  instance.get('/private', handler)
})

fastify.get('/public', handler) // authCheck bu yerga ta'sir qilmaydi
```

---

### 3. `fastify-plugin` (`fp`) nima uchun kerak va qachon ishlatilmaydi? `[Middle+]`

**Javob:**
`fastify-plugin` plugin funksiyasiga `Symbol.for('skip-override')` belgisini qo'yadi. Natijada `avvio` yangi bola kontekst yaratmaydi va plugin ichidagi `decorate`, `addHook` yoki `addSchema` lar to'g'ridan-to'g'ri chaqiruvchi (parent) kontekstga qo'shiladi.

- **Qachon ishlatiladi:** DB ulanishi (`fastify.db`), Redis, Swagger, umumiy `authenticate` decorator kabi butun ilovaga kerakli infratuzilma pluginlarida.
- **Qachon ishlatilmaydi:** Biznes route'lar (`users`, `orders`) yoki faqat ma'lum bir bo'limga tegishli `setErrorHandler` va `onRequest` hook'larida. Aks holda ular butun loyihaga sizib chiqadi.

---

### 4. `fastify.after()` va `fastify.ready()` farqi nimada? Plugin ichida `ready()` chaqirsa nima bo'ladi? `[Senior]`

**Javob:**
- `fastify.after(cb)`: O'zidan oldingi `register()` va uning bolalari yuklanib bo'lgandan keyin darhol ishlaydi (hali keyingi pluginlar yuklanmagan bo'lishi mumkin). Masalan, DB pluginni `register` qilib, darhol root darajada `fastify.db` dan foydalanish uchun kerak.
- `fastify.ready()`: Barcha pluginlar yuklanib bo'lganda chaqiriladi (testlarda `await fastify.ready()` qilib port ochmasdan serverni tayyorlashda ishlatiladi).

**Deadlock muammosi:** Agar plugin funksiyasi ichida `await fastify.ready()` chaqirilsa, `avvio` deadlock'ga tushadi (server osilib qoladi). Chunki `ready()` pluginlar tugashini kutadi, plugin esa `ready()` ni kutadi. Plugin ichida buning o'rniga `fastify.addHook('onReady', ...)` ishlatish kerak.
