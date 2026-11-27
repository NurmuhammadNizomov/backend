# Interview: Bo'lim 9 — Memory Management va GC

---

### 1. V8 Garbage Collector da Scavenger (Minor GC) va Mark-Sweep-Compact (Major GC) qanday ishlaydi? `[Senior]`

**Javob:**
V8 Heap ni ikkiga bo'ladi:
- **New Space (Young Generation)**: Kichik va tez-tez tozalanadigan hudud. **Scavenger** algoritmi tirik obyektlarni ikkinchi yarim bo'shliqqa ko'chiradi, qolganini darhol bo'shatadi (1-5ms).
- **Old Space (Old Generation)**: Bir necha Minor GC dan omon qolgan obyektlar ko'chiriladi. **Mark-Sweep-Compact** tirik obyektlarni belgilaydi (Mark), o'liklarini tozalaydi (Sweep) va fragmentatsiyani yo'qotish uchun siqadi (Compact).

---

### 2. `process.memoryUsage()` dagi `rss` va `heapUsed` farqi nimada? `[Middle]`

**Javob:**
- `heapUsed`: Faqat V8 Heap ichida JS obyektlari band qilgan xotira.
- `rss` (Resident Set Size): Jarayon OS RAM da band qilgan jami xotira (Code, Stack, V8 Heap va C++ `Buffer`/`ArrayBuffer` lar). Agar sizda katta `Buffer` lar bo'lsa, `heapUsed` past ko'rinsa ham `rss` oshib container OOM ga tushishi mumkin.

---

### 3. Productionda Memory Leak ni qanday topasiz? `[Middle+]`

**Javob:**
1. Metrikalardan `rss` va `heapUsed` doimiy o'sib, Major GC dan keyin ham tushmayotganini tekshiraman.
2. Ikki xil vaqtda (`T1` va `T2` — yuklama ostida) `v8.writeHeapSnapshot()` orqali heap snapshot olaman.
3. Chrome DevTools Memory tabida **Comparison** rejimida `Delta` o'sib borayotgan obyektlarni va ularning **Retainers** daraxtini tahlil qilaman (odatda uncleaned cache Map, closure, timer yoki event listener chiqadi).
