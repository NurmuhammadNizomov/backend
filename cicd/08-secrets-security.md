# Bo'lim 8: Secrets Management — Vault, OIDC (Keyless Auth) va Environment Isolation

[← Oldingi bo'lim: DB Migrations CI/CD'da](07-db-migrations-cicd.md) | [Keyingi bo'lim: Monitoring & Observability →](09-observability.md)

CI/CD pipeline'larda eng katta xavfsizlik teshigi bu uzoq muddatli statik kalitlardir (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `KUBECONFIG`). Agar bu kalitlar GitHub/GitLab da saqlansa va biror third-party action orqali sizib chiqsa, hujumchi butun production infrastrukturaga kirish huquqini oladi.

---

## 1. Static API Keys O'rniga OIDC (Keyless Auth)

**OpenID Connect (OIDC)** yordamida GitHub Actions (yoki GitLab CI) AWS, GCP yoki Azure ga hech qanday parolsiz, qisqa muddatli (masalan 15 daqiqalik) token bilan kiradi.

Qanday ishlaydi:
1. GitHub Actions jobi boshlanganda GitHub OIDC provideri bu job uchun imzolangan JWT token beradi (ichida repo nomi, branch `main`, environment `production` yozilgan).
2. AWS IAM bu JWT ni tekshiradi: "Haqiqatan ham `my-org/orders-api` reposining `main` branchidan kelyaptimi? Unda senga 15 daqiqaga `deploy-role` beraman."
3. Job tugashi bilan token o'z kuchini yo'qotadi. Hech qanday statik secret saqlanmaydi va rotation qilish shart emas!

GitHub Actions OIDC namunasi (AWS ECR va EKS ga kirish):

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    permissions:
      id-token: write # OIDC JWT olish uchun shart
      contents: read
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-prod-deploy
          aws-region: eu-central-1

      - name: Update kubeconfig & Deploy
        run: |
          aws eks update-kubeconfig --name prod-cluster --region eu-central-1
          helm upgrade --install orders-api ./chart -n prod --atomic
```

---

## 2. HashiCorp Vault / AWS Secrets Manager va Runtime Secrets

CI/CD secretlari (deploy qilish huquqi) bilan ilova runtime secretlari (`DATABASE_URL`, `STRIPE_KEY`) alohida boshqarilishi kerak.

Yomon amaliyot: Barcha app secretlarini GitHub Secrets ga yozib, deploy paytida `kubectl create secret` ga uzatish. Bu secretlar bir joyda yig'ilib qolishiga va audit yo'qligiga olib keladi.

**To'g'ri arxitektura:**
1. Barcha runtime secretlar **HashiCorp Vault** yoki **AWS Secrets Manager / GCP Secret Manager** da saqlanadi.
2. Kubernetes klasterida **External Secrets Operator (ESO)** ishlaydi.
3. ESO Vault/AWS dan secretlarni tortib, klaster ichida K8s `Secret` yaratadi va secret rotation bo'lganda avtomatik yangilab turadi.

---

## 3. Environment Isolation va Approval Gates

Staging va Production secretlari bir xil joyda turmasligi kerak.
- GitHub/GitLab **Environments** (`staging`, `production`) dan foydalaning.
- `production` environment uchun **Required Reviewers** (kamida 1 ta senior/lead tasdig'i) va **Deployment branches** (faqat `main` branchidan deploy qilish) qoidasini yoqing.
- `pull_request` (ayniqsa fork PR lar) hech qachon production secretlariga va OIDC role ga ruxsat olmasligi shart.

---

[← Oldingi bo'lim: DB Migrations CI/CD'da](07-db-migrations-cicd.md) | [Keyingi bo'lim: Monitoring & Observability →](09-observability.md)
