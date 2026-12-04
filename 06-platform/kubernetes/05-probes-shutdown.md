# Bo'lim 5: Liveness, Readiness, Startup Probes va Graceful Shutdown

[← Oldingi bo'lim: ConfigMaps, Secrets va StatefulSets](04-config-statefulsets.md) | [Keyingi bo'lim: Resource Requests/Limits, HPA va Helm →](06-hpa-helm.md)

Zero-downtime deploy qilish uchun Kubernetes Podning qachon tayyor bo'lganini, qachon osilib qolganini va qachon xavfsiz yopilishini aniq bilishi kerak. Noto'g'ri yozilgan probe'lar production'da butun klasterni yiqitishi mumkin.

---

## 1. Uchta Probe va Ularning Vazifasi

| Probe | Savoli | Yiqilsa K8s nima qiladi | Nima tekshirilishi kerak |
| :--- | :--- | :--- | :--- |
| **`startupProbe`** | Ilova ishga tushib bo'ldimi? | Tugamaguncha `liveness` va `readiness` ni ushlab turadi; `failureThreshold` oshsa restart qiladi. | Ilova port ochgani / boshlang'ich yuklanish tugagani. |
| **`readinessProbe`** | Pod **hozir trafik qabul qilishga tayyormi?** | Podni Service `EndpointSlice` dan chiqaradi (trafik bermaydi), lekin **restart qilmaydi**. | DB pool, Redis ulanishi, cache warmup. |
| **`livenessProbe`** | Jarayon **tirikmi (deadlock emasmi)?** | Konteynerni **o'ldirib restart qiladi**. | Faqat jarayonning o'zi event loop / HTTP javob bera olishi (`200 OK`). |

### Eng katta xato: `livenessProbe` da tashqi servisni tekshirish

Tasavvur qiling, `livenessProbe` ham `/health` ni chaqiradi va `/health` ichida `SELECT 1` (PostgreSQL) tekshiruvi bor.
PostgreSQL ga 10 soniyalik tarmoq uzilishi bo'ldi yoki baza restart bo'lyapti. Shunda:
1. Barcha 20 ta API Podning `livenessProbe` si yiqiladi.
2. K8s barcha 20 ta API Podni `CrashLoopBackOff` qilib restart qiladi.
3. Baza qaytib kelganida 20 ta API bir vaqtda start bo'lib bazaga ulanishga tashlanadi va bazani yana yiqitadi.

**Qoida:**
- `/health/live` (`livenessProbe`): Faqat `res.status(200).json({ status: 'ok' })`. Tashqi DB/Redis ga tegmang!
- `/health/ready` (`readinessProbe`): DB va Redis ga `ping` bering. Baza o'chsa, Podlar restart bo'lmaydi, trafikni to'xtatib bazaning tiklanishini kutadi.

```yaml
containers:
  - name: api
    image: ghcr.io/org/api:v1.5.0
    ports:
      - containerPort: 3000
    startupProbe:
      httpGet:
        path: /health/live
        port: 3000
      periodSeconds: 2
      failureThreshold: 30 # Maksimal 60 soniya kutadi
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 3000
      periodSeconds: 5
      timeoutSeconds: 2
      failureThreshold: 2
    livenessProbe:
      httpGet:
        path: /health/live
        port: 3000
      periodSeconds: 10
      timeoutSeconds: 2
      failureThreshold: 3
```

---

## 2. Graceful Shutdown Jarayoni (`SIGTERM` -> `preStop` -> `terminationGracePeriodSeconds`)

Rolling update yoki scale down paytida Pod o'chirilganda sodir bo'ladigan hodisalar ketma-ketligi:

```text
t=0s: Pod "Terminating" holatiga o'tadi.
      Ikki ish PARALLEL boshlanadi:
      A) Control Plane Pod IP sini EndpointSlice dan o'chiradi
         -> kube-proxy va Ingress qoidalarni yangilaydi (1-3s oladi)
      B) Kubelet `preStop` hook ni ishga tushiradi (masalan: sleep 5)

t=5s: `preStop` tugaydi -> Kubelet konteynerga `SIGTERM` yuboradi.
      (Bu paytda barcha nodelarda tarmoq qoidalari allaqachon yangilangan,
       yangi so'rovlar boshqa Podlarga ketmoqda!)

t=6s: Ilova `SIGTERM` ni ushlab, yangi ulanishlarni yopadi,
      ishlayotgan so'rovlarni tugatadi, DB pool ni yopadi va exit(0) qiladi.

t=30s: Agar ilova hali ham tugamagan bo'lsa (`terminationGracePeriodSeconds`),
       Kubelet `SIGKILL` yuborib majburan o'ldiradi.
```

YAML konfiguratsiyasi:
```yaml
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: api
      lifecycle:
        preStop:
          exec:
            command: ["/bin/sh", "-c", "sleep 5"]
```

Eslatma: `distroless` image'da `/bin/sh` yo'q. Unda `preStop` uchun ilova ichida `/prestop` endpointi yoki kichik static binary ishlating, yoki ilovaning o'zida `SIGTERM` kelganda darhol `server.close()` qilmasdan 5 soniya kutib keyin yopish mantiqini yozing.

---

[← Oldingi bo'lim: ConfigMaps, Secrets va StatefulSets](04-config-statefulsets.md) | [Keyingi bo'lim: Resource Requests/Limits, HPA va Helm →](06-hpa-helm.md)
