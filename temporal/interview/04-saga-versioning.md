# Temporal Interview: Signals, Saga Pattern & Workflow Versioning

---

### 1. `[Middle]` Temporal da `Signal`, `Query` va `Update` farqi nimada?

**Javob:**
- **`Signal`**: Ishlab turgan Workflow ga tashqaridan asinxron event yuborish (masalan, `approveOrder`). State ni o'zgartiradi, Event History ga yoziladi, lekin chaqiruvchiga javob qaytarmaydi.
- **`Query`**: Workflow ning joriy holatini (o'zgaruvchilarini) sinxron o'qish. Qat'iy **read-only**, state ni o'zgartirmaydi va Event History ga yozilmaydi.
- **`Update`**: Signal va Query ning birlashmasi. Tashqaridan so'rov yuboriladi, validator tekshiradi, state o'zgaradi va chaqiruvchiga **sinxron javob** (yoki validatsiya xatosi) qaytariladi.

---

### 2. `[Senior]` Temporal da Distributed Saga Pattern qanday amalga oshiriladi va kompensatsiya activity'lariga qanday talab qo'yiladi?

**Javob:**
Workflow ichida har bir muvaffaqiyatli qadamdan keyin uning teskari amalini (kompensatsiyasini) `compensations` massiviga qo'shib boriladi. `catch` blokida esa bu massiv `.reverse()` qilinib, teskari tartibda (LIFO) bajariladi.

**Talablar:**
1. Barcha kompensatsiya amallari ham **Activity** bo'lishi kerak (shunda Temporal xato bersa avtomatik retry qiladi).
2. Kompensatsiya Activity lari ham **Idempotent** bo'lishi shart (masalan, ikki marta `refundFunds` chaqirilsa, pul ikki marta qaytib ketmasligi kerak).

---

### 3. `[Senior]` Productionda minglab Workflow lar `sleep('30 days')` da kutib turganda kodni yangilab deploy qilish kerak bo'lsa, `NonDeterminismError` dan qanday qochasiz?

**Javob:**
Ikki xil yo'l bilan:
1. **Kod ichida `patched('patch-id')`**: Yangi qo'shilgan kod qismini `if (patched('v2-step'))` ichiga olish. Replay paytida eski Event History da bu patch markeri bo'lmagani uchun eski workflow lar `false` olib eski yo'ldan davom etadi, yangi boshlangan workflow lar esa `true` olib yangi yo'ldan yuradi.
2. **Worker Versioning (Build IDs)**: Yangi Workerlarga yangi `Build ID` berish — Temporal Server eski workflow larni eski Worker versiyasiga, yangilarini esa yangi Workerlarga yo'naltiradi.

---

### 4. `[Middle+]` 30 kunlik `sleep()` bor Workflow ni unit/integratsiya testida qanday tez test qilasiz?

**Javob:**
Temporal SDK ning **`TestWorkflowEnvironment.createTimeSkipping()`** muhiti orqali. Bu test serveri Workflow `sleep('30 days')` da kutayotganini ko'rganda (va boshqa faol Activity yo'q bo'lganda), virtual soatni avtomatik ravishda 30 kun oldinga sakratadi. Natijada 30 kunlik jarayon bir necha millisekundda to'liq test qilinadi.
