# Bo'lim 4: Signals, Queries va Updates (Human-in-the-loop)

Ko'plab biznes jarayonlar tashqi hodisani kutishi kerak bo'ladi: foydalanuvchi SMS kodni tasdiqlashi, admin arizani ma'qullashi (approve), yoki haydovchi buyurtmani qabul qilishi. Temporal da ishlab turgan Workflow bilan muloqot qilishning 3 ta vositasi bor: **Signal**, **Query** va **Update**.

---

## 4.1. Signal (Asinxron tashqi event yuborish)

`Signal` — bu ishlab turgan Workflow ga tashqaridan xabar yuborish. Signal **asinxron** (fire-and-forget): yuboruvchi Signal Temporal Server Event History ga yozilganini biladi, lekin Workflow handler natijasini kutmaydi.

Workflow ichida `condition(() => ...)` yordamida Signal kelishini vaqt chegarasi bilan kutish mumkin:

```typescript
import { defineSignal, setHandler, condition, sleep } from '@temporalio/workflow';

export const approveSignal = defineSignal<[string]>('approve');

export async function loanApprovalWorkflow(loanId: string): Promise<string> {
  let approvedBy: string | null = null;

  setHandler(approveSignal, (managerId: string) => {
    approvedBy = managerId;
  });

  // Manager 48 soat ichida tasdiqlashini kutamiz
  const wasApproved = await condition(() => approvedBy !== null, '48 hours');

  if (!wasApproved) {
    return 'REJECTED_TIMEOUT';
  }
  return `APPROVED_BY_${approvedBy}`;
}
```

Tashqaridan (API dan) Signal yuborish:
```typescript
const handle = client.workflow.getHandle(`loan-${loanId}`);
await handle.signal(approveSignal, 'manager_42');
```

---

## 4.2. Query (Joriy holatni o'qish)

`Query` — bu Workflow ning ichki o'zgaruvchilarini (joriy bosqichi, progress foizi, holati) tashqaridan **sinxron** o'qish.
- Query **read-only** bo'lishi shart! Query handler ichida Activity chaqirish, `sleep()` qilish yoki state ni o'zgartirish taqiqlanadi.
- Event History ga yozilmaydi.

```typescript
export const getStatusQuery = defineQuery<string>('getStatus');
// Workflow ichida:
let currentStep = 'INIT';
setHandler(getStatusQuery, () => currentStep);

// Tashqaridan o'qish:
const status = await handle.query(getStatusQuery);
```

---

## 4.3. Update (Sinxron validatsiya + state o'zgartirish + javob)

Signal da yuboruvchi "mening signalim validatsiyadan o'tdimi?" deb javob ololmaydi. **Update** esa Signal va Query ning birlashmasidir:
1. Tashqaridan so'rov keladi.
2. Validator funksiya (ixtiyoriy) tekshiradi — agar xato bo'lsa, Event History ga yozmasdan darhol xato qaytaradi.
3. Update handler state ni o'zgartiradi (hatto Activity chaqirishi ham mumkin) va chaqiruvchiga **sinxron javob** qaytaradi.

| Xususiyat | Signal | Query | Update |
| :--- | :--- | :--- | :--- |
| **State o'zgartiradimi?** | Ha | Yo'q (Read-only) | Ha |
| **Event History ga yoziladimi?** | Ha | Yo'q | Ha (agar validator o'tsa) |
| **Chaqiruvchiga javob qaytaradimi?** | Yo'q (Void) | Ha | Ha |
| **Activity / `sleep` mumkinmi?** | Ha | Yo'q | Ha |

---

## Keyingi bo'lim
→ [Bo'lim 5: Distributed Saga Pattern va Kompensatsiya](05-saga-pattern.md) — Ko'p servisli tranzaksiyalarda xato yuz berganda rollback qilishni ko'ramiz.
