# Docker Course — Mavzular Ro'yxati

---

### QISM 1: LINUX KERNEL VA KONTEYNER ASOSLARI (Bo'lim 1-3)

### `01-internals.md` — Konteynerlar Ichidan
**Sub-sectionlar:**
- VM vs Container (Hypervisor vs Shared Kernel)
- Linux Namespaces (`pid`, `net`, `mnt`, `ipc`, `uts`, `user`) — izolyatsiya mexanizmi
- Control Groups (`cgroups v1/v2`) — CPU va RAM limitlari
- UnionFS / `overlay2` (`lowerdir`, `upperdir`, `merged`) — Copy-on-Write (CoW)

**Keyingi bo'limga ilova:** → `02-images-layers.md` — Docker image qatlamlari va build cache.

### `02-images-layers.md` — Images, Layers va Cache
**Sub-sectionlar:**
- `COPY package*.json ./` → `npm ci` → `COPY . .` tartibining sababi
- BuildKit, `--mount=type=cache` va `.dockerignore`
- `RUN`, `CMD` vs `ENTRYPOINT` (Exec form vs Shell form)

**Keyingi bo'limga ilova:** → `03-multistage-builds.md` — Multi-stage va kichik image'lar.

### `03-multistage-builds.md` — Multi-Stage Builds
**Sub-sectionlar:**
- Builder stage vs Runner stage (TS compile → faqat `dist` va production deps)
- `node:alpine` (musl libc muammolari) vs `node:slim` (glibc) vs `distroless`

**Keyingi bo'limga ilova:** → `04-networking.md` — Docker tarmoq mexanizmi.

---

### QISM 2: NETWORKING, VOLUMES VA COMPOSE (Bo'lim 4-6)

### `04-networking.md` — Docker Networking
**Sub-sectionlar:**
- Default bridge vs User-defined bridge (embedded DNS `127.0.0.11`)
- `host`, `none`, `overlay` tarmoqlari
- `host.docker.internal` va port mapping (`-p`)

**Keyingi bo'limga ilova:** → `05-volumes-storage.md` — Stateful konteynerlar va storage.

### `05-volumes-storage.md` — Volumes va Storage
**Sub-sectionlar:**
- Named Volumes vs Bind Mounts vs `tmpfs`
- PostgreSQL/Kafka ma'lumotlarini saqlash va permission (UID/GID) muammolari

**Keyingi bo'limga ilova:** → `06-compose.md` — Docker Compose.

### `06-compose.md` — Docker Compose
**Sub-sectionlar:**
- `depends_on` + `condition: service_healthy`
- `healthcheck`, `networks`, `profiles`, `watch` (develop mode)

**Keyingi bo'limga ilova:** → `07-security.md` — Container security.

---

### QISM 3: PRODUCTION, SECURITY VA KUBERNETES ASOSLARI (Bo'lim 7-9)

### `07-security.md` — Container Security
**Sub-sectionlar:**
- `USER node` (non-root), `--read-only` root filesystem
- Linux Capabilities (`--cap-drop=ALL`), `no-new-privileges`
- Image vulnerability scanning (`trivy`, `docker scout`) va secret'larni image'ga qo'shmaslik (`--mount=type=secret`)

**Keyingi bo'limga ilova:** → `08-runtime-production.md` — PID 1 va OOMKill.

### `08-runtime-production.md` — Runtime Production
**Sub-sectionlar:**
- PID 1 muammosi — nega `npm start` SIGTERM'ni yutib yuboradi (`exec` form / `dumb-init` / `tini`)
- Memory limits va OOMKill (exit code 137) — Node.js `--max-old-space-size` bilan moslash
- `json-file` log rotation (`max-size`, `max-file`)

**Keyingi bo'limga ilova:** → `09-kubernetes-basics.md` — Kubernetes asoslari.

### `09-kubernetes-basics.md` — Kubernetes Asoslari Backendchi Uchun
**Sub-sectionlar:**
- Pod, Deployment, Service (ClusterIP, NodePort, LoadBalancer), Ingress
- `livenessProbe`, `readinessProbe`, `startupProbe`
- ConfigMap, Secret, HPA (Horizontal Pod Autoscaler) va Graceful Shutdown (`preStop` hook)
