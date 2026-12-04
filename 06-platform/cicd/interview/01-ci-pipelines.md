# CI/CD Interview Savollari: CI Fundamentals, GitHub Actions, GitLab CI & Quality Gates (Bo'lim 1-4)

[← Interview Mundarijasi](00-index.md) | [Keyingi: CD, Registry & DB Migrations →](05-cd-deployments.md)

---

### 1. `[Junior+]` Continuous Delivery va Continuous Deployment ning farqi nimada?

**Javob:**
**Continuous Delivery** da har bir muvaffaqiyatli CI build dan keyin kod production'ga chiqarishga tayyor artifact holatiga keladi (staging'ga avtomatik chiqishi mumkin), lekin production deploy inson tasdig'i (manual approval) bilan amalga oshiriladi. **Continuous Deployment** da esa inson tasdig'i yo'q: barcha avtomatik testlar va quality gate'lardan o'tgan har bir commit avtomatik ravishda production'ga chiqadi.

---

### 2. `[Middle]` Trunk-Based Development vs GitFlow: qaysi biri zamonaviy CI/CD ga ko'proq mos va nega?

**Javob:**
**Trunk-Based Development** ko'proq mos. GitFlow da uzoq yashaydigan `feature/*` va `develop` branchlar tufayli merge conflictlar ko'payadi va deploy sekinlashadi. Trunk-Based da esa dasturchilar `main` ga kuniga bir necha marta kichik PR lar qo'shadi, tugallanmagan funksiyalar esa **Feature Flag** ortida yopiladi. Bu CI feedback loop ni tezlashtiradi va DORA metriclarni yaxshilaydi.

---

### 3. `[Middle]` GitHub Actions'da Docker build sekin ishlayapti (har safar `npm ci` noldan ketyapti). Qanday tezlashtiriladi?

**Javob:**
GitHub Actions runnerlari har safar toza VM bo'lgani uchun oddiy local Docker cache saqlanmaydi. `docker/setup-buildx-action` bilan birga `docker/build-push-action` da `cache-from: type=gha` va `cache-to: type=gha,mode=max` yoqilsa, BuildKit qatlamlarini GitHub Actions Cache da saqlaydi. Shuningdek, Dockerfile da `package*.json` ni koddan oldin nusxalash va `concurrency` bilan eski PR runlarini bekor qilish kerak.

---

### 4. `[Middle+]` GitLab CI da `cache` va `artifacts` ning farqi nima? `needs` kalit so'zi nima beradi?

**Javob:**
- **`cache`** turli pipeline runlar orasida dependency'larni (`node_modules`, `.npm`) saqlab tezlashtirish uchun ishlatiladi, lekin mavjudligi 100% kafolatlanmaydi.
- **`artifacts`** esa bitta pipeline ichida bir job natijasini (`dist/`, test report) keyingi joblarga uzatish uchun ishlatiladi.
- **`needs`** (DAG) jobga oldingi stage dagi barcha joblarni kutmasdan, faqat o'ziga kerakli job tugashi bilan darhol boshlanish imkonini beradi.

---

### 5. `[Middle]` CI pipeline'da Quality Gates qanday tartibda joylashtiriladi?

**Javob:**
**Fail-Fast** tamoyili bo'yicha eng tez tekshiruvlar birinchi va parallel qo'yiladi: `lint`, `typecheck`, `gitleaks` (secret scan), `unit test` (30-60 soniya). Shular o'tsagina og'irroq `integration test` (Postgres/Redis bilan), `SAST` (Semgrep) va `Docker build + Trivy scan` ishga tushiriladi.

---

[← Interview Mundarijasi](00-index.md) | [Keyingi: CD, Registry & DB Migrations →](05-cd-deployments.md)
