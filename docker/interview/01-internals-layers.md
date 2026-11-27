# Docker Interview Savollari: Kernel Internals, Layers & Multi-Stage Builds (Bo'lim 1-3)

[← Interview Mundarijasi](00-index.md) | [Keyingi: Networking & Compose →](04-networking-compose.md)

---

### 1. `[Junior+]` Docker konteyneri virtual mashinadan (VM) nimasi bilan farq qiladi?

**Javob:**
VM da har bir mehmon tizim alohida OS kerneli va Hypervisor ustida ishlaydi, shuning uchun ko'p RAM yeydi va sekin yuklanadi. Konteyner esa hostning yagona Linux kernelini ulashadi; u oddiy Linux jarayoni bo'lib, **Namespaces** (izolyatsiya) va **cgroups** (resurs cheklovi) orqali ajratilgan. Natijada millisekundlarda ishga tushadi va ortiqcha OS overhead bo'lmaydi. Lekin umumiy kernel sababli xavfsizlik chegarasi VM ga qaraganda zaifroq.

---

### 2. `[Middle]` Docker konteyner izolyatsiyasi va resurs cheklovi qaysi Linux kernel mexanizmlari ustida qurilgan?

**Javob:**
Uchta asosiy mexanizm ishlaydi:
1. **Namespaces** (ko'rinishni izolyatsiya qiladi): `pid` (jarayonlar), `net` (tarmoq va portlar), `mnt` (fayl tizimi), `ipc` (shared memory), `uts` (hostname), `user` (UID/GID xaritasi).
2. **cgroups v1/v2** (resurslarni cheklaydi): CPU (`cpu.max`), RAM (`memory.max`), disk I/O va PIDlar soni. Memory limit oshsa OOM Killer ishlaydi, CPU limit oshsa jarayon throttle qilinadi.
3. **UnionFS (`overlay2`)**: Read-only image qatlamlarini (`lowerdir`) bitta yoziladigan qatlam (`upperdir`) bilan birlashtirib, Copy-on-Write asosida ishlaydi.

---

### 3. `[Middle]` `overlay2` fayl tizimida Copy-on-Write (CoW) qanday ishlaydi? Mavjud fayl o'chirilsa nima bo'ladi?

**Javob:**
Image qatlamlari (`lowerdir`) read-only bo'ladi. Konteyner faylni faqat o'qisa, u to'g'ridan-to'g'ri `lowerdir` dan o'qiladi. Agar `lowerdir` dagi faylni tahrirlamoqchi bo'lsa, `overlay2` faylni avval `upperdir` ga nusxalaydi (copy-up) va o'sha nusxani o'zgartiradi. Agar `lowerdir` dagi fayl o'chirilsa, `lowerdir` o'zgarmaydi; `upperdir` da maxsus **whiteout** fayli yaratiladi va birlashtirilgan (`merged`) ko'rinishda fayl yo'qoladi.

---

### 4. `[Junior+]` Dockerfile'da `COPY package*.json ./` va `RUN npm ci` ni `COPY . .` dan oldin yozishning sababi nima?

**Javob:**
Docker build cache qatlamlar bo'yicha ketma-ket ishlaydi: bir qatlamda cache buzilsa, undan keyingi barcha qatlamlar ham qaytadan bajariladi. Agar avval `COPY . .` yozilsa, oddiy kod fayli o'zgarganda ham `COPY . .` checksum'i o'zgaradi va `npm ci` har safar noldan ishlaydi. `package*.json` ni alohida nusxalab `npm ci` qilinsa, kod o'zgarganda ham dependency qatlami cache'dan olinadi.

---

### 5. `[Middle]` `CMD node app.js` (shell form) va `CMD ["node", "app.js"]` (exec form) ning farqi nimada?

**Javob:**
Shell formda Docker buyruqni `/bin/sh -c "node app.js"` qilib ishga tushiradi. Bunda `PID 1` bu `sh` bo'ladi, `node` emas. Konteyner to'xtatilganda (`SIGTERM`) `sh` signalni `node` ga uzatmaydi va dastur graceful shutdown qila olmaydi (timeout dan keyin `SIGKILL` yeydi). Exec formda esa `node` to'g'ridan-to'g'ri `PID 1` sifatida ishga tushadi va `SIGTERM` ni o'zi qabul qiladi.

---

### 6. `[Middle+]` Multi-stage build nima va production'da `node:alpine` o'rniga `node:slim` yoki `distroless` qachon tanlanadi?

**Javob:**
Multi-stage build birinchi bosqichda (`builder`) kodni kompilyatsiya qilib (`tsc`, `go build`), ikkinchi bosqichga (`runner`) faqat tayyor artifact va production dependency'larni ko'chiradi. Natijada image hajmi 1 GB dan ~150-200 MB ga tushadi va hujum yuzasi kamayadi.

Base image tanlovi:
- `alpine` `musl libc` ishlatadi, shu sababli `glibc` ga bog'liq C++ native modullar (`sharp`, `bcrypt`, `prisma`) va Kubernetes DNS (`ndots:5`) da muammolar chiqishi mumkin.
- `slim` (Debian) `glibc` bilan 100% mos va shell bor.
- `distroless` da esa shell va package manager umuman yo'q, RCE xavfini minimallashtirish uchun eng yuqori xavfsizlik kerak bo'lganda tanlanadi.

---

### 7. `[Senior]` BuildKit `--mount=type=cache` va `--mount=type=secret` nima uchun ishlatiladi?

**Javob:**
- `--mount=type=cache,target=/root/.npm`: `package-lock.json` o'zgarganda ham oldin yuklangan npm paketlarini host keshidan oladi, lekin bu kesh yakuniy image qatlamiga kirmaydi.
- `--mount=type=secret,id=npmrc,target=/root/.npmrc`: Private registry tokenlarini build vaqtida vaqtinchalik mount qiladi. Token image layer'larida ham, `docker history` da ham qolib ketmaydi (`ARG` dan farqli ravishda).

---

[← Interview Mundarijasi](00-index.md) | [Keyingi: Networking & Compose →](04-networking-compose.md)
