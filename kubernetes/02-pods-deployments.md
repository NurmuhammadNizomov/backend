# Bo'lim 2: Pods, ReplicaSets va Deployments (Rolling Update & Rollback)

[← Oldingi bo'lim: K8s Arxitekturasi](01-architecture.md) | [Keyingi bo'lim: Services va Ingress →](03-services-ingress.md)

Kubernetes'da hech qachon to'g'ridan-to'g'ri yakka `Pod` yaratilmaydi (faqat debug dan tashqari). Sababi yakka Pod o'lsa yoki node o'chsa, uni hech kim qayta yaratmaydi. Production'da Podlar doim `Deployment` orqali boshqariladi.

---

## 1. Pod Hayot Sikli (Lifecycle)

Pod ichidagi konteynerlar holati `kubectl get pods` da ko'rinadi:

| Holat (Status) | Nimani anglatadi | Asosiy sababi |
| :--- | :--- | :--- |
| **`Pending`** | Pod yaratildi, lekin hali ishga tushmadi | Klasterda bo'sh CPU/RAM yetmayapti (Scheduler node topolmayapti) yoki image yuklanmoqda. |
| **`ContainerCreating`** | Node tanlandi, konteyner yig'ilmoqda | Image pull qilinmoqda yoki Volume/ConfigMap ulanmoqda. |
| **`Running`** | Kamida bitta konteyner ishlamoqda | Normal holat (lekin `READY 0/1` bo'lsa, `readinessProbe` hali o'tmagan). |
| **`CrashLoopBackOff`** | Konteyner ishga tushib, darhol xato bilan yiqilmoqda | Ilova kodi xatosi, noto'g'ri ENV/DB parol, port band, `livenessProbe` yiqilishi. K8s qayta ishga tushirish orasini 10s, 20s, 40s ... 5m gacha cho'zadi. |
| **`OOMKilled`** | Exit code `137` bilan o'ldirildi | Konteyner `resources.limits.memory` dan oshib ketdi. |
| **`ImagePullBackOff`** | Docker image'ni tortib bo'lmadi | Image nomi/tegi xato yoki private registry uchun `imagePullSecrets` yo'q. |

Debug qilish buyruqlari:
```bash
# Sababini ko'rish (Events bo'limi eng muhimi)
kubectl describe pod orders-api-7d9f8b-x2k9p

# Qulagan oldingi konteynerning logini ko'rish
kubectl logs orders-api-7d9f8b-x2k9p --previous
```

---

## 2. Deployment va Rolling Update Strategiyasi

`Deployment` tagida `ReplicaSet` yaratadi. Har safar image versiyasini o'zgartirganingizda (masalan `v1.0` -> `v1.1`), Deployment yangi `ReplicaSet` ochadi va trafikni asta-sekin eskidan yangiga o'tkazadi.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-api
  namespace: prod
spec:
  replicas: 4
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: payment-api
  template:
    metadata:
      labels:
        app: payment-api
    spec:
      containers:
        - name: api
          image: ghcr.io/org/payment-api:v1.2.0
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
```

### `maxSurge` va `maxUnavailable` qanday ishlaydi?

Yuqoridagi misolda `replicas: 4`, `maxSurge: 1`, `maxUnavailable: 0`:
1. K8s avval **1 ta yangi Pod** yaratadi (jami 5 ta Pod bo'ladi, `maxSurge: 1` bunga ruxsat beradi).
2. Yangi Podning `readinessProbe` si `200 OK` qaytarmaguncha, eski Podlardan birortasi ham o'chirilmaydi!
3. Yangi Pod tayyor bo'lgach, **1 ta eski Pod** o'chiriladi (`maxUnavailable: 0` bo'lgani uchun doim kamida 4 ta tayyor Pod ishlab turadi).
4. Shu jarayon barcha 4 ta Pod yangilanmaguncha davom etadi.

Agar yangi versiya (`v1.2.0`) bug tufayli `CrashLoopBackOff` ga tushsa va `readinessProbe` dan o'tmasa, RollingUpdate **to'xtab qoladi**, eski 4 ta Pod esa trafikni qabul qilishda davom etadi (sayt yiqilmaydi).

### `Recreate` strategiyasi

```yaml
strategy:
  type: Recreate
```
Avval barcha eski Podlarni o'chirib, keyin yangilarini yaratadi. Downtime bo'ladi. Faqat bir vaqtda ikkita nusxasi ishlay olmaydigan ilovalar (masalan, `ReadWriteOnce` diskni band qiladigan monolit yoki eski worker) uchun ishlatiladi.

---

## 3. Rollback Qilish

Agar deploy dan keyin xatolik aniqlansa, `revisionHistoryLimit` saqlab qolgan oldingi ReplicaSet ga bir soniyada qaytish mumkin:

```bash
# Deploy tarixini ko'rish
kubectl rollout history deployment/payment-api -n prod

# Bitta oldingi versiyaga qaytarish
kubectl rollout undo deployment/payment-api -n prod

# Aniq bir revision ga qaytarish
kubectl rollout undo deployment/payment-api -n prod --to-revision=3

# Jarayon holatini kuzatish
kubectl rollout status deployment/payment-api -n prod
```

---

[← Oldingi bo'lim: K8s Arxitekturasi](01-architecture.md) | [Keyingi bo'lim: Services va Ingress →](03-services-ingress.md)
