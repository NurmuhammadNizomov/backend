# Docker Interview Savollari: Networking, Volumes & Compose (Bo'lim 4-6)

[← Oldingi: Kernel Internals & Layers](01-internals-layers.md) | [Keyingi: Security, PID 1 & K8s →](07-production-k8s.md)

---

### 1. `[Junior+]` Konteyner ichidan `localhost:5432` ga murojaat qilganda nega PostgreSQL ga ulanib bo'lmaydi?

**Javob:**
Har bir konteyner o'zining alohida network namespace'iga (`CLONE_NEWNET`) ega. Shu sababli konteyner ichidagi `localhost` (127.0.0.1) host mashinani emas, konteynerning o'zini anglatadi. Boshqa konteynerga ulanish uchun ular bitta user-defined bridge tarmoqda bo'lishi va servis nomi (masalan `postgres:5432`) orqali murojaat qilishi kerak. Host mashinaning o'zidagi servisga ulanish uchun esa `host.docker.internal` ishlatiladi (Linuxda `--add-host=host.docker.internal:host-gateway` bilan).

---

### 2. `[Middle]` Default `bridge` tarmog'i va user-defined `bridge` tarmog'ining asosiy farqi nima?

**Javob:**
Default `bridge` (`docker0`) tarmog'ida embedded DNS yo'q, konteynerlar bir-birini nomi bilan topa olmaydi (faqat IP bilan). User-defined `bridge` da esa Docker ichki DNS serveri (`127.0.0.11`) ishlaydi va konteynerlar bir-biriga konteyner/servis nomi orqali ulanadi. Bundan tashqari, user-defined tarmoqlar har bir loyiha uchun tarmoq izolyatsiyasini ta'minlaydi.

---

### 3. `[Middle+]` Serverda UFW firewall yoqilgan bo'lsa ham `-p 5432:5432` ochilgan konteynerga tashqaridan kirib bo'lyapti. Sababi va yechimi nima?

**Javob:**
Docker port mapping qilganda Linux `iptables` dagi `DOCKER` zanjiriga to'g'ridan-to'g'ri ruxsat qoidalarini yozadi va bu UFW ning `INPUT` qoidalarini chetlab o'tadi. Yechim: agar port tashqi internetga kerak bo'lmasa, uni faqat loopback ga bog'lash (`-p 127.0.0.1:5432:5432`) yoki konteynerlarni bitta ichki Docker tarmoqqa qo'yib, umuman `-p` bermaslik.

---

### 4. `[Junior+]` Named Volume, Bind Mount va `tmpfs` ning farqi nima va qaysi biri qayerda ishlatiladi?

**Javob:**
- **Named Volume:** Docker boshqaradigan saqlash joyi (`/var/lib/docker/volumes/`). Konteyner o'chsa ham ma'lumot qoladi. Production DB lar (PostgreSQL, Redis, Kafka) uchun ishlatiladi.
- **Bind Mount:** Hostdagi aniq bir katalogni konteynerga ulaydi. Local dev da kod o'zgarishini darhol ko'rish yoki config fayllarni (`nginx.conf:ro`) uzatish uchun qulay.
- **`tmpfs`:** Faqat RAM da saqlanadi, diskka yozilmaydi, konteyner to'xtashi bilan o'chadi. Maxfiy vaqtinchalik ma'lumotlar yoki `--read-only` konteynerda `/tmp` uchun ishlatiladi.

---

### 5. `[Middle]` Docker Compose'da `depends_on: [postgres]` yozilgan, lekin API baribir `ECONNREFUSED` bilan qulayapti. Nega?

**Javob:**
Oddiy `depends_on` faqat PostgreSQL konteynerining jarayoni boshlanishini (started) kutadi, ichkarida baza to'liq init bo'lib port tinglashga tayyor bo'lishini kutmaydi. Yechim: `postgres` servisiga `healthcheck` (`pg_isready`) yozib, API da `depends_on` ni `condition: service_healthy` bilan belgilash.

---

### 6. `[Middle+]` Bind mount ishlatganda `Permission denied` xatosi qachon chiqadi va qanday hal qilinadi?

**Javob:**
Konteyner ichidagi jarayon masalan UID `1001` (yoki `999`) bilan ishlayotgan bo'lsa, hostdagi katalog esa UID `1000` ga tegishli bo'lsa, konteyner u yerga yoza olmaydi. Hal qilish uchun: DB larda bind mount o'rniga Named Volume ishlatish (Docker birinchi ulanishda ruxsatlarni avtomatik nusxalaydi), yoki host katalog egasini moslash (`chown`), yoki dev da `--user $(id -u):$(id -g)` berish kerak.

---

[← Oldingi: Kernel Internals & Layers](01-internals-layers.md) | [Keyingi: Security, PID 1 & K8s →](07-production-k8s.md)
