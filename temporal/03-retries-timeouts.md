# Bo'lim 3: Retry Policies, Timeouts va Heartbeats

Temporal ning kuchli tomonlaridan biri — siz `try/catch` ichida qo'lda `while` va `setTimeout` yozmasdan, deklarativ **RetryPolicy** va **Timeout** lar bilan xatolarni boshqarasiz.

---

## 3.1. Activity Timeout turlari

Har bir Activity yaratilayotganda kamida bitta timeout ko'rsatilishi shart:

1. **`StartToCloseTimeout`** *(eng muhimi!)*:
   - Worker Activity ni olgan paytdan boshlab uni tugatgunigacha bo'lgan maksimal vaqt (bitta urinish uchun).
   - Agar Worker crash bo'lsa, Temporal Server shu timeout tugashini kutadi va Activity ni boshqa Workerga qayta beradi.
   - Shuning uchun agar Activity 5 soniya davom etsa, `StartToCloseTimeout` ni 30 soniya qo'ying (1 soat qo'ysangiz, Worker o'lganda 1 soat kutib qolasiz!).

2. **`ScheduleToCloseTimeout`**:
   - Activity navbatga qo'yilgan paytdan boshlab, **barcha retry larni qo'shib hisoblaganda** tugashigacha bo'lgan umumiy maksimal vaqt.

3. **`ScheduleToStartTimeout`**:
   - Activity Task Queue da Worker olib ketishini kutadigan maksimal vaqt (odatda Workerlar o'chib qolganini aniqlash uchun ishlatiladi).

4. **`HeartbeatTimeout`**:
   - Uzoq davom etadigan Activity lar (masalan, 10 GB faylni transkodlash yoki 100k qatorni import qilish) uchun ishlatiladi.
   - Bunday Activity ga `StartToCloseTimeout: '2 hours'` qo'ysangiz va Worker 5-daqiqada o'lsa, Temporal 2 soat kutib o'tiradi.
   - Buning o'rniga `HeartbeatTimeout: '30 seconds'` qo'yiladi va Activity har 10 soniyada `Context.current().heartbeat(progress)` chaqirib turadi. Agar 30 soniya heartbeat kelmasa, Temporal Worker o'lganini darhol biladi va Activity ni boshqa Workerga (oxirgi `heartbeat` dagi progress bilan!) qayta beradi.

---

## 3.2. RetryPolicy sozlamalari

Standart holatda Temporal har bir Activity ni xato berganda cheksiz (exponential backoff bilan) qayta urinadi. Productionda buni boshqarish uchun `retry` opsiyasi beriladi:

```typescript
const { chargeCard } = proxyActivities<typeof activities>({
  startToCloseTimeout: '15 seconds',
  scheduleToCloseTimeout: '5 minutes',
  retry: {
    initialInterval: '1 second',     // Birinchi retry 1s dan keyin
    backoffCoefficient: 2,           // 1s -> 2s -> 4s -> 8s ...
    maximumInterval: '1 minute',     // Interval 1 daqiqadan oshmaydi
    maximumAttempts: 5,              // Jami 5 marta urinadi (0 = cheksiz)
    nonRetryableErrorTypes: [        // Bu xatolarda retry QILMAYDI!
      'InsufficientFundsError',
      'InvalidCardError',
    ],
  },
});
```

**Muhim qoida (`nonRetryableErrorTypes`):**
Agar mijozning kartasida pul yetarli bo'lmasa (`InsufficientFundsError`), uni 5 marta qayta urinishdan foyda yo'q. `ApplicationFailure.nonRetryable(...)` yoki `nonRetryableErrorTypes` orqali bunday biznes xatolarini darhol to'xtatib, Workflow dagi `catch` blokiga o'tkazish kerak.

---

## Keyingi bo'lim
→ [Bo'lim 4: Signals, Queries va Updates (Human-in-the-loop)](04-signals-queries.md) — Ishlab turgan workflow bilan tashqaridan muloqot qilishni ko'ramiz.
