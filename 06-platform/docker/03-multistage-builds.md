# Bo'lim 3: Multi-Stage Builds, Alpine vs Distroless va Image Hajmi

[← Oldingi bo'lim: Images, Layers va Cache](02-images-layers.md) | [Keyingi bo'lim: Docker Networking →](04-networking.md)

Production'ga TypeScript kompilyatori (`tsc`), `devDependencies`, test frameworklar (Jest, Vitest), `git` va `gcc` ni jo'natishning keragi yo'q. Ortiqcha paketlar image hajmini 1 GB dan oshirib yuboradi (CI/CD da pull/push sekinlashadi) va hujum yuzasini (attack surface) kengaytiradi. Multi-stage build shu muammoni hal qiladi.

---

## 1. Builder Stage vs Runner Stage

Multi-stage Dockerfile'da bir nechta `FROM` bo'ladi. Birinchi bosqichda (`builder`) kod kompilyatsiya qilinadi, ikkinchi bosqichda (`runner`) esa faqat tayyor `dist/` va production paketlar ko'chiriladi.

To'liq production-ready Node.js (TypeScript) Dockerfile namunasi:

```dockerfile
# syntax=docker/dockerfile:1

# ==========================================
# STAGE 1: Dependencies & Build
# ==========================================
FROM node:20-slim AS builder
WORKDIR /app

# Faqat lockfile va manifestlar
COPY package.json package-lock.json ./

# Barcha (dev + prod) paketlarni o'rnatish
RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY tsconfig.json ./
COPY src ./src

# TypeScript -> JavaScript kompilyatsiyasi
RUN npm run build

# Production'ga keraksiz devDependencies ni olib tashlash
RUN npm prune --omit=dev

# ==========================================
# STAGE 2: Production Runner
# ==========================================
FROM node:20-slim AS runner
WORKDIR /app

ENV NODE_ENV=production

# Security: non-root user
RUN addgroup --system --gid 1001 nodejs && \
    adduser --system --uid 1001 nestjs

# Faqat tayyor dist va production node_modules ni ko'chirish
COPY --from=builder --chown=nestjs:nodejs /app/package.json ./
COPY --from=builder --chown=nestjs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nestjs:nodejs /app/dist ./dist

USER nestjs

EXPOSE 3000
CMD ["node", "dist/main.js"]
```

Natija:
- `node:20` (to'liq Debian) bitta bosqichli build: ~1.1 GB
- `node:20-slim` multi-stage build: ~220 MB
- `distroless` multi-stage build: ~140 MB

Go kabi statik binary chiqaradigan tillarda bu farq yanada katta: `golang:1.22` (850 MB) da build qilib, `scratch` yoki `gcr.io/distroless/static-debian12` ga ko'chirganda yakuniy image **15-20 MB** chiqadi.

---

## 2. `alpine` vs `slim` vs `distroless`

Base image tanlashda faqat megabaytga qarash xato. C kutubxonasi (`libc`) va debug imkoniyatlari muhim.

| Xususiyat | `node:20-alpine` | `node:20-slim` | `gcr.io/distroless/nodejs20-debian12` |
| :--- | :--- | :--- | :--- |
| **Asos** | Alpine Linux | Debian (minimal) | Debian (package manager va shell siz) |
| **C Library** | `musl libc` | `glibc` | `glibc` |
| **Image hajmi** | ~135 MB | ~200 MB | ~140 MB |
| **Shell (`sh`/`bash`)** | Bor (`ash`) | Bor (`bash`/`sh`) | **Yo'q** |
| **Package manager** | `apk` | `apt` | **Yo'q** |
| **Native addon (C++)** | Muammoli | Muammosiz | Muammosiz |

### `alpine` (`musl libc`) muammolari nimada?

1. **Native modullar va binary'lar:** Ko'pchilik prebuilt C++ binary'lar (`sharp`, `bcrypt`, `canvas`, `prisma` engine, `grpc`) `glibc` uchun kompilyatsiya qilinadi. Alpine'da `musl` bo'lgani uchun `npm ci` paytida ularni noldan kompilyatsiya qilishga to'g'ri keladi (`python3`, `make`, `g++` o'rnatish kerak bo'ladi, bu esa image'ni yana kattalashtiradi).
2. **DNS resolution farqlari:** `musl` da DNS resolver (ayniqsa Kubernetes `ndots:5` sharoitida) `glibc` dan boshqacha ishlaydi, `AAAA` va `A` so'rovlarida kutilmagan timeout yoki `EAI_AGAIN` xatolari uchrab turadi.
3. **Memory allocator:** `musl` ning `malloc` implementatsiyasi ko'p oqimli (multi-threaded) yuklamalarda `glibc` ga qaraganda sekinroq ishlashi mumkin (masalan, Node.js worker threads yoki Rust/Python ilovalarida).

### Qaysi birini tanlash kerak?

- **`node:20-slim`:** Backend jamoalar uchun eng xavfsiz va muvozanatli tanlov. `glibc` bilan moslik 100%, image kichik, kerak bo'lsa debug uchun shell bor.
- **`distroless`:** Eng yuqori xavfsizlik talab qilinadigan production uchun. Ichida `sh`, `bash`, `curl`, `apt` yo'q. Agar hujumchi RCE (Remote Code Execution) topsa ham, reverse shell ocholmaydi. Debug qilish uchun esa Kubernetes'da `kubectl debug` (ephemeral containers) ishlatiladi.
- **`alpine`:** Faqat oddiy statik binary'lar (Go) yoki native bog'liqligi yo'q yengil utilitalar uchun ma'qul.

---

## 3. Build Cache va Multi-Stage

Agar Dockerfile'da test va lint bosqichlari ham bo'lsa, `--target` flagi bilan kerakli bosqichgacha build qilish mumkin:

```dockerfile
FROM node:20-slim AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS test
COPY . .
RUN npm test

FROM base AS builder
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:20-slim AS runner
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/main.js"]
```

CI da faqat testni tekshirish:
```bash
docker build --target test -t my-app:test .
```
Production build:
```bash
docker build --target runner -t my-app:prod .
```

BuildKit aqlli: agar `--target runner` desangiz va `runner` stage `test` ga bog'liq bo'lmasa, `test` bosqichini umuman bajarmaydi.

---

[← Oldingi bo'lim: Images, Layers va Cache](02-images-layers.md) | [Keyingi bo'lim: Docker Networking →](04-networking.md)
