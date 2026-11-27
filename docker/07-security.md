# Bo'lim 7: Container Security — Non-Root, Capabilities, Rootless va Scanning

[← Oldingi bo'lim: Docker Compose](06-compose.md) | [Keyingi bo'lim: Runtime Production →](08-runtime-production.md)

Standart Docker konteyneri ichida jarayon `root` (UID 0) sifatida ishga tushadi. Agar ilovada RCE (Remote Code Execution) zaifligi bo'lsa va konteynerda runtime/kernel bug topilsa, hujumchi host tizimga ham `root` sifatida chiqib ketishi mumkin. Shu sababli production konteynerlarni "least privilege" (minimal huquq) tamoyili bilan mustahkamlash shart.

---

## 1. Non-Root User (`USER`)

Hech qachon ilovani konteyner ichida `root` bilan ishga tushirmang. Rasmiy `node` image larida tayyor `node` foydalanuvchisi (UID 1000) mavjud, yoki o'zingiz tizim foydalanuvchisi yarating:

```dockerfile
FROM node:20-slim AS runner
WORKDIR /app

RUN groupadd -r appgroup && useradd -r -g appgroup -u 1001 appuser

COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules

USER appuser
CMD ["node", "dist/main.js"]
```

Tekshirish:
```bash
docker run --rm my-api id
# uid=1001(appuser) gid=1001(appgroup) groups=1001(appgroup)
```

Eslatma: Non-root user 1024 dan kichik portlarni (80, 443) binda qila olmaydi (agar `CAP_NET_BIND_SERVICE` berilmagan bo'lsa). Konteyner ichida har doim 3000, 8080 kabi port ishlating, tashqi 80/443 ni esa Ingress yoki Nginx ga qo'ying.

---

## 2. Read-Only Root Filesystem (`--read-only`)

Agar hujumchi dasturga kirib olsa, birinchi qiladigan ishi zararli skript yuklash yoki fayllarni o'zgartirish bo'ladi. `--read-only` flagi konteynerning butun ildiz fayl tizimini read-only qiladi.

Agar ilovaga `/tmp` ga vaqtinchalik fayl yozish kerak bo'lsa, faqat o'sha katalogga `tmpfs` biriktiriladi:

```bash
docker run -d \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  my-api
```
`noexec` va `nosuid` flaglari `/tmp` ga tushgan binary'ni ishga tushirishga yo'l qo'ymaydi.

---

## 3. Linux Capabilities (`--cap-drop=ALL`) va `no-new-privileges`

Linux `root` huquqini bitta monolit emas, o'nlab alohida **Capabilities** ga bo'lgan (`CAP_NET_RAW`, `CAP_SYS_ADMIN`, `CAP_CHOWN`, `CAP_KILL` va hokazo). Docker standart holatda konteynerga ~14 ta capability beradi. Masalan `CAP_NET_RAW` konteyner ichidan raw socket ochib tarmoqni sniff qilish imkonini beradi.

Production konteynerlarning 99% ga **hech qanday** Linux capability kerak emas:

```bash
docker run -d \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  my-api
```

- `--cap-drop=ALL`: Barcha kernel capability'larni olib tashlaydi.
- `--security-opt=no-new-privileges:true`: Jarayon va uning child processlari `setuid`/`setgid` binary'lar orqali o'z huquqini oshira olmaydi.

Hech qachon production'da `--privileged` flagini ishlatmang! `--privileged` konteynerga hostning barcha qurilmalari (`/dev`) va barcha kernel capability'larini ochib beradi, izolyatsiya amalda yo'qoladi.

---

## 4. Secret'larni Image Ichiga Qo'shmaslik (`--mount=type=secret`)

Private npm registry (yoki private Go/Git repo) dan paket o'rnatish uchun token kerak bo'lganda, ko'pchilik xato qilib `ARG NPM_TOKEN` yoki `COPY .npmrc` yozadi:

```dockerfile
# XATO! Token image layer tarixida (docker history) saqlanib qoladi!
ARG NPM_TOKEN
RUN echo "//registry.npmjs.org/:_authToken=${NPM_TOKEN}" > .npmrc && \
    npm ci && \
    rm -f .npmrc
```
`rm -f .npmrc` qilsangiz ham, oldingi layer'da yoki `docker history` da `ARG` qiymati ochiq ko'rinib turadi.

**To'g'ri usul (BuildKit secret mount):**
```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-slim
WORKDIR /app
COPY package*.json ./

RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci
```
Build qilish:
```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t my-api .
```
Bu usulda `.npmrc` faqat o'sha `RUN` qadami davomida RAM (tmpfs) ga mount qilinadi, tugashi bilan o'chadi va **hech qanday image layer ga kirmaydi**.

---

## 5. Image Vulnerability Scanning (`trivy`, `docker scout`)

Base image va `node_modules` dagi ma'lum CVE zaifliklarini CI/CD da tekshirib borish kerak. Buning uchun eng mashhur ochiq kodli vosita **Trivy**:

```bash
# Faqat CRITICAL va HIGH zaifliklarni tekshirish, topilsa exit code 1 qaytarish
trivy image --severity HIGH,CRITICAL --exit-code 1 my-api:1.0.0

# Yoki Docker Scout
docker scout cves my-api:1.0.0
```

Shuningdek, Rootless Docker (`dockerd-rootless.sh`) yoki Podman ishlatish Docker daemon'ning o'zini ham `root` huquqisiz yurgizish imkonini beradi.

---

[← Oldingi bo'lim: Docker Compose](06-compose.md) | [Keyingi bo'lim: Runtime Production →](08-runtime-production.md)
