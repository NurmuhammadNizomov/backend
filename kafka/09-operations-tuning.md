# Bo'lim 9: Performance Tuning, Lag Monitoring va Production Pitfalls

Kafka productionga chiqqandan keyin eng ko'p uchraydigan muammolar: **Consumer Lag** o'sib ketishi, **Hot Partition** sababli bitta consumerning bo'g'ilib qolishi va noto'g'ri partition soni tanlash.

---

## 9.1. Consumer Lag va Backpressure

**Consumer Lag** — bu partitiondagi eng oxirgi yozilgan offset (**Log End Offset — LEO**) bilan consumer oxirgi commit qilgan offset (**Current Offset**) orasidagi farqdir:
`Lag = Log End Offset - Current Offset`

- Lag biroz o'ynab turishi normal (burst yuklama paytida).
- Lekin Lag **doimiy ravishda o'sib borayotgan bo'lsa**, demak Consumerlar Producer tezligiga yetib ololmayapti.

### Lag ni qanday tekshirish va tuzatish mumkin?
1. CLI orqali: `kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group orders-group`.
2. Monitoring: **Burrow** yoki **Kafka Exporter (Prometheus + Grafana)** orqali `kafka_consumergroup_lag` metrikasiga alert qo'yish.
3. **Yechimlar:**
   - Consumerlar sonini oshirish (faqat `consumers <= partitions` bo'lgungacha foydasi bor!).
   - Consumer ichidagi I/O ni optimallashtirish (masalan, har bir xabarda DB ga 1 tadan `INSERT` qilish o'rniga, batch qilib 100 tasini bitta `INSERT` da yozish).
   - `fetch.min.bytes` va `max.poll.records` ni sozlash.

---

## 9.2. Hot Partition muammosi (Skewed Keys)

Agar xabarlar `key` bo'yicha partitionlarga bo'linsa (masalan, `merchant_id` bo'yicha), va bitta yirik mijoz (masalan, barcha buyurtmalarning 80% i bitta merchantga tegishli) bo'lsa:
- O'sha `merchant_id` ning barcha xabarlari **aynan bitta partitionga** tushadi.
- Natijada topicda 12 ta partition va 12 ta consumer bo'lsa ham, 11 ta consumer deyarli bekor o'tiradi, 1 ta partition va 1 ta consumer esa 80% yuklama ostida qolib ketadi va ulkan Lag yig'iladi.

**Yechim (Key Salting):**
Kalitning oxiriga tasodifiy yoki round-robin suffix qo'shish (masalan, `merchant_123#0`, `merchant_123#1`, ..., `merchant_123#7`). Bu yirik merchantning xabarlarini 8 ta partitionga tarqatadi. (Kamchiligi: agar o'sha merchant ichida qat'iy tartib kerak bo'lsa, salting tartibni buzadi).

---

## 9.3. Partition sonini qanday tanlash kerak?

- **Kam partition** = parallelizm cheklanadi (keyinchalik partition qo'shish mumkin, lekin bu `hash(key) % N` ni buzadi!).
- **Juda ko'p partition** = har bir brokerda ko'p ochiq file descriptor, ko'proq xotira, sekinroq Leader election va ko'proq end-to-end latency.
- **Amaliy qoida**: Kichik/o'rta servislar uchun **6, 12 yoki 24 ta** partitiondan boshlash (chunki 12 soni 1, 2, 3, 4, 6, 12 ta consumerga qoldiqsiz bo'linadi!). Broker boshiga jami partitionlar sonini 4000 tadan oshirmaslik tavsiya etiladi.

---

## 9.4. Node.js da Kafka: `kafkajs` vs `confluent-kafka-javascript`

Node.js ekotizimida ikkita asosiy tanlov bor:
- **`kafkajs`**: Toza TypeScript/JS da yozilgan, o'rnatish oson (C++ kompilyatsiya talab qilmaydi). Lekin loyiha hozirda sust qo'llab-quvvatlanmoqda, yuqori yuklamada (50k+ msg/sec) GC va Event Loop bosimi yuqori, hamda `CooperativeStickyAssignor` kabi yangi xususiyatlari to'liq emas.
- **`@confluentinc/kafka-javascript`** (eski `node-rdkafka` ning rasmiy davomchisi): C/C++ da yozilgan rasmiy **`librdkafka`** kutubxonasi ustida ishlaydi. Tezligi juda yuqori, Event Loop ni bloklamaydi, Cooperative rebalancing, Schema Registry va EOS ni to'liq qo'llab-quvvatlaydi. Yangi production Node.js loyihalarida shuni ishlatish tavsiya etiladi.

---

## Keyingi qadam
→ [Kafka Interview Savollari](interview/00-index.md) — Barcha mavzular bo'yicha interview savol-javoblarini ko'ring.
