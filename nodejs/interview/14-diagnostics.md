# Interview: Bo'lim 14 — Diagnostics va Profiling

---

### 1. Event Loop Utilization (ELU) nima va u oddiy CPU % dan nimasi bilan ustun? `[Senior]`

**Javob:**
CPU % ko'rsatkichi containerdagi boshqa jarayonlar yoki GC tufayli chalg'ituvchi bo'lishi mumkin. **ELU** (`performance.eventLoopUtilization()`) esa Event Loopning vaqtning necha foizida haqiqatan ish bajarganini (idle kutishdan tashqari) aniq o'lchaydi. ELU > 75% bo'lsa, asosiy thread to'yinishga yaqinlashgan bo'ladi.

---

### 2. Productionda CPU 100% ga chiqib qolsa, sababini qanday aniqlaysiz? `[Middle+]`

**Javob:**
1. `node --cpu-prof` yoki `node:inspector` orqali CPU profile (`.cpuprofile`) yozib olaman.
2. Uni Chrome DevTools Performance tabida yoki `clinic.js flame` / `0x` bilan Flamegraph ko'rinishida ochaman.
3. Eng keng gorizontal bloklar (ko'p self-time olgan funksiyalar) bottleneck joyini (masalan, katta `JSON.stringify`, regex backtracking yoki sikl) aniq ko'rsatadi.

---

### 3. Nima uchun productionda `console.log` o'rniga `pino` kabi structured logger ishlatiladi? `[Junior+]`

**Javob:**
`console.log` oddiy matn chiqaradi va uni ELK/Loki da filtrlash qiyin; shuningdek u ko'p hollarda asosiy threadga yuk tushiradi. `pino` esa JSON formatda (`requestId`, `level`, `timestamp` bilan) yozadi va formatlash/transport ishlarini alohida worker threadga chiqarib Event Loopni asraydi.
