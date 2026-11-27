# Kubernetes — Mavzular Rejasi

---

### `01-architecture.md` — K8s Arxitekturasi
- Control Plane (`kube-apiserver`, `scheduler`, `controller-manager`, `etcd`)
- Worker Node (`kubelet`, `kube-proxy`, container runtime)

### `02-pods-deployments.md` — Pods va Deployments
- Pod hayot sikli (`Pending`, `Running`, `CrashLoopBackOff`, `OOMKilled`)
- `Deployment` strategiyalari (`RollingUpdate`: `maxSurge`, `maxUnavailable`, `Recreate`)

### `03-services-ingress.md` — Services va Ingress
- Pod IP dinamikligi va `Service` selector orqali load balancing
- `Ingress` controller (NGINX/Traefik) va TLS termination

### `04-config-statefulsets.md` — ConfigMaps, Secrets va StatefulSets
- Env/volume orqali config va secret uzatish
- `Deployment` vs `StatefulSet` (barqaror tarmoq nomi va PersistentVolumeClaim)

### `05-probes-shutdown.md` — Probes va Graceful Shutdown
- `readinessProbe` (trafik qabul qilishga tayyorlik) vs `livenessProbe` (deadlock restart)
- `SIGTERM` → `preStop` hook → `terminationGracePeriodSeconds`

### `06-hpa-helm.md` — Scaling va Helm
- CPU/Memory `requests` vs `limits` (OOMKill va CPU throttling)
- Horizontal Pod Autoscaler (HPA) va Helm chartlar tuzilishi
