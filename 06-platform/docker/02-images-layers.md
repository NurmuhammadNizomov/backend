# Bo'lim 2: Images, Layers, Cache Invalidation va Dockerfile Optimizatsiya

[← Oldingi bo'lim: Konteynerlar Ichidan](01-internals.md) | [Keyingi bo'lim: Multi-Stage Builds →](03-multistage-builds.md)

Yomon yozilgan Dockerfile har bir kod o'zgarishida `npm install` ni qaytadan yurgizib, CI/CD da 3-5 daqiqa vaqt yo'qotadi. Yaxshi yozilgan Dockerfile esa faqat o'zgargan kod qatlamini qayta yig'adi va build 5-10 soniyada tugaydi. Buning siri Docker build cache qoidalarini tushunishda.

---

## 1. Layer Caching va Cache Invalidation Qoidasi

Dockerfile dagi har bir `FROM`, `RUN`, `COPY`, `ADD` buyrug'i yangi image layer yaratadi. Docker build paytida har bir qadamni oldingi build bilan solishtiradi:
- `RUN` buyrug'ida: buyruq matni (string) o'zgarmagan bo'lsa, cache ishlaydi.
- `COPY` / `ADD` buyrug'ida: nusxalanayotgan fayllarning mazmuni (checksum) va metadata'si o'zgarmagan bo'lsa, cache ishlaydi.

**Eng muhim qoida:** Biror qatlamda cache buzilsa (cache invalidation), undan **keyingi barcha qatlamlar** ham cache'dan mahrum bo'ladi va qaytadan bajariladi.

### Noto'g'ri tartib (Antipattern)

```dockerfile
FROM node:20-slim
WORKDIR /app

# Barcha fayllarni birdan nusxalash
COPY . .

# Har gal README.md yoki src/index.ts o'zgarganda npm ci qaytadan ishlaydi!
RUN npm ci

CMD ["node", "dist/main.js"]
```

Bu yerda `src/app.ts` dagi bitta vergul o'zgarsa ham `COPY . .` checksum'i o'zgaradi va Docker `RUN npm ci` ni qaytadan bajaradi.

### To'g'ri tartib

Kam o'zgaradigan qismlarni yuqoriga, tez-tez o'zgaradigan qismlarni pastga qo'ying:

```dockerfile
FROM node:20-slim
WORKDIR /app

# 1. Avval faqat dependency manifestlarini nusxalash
COPY package.json package-lock.json ./

# 2. Paketlarni o'rnatish (package-lock.json o'zgarmasa, bu qatlam cache'dan olinadi)
RUN npm ci

# 3. Endi asosiy kodni nusxalash
COPY . .

RUN npm run build
CMD ["node", "dist/main.js"]
```

Endi `src/` ichidagi kod o'zgarganda `package.json` va `package-lock.json` o'zgarmagani uchun `RUN npm ci` cache'dan olinadi.

---

## 2. `.dockerignore` Fayli

