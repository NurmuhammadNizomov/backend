# Bo'lim 2: Workflows vs Activities va Deterministic Replay Qoidalari

Temporal da kod qat'iy ravishda ikkiga bo'linadi: **Workflow** (orkestratsiya) va **Activity** (tashqi dunyo bilan ishlash). Bu ajratishning sababi Temporal ning **Replay** mexanizmidadir.

---

## 2.1. Deterministic Replay qanday ishlaydi?

Tasavvur qiling, Workflow 1-activity ni chaqirdi, natijani oldi, keyin 2-activity ni chaqirayotganda Worker serveri o'chib qoldi. Yangi Worker yonganda Temporal unga o'sha workflow ning **Event History** sini beradi va Workflow funksiyasini **boshidan qayta ishga tushiradi (Replay)**.

- Replay paytida 1-activity qatoriga kelganda, Temporal uni haqiqatda qayta bajarmaydi! Event History da `ActivityTaskCompleted` yozuvi borligini ko'rib, o'sha saqlangan natijani darhol qaytaradi.
- 2-activity qatoriga kelganda esa Event History da natija yo'qligini ko'radi va endi uni haqiqatda bajarishga yuboradi.

**Agar Workflow kodi deterministik bo'lmasa nima bo'ladi?**
Aytaylik, siz Workflow ichida `if (Math.random() > 0.5)` yoki `if (Date.now() > ...)` yozdingiz.
Birinchi ijroda `Math.random()` `0.7` chiqib, `Activity A` ni chaqirgan edi. Replay paytida esa `Math.random()` `0.2` chiqib, kod `Activity B` ni chaqirishga harakat qiladi!
Temporal Event History da `Activity A` yozilganini ko'rib, kod `Activity B` so'rayotganini aniqlaydi va darhol **`NonDeterminismError`** tashlab workflow ni to'xtatib qo'yadi.

---

## 2.2. Workflow ichida nimalar TAQIQLANADI?

Workflow funksiyasi bir xil kirish ma'lumotlari va bir xil Event History bilan 100 marta qayta ishga tushsa ham, **aynan bir xil** buyruqlar ketma-ketligini berishi shart.

Shuning uchun Workflow ichida **taqiqlanadi**:
- Tashqi I/O: HTTP so'rovlar (`fetch`, `axios`), DB so'rovlari (`pg`, `prisma`), fayl tizimi (`fs`).
- `Date.now()`, `new Date()` -> buning o'rniga Temporal SDK bergan deterministik vaqt (yoki Event History dagi vaqt) ishlatiladi.
- `Math.random()`, `crypto.randomUUID()` -> buning o'rniga `uuid4()` (Temporal SDK dan) ishlatiladi.
- Global o'zgaruvchilar yoki tashqi mutable state ga bog'lanish.
- `setTimeout` -> buning o'rniga Temporal ning `sleep()` funksiyasi ishlatiladi.

*(TypeScript SDK da Workflow kodi alohida V8 isolate sandbox ichida ishlaydi va `fs`, `http`, `fetch` kabi modullarni import qilishni kompilatsiya/runtime paytida bloklaydi).*

---

## 2.3. Activities: Tashqi dunyo va Idempotency

Barcha xavfli, deterministik bo'lmagan ishlar (HTTP API chaqirish, PostgreSQL ga yozish, email/SMS yuborish, S3 ga yuklash) **Activity** funksiyalari ichida yoziladi.

- Activity natijasi Event History ga yoziladi, shuning uchun Replay paytida Activity qayta chaqirilmaydi.
- Lekin Activity bajarilib bo'lgach, natijani Temporal Serverga yetkazishdan oldin Worker crash bo'lishi mumkin. Bunday holda Temporal Activity ni **qayta ishga tushiradi (At-Least-Once)**.
- Shuning uchun har bir Activity **Idempotent** bo'lishi kerak (masalan, to'lov API siga `workflowId + activityId` ni idempotency key qilib yuborish).

```typescript
// workflows.ts (Deterministik orkestratsiya)
import { proxyActivities, sleep } from '@temporalio/workflow';
import type * as activities from './activities';

const { reserveFunds, notifyUser } = proxyActivities<typeof activities>({
  startToCloseTimeout: '10 seconds',
});

export async function payoutWorkflow(orderId: string, amount: number): Promise<void> {
  await reserveFunds(orderId, amount);
  await sleep('1 hour');
  await notifyUser(orderId);
}
```

```typescript
// activities.ts (Tashqi I/O va idempotent amallar)
export async function reserveFunds(orderId: string, amount: number): Promise<void> {
  // Tashqi to'lov API siga idempotencyKey sifatida orderId yuboriladi
  await paymentGateway.hold({ idempotencyKey: `hold_${orderId}`, amount });
}
```

---

## Keyingi bo'lim
→ [Bo'lim 3: Retry Policies, Timeouts va Heartbeats](03-retries-timeouts.md) — Activity va Workflow vaqt chegaralarini to'g'ri sozlashni ko'ramiz.
