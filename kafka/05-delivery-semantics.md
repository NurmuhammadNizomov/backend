# Bo'lim 5: Delivery Semantics: At-Most-Once, At-Least-Once va Exactly-Once (EOS)

Taqsimlangan tizimlarda xabar yetkazib berishning uchta kafolat darajasi mavjud:

1. **At-Most-Once (Ko'pi bilan bir marta)**: Xabar yo'qolishi mumkin, lekin hech qachon 2 marta kelmaydi. (Masalan: `acks=0` yoki consumer offsetni xabarni qayta ishlashdan *oldin* commit qilsa).
2. **At-Least-Once (Kamida bir marta)**: Xabar hech qachon yo'qolmaydi, lekin tarmoq xatosi yoki crash bo'lsa 2 marta kelishi mumkin. (`acks=all` + xabar qayta ishlangandan *keyin* manual commit).
3. **Exactly-Once (EOS — Aynan bir marta)**: Har bir xabar natijasi tizimda aynan bir marta aks etadi.

---

## 5.1. Kafka Transactions va EOS (Read-Process-Write uchun)

Kafka ning o'rnatilgan **Exactly-Once Semantics (EOS)** mexanizmi **Kafka -> Process -> Kafka** zanjirida (masalan, Kafka Streams yoki bir topicdan o'qib, qayta ishlab, boshqa topicga yozuvchi servisda) ishlaydi.

Buning uchun 3 ta komponent birga ishlaydi:
1. **Idempotent Producer** (`enable.idempotence=true`) — bitta partitionda dublikat yozishni oldini oladi.
2. **Transactions API (`transactional.id`)**:
   - Producer bir nechta partitionlarga yozishni hamda Consumer ning offsetini commit qilishni (`sendOffsetsToTransaction`) **bitta atomik tranzaksiyaga** birlashtiradi.
   - Agar jarayon o'rtasida uzilsa, Transaction Coordinator tranzaksiyani `ABORT` qiladi — na yangi xabarlar, na offset commit kuchga kiradi.
3. **Consumer `isolation.level = read_committed`**:
   - Standart `read_uncommitted` rejimida consumer hali commit qilinmagan yoki abort qilingan tranzaksiya xabarlarini ham ko'raveradi.
   - `read_committed` yoqilganda esa consumer faqat `COMMIT` qilingan tranzaksiya xabarlarini o'qiydi (abort qilinganlarni tashlab ketadi).

```text
[Topic A] ---> [App: Read + Process + Write] ---> [Topic B]
                    |
                    +-- 1 ta Kafka Transaction ichida:
                        1. Topic B ga yozish
                        2. Topic A offsetini commit qilish
```

---

## 5.2. Kafka dan tashqaridagi DB bilan EOS qiyinligi

Agar ilovangiz Kafka dan o'qib, natijani **PostgreSQL** ga yozsa (yoki tashqi to'lov API sini chaqirsa), Kafka Transaction PostgreSQL tranzaksiyasini qamrab ololmaydi (chunki ikki xil tizim orasida 2PC/Two-Phase Commit juda sekin va mo'rt).

Shuning uchun **Kafka <-> External DB** chegarasida amaliyotda quyidagi formula ishlatiladi:
> **At-Least-Once Delivery + Idempotent Consumer = Effectively-Once**

Qanday qilib?
1. Consumer Kafka dan `At-Least-Once` rejimida o'qiydi (PostgreSQL ga yozib bo'lgandan keyin Kafka offsetni commit qiladi).
2. PostgreSQL ga yozish **Idempotent** bo'ladi: xabardagi unikal `event_id` (yoki `topic + partition + offset`) ni biznes jadval bilan **bitta PostgreSQL tranzaksiyasi** ichida `processed_events` jadvaliga yozadi (`ON CONFLICT DO NOTHING`).
3. Agar PostgreSQL ga yozib bo'lib, Kafka offset commit bo'lishidan oldin pod o'chsa, yangi pod xabarni qayta oladi, lekin `processed_events` da bu `event_id` borligini ko'rib, uni ikkinchi marta bajarmaydi va shunchaki Kafka offsetni commit qiladi.

---

## Keyingi bo'lim
→ [Bo'lim 6: Schema Registry (Avro/Protobuf) va Schema Evolution](06-schema-registry.md) — Producer va Consumer orasidagi ma'lumot shartnomasini buzmasdan yangilashni ko'ramiz.
