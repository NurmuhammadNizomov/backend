# CI/CD Course — Mavzular Ro'yxati

---

### QISM 1: CI ASOSLARI VA PIPELINE DIZAYNI (Bo'lim 1-4)

### `01-ci-fundamentals.md` — CI/CD Falsafasi va Git Workflow
**Sub-sectionlar:**
- Continuous Integration vs Continuous Delivery vs Continuous Deployment
- Trunk-Based Development vs GitFlow — zamonaviy backend jamoalarda
- Fast Feedback Loop: Fail-fast tamoyili

**Keyingi bo'limga ilova:** → `02-github-actions.md` — GitHub Actions ichki mexanizmi.

### `02-github-actions.md` — GitHub Actions
**Sub-sectionlar:**
- Event → Workflow → Job → Step → Action ierarxiyasi
- `actions/cache`, Docker layer caching (`gha` cache), `concurrency` (eski run'larni cancel qilish)
- Reusable workflows (`workflow_call`) va Composite actions

**Keyingi bo'limga ilova:** → `03-gitlab-ci.md` — GitLab CI/CD.

### `03-gitlab-ci.md` — GitLab CI/CD
**Sub-sectionlar:**
- `.gitlab-ci.yml`: `stages`, `rules`, `needs` (DAG), `artifacts` vs `cache`
- GitLab Runner turlari (Docker executor, Kubernetes executor)

**Keyingi bo'limga ilova:** → `04-quality-gates.md` — Sifat nazorati.

### `04-quality-gates.md` — Quality Gates
**Sub-sectionlar:**
- Typecheck, ESLint/Prettier, Unit + Integration testlar (Docker-in-Docker / Services)
- SAST (Semgrep, SonarQube), Secret scanning (`gitleaks`), Dependency audit

**Keyingi bo'limga ilova:** → `05-artifacts-registry.md` — Docker image'larni build va push qilish.

---

### QISM 2: CD VA RELEASE STRATEGIYALARI (Bo'lim 5-7)

### `05-artifacts-registry.md` — Registry va Image Tagging
**Sub-sectionlar:**
- Nega `latest` tegi production'da taqiqlangan (immutable tags: Git SHA / SemVer)
- Build once, deploy everywhere tamoyili

**Keyingi bo'limga ilova:** → `06-deployment-strategies.md` — Zero-downtime deploy.

### `06-deployment-strategies.md` — Deployment Strategiyalari
**Sub-sectionlar:**
- Recreate vs Rolling Update vs Blue-Green vs Canary
- Feature Flags (LaunchDarkly / Unleash) — deploy ≠ release

**Keyingi bo'limga ilova:** → `07-db-migrations-cicd.md` — CI/CD'da DB migratsiya.

### `07-db-migrations-cicd.md` — Database Migrations CI/CD'da
**Sub-sectionlar:**
- Backward-compatible migratsiyalar (Rolling update paytida eski va yangi kod bir vaqtda ishlaydi!)
- Migratsiyani app startup'da emas, alohida pre-deploy job'da ishga tushirish

**Keyingi bo'limga ilova:** → `08-secrets-security.md` — Secrets va OIDC.

---

### QISM 3: SECURITY, SECRETS VA OBSERVABILITY (Bo'lim 8-9)

### `08-secrets-security.md` — Secrets Management
**Sub-sectionlar:**
- Static API keys o'rniga OIDC (OpenID Connect) — AWS/GCP/Azure'ga kalitsiz kirish
- HashiCorp Vault / AWS Secrets Manager va secret rotation

**Keyingi bo'limga ilova:** → `09-observability.md` — Observability.

### `09-observability.md` — Monitoring & Observability
**Sub-sectionlar:**
- 3 ustun: Logs (Loki/ELK), Metrics (Prometheus RED/USE), Traces (OpenTelemetry/Jaeger)
- DORA metrics (Deployment Frequency, Lead Time, MTTR, Change Failure Rate)
