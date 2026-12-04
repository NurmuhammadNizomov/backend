# Bo'lim 5: Distributed Saga Pattern va Kompensatsiya

Mikroservislarda bitta biznes jarayon bir nechta mustaqil servislar va bazalarga tegadi. Masalan, taksi yoki e-commerce buyurtmasida:
1. `reserveFunds` (To'lov servisi — kartadan pulni band qilish)
2. `createOrder` (Buyurtmalar servisi — buyurtma yaratish)
3. `assignDriver` (Haydovchi servisi — haydovchi biriktirish)

Agar 3-qadamda (`assignDriver`) bo'sh haydovchi topilmasa yoki xato yuz bersa, biz bitta umumiy DB `ROLLBACK` qila olmaymiz. Buning o'rniga oldingi muvaffaqiyatli qadamlarni **teskari tartibda bekor qiluvchi (kompensatsiya)** amallarni bajarishimiz kerak (**Saga Pattern**).

---

## 5.1. Temporal da Saga Pattern qanday yoziladi?

Temporal da Saga alohida murakkab framework talab qilmaydi — oddiy `try / catch` va `compensations` massivi bilan yoziladi. Eng muhimi: har bir kompensatsiya amali ham Activity bo'lgani uchun Temporal uni ham xato bersa **muvaffaqiyatli bo'lguncha retry qiladi**!

```typescript
import { proxyActivities } from '@temporalio/workflow';
import type * as activities from './activities';

const {
  reserveFunds,
  refundFunds,
  createOrder,
  cancelOrder,
  assignDriver,
} = proxyActivities<typeof activities>({
  startToCloseTimeout: '15 seconds',
  retry: {
    maximumAttempts: 3,
    nonRetryableErrorTypes: ['NoDriversAvailableError'],
  },
});

export async function bookRideWorkflow(rideId: string, userId: string, amount: number) {
  // Bajarilgan kompensatsiyalar ro'yxati
  const compensations: Array<() => Promise<void>> = [];

  try {
    // 1-qadam: Pulni band qilish
    await reserveFunds(rideId, userId, amount);
    compensations.push(() => refundFunds(rideId, userId, amount));

    // 2-qadam: Buyurtma yaratish
    await createOrder(rideId, userId);
    compensations.push(() => cancelOrder(rideId));

    // 3-qadam: Haydovchi biriktirish
    await assignDriver(rideId);

    return { status: 'CONFIRMED', rideId };
  } catch (err) {
    // Xatolik yuz berdi: teskari tartibda (LIFO) kompensatsiyalarni ishga tushiramiz
    for (const compensate of compensations.reverse()) {
      try {
        await compensate();
      } catch (compErr) {
        // Kompensatsiya ham barcha retry lardan keyin xato bersa, log qilib keyingi kompensatsiyaga o'tamiz
        // yoki alohida alert tizimiga xabar beramiz
        console.error('Kompensatsiya xatosi:', compErr);
      }
    }
    throw err;
  }
}
```

### Nega bu yerda Temporal qulay?
- **Holat yo'qolmaydi**: Agar `refundFunds` ishlayotganda server o'chib qolsa, Temporal qayta yonganda `catch` bloki ichidagi o'sha kompensatsiyadan davom etadi.
- **Kompensatsiya idempotentligi**: `refundFunds` va `cancelOrder` ham idempotent bo'lishi shart (masalan, agar `cancelOrder` allaqachon bekor qilingan buyurtmaga kelsa, xato bermasdan muvaffaqiyatli tugashi kerak).

---

## Keyingi bo'lim
→ [Bo'lim 6: Workflow Versioning (Patching) va Production Monitoring](06-versioning-testing.md) — Ishlab turgan workflow larni buzmasdan kod yangilash va test yozishni ko'ramiz.
