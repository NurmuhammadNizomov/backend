# Bo'lim 1: CI/CD Falsafasi, Git Workflow va Pipeline Arxitekturasi

[← Mundarija](00-index.md) | [Keyingi bo'lim: GitHub Actions →](02-github-actions.md)

CI/CD (Continuous Integration / Continuous Delivery & Deployment) kodni yozishdan production'ga chiqarishgacha bo'lgan jarayonni avtomatlashtirish, inson xatolarini (qo'lda `ssh` qilib `git pull` qilishni) yo'qotish va xatolarni iloji boricha erta ushlash tizimi.

---

## 1. CI vs Continuous Delivery vs Continuous Deployment

Bu uchta atama ko'p adashtiriladi, lekin farqi aniq:

1. **Continuous Integration (CI):** Dasturchilar kodni tez-tez asosiy branch'ga (`main`) qo'shadi. Har bir PR/push da avtomatik build, lint, unit/integration testlar va security scan ishga tushadi. Maqsad: integratsiya ziddiyatlarini erta topish.
2. **Continuous Delivery (CD):** CI dan o'tgan kod avtomatik ravishda **deploy qilishga tayyor artifact** (masalan imzolangan Docker image) holiga keltiriladi va staging'ga chiqariladi. Production'ga chiqarish esa bitta tugma (manual approval) bilan amalga oshiriladi.
3. **Continuous Deployment:** Inson tasdig'isiz ham, barcha avtomatik test va quality gate'lardan o'tgan har bir commit to'g'ridan-to'g'ri production'ga chiqadi (kuchli test coverage, canary deploy va avtomatik rollback tizimi talab qilinadi).

---

## 2. Trunk-Based Development vs GitFlow

Backend jamoalarida Git branching strategiyasi CI/CD tezligini belgilaydi.

| Jihat | GitFlow | Trunk-Based Development (TBD) |
| :--- | :--- | :--- |
| **Branchlar** | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Asosiy `main` (trunk) + juda qisqa umrli `feat/*` branchlar (1-2 kun) |
| **Merge tezligi** | Haftalab alohida branchda qolib ketadi -> og'ir merge conflict | Kuniga bir necha marta `main` ga kichik PR lar |
| **CI/CD mosligi** | Og'ir, sekin, environmentlar ko'payib ketadi | Yuqori tezlik, DORA metriclar yaxshilanadi |
| **Tugallanmagan feature** | Alohida branchda saqlanadi | `main` ga qo'shiladi, lekin **Feature Flag** ortida yopiq turadi |
| **Qachon ishlatiladi** | Versiyali desktop/mobile ilovalar, qat'iy release sikllari | Zamonaviy SaaS, mikroservislar, backend API lar |

---

## 3. Fast Feedback Loop: Fail-Fast Tamoyili

Dasturchi PR ochganidan keyin CI 25 daqiqa ishlasa, u boshqa vazifaga o'tib ketadi va CI xatosini ko'rganda kontekstni yo'qotadi. Yaxshi pipeline **eng tez va arzon tekshiruvlarni birinchi** qo'yadi (**Fail-Fast**):

```text
[Lint & Typecheck: 30s] ──┐
                          ├──> [Integration Tests (DB): 3m] ──> [Docker Build & Trivy: 2m] ──> [Deploy]
[Unit Tests: 45s] ────────┘
```

Agar kodda oddiy TypeScript yoki ESLint xatosi bo'lsa, 5 daqiqalik Docker build va PostgreSQL ko'taradigan integration testlarni boshlab o'tirish shart emas; pipeline 30 soniyada to'xtashi kerak.

Yaxshi CI/CD pipeline qoidalari:
- PR tekshiruvi ideal holatda **5-10 daqiqadan** oshmasligi kerak.
- Mustaqil joblar (lint, unit test, SAST) ketma-ket emas, **parallel** ishlashi kerak.
- Bir xil `package-lock.json` va Docker qatlamlari **cache** qilinishi shart.

---

[← Mundarija](00-index.md) | [Keyingi bo'lim: GitHub Actions →](02-github-actions.md)
