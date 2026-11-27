# Bo'lim 5: Volumes, Bind Mounts, tmpfs va Ma'lumotlarni Saqlash

[← Oldingi bo'lim: Docker Networking](04-networking.md) | [Keyingi bo'lim: Docker Compose →](06-compose.md)

Konteynerning ichki fayl tizimi (`upperdir`) vaqtinchalik (ephemeral). Konteyner o'chirilsa (`docker rm`), uning ichidagi barcha fayllar ham yo'qoladi. Ma'lumotlar bazasi, yuklangan fayllar yoki keshni saqlash uchun ma'lumotlarni konteyner hayot siklidan ajratish kerak.

---

## 1. Uch Xil Mount Turi

Docker'da ma'lumot saqlashning uchta asosiy usuli bor:

| Xususiyat | Named Volume (`-v pgdata:/var/lib/postgresql/data`) | Bind Mount (`-v ./src:/app/src`) | `tmpfs` (`--tmpfs /tmp`) |
| :--- | :--- | :--- | :--- |
| **Qayerda saqlanadi** | Docker boshqaradigan katalog (`/var/lib/docker/volumes/`) | Hostdagi istalgan katalog | Faqat **RAM** da (diskka yozilmaydi) |
| **Hayot sikli** | Konteyner o'chsa ham qoladi | Hostdagi fayl tizimiga bog'liq | Konteyner to'xtashi bilan yo'qoladi |
| **Portativlik** | Yuqori (Docker CLI/Compose boshqaradi) | Host OS va path ga bog'liq | Yuqori |
| **Ishlash tezligi** | Linuxda native; macOS/Windows da tezroq | macOS/Windows da sekin (VirtioFS kerak) | Eng tez (memory speed) |
| **Qo'llanilishi** | Production DB (Postgres, Redis, Kafka) | Local dev (hot-reload), config fayllar | Maxfiy vaqtinchalik fayllar, session/cache |

Zamonaviy sintaksisda `-v` o'rniga aniqroq `--mount` flagini ishlatish tavsiya etiladi (xato bo'lsa jim yangi katalog yaratmaydi, xatolik qaytaradi):

```bash
# Named volume
docker run -d \
  --name pg \
  --mount type=volume,source=pgdata,target=/var/lib/postgresql/data \
  postgres:16

# Bind mount (read-only config)
docker run -d \
  --name nginx \
  --mount type=bind,source="$(pwd)/nginx.conf",target=/etc/nginx/nginx.conf,readonly \
  nginx:alpine
```

---

## 2. PostgreSQL/Kafka Ma'lumotlari va Permission (UID/GID) Muammolari

Production va local dev da eng ko'p uchraydigan xatolardan biri: `Permission denied`.

**Sababi:**
Konteyner ichidagi jarayon ma'lum bir UID/GID bilan ishlaydi (masalan `postgres` image da UID `999`, Node.js da `1001`). Host mashinadagi sizning foydalanuvchingiz esa odatda UID `1000`.
Agar siz hostda `mkdir ./data` qilib (egasi UID `1000`), uni bind mount orqali konteynerga bersangiz va konteyner ichida `USER 1001` ishlasa, konteyner `./data` ga yozolmaydi.

### Muammoni hal qilish usullari:

1. **Named Volume ishlatish:** Bo'sh named volume birinchi marta konteynerga ulanganda, Docker konteyner ichidagi o'sha katalogning fayllari va UID/GID ruxsatlarini volume'ga nusxalab qo'yadi. Shuning uchun DB lar uchun doim Named Volume ishlating.
2. **Bind mount uchun UID moslash:** Hostda katalog egasini moslash (`chown -R 1001:1001 ./data`) yoki dev muhitda `--user $(id -u):$(id -g)` bilan ishga tushirish.
3. **Dockerfile da mos UID:** Agar loyiha jamoaviy bo'lsa, Dockerfile da `1000` yoki standart UID dan foydalanish va entrypoint script siz keraksiz `chown` larni oldini olish.

---

## 3. Named Volume Backup va Restore

Named volume'lar `/var/lib/docker/volumes/` ichida yotadi, lekin ularni to'g'ridan-to'g'ri hostdan nusxalash xavfli (ayniqsa DB ishlayotgan paytda). Eng toza usul:

**Fayl tizimi darajasida backup (konteyner to'xtatilganda):**
```bash
docker run --rm \
  -v pgdata:/source:ro \
  -v "$(pwd)/backups":/backup \
  alpine tar czf /backup/pgdata-backup.tar.gz -C /source .
```

**Ishlayotgan PostgreSQL uchun mantiqiy backup (`pg_dump`):**
Hech qachon ishlayotgan PostgreSQL volume'ini `tar` qilmang (baza buzilishi mumkin). `pg_dump` ishlating:
```bash
docker exec pg pg_dump -U postgres app_db > backup_$(date +%Y%m%d).sql
```

**Restore:**
```bash
cat backup.sql | docker exec -i pg psql -U postgres app_db
```

---

## 4. Ortiqcha Volume'larni Tozalash

`docker rm` buyrug'i volume'larni o'chirmaydi (ma'lumot saqlanib qolishi uchun). Vaqt o'tishi bilan ishlatilmayotgan (dangling) volume'lar diskni to'ldirib yuboradi:

```bash
# Konteynerni uning anonim volume'lari bilan birga o'chirish
docker rm -v my-container

# Hech qaysi konteynerga ulanmagan barcha volume'larni ko'rish
docker volume ls -f dangling=true

# Ishlatilmayotgan volume'larni tozalash (Ehtiyot bo'ling: kerakli DB volume'lar o'chib ketmasin!)
docker volume prune
```

---

[← Oldingi bo'lim: Docker Networking](04-networking.md) | [Keyingi bo'lim: Docker Compose →](06-compose.md)
