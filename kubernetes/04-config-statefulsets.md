# Bo'lim 4: ConfigMaps, Secrets va StatefulSets (DB/Brokerlar Uchun)

[← Oldingi bo'lim: Services va Ingress](03-services-ingress.md) | [Keyingi bo'lim: Probes va Graceful Shutdown →](05-probes-shutdown.md)

Konfiguratsiyani Docker image ichiga qotirib qo'yish ("hardcode") mumkin emas: bitta image ham staging'da, ham production'da ishlashi kerak. Shuningdek, stateless API lar bilan birga stateful tizimlar (PostgreSQL, Redis, Kafka) ni K8s da qanday saqlashni bilish muhim.

---

## 1. ConfigMap va Secret

- **`ConfigMap`**: Ochiq konfiguratsiyalar (`LOG_LEVEL=info`, `REDIS_HOST=redis`, `nginx.conf` fayli).
- **`Secret`**: Parollar, JWT kalitlar, TLS sertifikatlar.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
  namespace: prod
data:
  LOG_LEVEL: "info"
  PORT: "3000"
---
apiVersion: v1
kind: Secret
metadata:
  name: api-secrets
  namespace: prod
type: Opaque
stringData:
  DATABASE_URL: "postgres://app:supersecret@pg-0.pg-headless:5432/appdb"
  JWT_SECRET: "change-me-in-vault"
```

Diqqat: `Secret` ichidagi qiymatlar faqat `base64` kodlangan (shifrlanmagan). Git reposiga `Secret` YAML ni ochiq commit qilmang! Production'da **External Secrets Operator** (AWS Secrets Manager / HashiCorp Vault dan tortadi) yoki **Sealed Secrets** ishlatiladi.

### Podga uzatishning 2 usuli:

1. **Environment variables (`envFrom`):**
   Qulay, lekin ConfigMap/Secret yangilanganda ishlayotgan Poddagi ENV **avtomatik yangilanmaydi** (Pod restart kerak).
2. **Volume mount (`volumes`):**
   Config fayl sifatida ulash (`/etc/config/app.json`). ConfigMap yangilanganda K8s 1 daqiqa ichida faylni Pod ichida ham yangilaydi (dastur faylni qayta o'qiy olsa, restart shart emas).

---

## 2. Deployment vs StatefulSet

`Deployment` stateless ilovalar uchun: barcha Podlar bir-birining nusxasi, nomlari tasodifiy (`api-7d9f8b-x2k9p`), istalgan tartibda o'chirilishi mumkin va bitta umumiy diskka muhtoj emas.

`StatefulSet` esa PostgreSQL, Kafka, ZooKeeper, ClickHouse kabi **stateful** tizimlar uchun:

| Xususiyat | `Deployment` | `StatefulSet` |
| :--- | :--- | :--- |
| **Pod nomlari** | Tasodifiy (`api-7d9f8b-x2k9p`) | Tartibli va barqaror (`pg-0`, `pg-1`, `pg-2`) |
| **Tarmoq DNS** | Umumiy Service orqali load balance | Har bir Podga alohida DNS (`pg-0.pg-headless`) |
| **Storage (PVC)** | Hamma Pod bitta PVC ni bo'lishadi (yoki yo'q) | Har bir Podga **o'zining shaxsiy PVC** si (`data-pg-0`, `data-pg-1`) |
| **Ishga tushish tartibi** | Parallel | Ketma-ket (`0` -> `1` -> `2`), o'chirishda teskari (`2` -> `1` -> `0`) |

---

## 3. StatefulSet + Headless Service + PVC Namunasi

StatefulSet uchun `clusterIP: None` bo'lgan **Headless Service** kerak bo'ladi:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: pg-headless
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: pg
spec:
  serviceName: "pg-headless"
  replicas: 2
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - containerPort: 5432
          volumeMounts:
            - name: pgdata
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: pgdata
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3
        resources:
          requests:
            storage: 50Gi
```

Agar `pg-0` Pod o'chsa va boshqa node'da qayta yaralsa ham, K8s unga aynan `pg-0` nomini va oldingi `pgdata-pg-0` diskini qayta ulab beradi.

*(Amaliy maslahat: agar imkon bo'lsa, production DB ni K8s ichida o'zingiz StatefulSet da saqlagandan ko'ra Managed DB (RDS/CloudSQL) yoki maxsus Operatorlar (CloudNativePG/Strimzi) ishlatish ancha xavfsizroq.)*

---

[← Oldingi bo'lim: Services va Ingress](03-services-ingress.md) | [Keyingi bo'lim: Probes va Graceful Shutdown →](05-probes-shutdown.md)
