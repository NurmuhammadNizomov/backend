# Docker Interview Savollari: Security, PID 1, OOMKill & Kubernetes (Bo'lim 7-9)

[← Oldingi: Networking & Compose](04-networking-compose.md) | [Interview Mundarijasi →](00-index.md)

---

### 1. `[Middle]` Production konteynerni xavfsiz (hardened) qilish uchun qaysi asosiy qadamlar bajariladi?

**Javob:**
1. `USER` buyrug'i bilan non-root foydalanuvchiga o'tish.
2. `--cap-drop=ALL` orqali barcha Linux capabilities'larni olib tashlash va `--security-opt=no-new-privileges:true` berish.
3. `--read-only` root filesystem yoqish (kerak bo'lsa `/tmp` uchun `tmpfs` berish).
4. Minimal base image (`slim` yoki `distroless`) ishlatish va CI da `trivy` bilan CVE skanerlash.
5. Secret'larni image ichiga qo'shmaslik (BuildKit `--mount=type=secret` yoki runtime env/secret mount).

---

### 2. `[Middle+]` Konteyner `Exit Code 137` bilan to'xtadi. Bu nimani anglatadi va Node.js da buni qanday oldini olish mumkin?

**Javob:**
`137` (`128 + 9`) bu `SIGKILL` signali. Konteyner belgilangan memory limit (`cgroups memory.max`) dan oshib ketgan va Linux OOM Killer uni o'ldirgan (`OOMKilled: true`). Node.js da V8 garbage collector konteyner limitini to'g'ri ko'rmasligi mumkin. Oldini olish uchun `NODE_OPTIONS="--max-old-space-size=..."` ni konteyner RAM limitining ~70-75% ga sozlash va ilovadagi memory leak larni tuzatish kerak.

---

### 3. `[Senior]` Nega konteynerda `tini` yoki `dumb-init` ishlatiladi? `CMD ["node", "dist/main.js"]` yetarli emasmi?

**Javob:**
To'g'ridan-to'g'ri `node` PID 1 bo'lganda ikkita muammo bo'lishi mumkin:
1. Agar ilova child processlar ochsa (masalan `ffmpeg`, `python`, shell script) va ular tugagach parent ularni `wait()` qilmasa, zombie jarayonlar yig'ilib qoladi (PID 1 ularni tozalashi kerak, `node` esa buni qilmaydi).
2. `node` PID 1 bo'lganda agar signal handler yozilmagan bo'lsa, kernel `SIGTERM` ni tashlab yuboradi.
`tini` PID 1 vazifasini bajaradi: zombie jarayonlarni tozalaydi va signallarni `node` ga to'g'ri uzatadi. Baribir ilova ichida `SIGTERM` ni ushlab DB pool va HTTP serverni graceful yopish shart.

---

### 4. `[Middle]` Docker `json-file` log driveri production'da qanday muammo keltirib chiqarishi mumkin?

**Javob:**
Standart holatda `json-file` log hajmini cheklamaydi. Ko'p log yozadigan ilova diskni 100% to'ldirib, butun serverni to'xtatib qo'yishi mumkin. Yechim: `/etc/docker/daemon.json` da `"max-size": "50m"` va `"max-file": "5"` log rotation sozlamalarini yoqish.

---

### 5. `[Middle+]` Kubernetes'da `readinessProbe` va `livenessProbe` ning farqi nima? `livenessProbe` da DB ni tekshirish nega xavfli?

**Javob:**
- `readinessProbe`: Pod trafik qabul qilishga tayyormi? Yiqilsa Pod Service dan uziladi, lekin restart bo'lmaydi. Bu yerda DB/Redis ulanishini tekshirish to'g'ri.
- `livenessProbe`: Jarayon deadlock ga tushib qolmadimi? Yiqilsa K8s Podni o'ldirib restart qiladi. Agar bu yerda DB tekshirilsa va DB 5 soniyaga uzilsa, K8s barcha API podlarni bir vaqtda restart qilib, tizimni tiklanishini yanada qiyinlashtiradi (cascading failure).

---

### 6. `[Senior]` Kubernetes'da rolling update paytida `502 Bad Gateway` chiqmasligi uchun `preStop` hook nega kerak?

**Javob:**
Pod o'chirilayotganda K8s bir vaqtda ham konteynerga `SIGTERM` yuboradi, ham EndpointSlice dan Pod IP sini o'chiradi. Tarmoq qoidalarining (`kube-proxy`, Ingress) barcha nodelarda yangilanishi 1-3 soniya vaqt oladi. Agar ilova `SIGTERM` kelishi bilan darhol portni yopsa, hali yangilanmagan nodelardan kelayotgan trafik `502` oladi. `preStop` da `sleep 5` qo'yish `SIGTERM` ni kechiktiradi, bu orada tarmoq qoidalari yangilanib yangi trafik to'xtaydi, keyin esa `SIGTERM` bilan mavjud so'rovlar tugatiladi.

---

[← Oldingi: Networking & Compose](04-networking-compose.md) | [Interview Mundarijasi →](00-index.md)
