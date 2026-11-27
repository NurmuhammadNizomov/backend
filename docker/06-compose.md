# Bo'lim 6: Docker Compose — Local Dev, Healthchecks va Profiles

[← Oldingi bo'lim: Volumes va Storage](05-volumes-storage.md) | [Keyingi bo'lim: Container Security →](07-security.md)

Backend ilova odatda bitta konteynerdan iborat bo'lmaydi: API, PostgreSQL, Redis, Kafka yoki Worker yonma-yon ishlaydi. Docker Compose (`docker compose`, v2 plugin) bir nechta servislarni yagona deklarativ YAML faylida boshqarish imkonini beradi.

---

## 1. `depends_on` va `condition: service_healthy`

Ko'pchilik `depends_on: [postgres]` yozsam API bazadan keyin ishga tushadi deb o'ylaydi. Aslida oddiy `depends_on` faqat konteyner **start** bo'lishini kutadi, PostgreSQL ichida ulanishlarni qabul qilishga tayyor bo'lishini (ready) kutmaydi. Natijada API birinchi urinishda `ECONNREFUSED` bilan qulaydi.

Buni hal qilish uchun `healthcheck` va `condition: service_healthy` ishlatiladi:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app_db
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app_db"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
    networks:
      - backend

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks:
      - backend

  api:
    build:
      context: .
      target: runner
    ports:
      - "127.0.0.1:3000:3000"
    environment:
      DATABASE_URL: postgres://app:secret@postgres:5432/app_db
      REDIS_URL: redis://redis:6379
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - backend

volumes:
  pgdata:

networks:
  backend:
    driver: bridge
```

`start_period: 10s` muhim: agar DB birinchi marta bo'sh volume bilan ochilayotgan bo'lsa (initdb), dastlabki 10 soniyadagi muvaffaqiyatsiz healthchecklar `retries` hisobiga kirmaydi.

---

## 2. `profiles` Bilan Ixtiyoriy Servislar

Hamma dasturchi ham har safar PgAdmin, MailHog, Kafka UI yoki Prometheus/Grafana ni ishga tushirishi shart emas. `profiles` orqali bunday servislarni faqat kerak paytda yoqish mumkin:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    # Profile ko'rsatilmagan servislar doim ishga tushadi

  pgadmin:
    image: dpage/pgadmin4:8
    profiles: ["tools"]
    ports:
      - "5050:80"
    environment:
      PGADMIN_DEFAULT_EMAIL: dev@local.dev
      PGADMIN_DEFAULT_PASSWORD: admin

  prometheus:
    image: prom/prometheus:v2.51.0
    profiles: ["monitoring"]
    ports:
      - "9090:9090"
```

Ishga tushirish:
```bash
# Faqat asosiy servislar (postgres, redis, api)
docker compose up -d

# Asosiy servislar + pgadmin
docker compose --profile tools up -d

# Bir nechta profile
docker compose --profile tools --profile monitoring up -d
```

---

## 3. `develop.watch` (Zamonaviy Hot-Reload)

Oldin local dev da kod o'zgarishini ko'rish uchun butun loyihani bind mount qilib (`- ./:/app`), `node_modules` ni host bilan aralashtirib yuborardik. Docker Compose v2.22+ da `develop.watch` mexanizmi mavjud:

```yaml
services:
  api:
    build:
      context: .
      target: dev
    ports:
      - "3000:3000"
    develop:
      watch:
        # 1. src/ o'zgarsa faqat faylni sinxronlash (tez hot-reload)
        - action: sync
          path: ./src
          target: /app/src
        # 2. package.json o'zgarsa image'ni qayta yig'ish
        - action: rebuild
          path: package.json
        # 3. Config o'zgarsa konteynerni restart qilish
        - action: sync+restart
          path: ./config
          target: /app/config
```

Ishga tushirish:
```bash
docker compose watch
```
Bu usulda konteyner ichidagi `node_modules` host OS ga bog'liq bo'lmaydi (masalan macOS host va Linux konteyner orasida native binary ziddiyati chiqmaydi).

---

## 4. Compose da Loglar va Clean Up

```bash
# Barcha servislar logini real-time ko'rish
docker compose logs -f --tail=100 api postgres

# Konteynerlarni to'xtatish va tarmoqlarni o'chirish (volume qoladi)
docker compose down

# Volume va orphan konteynerlar bilan birga tozalash
docker compose down -v --remove-orphans
```

---

[← Oldingi bo'lim: Volumes va Storage](05-volumes-storage.md) | [Keyingi bo'lim: Container Security →](07-security.md)
