# CI/CD Interview Savollari: Registry, Deployment Strategies & DB Migrations (Bo'lim 5-7)

[← Oldingi: CI Fundamentals & Pipelines](01-ci-pipelines.md) | [Keyingi: Secrets, OIDC & Observability →](08-security-observability.md)

---

### 1. `[Junior+]` Nega production Kubernetes/Docker da `:latest` image tegini ishlatish taqiqlanadi?

**Javob:**
1. `:latest` mutable (o'zgaruvchan) teg: turli nodelarda bir vaqtda har xil kod versiyasi ishlab qolishi mumkin (autoscaling paytida yangi Pod boshqa image tortadi).
2. Rollback qilib bo'lmaydi, chunki eski versiya ustiga yozib yuboriladi.
Buning o'rniga immutable teglar: Git commit SHA (`sha-a1b2c3d`), SemVer (`v1.4.2`) yoki image digest (`@sha256:...`) ishlatiladi.

---

### 2. `[Middle]` "Build once, deploy everywhere" tamoyili nimani anglatadi?

**Javob:**
Staging va production uchun alohida Docker image build qilinmaydi. CI bitta immutable image yaratadi; u avval staging'da tekshiriladi, keyin xuddi o'sha image (hech qanday qayta build siz) production'ga chiqariladi. Muhitlar orasidagi farq faqat runtime'da `ConfigMap` va `Secret` orqali beriladi.

---

### 3. `[Middle]` Rolling Update, Blue-Green va Canary deployment strategiyalarining farqi va tanlash mezoni nima?

**Javob:**
- **Rolling Update:** Podlarni asta-sekin almashtiradi. Kam qo'shimcha resurs (~10-25%), lekin bir vaqtda eski va yangi versiya parallel ishlaydi.
- **Blue-Green:** Ikki to'liq muhit (2x resurs). Trafik bir zumda o'tkaziladi, rollback 1 soniyada bo'ladi.
- **Canary:** Yangi versiyaga avval 5% trafik berilib metrikalar (error rate, latency) kuzatiladi, yaxshi bo'lsa 100% ga oshiriladi. Xavfni minimallashtirish uchun eng yaxshi usul.

---

### 4. `[Senior]` Nega DB migratsiyalarini ilova ishga tushayotganda (`CMD`) emas, alohida pre-deploy jobda bajarish kerak?

**Javob:**
Agar bir vaqtda 5 ta API Pod start bo'lsa, hammasi parallel migratsiya yurgizib DB lock/race condition yaratadi. Shuningdek, og'ir migratsiya `startupProbe` dan oshib ketib Podni o'ldirishi mumkin. Alohida `Job` esa faqat 1 nusxada ishlaydi va muvaffaqiyatli tugagach yangi Podlar deploy qilinadi.

---

### 5. `[Senior]` Zero-downtime deploy paytida jadval ustunini o'chirish yoki nomini o'zgartirish kerak bo'lsa, qanday qilib downtime siz bajariladi?

**Javob:**
**Expand/Contract** patterni bilan 3 bosqichda:
1. **Expand:** Yangi ustunni qo'shish (eski ustunni o'chirmasdan), dual-write va backfill qilish.
2. **Migrate:** Yangi kod (`v2`) ni deploy qilish (u faqat yangi ustunni ishlatadi). Eski `v1` Podlar to'liq o'chishini kutish.
3. **Contract:** Keyingi deployda eski ustunni `DROP COLUMN` qilish.
Shuningdek, PostgreSQL da indeks qo'shishda jadvalni lock qilmaslik uchun `CREATE INDEX CONCURRENTLY` ishlatiladi.

---

[← Oldingi: CI Fundamentals & Pipelines](01-ci-pipelines.md) | [Keyingi: Secrets, OIDC & Observability →](08-security-observability.md)
