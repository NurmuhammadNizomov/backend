# Kubernetes Kursi

> Konteynerlarni orkestratsiya qilish, autoscaling va zero-downtime deploy bo'yicha amaliy qo'llanma.

---


## Avval shu yerdan boshlang

Oldindan kerak: Docker image/container, networking, health check va deployment asoslari. Bu birinchi deploy mavzusi emas; ko‘p workload boshqarish ehtiyoji tug‘ilganda boshlang.

## Mundarija

### QISM 1: ASOSIY RESURSLAR VA TARMOQ
- [Bo'lim 1: K8s Arxitekturasi — Control Plane, Nodes, Kubelet va etcd](01-architecture.md)
- [Bo'lim 2: Pods, ReplicaSets va Deployments (Rolling Update & Rollback)](02-pods-deployments.md)
- [Bo'lim 3: Services (ClusterIP, NodePort, LoadBalancer) va Ingress](03-services-ingress.md)

### QISM 2: KONFIGURATSIYA, BARQARORLIK VA SCALING
- [Bo'lim 4: ConfigMaps, Secrets va StatefulSets (DB/Brokerlar uchun)](04-config-statefulsets.md)
- [Bo'lim 5: Liveness, Readiness, Startup Probes va Graceful Shutdown](05-probes-shutdown.md)
- [Bo'lim 6: Resource Requests/Limits, HPA va Helm Asoslari](06-hpa-helm.md)

### INTERVIEW
- [Interview Savollari](interview/00-index.md)
