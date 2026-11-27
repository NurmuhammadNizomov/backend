# Bo'lim 9: Monitoring, Memory Alarms, Backpressure va RabbitMQ vs Kafka

Productionda RabbitMQ bilan bog'liq eng katta avariyalar broker xotirasi yoki diskining to'lib qolishi hamda monitoring yetishmasligidan kelib chiqadi.

---

## 9.1. Memory/Disk Watermarks va Flow Control (Publisher Block)

RabbitMQ o'zini OOM (Out of Memory) dan himoya qilish uchun qat'iy chegaralarga (watermarks) ega:

1. **Memory High Watermark (`vm_memory_high_watermark`)**:
   - Standart qiymati `0.4` (server RAM ining 40%).
   - Xotira bu chegaradan oshsa, RabbitMQ **Memory Alarm** yoqadi va **barcha publisher connectionlarni bloklaydi** (`connection.blocked` freymi yuboriladi).
   - Consumerlar ishlashda davom etadi (xabarlarni o'qib, queue'ni bo'shatishi uchun). Shuning uchun Bo'lim 1 da aytganimizdek, **publisher va consumer uchun alohida TCP connection** ochish shart! Aks holda bitta connection bloklansa, consumer ham xabar o'qiy olmay qoladi va deadlock yuzaga keladi.

2. **Disk Free Limit (`disk_free_limit`)**:
   - Standart qiymati `50MB` (productionda kamida RAM hajmiga teng, masalan `1.0` relative yoki `10GB` qo'yish tavsiya etiladi).
   - Disk bo'sh joyi bu chegaradan tushib ketsa, **Disk Alarm** yoqiladi va barcha publisherlar bloklanadi.

### Per-Connection Flow Control (Credit Flow)
Agar bitta tez publisher sekin queue'ni ko'mib tashlayotgan bo'lsa, RabbitMQ butun brokerni emas, faqat o'sha publisherning TCP socketidan o'qishni vaqtincha sekinlashtiradi (**Credit-based flow control**). Management UI da bunday connection holati `flow` deb ko'rinadi.

---

## 9.2. Productionda nimani monitoring qilish kerak?

Prometheus (`rabbitmq_prometheus` plugini orqali `/metrics`) va Grafana da quyidagi metrikalar kuzatilishi shart:
- **Queue depth (`rabbitmq_queue_messages_ready`)**: Navbatda kutayotgan xabarlar soni (o'sib ketishi consumerlar yetishmayotganini yoki qotganini bildiradi).
- **Unacknowledged messages (`rabbitmq_queue_messages_unacked`)**: Consumerlar olgan lekin hali `ack` qilmagan xabarlar.
- **DLQ hajmi**: `parking_lot` yoki `dlq` queue'larida xabarlar ko'payishi kodda bug yoki tashqi servisda nosozlik borligini ko'rsatadi.
- **File descriptors & Erlang processes**: Limitga (`ulimit -n`) yaqinlashmasligi kerak.
- **Memory & Disk alarms**: `rabbitmq_alarms_memory_used_watermark` (har doim `0` bo'lishi kerak).

---

## 9.3. RabbitMQ vs Apache Kafka

Arxitektura intervyularida eng ko'p beriladigan savol: qachon RabbitMQ, qachon Kafka?

| Xususiyat | RabbitMQ (Smart Broker / Dumb Consumer) | Apache Kafka (Dumb Broker / Smart Consumer) |
| :--- | :--- | :--- |
| **Model** | Message Queue (Push model — broker xabarni consumerga itaradi) | Distributed Commit Log (Pull model — consumer o'zi so'rab oladi) |
| **Xabar taqdiri** | `ack` qilingandan keyin o'chiriladi | Retention (masalan 7 kun) tugaguncha saqlanadi |
| **Routing** | Juda boy (`topic`, `direct`, `headers`, per-message TTL, priority) | Oddiy (faqat Topic va Partition key) |
| **Throughput** | O'rtacha/Yuqori (10k - 100k msg/sec; Streams bilan ko'proq) | Juda yuqori (1M+ msg/sec, Zero-copy) |
| **Replay (Qayta o'qish)** | Yo'q (faqat Streams turida bor) | Bor (offsetni orqaga qaytarib qayta o'qish oson) |
| **Tartib (Ordering)** | Bitta consumer bo'lsa saqlanadi; ko'p consumerda buziladi | Partition ichida qat'iy saqlanadi |
| **Qo'llanilishi** | Background jobs, RPC, murakkab routing, per-task retry/DLQ | Event streaming, CDC, Log aggregation, Analytics, Event Sourcing |

**Qisqa qoida:**
- Agar sizga **vazifalarni taqsimlash (task distribution)**, murakkab routing, har bir xabar uchun alohida ack/retry/DLQ kerak bo'lsa -> **RabbitMQ**.
- Agar sizga **katta oqimdagi hodisalarni (event stream) saqlash**, bir nechta mustaqil servislar o'z tezligida o'qishi, replay va strict ordering kerak bo'lsa -> **Kafka**.

---

## Keyingi qadam
→ [RabbitMQ Interview Savollari](interview/00-index.md) — Barcha mavzular bo'yicha savol-javoblar bilan bilimingizni tekshiring.
