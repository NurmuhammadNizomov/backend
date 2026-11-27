# Bo'lim 2: GitHub Actions — Runners, Workflows, Matrix, Caching va Artifacts

[← Oldingi bo'lim: CI/CD Falsafasi](01-ci-fundamentals.md) | [Keyingi bo'lim: GitLab CI/CD →](03-gitlab-ci.md)

GitHub Actions YAML fayllari `.github/workflows/*.yml` katalogida yashaydi. Uni samarali ishlatish uchun ichki ierarxiya, caching va concurrency boshqaruvini bilish kerak.

---

## 1. Ierarxiya: Event -> Workflow -> Job -> Step -> Action

- **Event (`on:`):** Pipeline'ni boshlovchi hodisa (`push`, `pull_request`, `workflow_dispatch`, `schedule`).
- **Workflow:** Bitta `.yml` fayli.
- **Job:** Alohida virtual mashina (runner, masalan `ubuntu-latest`) da ishlaydigan vazifalar guruhi. Joblar standart holatda **parallel** ishlaydi (`needs:` yozilmasa).
- **Step:** Bitta job ichidagi ketma-ket qadamlar (shell buyrug'i `run:` yoki tayyor `uses:` action).

---

## 2. Concurrency, Matrix, Caching va Docker `gha` Cache

Quyidagi real `.github/workflows/ci.yml` da production uchun zarur barcha optimizatsiyalar jamlangan:

```yaml
name: Backend CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

# Eski tugallanmagan run'larni bekor qilish (PR ga ketma-ket push qilinganda resurs tejaydi)
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        node-version: [20, 22]
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: "npm" # package-lock.json hash bo'yicha ~/.npm ni avtomatik cache qiladi

      - name: Install dependencies
        run: npm ci

      - name: Lint & Typecheck
        if: matrix.node-version == 20
        run: npm run lint && npm run typecheck

      - name: Run Unit Tests
        run: npm test -- --coverage

      - name: Upload coverage artifact
        if: matrix.node-version == 20
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 7

  docker-build:
    needs: lint-and-test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push with GHA layer cache
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:sha-${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### Muhim detallar:
1. **`concurrency`:** PR ga 1 daqiqada 3 ta commit push qilsangiz, oldingi 2 ta run darhol `cancelled` bo'ladi va runner vaqti tejaladi. (Diqqat: `main` dagi **deploy** workflow'da `cancel-in-progress: false` qo'ying, aks holda yarim qolgan deploy uzilib qolishi mumkin!)
2. **`cache-from: type=gha` va `cache-to: type=gha,mode=max`:** GitHub Actions runnerlari har safar toza VM bo'lgani uchun oddiy Docker build cache saqlanmaydi. `type=gha` BuildKit qatlamlarini GitHub Actions Cache API ga saqlab, keyingi buildni 5 barobar tezlashtiradi.
3. **Action pinning:** Xavfsizlik uchun muhim workflowlarda `@v4` o'rniga to'liq commit SHA (`actions/checkout@b4ffde65...`) ishlatish supply-chain hujumlaridan himoya qiladi.

---

## 3. Reusable Workflows (`workflow_call`) va Composite Actions

Agar kompaniyada 15 ta mikroservis bo'lsa, hammasiga bir xil CI YAML ni nusxalash xato. Buning ikki yechimi bor:

1. **Reusable Workflow (`workflow_call`):** Butun bir joblar zanjirini (masalan: build + trivy + helm deploy) markaziy `.github` reposida yozib, boshqa repolardan chaqirish:

```yaml
# Markaziy repo: .github/workflows/reusable-node-ci.yml
on:
  workflow_call:
    inputs:
      node-version:
        type: string
        default: "20"

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
      - run: npm ci && npm test
```

Boshqa mikroservisdan chaqirish:
```yaml
jobs:
  ci:
    uses: my-org/.github/.github/workflows/reusable-node-ci.yml@main
    with:
      node-version: "20"
```

2. **Composite Action:** Bitta job ichidagi takrorlanuvchi 4-5 ta `step` ni (masalan AWS login + Helm setup) bitta `action.yml` ga birlashtirish uchun ishlatiladi.

---

[← Oldingi bo'lim: CI/CD Falsafasi](01-ci-fundamentals.md) | [Keyingi bo'lim: GitLab CI/CD →](03-gitlab-ci.md)
