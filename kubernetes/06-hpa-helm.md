# Bo'lim 6: Resource Requests/Limits, HPA va Helm Asoslari

[← Oldingi bo'lim: Probes va Graceful Shutdown](05-probes-shutdown.md) | [Interview Savollari →](interview/00-index.md)

Resource chegaralari qo'yilmagan Podlar bitta serverdagi barcha xotirani yeb qo'yib, qo'shni Podlarni ham yiqitadi. Bundan tashqari, `requests` siz Horizontal Pod Autoscaler (HPA) umuman ishlamaydi.

---

## 1. `requests` vs `limits`

| Tushuncha | Ma'nosi | K8s uni qayerda ishlatadi |
| :--- | :--- | :--- |
| **`requests`** | Podga **kafolatlangan** minimal resurs. | `kube-scheduler` Podni qaysi node'ga joylashtirishni shu qiymatga qarab hisoblaydi. HPA foizni shu qiymatga nisbatan oladi. |
| **`limits`** | Pod olishi mumkin bo'lgan **maksimal** chegara. | `kubelet` cgroups ga yozadi (`cpu.max`, `memory.max`). |

```yaml
resources:
  requests:
    cpu: "250m"     # 0.25 CPU core
    memory: "256Mi"
  limits:
    cpu: "1000m"    # 1.0 CPU core (yoki umuman qo'ymaslik ham mumkin)
    memory: "512Mi"
```

### Muhim farq: Memory OOMKill vs CPU Throttling

1. **Memory limitdan oshsa:** Xotira siqilmaydi (uncompressible resource). Kernel jarayonni darhol `SIGKILL` (`OOMKilled`, Exit 137) bilan o'ldiradi. Shu sababli production'da ko'pincha memory `requests == limits` qilib qo'yiladi (QoS class: `Guaranteed`), kutilmagan node OOM dan qochish uchun.
2. **CPU limitdan oshsa:** Jarayon o'ldirilmaydi, lekin cgroups **CPU throttling** qiladi (keyingi 100ms davrgacha to'xtatib turadi). Node.js yoki Go kabi ko'p oqimli/GC li tillarda past `cpu.limits` (masalan `200m`) qo'yish P99 latency ni keskin oshirib yuborishi mumkin. Ko'p jamoalar `cpu.requests` ni aniq belgilab, `cpu.limits` ni umuman qo'ymaydi yoki yetarlicha baland qo'yadi.

---

## 2. Horizontal Pod Autoscaler (HPA)

HPA `metrics-server` dan Podlarning CPU/RAM yuklamasini o'qib, `replicas` sonini avtomatik boshqaradi:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: orders-api-hpa
  namespace: prod
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: orders-api
  minReplicas: 3
  maxReplicas: 20
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300 # Trafik tushgach 5 daqiqa kutib keyin kamaytiradi (flapping oldini olish)
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Qanday hisoblaydi?
Agar `cpu.requests = 200m` va joriy o'rtacha yuklama `280m` (140%) bo'lsa, target `70%` ga tushirish uchun HPA `replicas` sonini 2 barobar oshiradi.

---

## 3. Helm Asoslari (Kubernetes Package Manager)

Har bir muhit (`dev`, `staging`, `prod`) va har bir mikroservis uchun o'nlab YAML fayllarni copy-paste qilish xatolarga olib keladi. **Helm** K8s YAML larini shablon (Go templates) va `values.yaml` orqali boshqaradi.

Helm chart tuzilishi:
```text
my-service-chart/
├── Chart.yaml          # Chart nomi va versiyasi
├── values.yaml         # Standart parametrlar
├── values-prod.yaml    # Production uchun override parametrlar
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    └── hpa.yaml
```

`templates/deployment.yaml` dan parcha:
```yaml
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

CI/CD da deploy qilish:
```bash
helm upgrade --install orders-api ./my-service-chart \
  --namespace prod \
  --create-namespace \
  -f ./my-service-chart/values-prod.yaml \
  --set image.tag=sha-a1b2c3d \
  --atomic \
  --timeout 5m
```
`--atomic` flagi juda foydali: agar deploy muvaffaqiyatsiz tugasa (masalan Pod `CrashLoopBackOff` bo'lsa), Helm avtomatik ravishda oldingi ishlayotgan release'ga rollback qiladi.

---

[← Oldingi bo'lim: Probes va Graceful Shutdown](05-probes-shutdown.md) | [Interview Savollari →](interview/00-index.md)
