# Bo'lim 7: Database Migrations CI/CD'da — Expand/Contract va Rollback Muammolari

[← Oldingi bo'lim: Deployment Strategiyalari](06-deployment-strategies.md) | [Keyingi bo'lim: Secrets Management →](08-secrets-security.md)

Zero-downtime deployment paytida eng ko'p outage (uzilish) keltirib chiqaradigan joy bu kod emas, **ma'lumotlar bazasi migratsiyasi**. Sababi Rolling Update paytida bir necha soniya yoki daqiqa davomida **eski kod (v1) va yangi kod (v2) bitta bazaga parallel yozib turadi**.

---

## 1. Migratsiyani App Startup'da Emas, Alohida Job'da Ishga Tushirish

Ko'pchilik `Dockerfile` da `CMD ["sh", "-c", "npx prisma migrate deploy && node dist/main.js"]` yozadi. Bu production'da ikkita muammo tug'diradi:
1. **Race condition:** Kubernetes bir vaqtda 5 ta Podni ko'targanda, 5 ta Pod bir vaqtda migratsiya yurgizishga urinib, DB lock yoki xato beradi.
2. **Rollback va startup kechikishi:** Katta jadvalga indeks qo'shish 2 daqiqa olsa, `startupProbe` / `livenessProbe` Podni o'ldirib yuboradi.

**To'g'ri usul:** Migratsiya ilovadan ajratilgan alohida bosqichda (CI/CD pre-deploy job yoki Kubernetes `Job` / Helm `pre-upgrade` hook) faqat **1 nusxada** bajariladi:

```yaml
# GitHub Actions da deploy dan oldingi bosqich
jobs:
  migrate:
    needs: docker-build
    runs-on: ubuntu-latest
    steps:
      - name: Run DB Migrations
        run: |
          kubectl apply -f k8s/migrate-job.yaml
          kubectl wait --for=condition=complete job/db-migrate --timeout=120s
  deploy:
    needs: migrate
    runs-on: ubuntu-latest
    steps:
      - name: Deploy new app version
        run: kubectl set image deployment/api api=ghcr.io/org/api:sha-${{ github.sha }}
```

---

## 2. Backward-Compatible Migratsiyalar: Expand / Contract Pattern

Agar siz `users` jadvalidagi `full_name` ustunini `name` ga o'zgartirsangiz (`ALTER TABLE users RENAME COLUMN full_name TO name`), migratsiya tugashi bilan hali ishlab turgan eski `v1` Podlar `SELECT full_name` qilib **500 xato** bera boshlaydi!

Yechim: **Expand / Contract** (yoki Parallel Change) strategiyasi, 3 ta alohida deploy bilan:

1. **Expand (Kengaytirish):** Yangi `name` ustunini qo'shing (nullable). Eski `full_name` ga tegmang. Trigger yoki kod orqali ikkala ustunga ham yozing (dual-write), eski qatorlarni backfill qiling.
2. **Migrate (Kod almashinuvi):** Yangi kod (`v2`) faqat `name` ni o'qiydi va yozadi. Eski `v1` Podlar o'chib bo'lguncha kuting.
3. **Contract (Qisqartirish):** Endi `v1` yo'qligiga ishonch hosil qilgach, keyingi PR/migratsiyada `full_name` ustunini `DROP COLUMN` qiling.

### Boshqa xavfli operatsiyalar:
- **`NOT NULL` ustun qo'shish:** Default qiymatsiz yoki katta jadvalni lock qilmasdan qo'shish (avval nullable qo'shing, backfill qiling, keyin `NOT VALID` constraint qo'yib `VALIDATE CONSTRAINT` bering).
- **`CREATE INDEX`:** PostgreSQL da oddiy `CREATE INDEX` jadvalga yozishni (`INSERT`/`UPDATE`/`DELETE`) bloklaydi! Har doim **`CREATE INDEX CONCURRENTLY`** ishlating (u jadvalni lock qilmaydi, lekin transaction blokidan tashqarida bajarilishi kerak).

---

## 3. Rollback Muammosi

Kodga rollback qilish oson (`kubectl rollout undo`), lekin **DB migratsiyasini rollback (`down` script) qilish xavfli**:
- Agar `v2` yangi ustunga ma'lumot yozgan bo'lsa, `DROP COLUMN` qilsangiz ma'lumot yo'qoladi.
- Shu sababli production'da "down migration" o'rniga **forward-only** va **backward-compatible** migratsiyalar yoziladi. Shunda `v2` dan `v1` ga kod rollback qilinganda ham, baza `v1` bilan ishlashda davom etaveradi.

---

[← Oldingi bo'lim: Deployment Strategiyalari](06-deployment-strategies.md) | [Keyingi bo'lim: Secrets Management →](08-secrets-security.md)
