# CI/CD & DevOps To'liq Kurs — Under the Hood

> Zamonaviy CI/CD pipeline'lar, GitHub Actions, GitLab CI, Zero-Downtime Deployment strategiyalari va Observability asoslarini Senior darajada o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Oldindan kerak: Git branch/PR va kichik app. Pipeline’ni lint → test → build’dan boshlang, keyin deploy/secrets/rollback’ni qo‘shing.

## Mundarija

### QISM 1: CI (CONTINUOUS INTEGRATION) ASOSLARI VA PIPELINE DIZAYNI
- [Bo'lim 1: CI/CD Falsafasi, Git Workflow (Trunk-Based vs GitFlow) va Pipeline Arxitekturasi](01-ci-fundamentals.md)
- [Bo'lim 2: GitHub Actions — Runners, Workflows, Matrix, Caching va Artifacts](02-github-actions.md)
- [Bo'lim 3: GitLab CI/CD — Stages, Runners, DAG (`needs`) va Environments](03-gitlab-ci.md)
- [Bo'lim 4: Code Quality Gates — Linting, SAST, Dependency Audit va Test Parallelization](04-quality-gates.md)

### QISM 2: CD (CONTINUOUS DELIVERY / DEPLOYMENT) VA RELEASE STRATEGIYALARI
- [Bo'lim 5: Container Registry, Image Tagging (SemVer/SHA) va Artifact Signing](05-artifacts-registry.md)
- [Bo'lim 6: Deployment Strategiyalari — Rolling, Blue-Green, Canary va Feature Flags](06-deployment-strategies.md)
- [Bo'lim 7: Database Migrations CI/CD'da — Expand/Contract va Rollback Muammolari](07-db-migrations-cicd.md)

### QISM 3: SECURITY, SECRETS VA OBSERVABILITY
- [Bo'lim 8: Secrets Management — Vault, OIDC (Keyless Auth) va Environment Isolation](08-secrets-security.md)
- [Bo'lim 9: Monitoring & Observability — Prometheus, Grafana, Loki va Alerting](09-observability.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
