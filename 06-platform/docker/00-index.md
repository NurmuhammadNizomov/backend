# Docker & Containers To'liq Kurs — Under the Hood

> Docker konteynerizatsiyasini Linux kernel (namespaces, cgroups, OverlayFS) dan multi-stage production build va security hardening gacha o'rganish kursi.  
> Junior dan Senior gacha — har bir mavzu deep dive bilan.

---


## Avval shu yerdan boshlang

Oldindan kerak: terminal, Linux process, port va environment config. Avval lokal API’ni container ichida ishlating; production xavfsizligi va orchestration’ni keyin o‘rganing.

## Mundarija

### QISM 1: LINUX KERNEL VA KONTEYNER ASOSLARI
- [Bo'lim 1: Konteynerlar Ichidan — Namespaces, cgroups va OverlayFS](01-internals.md)
- [Bo'lim 2: Images, Layers, Cache Invalidation va Dockerfile Optimizatsiya](02-images-layers.md)
- [Bo'lim 3: Multi-Stage Builds, Alpine vs Distroless va Node.js Image Hajmi](03-multistage-builds.md)

### QISM 2: NETWORKING, VOLUMES VA COMPOSE
- [Bo'lim 4: Docker Networking — Bridge, Host, Overlay va Container DNS](04-networking.md)
- [Bo'lim 5: Volumes, Bind Mounts, tmpfs va Ma'lumotlarni Saqlash](05-volumes-storage.md)
- [Bo'lim 6: Docker Compose — Local Dev, Healthchecks va Profiles](06-compose.md)

### QISM 3: PRODUCTION, SECURITY VA KUBERNETES ASOSLARI
- [Bo'lim 7: Container Security — Non-Root User, Capabilities, Rootless & Scanning](07-security.md)
- [Bo'lim 8: Signals (PID 1, tini), Resource Limits (OOMKill) va Logging](08-runtime-production.md)
- [Bo'lim 9: Kubernetes Asoslari Backendchi Uchun — Pods, Deployments, Probes](09-kubernetes-basics.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
