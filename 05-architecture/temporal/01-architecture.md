# Bo'lim 1: Temporal Arxitekturasi: Server, Task Queue va Worker

Ko'p bosqichli, uzoq davom etadigan biznes jarayonlarni (masalan, 30 kunlik obuna, to'lov + yetkazib berish + qaytarish zanjiri) oddiy queue (`RabbitMQ`, `BullMQ`) va cron joblar bilan boshqarish tezda murakkab `state machine` va `status` jadvallari botqog'iga aylanadi. **Temporal** bu muammoni **Durable Execution** (uzilmas ijro) modeli bilan hal qiladi.

---

## 1.1. Oddiy Queue (`BullMQ`/`RabbitMQ`) dan farqi

Oddiy queue da:
- Har bir qadam orasidagi holatni (state) o'zingiz PostgreSQL da saqlashingiz kerak.
- Agar 3-qadamda server o'chsa yoki `sleep(7 days)` kerak bo'lsa, cron job yozishingiz va "qaysi buyurtma qaysi bosqichda qoldi" deb bazani polling qilishingiz kerak.
- Retry, timeout, kompensatsiya (rollback) mantiqi bir nechta worker va handlerlarga sochilib ketadi.

Temporal da esa butun biznes jarayon **oddiy ketma-ket funksiya (Workflow)** sifatida yoziladi:
```typescript
export async function subscriptionWorkflow(userId: string) {
  await sendWelcomeEmail(userId);
  await sleep('30 days'); // Server 100 marta restart bo'lsa ham, 30 kundan keyin shu qatordan davom etadi!
  await chargeMonthlyFee(userId);
}
```
Agar Worker jarayon o'rtasida OOMKill bo'lsa yoki deploy qilinsa, Temporal Server **Event History** asosida funksiyaning lokal o'zgaruvchilari va execution stackini avtomatik qayta tiklaydi (**Deterministic Replay**).

---

## 1.2. Temporal Komponentlari: Server, Persistence, Task Queue va Worker

```text
+-------------------+      gRPC       +------------------------+
|   Client / API    | --------------> |    Temporal Server     |
| (startWorkflow)   |                 | (Frontend, History,    |
+-------------------+                 |  Matching, Worker)     |
                                      +-----------+------------+
                                                  |
                                      +-----------v------------+
                                      |  Persistence (DB)      |
                                      | (PostgreSQL / Cassandra|
                                      |  Event History)        |
                                      +------------------------+
                                                  ^
                                        (Long Poll via gRPC)
                                                  |
                                      +-----------+------------+
                                      |    Temporal Worker     |
                                      | (Sizning ilova kodingiz|
                                      |  Workflow + Activity)  |
                                      +------------------------+
```

1. **Temporal Server**:
   - Sizning biznes kodingizni **ishlatmaydi**! U faqat jarayon holatini (Event History), timerlarni, retry larni va vazifalar navbatini boshqaradi.
   - Asosiy servislari: `Frontend` (gRPC gateway), `History` (event history va state), `Matching` (Task Queue larni boshqaradi).
2. **Persistence (PostgreSQL / Cassandra)**:
   - Har bir workflow ning barcha hodisalari (`WorkflowExecutionStarted`, `ActivityTaskScheduled`, `ActivityTaskCompleted`, `TimerFired`) append-only Event History sifatida bazaga yoziladi.
3. **Task Queue**:
   - Temporal Server ichidagi mantiqiy navbatlar (`Workflow Task Queue` va `Activity Task Queue`). Workerlar shu navbatlardan gRPC long-polling orqali vazifa tortib oladi (pull model).
4. **Worker**:
   - Sizning serveringizda (Node.js, Go, Python, Java) ishlaydigan oddiy jarayon. U Temporal Serverga ulanib, `Task Queue` dan vazifa oladi va siz yozgan `Workflow` hamda `Activity` funksiyalarini bajaradi.

---

## Keyingi bo'lim
→ [Bo'lim 2: Workflows vs Activities va Deterministic Replay Qoidalari](02-workflows-activities.md) — Nima uchun Workflow ichida `Date.now()` yoki HTTP chaqiruv mumkin emasligini ko'ramiz.
