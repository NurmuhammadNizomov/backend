# Bo'lim 4: Code Quality Gates — Linting, SAST, Secret Scanning va Test Parallelization

[← Oldingi bo'lim: GitLab CI/CD](03-gitlab-ci.md) | [Keyingi bo'lim: Container Registry va Image Tagging →](05-artifacts-registry.md)

CI pipeline faqat `npm run build` dan iborat bo'lsa, u oddiy kompilyator vazifasini bajaradi xolos. Haqiqiy CI da **Quality Gates** bo'lishi kerak: xato kod, SQL injection, yoki `.env` dagi AWS kaliti `main` branch'ga tushishidan oldin bloklanishi shart.

---

## 1. Tezkor Tekshiruvlar: Lint, Format, Typecheck

- **Typecheck (`tsc --noEmit`):** TypeScript tiplarini tekshiradi.
- **ESLint / Prettier:** Kod uslubi va potensial xatolarni (`no-floating-promises`, `no-unused-vars`) ushlaydi.

---

## 2. Integration Testlar: GitHub Actions `services` vs Testcontainers

Unit testlar tez, lekin real PostgreSQL va Redis siz SQL so'rovlaridagi xatolarni topa olmaydi. CI da haqiqiy DB ko'tarishning ikki yo'li bor:

### A) GitHub Actions `services:` bloki
```yaml
integration-test:
  runs-on: ubuntu-latest
  services:
    postgres:
      image: postgres:16-alpine
      env:
        POSTGRES_USER: test
        POSTGRES_PASSWORD: test
        POSTGRES_DB: app_test
      ports:
        - 5432:5432
      options: >-
        --health-cmd pg_isready
        --health-interval 5s
        --health-timeout 5s
        --health-retries 5
  steps:
    - uses: actions/checkout@v4
    - run: npm ci
    - run: npm run test:integration
      env:
        DATABASE_URL: postgres://test:test@localhost:5432/app_test
```

### B) Testcontainers
Kodning o'zida (Node.js/Go/Java) test boshlanishidan oldin Docker socket orqali vaqtinchalik Postgres/Kafka konteyneri ko'tariladi. Afzalligi: lokalda ham, CI da ham bir xil ishlaydi.

### Test Parallelization (Sharding)
Agar integration testlar 15 daqiqa olsa, ularni 4 ta runnerga bo'lib (sharding) 4 daqiqada tugatish mumkin:

```yaml
test-shard:
  runs-on: ubuntu-latest
  strategy:
    matrix:
      shard: [1, 2, 3, 4]
  steps:
    - uses: actions/checkout@v4
    - run: npm ci
    - run: npx jest --shard=${{ matrix.shard }}/4
```

---

## 3. SAST, Secret Scanning va Dependency Audit

1. **Secret Scanning (`gitleaks`):** Dasturchi tasodifan AWS key, Stripe secret yoki DB parolni commit qilib yuborsa, `gitleaks` PR ni darhol bloklaydi:
```yaml
- uses: gitleaks/gitleaks-action@v2
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

2. **SAST (Static Application Security Testing):** Kodni ishga tushirmasdan zaifliklarni (SQL injection, XSS, hardcoded JWT secret, eval) qidiradi. Eng tezkor va qulay ochiq kodli vosita **Semgrep** (yoki SonarQube):
```yaml
- name: Run Semgrep SAST
  uses: returntocorp/semgrep-action@v1
  with:
    config: p/owasp-top-ten
```

3. **Dependency Audit:** Uchinchi tomon paketlaridagi (`node_modules`) ma'lum CVE larni tekshirish:
```bash
npm audit --audit-level=high
```
Yoki `trivy fs .` orqali lockfile'larni tekshirish.

---

[← Oldingi bo'lim: GitLab CI/CD](03-gitlab-ci.md) | [Keyingi bo'lim: Container Registry va Image Tagging →](05-artifacts-registry.md)
