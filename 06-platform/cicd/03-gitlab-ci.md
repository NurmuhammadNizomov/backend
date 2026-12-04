# Bo'lim 3: GitLab CI/CD — Stages, Runners, DAG (`needs`) va Environments

[← Oldingi bo'lim: GitHub Actions](02-github-actions.md) | [Keyingi bo'lim: Quality Gates →](04-quality-gates.md)

GitLab CI/CD bitta `.gitlab-ci.yml` faylida boshqariladi. Ko'pgina enterprise va self-hosted kompaniyalarda GitLab CI asosiy standart hisoblanadi.

---

## 1. `stages`, `rules`, `needs` (DAG), `artifacts` vs `cache`

Standart holatda GitLab `stages` bo'yicha ketma-ket ishlaydi: oldingi stage dagi **barcha** joblar tugamaguncha keyingi stage boshlanmaydi. Lekin **`needs`** kalit so'zi orqali Directed Acyclic Graph (DAG) qurib, bog'liq bo'lmagan joblarni kutmasdan oldinga o'tish mumkin.

`artifacts` vs `cache` farqi:
- **`cache`:** Keyingi pipeline runlar orasida tezlikni oshirish uchun (`node_modules`, `.npm`). Kafolatlanmagan (o'chib ketishi mumkin).
- **`artifacts`:** Bitta pipeline ichidagi bir jobning natijasini (`dist/`, `coverage/`) keyingi jobga uzatish yoki yuklab olish uchun.

To'liq `.gitlab-ci.yml` namunasi:

```yaml
stages:
  - prepare
  - test
  - build
  - deploy

variables:
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

# Global cache (branch bo'yicha)
cache:
  key:
    files:
      - package-lock.json
  paths:
    - node_modules/

install_deps:
  stage: prepare
  image: node:20-slim
  script:
    - npm ci --prefer-offline
  artifacts:
    paths:
      - node_modules/
    expire_in: 1 hour

lint:
  stage: test
  image: node:20-slim
  needs: ["install_deps"]
  script:
    - npm run lint

unit_test:
  stage: test
  image: node:20-slim
  needs: ["install_deps"]
  script:
    - npm test
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'

build_image:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.21.0-debug
    entrypoint: [""]
  # `lint` tugamasidan ham `unit_test` o'tsa boshlash yoki ikkalasini kutish
  needs: ["lint", "unit_test"]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"$CI_REGISTRY\":{\"auth\":\"$(printf "%s:%s" "${CI_REGISTRY_USER}" "${CI_REGISTRY_PASSWORD}" | base64 | tr -d '\n')\"}}}" > /kaniko/.docker/config.json
    - /kaniko/executor
      --context "${CI_PROJECT_DIR}"
      --dockerfile "${CI_PROJECT_DIR}/Dockerfile"
      --destination "${IMAGE_TAG}"
      --cache=true

deploy_prod:
  stage: deploy
  image: bitnami/kubectl:1.29
  needs: ["build_image"]
  environment:
    name: production
    url: https://api.mysite.uz
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  script:
    - kubectl set image deployment/orders-api api=$IMAGE_TAG -n prod
    - kubectl rollout status deployment/orders-api -n prod --timeout=180s
```

Yuqorida Docker build uchun **Kaniko** ishlatildi. Sababi Kubernetes runnerlarda xavfsiz (`--privileged` siz) Docker image yig'ish uchun Docker daemon (DinD) o'rniga Kaniko yoki BuildKit rootless ishlatiladi.

---

## 2. GitLab Runner Turlari

GitLab Runner bu joblarni haqiqatda bajaradigan agent:

1. **Shell Executor:** To'g'ridan-to'g'ri serverning o'zida buyruqlarni bajaradi. Izolyatsiya yo'q, muhit ifloslanadi, production uchun tavsiya etilmaydi.
2. **Docker Executor:** Har bir job uchun alohida toza Docker konteyner ochadi va tugagach o'chiradi. Kichik va o'rta jamoalar uchun eng oson va qulay usul.
3. **Kubernetes Executor:** Har bir CI jobi uchun K8s klasterida alohida vaqtinchalik Pod yaratadi. Yuklama oshganda avtomatik scale bo'ladi va tugashi bilan Pod yo'q qilinadi. Katta jamoalar uchun asosiy tanlov.

---

[← Oldingi bo'lim: GitHub Actions](02-github-actions.md) | [Keyingi bo'lim: Quality Gates →](04-quality-gates.md)
