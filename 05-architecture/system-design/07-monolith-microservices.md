# Bo'lim 7: Modular Monolith vs Microservices — Service Discovery va API Gateway

Ko'plab jamoalar loyiha boshidan mikroservislar qurib, biznes muammolar o'rniga taqsimlangan tizim muammolariga botib qoladi. Qachon qaysi arxitekturani tanlashni bilish muhim.

---

## 1. Qachon Modular Monolith yaxshiroq?

**Modular Monolith** — bitta deploy qilinadigan jarayon (yoki repo), lekin ichida biznes modullari (`Orders`, `Billing`, `Users`) qat'iy chegaralar (interfeyslar, alohida DB jadvallar/sxemalar) bilan ajratilgan arxitektura.

Nima uchun mikroservislarga shoshilmaslik kerak?
- **Network Latency**: Funksiya chaqiruvi (nanosekundlar) o'rniga HTTP/gRPC tarmoq chaqiruvi (millisekundlar va serialization xarajati) paydo bo'ladi.
- **Distributed Transactions**: Bitta SQL `BEGIN...COMMIT` o'rniga murakkab Saga va Outbox yozishga to'g'ri keladi.
- **Debugging & Observability**: 10 ta servis o'rtasida log va trace qidirish qiyinlashadi.
- **Conway's Law**: Mikroservislar texnik ehtiyojdan ko'ra ko'proq tashkiliy muammoni hal qiladi — 30+ dasturchi bitta kod bazasida bir-biriga xalaqit bermay mustaqil deploy qilishi uchun kerak.

**Qoida:** Kichik/o'rta jamoa (2-15 kishi) bo'lsa **Modular Monolith** dan boshlang. Faqat bitta modulning yuklamasi keskin farq qilganda (masalan, Video Processing yoki Taxi Location Tracking) yoki jamoalar mustaqil deploy talab qilganda o'sha modulni ajratib chiqaring.

---

## 2. API Gateway va BFF (Backend for Frontend)

- **API Gateway**: Barcha tashqi so'rovlar uchun yagona kirish nuqtasi (`Kong`, `Nginx`, `Envoy`, `AWS API Gateway`). Vazifalari: Authentication/JWT tekshiruvi, Rate Limiting, SSL termination, Routing (`/orders` -> Order Service), Logging.
- **BFF (Backend for Frontend)**: Web ilova va Mobile ilova har xil ma'lumot formatiga muhtoj (Mobile kamroq trafik va yig'ilgan bitta javob kutadi). Har bir mijoz turi uchun alohida BFF (`mobile-bff`, `web-bff`) yozilib, bir nechta mikroservis javoblarini bitta payloadga yig'ib beradi.

---

## 3. Service Discovery va Service Mesh

Mikroservislar Kubernetesda doimiy o'chib-yonib turadi va ularning IP manzillari o'zgaradi. Servislar bir-birining IP sini hardcoded qilmasligi uchun **Service Discovery** ishlatiladi:
- **Client-side Discovery**: Servis registrydan (`Consul`, `Eureka`) manzillar ro'yxatini olib, o'zi Load Balancing qiladi.
- **Server-side / DNS Discovery**: Kubernetesda `http://order-service:8080` ga murojaat qilinadi; `kube-dns` / `kube-proxy` avtomatik tirik Podlarga yo'naltiradi.

**Service Mesh (Istio, Linkerd)**: Har bir pod yoniga **Sidecar Proxy** (masalan, Envoy) qo'yiladi. Ilova kodini o'zgartirmasdan turib mTLS shifrlash, avtomatik retry, circuit breaker va distributed tracing infratuzilma darajasida hal qilinadi.

---

**Keyingi bo'lim:** [08-saga-outbox.md](08-saga-outbox.md) — Distributed Transactions, Saga Pattern va Transactional Outbox + CDC.
