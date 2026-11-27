# Bo'lim 6: Workflow Versioning (Patching) va Testing

Temporal da Workflow lar kunlab, oylab ishlashi mumkin. Tasavvur qiling, minglab foydalanuvchilar uchun `subscriptionWorkflow` 30 kunlik `sleep('30 days')` da kutib turibdi. Shu payt siz kodga yangi Activity qo'shib deploy qildingiz. Eski workflow lar uyg'onib Replay qilganda, Event History da yangi Activity yo'q — natijada **`NonDeterminismError`** chiqadi!

---

## 6.1. Ishlab turgan Workflow larni buzmasdan kod yangilash

Buni hal qilishning ikkita asosiy usuli bor:

### 1. `patched()` API (Kod ichida versiyalash)
`patched('feature-id')` funksiyasi Replay paytida Event History ni tekshiradi:
- Agar bu workflow yangi kod bilan boshlangan bo'lsa -> `patched()` `true` qaytaradi (yangi kod yo'lidan yuradi va Event History ga marker yozadi).
- Agar bu workflow eski kod bilan boshlangan bo'lsa (marker yo'q) -> `patched()` `false` qaytaradi (eski kod yo'lidan yuradi, determinism buzilmaydi).

```typescript
import { patched, deprecatePatch } from '@temporalio/workflow';

export async function orderWorkflow(orderId: string) {
  await processPayment(orderId);

  if (patched('add-loyalty-points-v1')) {
    // Faqat yangi boshlangan workflow lar shu yerdan o'tadi
    await addLoyaltyPoints(orderId);
  }

  await sendReceipt(orderId);
}
```
Barcha eski workflow lar tugab bo'lgandan keyin `if (patched(...))` ni olib tashlab, `deprecatePatch('add-loyalty-points-v1')` qo'yiladi, keyingi deployda esa butunlay o'chiriladi.

### 2. Worker Versioning (Build IDs)
Yangi versiyadagi Workerlarga alohida `Build ID` beriladi. Temporal Server eski versiyada boshlangan workflow larni eski Workerlarga, yangi workflow larni esa yangi Workerlarga yo'naltiradi. Bu katta o'zgarishlarda kodni `if (patched)` bilan to'ldirmaslik imkonini beradi.

---

## 6.2. `TestWorkflowEnvironment` bilan Time-Skipping Testlar

30 kunlik `sleep('30 days')` bor workflow ni unit testda 30 kun kutib test qilib bo'lmaydi. Temporal SDK da **`TestWorkflowEnvironment.createTimeSkipping()`** mavjud:
- U ichki test serverini ishga tushiradi.
- Workflow `sleep('30 days')` ga yetib borganda va kutayotgan birorta Activity qolmaganda, test server **soatni avtomatik ravishda 30 kun oldinga sakratadi (time-skipping)** — test bir necha millisekundda tugaydi!

```typescript
import { TestWorkflowEnvironment } from '@temporalio/testing';
import { Worker } from '@temporalio/worker';
import { subscriptionWorkflow } from './workflows';

describe('subscriptionWorkflow', () => {
  let testEnv: TestWorkflowEnvironment;

  beforeAll(async () => {
    testEnv = await TestWorkflowEnvironment.createTimeSkipping();
  });

  afterAll(async () => {
    await testEnv?.teardown();
  });

  it('30 kundan keyin tolov yechadi', async () => {
    const mockCharge = jest.fn().mockResolvedValue(undefined);
    const worker = await Worker.create({
      connection: testEnv.nativeConnection,
      taskQueue: 'test',
      workflowsPath: require.resolve('./workflows'),
      activities: {
        sendWelcomeEmail: jest.fn(),
        chargeMonthlyFee: mockCharge,
      },
    });

    await worker.runUntil(async () => {
      await testEnv.client.workflow.execute(subscriptionWorkflow, {
        taskQueue: 'test',
        workflowId: 'sub-test-1',
        args: ['user-1'],
      });
    });

    expect(mockCharge).toHaveBeenCalledWith('user-1');
  });
});
```

---

## Keyingi qadam
→ [Temporal Interview Savollari](interview/00-index.md) — Durable Execution, Determinism, Saga va Versioning bo'yicha savol-javoblar.
