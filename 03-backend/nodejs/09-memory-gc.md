# Bo'lim 9: Memory Management, GC va Memory Leaks

Node.js da xotira V8 Garbage Collector (GC) tomonidan avtomatik boshqariladi. Lekin noto'g'ri kod yozilsa, GC tozalay olmaydigan obyektlar yig'ilib, ilova xotira yetishmasligidan (`heap out of memory`) qulaydi.

---

## 1. V8 Heap Tuzilishi: New Space vs Old Space

V8 **Generational Hypothesis** (ko'pchilik obyektlar yaratilgandan ko'p o'tmay keraksiz bo'ladi) prinsipiga tayanadi va Heap ni ikkiga bo'ladi:

1. **New Space (Young Generation)**:
   - Kichik hajmli (1-32 MB), yangi yaratilgan obyektlar shu yerga tushadi.
   - **Scavenger (Minor GC)**: Juda tez ishlaydi (1-5 ms). Tirik qolgan obyektlarni ikkinchi yarim bo'shliqqa ko'chiradi, qolganini tashlaydi.
2. **Old Space (Old Generation)**:
   - Ikki marta Scavenger dan omon qolgan obyektlar shu yerga ko'chiriladi.
   - **Mark-Sweep-Compact (Major GC)**: Barcha tirik obyektlarni belgilaydi (Mark), o'liklarini tozalaydi (Sweep) va xotira fragmentatsiyasini yo'qotish uchun siqadi (Compact). Bu "Stop-the-World" pauzasini keltirib chiqarishi mumkin (V8 buni kamaytirish uchun Incremental va Concurrent marking ishlatadi).

---

## 2. `process.memoryUsage()` Ko'rsatkichlari

```ts
console.log(process.memoryUsage());
```

| Maydon | Ma'nosi |
|---|---|
| `rss` (Resident Set Size) | Jarayon OS RAM da band qilgan jami xotira (Code + Stack + Heap + C++ Buffers) |
| `heapTotal` | V8 ajratgan umumiy Heap hajmi |
| `heapUsed` | V8 Heap ichida hozir haqiqatda ishlatilayotgan obyektlar hajmi |
| `external` | V8 obyektlariga bog'langan C++ obyektlari xotirasi |
| `arrayBuffers` | `ArrayBuffer` va `Buffer` lar band qilgan xotira (`external` ichiga kiradi) |

---

## 3. `--max-old-space-size` va Container Limitlari

Docker/Kubernetes da Node.js ba'zan container memory limitini (masalan, 512 MB) ko'rmasligi yoki V8 default heap limitini (~1.5-4 GB) olishi mumkin. Node 20+ cgroup limitlarini hisobga oladi, lekin productionda aniq limit berish yaxshi amaliyot:

```bash
# Container limiti 512MB bo'lsa, heapni ~384MB bilan cheklash (RSS va Buffer uchun joy qolishi kerak)
node --max-old-space-size=384 dist/main.js
```

---

## 4. Real Memory Leak Sabablari

1. **Global o'zgaruvchilar va cheksiz keshlar**: `const cache = new Map()` ga doimiy yozib, eski kalitlarni o'chirmaslik (yoki LRU / TTL ishlatmaslik).
2. **Unclosed Closures**: Katta obyektni ushlab turgan closure ni uzoq yashovchi event listener yoki taymerga berish.
3. **Detached Timers**: `setInterval` yaratib, vazifa tugaganda `clearInterval` qilmaslik.
4. **EventEmitter Listener Leaks**: `on()` bilan qo'shib, `off()` qilmaslik.

```ts
// XAVFLI: cheksiz o'suvchi Map (Memory Leak)
const userCache = new Map<string, User>();

// TO'G'RI: o'lchami cheklangan LRU Cache yoki Redis ishlatish
```

---

## 5. Heap Snapshot Tahlili

Memory leakni topish uchun taxmin qilmasdan, ikki vaqt nuqtasida Heap Snapshot olinadi:
1. `node --inspect dist/main.js` bilan ishga tushiring yoki kod ichida `v8.writeHeapSnapshot()` chaqiring.
2. Chrome DevTools (`chrome://inspect`) -> Memory -> Load snapshot.
3. Tizim stabil holatda **Snapshot 1**, yuklama berilgandan keyin **Snapshot 2** oling.
4. DevTools da **"Comparison"** rejimini tanlab, `Delta` (yangi yaratilgan va o'chirilmagan obyektlar soni) ijobiy va o'sib borayotgan klasslarni tekshiring. Retainers daraxti qaysi o'zgaruvchi ularni ushlab turganini ko'rsatadi.

---

**Keyingi bo'lim:** [10-concurrency.md](10-concurrency.md) — `child_process`, `cluster` va `worker_threads` orqali ko'p yadroli CPU dan foydalanish.
