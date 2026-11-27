# CI/CD Interview Savollari: Secrets, OIDC & Observability (Bo'lim 8-9)

[← Oldingi: CD, Registry & DB Migrations](05-cd-deployments.md) | [Interview Mundarijasi →](00-index.md)

---

### 1. `[Middle+]` CI/CD da statik AWS/GCP API kalitlari o'rniga OIDC (OpenID Connect) ishlatishning afzalligi nimada?

**Javob:**
OIDC keyless autentifikatsiya beradi: GitHub Actions/GitLab CI o'zining OIDC provideridan faqat shu job va branch uchun imzolangan qisqa muddatli JWT token oladi va AWS IAM Role ga almashadi. Statik `AWS_SECRET_ACCESS_KEY` saqlanmaydi, sizib chiqish xavfi va kalitlarni qo'lda rotation qilish zarurati yo'qoladi.

---

### 2. `[Middle]` Observabilityning 3 ta ustuni nima va ular bir-birini qanday to'ldiradi?

**Javob:**
1. **Metrics (Prometheus):** Raqamli agregatlar (RPS, 5xx rate, P99 latency). Muammo borligini tez aniqlash va alerting uchun.
2. **Logs (Loki/ELK):** Aniq hodisaning konteksti (error stack trace, `userId`, `orderId`). Nima sababdan xato bo'lganini ko'rish uchun.
3. **Traces (OpenTelemetry/Jaeger):** So'rovning mikroservislar zanjiri bo'ylab o'tishi. Aynan qaysi servis yoki SQL so'rov sekinlashganini topish uchun.

---

### 3. `[Middle+]` Prometheus va Grafana Loki ning resurs sarfi jihatidan farqi nimada? Loki nega ELK dan arzonroq?

**Javob:**
Prometheus faqat raqamli time-series metrikalarni saqlaydi. Loki esa loglarni saqlaydi, lekin Elasticsearch (ELK) dan farqli ravishda log matnini to'liq full-text indekslamaydi: faqat metadata label'larni (`app`, `namespace`, `pod`) indekslaydi, logning o'zini siqib saqlaydi. Shu sababli RAM va disk sarfi bir necha barobar kam.

---

### 4. `[Middle]` PromQL da RED metodikasini qanday o'lchaysiz?

**Javob:**
- **Rate:** `sum(rate(http_requests_total[5m]))`
- **Errors:** `sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))`
- **Duration (P99):** `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))`

---

### 5. `[Senior]` DORA metrikalari nima va ular CI/CD sifatini qanday ko'rsatadi?

**Javob:**
4 ta asosiy metrika:
1. **Deployment Frequency:** Production'ga deploy chastotasi (tezlik).
2. **Lead Time for Changes:** Commit dan production'gacha vaqt (pipeline tezligi).
3. **Change Failure Rate:** Muvaffaqiyatsiz deploylar ulushi (sifat va testlar kuchi).
4. **MTTR (Mean Time to Recovery):** Muammoni tiklash vaqti (observability va rollback tezligi).
Bular birgalikda tezlik bilan barqarorlik muvozanatini o'lchaydi.

---

[← Oldingi: CD, Registry & DB Migrations](05-cd-deployments.md) | [Interview Mundarijasi →](00-index.md)
