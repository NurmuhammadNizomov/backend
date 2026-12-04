# Bo'lim 1: K8s Arxitekturasi — Control Plane, Nodes, Kubelet va etcd

[← Mundarija](00-index.md) | [Keyingi bo'lim: Pods va Deployments →](02-pods-deployments.md)

Kubernetes (K8s) deklarativ orkestratsiya tizimi. Siz unga "qanday qadamlar bajarishni" emas, "oxirgi holat qanday bo'lishi kerakligini" (masalan, `orders-api` dan 3 ta nusxa ishlab tursin) YAML orqali aytasiz. Control Plane doimiy ravishda joriy holatni (current state) kerakli holatga (desired state) tenglashtirib turadi (**Reconciliation Loop**).

---

## 1. Umumiy Arxitektura

```text
+-------------------------------------------------------+
|                    CONTROL PLANE                      |
|                                                       |
|  kubectl ---> [ kube-apiserver ] <---> [ etcd ]       |
|                   ^        ^                          |
|                   |        |                          |
|     [ kube-scheduler ]  [ kube-controller-manager ]   |
+-------------------+-----------------------------------+
                    | (Watch / API calls)
        +-----------+-----------+
        v                       v
+-----------------+     +-----------------+
|  WORKER NODE 1  |     |  WORKER NODE 2  |
| - kubelet       |     | - kubelet       |
| - kube-proxy    |     | - kube-proxy    |
| - containerd    |     | - containerd    |
|   [Pod] [Pod]   |     |   [Pod] [Pod]   |
+-----------------+     +-----------------+
```

---

## 2. Control Plane Komponentlari

Control Plane klaster miyasi hisoblanadi (managed K8s da, masalan EKS/GKE/AKS da bulut provayder boshqaradi):

1. **`kube-apiserver`**: Klasterning yagona kirish nuqtasi (REST API). `kubectl`, node'lardagi `kubelet` va boshqa barcha komponentlar faqat `kube-apiserver` bilan gaplashadi. Autentifikatsiya, avtorizatsiya (RBAC) va validatsiya shu yerda o'tadi.
2. **`etcd`**: Taqsimlangan (distributed), Raft konsensusiga asoslangan key-value baza. Klasterning **butun holati** (barcha Pod, Deployment, Secret, Service ma'lumotlari) shu yerda saqlanadi. `etcd` ga faqat `kube-apiserver` murojaat qiladi. Agar `etcd` backup qilinmasa va yo'qolsa, klaster holati tiklanmaydi.
3. **`kube-scheduler`**: Yangi yaratilgan, lekin hali birorta node'ga biriktirilmagan (`nodeName` bo'sh) Podlarni kuzatadi. Node'lardagi bo'sh CPU/RAM, `affinity`/`anti-affinity`, `taints`/`tolerations` larni hisoblab, Pod uchun eng mos node'ni tanlaydi.
4. **`kube-controller-manager`**: Ichida o'nlab alohida kontrollerlar (ReplicaSet controller, Node controller, EndpointSlice controller) ishlaydi. Masalan, bitta node o'chsa, Node controller 5 daqiqadan keyin undagi Podlarni boshqa node'ga ko'chirishni boshlaydi.

---

## 3. Worker Node Komponentlari

Asosiy dasturlar (Podlar) ishlaydigan serverlar:

1. **`kubelet`**: Har bir worker node'da ishlaydigan asosiy agent. U `kube-apiserver` dan "shu node'da falon Podlar ishlashi kerak" degan spetsifikatsiyani oladi, konteyner runtime orqali ularni ishga tushiradi, `livenessProbe`/`readinessProbe` larni tekshiradi va holatini API serverga qaytaradi.
2. **Container Runtime (`containerd` / `CRI-O`)**: Konteyner image'larini tortib olish (pull) va CRI (Container Runtime Interface) orqali `runc` yordamida konteynerni ishga tushirish uchun javobgar. (Eslatma: K8s v1.24 dan beri `dockershim` olib tashlangan, ya'ni K8s Docker daemon'ni emas, to'g'ridan-to'g'ri `containerd` ni ishlatadi).
3. **`kube-proxy`**: Har bir node'da tarmoq qoidalarini (`iptables` yoki `IPVS`) boshqaradi. `Service` ga kelgan trafikni jonli Pod IP lariga yo'naltiradi (load balancing).

---

## 4. `kubectl apply` Qanday Ishlaydi? (Qadam-baqadam)

Siz `kubectl apply -f deployment.yaml` buyrug'ini berganingizda:
1. `kubectl` YAML ni `kube-apiserver` ga yuboradi. API server uni tekshirib `etcd` ga yozadi.
2. **Deployment Controller** yangi Deployment ni ko'rib, **ReplicaSet** yaratadi.
3. **ReplicaSet Controller** `replicas: 3` ekanini ko'rib, 3 ta Pod obyektini yaratadi (`Pending` holatda, `nodeName` yo'q).
4. **`kube-scheduler`** `nodeName` siz Podlarni ko'rib, resurslarga qarab Node-1 va Node-2 ga taqsimlaydi.
5. Node-1 va Node-2 dagi **`kubelet`** lar o'ziga biriktirilgan Podni ko'rib, `containerd` ga image'ni pull qilish va konteynerni ishga tushirish buyrug'ini beradi.
6. Konteyner ishga tushgach `kubelet` holatni `Running` deb yangilaydi.

---

[← Mundarija](00-index.md) | [Keyingi bo'lim: Pods va Deployments →](02-pods-deployments.md)
