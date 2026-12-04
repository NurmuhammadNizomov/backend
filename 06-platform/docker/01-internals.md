# Bo'lim 1: Konteynerlar Ichidan — Namespaces, cgroups va OverlayFS

[← Mundarija](00-index.md) | [Keyingi bo'lim: Images, Layers va Cache →](02-images-layers.md)

Docker konteyneri virtual mashina (VM) emas. U alohida operatsion tizim ham, mini-server ham emas. Linux nuqtai nazaridan konteyner oddiy jarayon (process), lekin kernel unga izolyatsiya, resurs chegarasi va alohida fayl tizimi ko'rinishini beradi. Konteyner ichidagi `node server.js` jarayonini host mashinada `ps aux` bilan ko'rish mumkin, chunki ikkalasi ham bitta Linux kernelida ishlaydi.

---

## 1. VM vs Container: Hypervisor va Shared Kernel

Virtual mashinada har bir mehmon tizim (Guest OS) o'z kerneliga ega bo'ladi. Hypervisor (KVM, VMware, Hyper-V) apparat resurslarini emulyatsiya qiladi yoki bo'lib beradi. Natijada har bir VM gigabaytlab RAM va soniyalar/daqiqalar davom etadigan boot vaqtini talab qiladi.

Konteynerda esa Guest OS va Hypervisor yo'q:

```text
+-----------------------------------+     +-----------------------------------+
|  App A   |  App B   |   App C     |     |  App A      |  App B              |
| Bins/Lib | Bins/Lib | Bins/Lib    |     |  Bins/Lib   |  Bins/Lib           |
+----------+----------+-------------+     +-------------+---------------------+
| Guest OS | Guest OS | Guest OS    |     |      Container Runtime (runc)     |
+----------+----------+-------------+     +-----------------------------------+
|           Hypervisor              |     |            Host OS                |
+-----------------------------------+     +-----------------------------------+
|            Host OS                |     |          Linux Kernel             |
+-----------------------------------+     +-----------------------------------+
|           Hardware                |     |            Hardware               |
+-----------------------------------+     +-----------------------------------+
          Virtual Machines                             Containers
```

Farq amaliyotda nimani anglatadi:
- **Boot vaqti:** Konteyner yangi kernel yuklamaydi, to'g'ridan-to'g'ri jarayon ishga tushiradi (millisekundlar).
- **Xotira sarfi:** Bo'sh Linux kernel va systemd xizmatlari uchun RAM ketmaydi.
- **Xavfsizlik chegarasi:** VM da bitta Guest OS kernelidagi xato boshqa VM larga o'tishi qiyin. Konteynerda esa bitta kernel bo'lishi sababli kernel exploit barcha konteynerlarga va hostga ta'sir qilishi mumkin. Shu sababli konteyner security (non-root, seccomp, capabilities) muhim.

---

## 2. Linux Namespaces: Izolyatsiya Mexanizmi

Namespace jarayonga tizim resurslarining faqat o'ziga tegishli qismini ko'rsatadi. Boshqa jarayonlar va ularning resurslari ko'rinmaydi. Linux `clone()` va `unshare()` tizim chaqiruvlari orqali quyidagi asosiy namespace'larni yaratadi:

| Namespace | Flag | Nimani izolyatsiya qiladi |
| :--- | :--- | :--- |
| **PID** | `CLONE_NEWPID` | Jarayon ID lari. Konteyner ichida asosiy dastur `PID 1` bo'lib ko'rinadi, hostda esa masalan `PID 24819`. |
| **NET** | `CLONE_NEWNET` | Tarmoq interfeyslari (`eth0`, `lo`), IP manzillar, routing jadvallari, portlar, iptables qoidalari. |
| **MNT** | `CLONE_NEWNS` | Fayl tizimi mount nuqtalari. Konteyner `/` ildizini image'dan oladi, host `/` ni ko'rmaydi. |
| **IPC** | `CLONE_NEWIPC` | Shared memory (`shm`), semaphore va message queue lar. |
| **UTS** | `CLONE_NEWUTS` | Hostname va domain name. Har bir konteyner o'z `hostname` ga ega. |
| **USER** | `CLONE_NEWUSER` | UID va GID xaritasi. Konteyner ichida `root` (UID 0), hostda esa oddiy foydalanuvchi (masalan UID 100000). |

Buni Docker siz ham Linuxda `unshare` buyrug'i bilan tekshirib ko'rish mumkin:

```bash
# Yangi PID, UTS va Mount namespace ochib bash ishga tushirish
sudo unshare --pid --uts --mount --fork /bin/bash

# Endi yangi namespace ichida hostname o'zgartirish hostga ta'sir qilmaydi
hostname test-container
hostname
# Natija: test-container
```

Konteyner ichida `ps aux` berganda faqat o'sha konteyner jarayonlari ko'rinadi. Hostda esa `ps aux | grep node` qilsangiz, o'sha jarayon oddiy Linux process sifatida ko'rinadi.

---

## 3. Control Groups (`cgroups v1/v2`): Resurs Chegaralari

Namespace jarayonga "nimani ko'ra olishini" belgilasa, `cgroups` jarayon "qancha resurs ishlata olishini" cheklaydi. Agar bitta konteynerda memory leak bo'lsa va `cgroups` limiti qo'yilmagan bo'lsa, u hostdagi barcha RAM ni yeb bitiradi va Linux OOM Killer hostdagi muhim xizmatlarni (PostgreSQL, SSH, kubelet) o'chirib qo'yadi.

Hozirgi zamonaviy Linux distributivlarida (Ubuntu 22.04+, Debian 11+, RHEL 9) **cgroups v2** standart hisoblanadi. `cgroups v2` da barcha kontrollerlar bitta yagona ierarxiyada (`/sys/fs/cgroup`) boshqariladi.

Docker buyrug'idagi flaglar to'g'ridan-to'g'ri cgroups fayllariga yoziladi:

```bash
docker run -d --name api \
  --memory="512m" \
  --memory-swap="512m" \
  --cpus="1.5" \
  node:20-slim
```

Kernel bu limitlarni qanday ijro etadi:
1. **Memory (`memory.max`):** Konteyner RSS + page cache yig'indisi `512m` dan oshsa, kernel konteyner cgroup ichida OOM Killer ni ishga tushiradi va jarayon `SIGKILL` (exit code `137`) bilan to'xtatiladi. `--memory-swap` ni `--memory` bilan teng qilish swap ishlatishni taqiqlaydi (latency sakrashlarini oldini olish uchun muhim).
2. **CPU (`cpu.max`):** `--cpus="1.5"` har 100ms (100000us) davr ichida konteynerga maksimal 150ms CPU vaqti berilishini bildiradi (`150000 100000`). CPU limiti tugasa jarayon o'ldirilmaydi, keyingi 100ms davrgacha kutishga majbur bo'ladi (**CPU throttling**).

Hostdan cgroup limitlarini tekshirish:

```bash
# Konteynerning to'liq ID sini olish
CID=$(docker inspect -f '{{.Id}}' api)

# cgroups v2 da memory limitini ko'rish
cat /sys/fs/cgroup/system.slice/docker-${CID}.scope/memory.max
# 536870912

# CPU limitini ko'rish
cat /sys/fs/cgroup/system.slice/docker-${CID}.scope/cpu.max
# 150000 100000
```

---

## 4. UnionFS va `overlay2`: Copy-on-Write (CoW)

Docker image bitta katta fayl emas, bir nechta read-only (o'zgarmas) qatlamlardan (layers) tashkil topgan. Bir xil image'dan 20 ta konteyner ishga tushirsangiz, diskda image 20 marta nusxalanmaydi. Barcha 20 ta konteyner o'sha read-only qatlamlarni ulashadi va har biri uchun faqat bitta yupqa writable (yoziladigan) qatlam qo'shiladi.

Linuxda buning uchun `overlay2` fayl tizimi ishlaydi. U 4 ta katalogni birlashtiradi:

```text
+-------------------------------------------------------+
|  merged/     (konteyner ko'radigan yagona fayl tizimi)|
+-------------------------------------------------------+
          ^                           ^
          | (o'qish/yozish)           | (faqat o'qish)
+--------------------+      +---------------------------+
|  upperdir/         |      |  lowerdir/                |
|  (Container R/W)   |      |  (Image Layers: R/O)      |
|  Yangi va o'zgargan|      |  Layer 3: COPY dist/      |
|  fayllar shu yerda |      |  Layer 2: RUN npm ci      |
+--------------------+      |  Layer 1: node:20-slim    |
                            +---------------------------+
  workdir/ (overlay2 ichki atomik operatsiyalar uchun)
```

Ishlash mexanizmi (Copy-on-Write):
1. **Fayl o'qish:** Konteyner `/app/config.json` ni o'qisa, `overlay2` avval `upperdir` dan qidiradi. Topilmasa `lowerdir` qatlamlaridan yuqoridan pastga qarab topib beradi.
2. **Yangi fayl yozish:** Konteyner `/tmp/log.txt` yaratsa, u to'g'ridan-to'g'ri `upperdir` ga yoziladi.
3. **Mavjud faylni o'zgartirish:** Agar konteyner `lowerdir` dagi `/etc/nginx/nginx.conf` faylini tahrirlasa, `overlay2` avval uni `lowerdir` dan `upperdir` ga to'liq nusxalaydi (copy-up), keyin `upperdir` dagi nusxani o'zgartiradi. Asl image qatlami o'zgarmaydi.
4. **Faylni o'chirish:** `lowerdir` read-only bo'lgani uchun fayl u yerdan o'chirilmaydi. `upperdir` da o'sha fayl nomiga mos `whiteout` (0 baytli char device `0/0`) yaratiladi va `merged` da fayl ko'rinmay qoladi.

Shu sababli konteyner ichida katta fayllarni (loglar, uploadlar) saqlash yomon amaliyot: `upperdir` shishib ketadi va konteyner o'chirilganda barcha ma'lumot yo'qoladi. Buning uchun Volume lar ishlatiladi.

`docker info` orqali storage driver va `docker inspect` orqali konteyner qatlamlarini ko'rish mumkin:

```bash
docker info | grep "Storage Driver"
# Storage Driver: overlay2

docker inspect -f '{{.GraphDriver.Data.UpperDir}}' api
```

---

[← Mundarija](00-index.md) | [Keyingi bo'lim: Images, Layers va Cache →](02-images-layers.md)
