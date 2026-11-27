# Bo'lim 9: Kubernetes Asoslari Backendchi Uchun — Pods, Deployments, Probes

[← Oldingi bo'lim: Runtime Production](08-runtime-production.md) | [Interview Savollari →](interview/00-index.md)

Bitta serverda `docker compose` yetarli, lekin server ishdan chiqsa butun xizmat to'xtaydi. Bir nechta serverda konteynerlarni boshqarish, avtomatik qayta tiklash, scaling va zero-downtime deploy uchun **Kubernetes (K8s)** ishlatiladi. Bu bo'lim backend dasturchi kundalik ishida bilishi shart bo'lgan asosiy K8s obyektlarini qamrab oladi.

*(K8s arxitekturasi, StatefulSet, HPA va Helm chuqurroq tarzda alohida [Kubernetes kursida](../kubernetes/00-index.md) yoritilgan.)*

---

## 1. Pod, Deployment, Service va Ingress

- **Pod:** Kubernetes'dagi eng kichik boshqariladigan birlik. Odatda bitta asosiy konteyner (ba'zan yonida bitta sidecar konteyner) saqlaydi. Podlar vaqtinchalik: o'lsa qayta tiklanmaydi, o'rniga yangi Pod va yangi IP beriladi.
- **Deployment:** Podlarning kerakli sonini (`replicas: 3`) ushlab turadi va yangi versiyaga zero-downtime (**RollingUpdate**) bilan o'tkazadi.
- **Service:** Podlar IP si doim o'zgargani uchun ularga barqaror ichki DNS nomi va load balancer beradi (`ClusterIP`, `NodePort`, `LoadBalancer`).
- **Ingress:** Tashqi HTTP/HTTPS trafikni domen va URL path bo'yicha ichki Service larga yo'naltiradi (SSL/TLS termination ham shu yerda bo'ladi).

To'liq `Deployment` + `Service` + `Ingress` namunasi:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  labels:
    app: orders-api
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: api
          image: ghcr.io/org/orders-api:v1.4.2
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "100m"
              memory: "256Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          envFrom:
            - configMapRef:
                name: orders-config
            - secretRef:
                name: orders-secret
---
apiVersion: v1
kind: Service
metadata:
  name: orders-api-svc
spec:
  type: ClusterIP
  selector:
    app: orders-api
  ports:
    - port: 80
      targetPort: 3000
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: orders-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.uz
      secretName: orders-tls
  rules:
    - host: api.example.uz
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: orders-api-svc
                port:
                  number: 80
```

---

## 2. `livenessProbe`, `readinessProbe` va `startupProbe`

Kubelet konteyner holatini 3 xil probe orqali tekshiradi:

1. **`startupProbe`**: Dastur uzoq ishga tushadigan bo'lsa (masalan katta cache yuklash), u tayyor bo'lguncha `livenessProbe` va `readinessProbe` ni to'xtatib turadi.
2. **`readinessProbe`**: Pod **trafik qabul qilishga tayyormi?** Agar muvaffaqiyatsiz bo'lsa, K8s Podni Service endpointlaridan chiqarib tashlaydi (trafik yubormaydi), lekin konteynerni restart qilmaydi. Masalan, DB ulanishi uzilsa `/health/ready` 503 qaytaradi.
3. **`livenessProbe`**: Pod **tirikmi yoki deadlock ga tushdimi?** Agar muvaffaqiyatsiz bo'lsa, K8s konteynerni o'ldirib restart qiladi. Diqqat: `livenessProbe` da DB ni tekshirmang! Aks holda DB 5 soniyaga o'chsa, K8s barcha API podlarni restart qilib yuboradi (cascading failure).

```yaml
startupProbe:
  httpGet:
    path: /health/live
    port: 3000
  failureThreshold: 30
  periodSeconds: 2
livenessProbe:
  httpGet:
    path: /health/live
    port: 3000
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet:
    path: /health/ready
    port: 3000
  periodSeconds: 5
  failureThreshold: 2
```

---

## 3. ConfigMap, Secret, HPA va Graceful Shutdown (`preStop`)

- **`ConfigMap`**: Maxfiy bo'lmagan konfiguratsiyalar (`PORT`, `LOG_LEVEL`, `NODE_ENV`).
- **`Secret`**: Parol, API kalitlar (base64 kodlangan bo'ladi, shifrlangan emas, shuning uchun `etcd` encryption yoki External Secrets Operator kerak).
- **`HPA` (Horizontal Pod Autoscaler)**: CPU/RAM yoki custom metrikalarga qarab Podlar sonini avtomatik oshirib-kamaytiradi.

### Graceful Shutdown (`preStop` hook)

Kubernetes'da Pod o'chirilayotganda ikki ish **parallel** sodir bo'ladi:
1. Kubelet konteynerga `SIGTERM` yuboradi.
2. Control plane Pod IP sini `Endpoints` / `EndpointSlice` dan o'chiradi va `kube-proxy` iptables qoidalarini yangilaydi.

Muammo shundaki, `SIGTERM` konteynerga 1 millisekundda yetib boradi, lekin `kube-proxy` va Ingress barcha nodelarda IP ni o'chirishi uchun 1-3 soniya ketadi. Agar ilova `SIGTERM` kelishi bilan srazu yopilsa, shu 2 soniya ichida kelgan so'rovlar `502 Bad Gateway` oladi!

**Yechim:** `preStop` hook bilan `SIGTERM` dan oldin 5 soniya kutish (bu vaqtda `readinessProbe` ham o'chgan bo'ladi va yangi trafik kelmaydi):

```yaml
lifecycle:
  preStop:
    exec:
      command: ["/bin/sh", "-c", "sleep 5"]
```

---

[← Oldingi bo'lim: Runtime Production](08-runtime-production.md) | [Interview Savollari →](interview/00-index.md)