`COPY . .` bajarilishidan oldin Docker CLI butun build context'ni (odatda `.` katalogini) Docker daemon'ga yuboradi. Agar loyihada `.dockerignore` bo'lmasa:
1. Lokal kompyuterdagi `node_modules` (ko'pincha 300-800 MB) daemon'ga yuboriladi va build sekinlashadi.
2. `.git` tarixi, `.env` maxfiy kalitlari va test loglari image ichiga tushib qolishi mumkin.

Har bir loyihada `.dockerignore` bo'lishi shart:

```gitignore
node_modules
dist
build
.git
.gitignore
.env
.env.*
*.log
coverage
.DS_Store
Dockerfile*
docker-compose*
README.md
```

---

## 3. BuildKit va `--mount=type=cache`

Zamonaviy Docker (23.0+) standart holatda **BuildKit** dan foydalanadi. BuildKit parallel stage build qilish, unused stage'larni tashlab yuborish va cache mount berish imkonini beradi.

Agar `package-lock.json` ga bitta yangi paket qo'shsangiz, `RUN npm ci` cache'i buziladi va npm barcha 500 ta paketni internetdan qaytadan yuklaydi. BuildKit `--mount=type=cache` yordamida paket menejeri cache'ini hostda saqlab qolish mumkin:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-slim
WORKDIR /app

COPY package.json package-lock.json ./

# /root/.npm katalogi image qatlamiga kirmaydi, lekin buildlar orasida saqlanadi
RUN --mount=type=cache,target=/root/.npm \
    npm ci
```

Xuddi shu usul boshqa tillar uchun ham ishlaydi:
- **pnpm:** `--mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile`
- **Go:** `--mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build go build ...`
- **Python (pip):** `--mount=type=cache,target=/root/.cache/pip pip install -r requirements.txt`
- **apt:** `--mount=type=cache,target=/var/cache/apt,sharing=locked apt-get update && apt-get install -y ...`

Diqqat: `apt-get` bilan bir nechta qatorda `apt-get update` va `apt-get install` yozish xato. Agar alohida `RUN apt-get update` yozsangiz, u cache'da qolib ketadi va keyinchalik yangi paket qo'shganingizda eski paket indeksi tufayli `404 Not Found` chiqadi. Har doim bitta `RUN` da yozing:

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*
```

---

## 4. `RUN`, `CMD` va `ENTRYPOINT` (Exec form vs Shell form)

Bu uchta buyruqning farqi va yozilish shakli production barqarorligiga bevosita ta'sir qiladi.

- **`RUN`**: Image yig'ilayotgan (build time) paytda bajariladi va natijasi yangi layer'ga saqlanadi.
- **`CMD`**: Konteyner ishga tushganda (runtime) bajariladigan standart buyruq. `docker run image <boshqa-buyruq>` desangiz, `CMD` almashtiriladi.
- **`ENTRYPOINT`**: Konteynerning asosiy bajariluvchi dasturi. `docker run` oxirida berilgan argumentlar `ENTRYPOINT` ga parametr sifatida uzatiladi.

### Exec form vs Shell form

Har bir buyruq ikki xil yozilishi mumkin:

**Shell form (tavsiya etilmaydi):**
```dockerfile
CMD node dist/main.js
```
Docker buni `/bin/sh -c "node dist/main.js"` shaklida ishga tushiradi. Natijada `PID 1` bu `sh` bo'ladi, `node` emas. Kubernetes yoki Docker konteynerni to'xtatish uchun `SIGTERM` yuborganda `sh` uni `node` ga uzatmaydi va dastur graceful shutdown qila olmaydi (10-30 soniyadan keyin `SIGKILL` bilan o'ldiriladi).

**Exec form (to'g'ri usul):**
```dockerfile
CMD ["node", "dist/main.js"]
```
JSON massiv ko'rinishida yoziladi. Shell ishga tushmaydi, `node` to'g'ridan-to'g'ri `PID 1` bo'ladi va `SIGTERM` signallarini qabul qiladi.

### `ENTRYPOINT` va `CMD` ni birgalikda ishlatish

```dockerfile
ENTRYPOINT ["node"]
CMD ["dist/main.js"]
```
- `docker run my-app` -> `node dist/main.js` ishlaydi.
- `docker run my-app dist/worker.js` -> `node dist/worker.js` ishlaydi (`CMD` o'zgardi, `ENTRYPOINT` qoldi).

Eslatma: Exec form da environment variable lar (`$PORT`) avtomatik ochilmaydi, chunki shell yo'q. Agar `$PORT` kerak bo'lsa, dastur ichida `process.env.PORT` o'qing yoki wrapper script ishlating.

---

[← Oldingi bo'lim: Konteynerlar Ichidan](01-internals.md) | [Keyingi bo'lim: Multi-Stage Builds →](03-multistage-builds.md)
