# Kubernetes Interview Savollari: Architecture, Deployments & Networking (Bo'lim 1-3)

[← Interview Mundarijasi](00-index.md) | [Keyingi: Config, Probes, Shutdown & HPA →](04-probes-scaling.md)

---

### 1. `[Junior+]` Kubernetes Control Plane va Worker Node dagi asosiy komponentlar nima ish qiladi?

**Javob:**
**Control Plane:**
- `kube-apiserver`: Yagona REST API kirish nuqtasi, barcha komponentlar faqat u bilan gaplashadi.
- `etcd`: Klasterning butun holatini saqlaydigan key-value baza.
- `kube-scheduler`: Yangi Podlar uchun resurs va qoidalarga qarab mos worker node tanlaydi.
- `kube-controller-manager`: Kerakli holatni (desired state) ushlab turuvchi kontrollerlar (ReplicaSet, Node, EndpointSlice).

**Worker Node:**
- `kubelet`: Node agenti, `containerd` orqali Podlarni ishga tushiradi va probe'larni tekshiradi.
- `kube-proxy`: `iptables`/`IPVS` orqali Service trafikini Podlarga yo'naltiradi.
- `containerd`: Konteyner runtime.

---

### 2. `[Middle]` `kubectl get pods` da `CrashLoopBackOff` va `Pending` holatlari nimani bildiradi va qanday debug qilinadi?

**Javob:**
- **`Pending`:** Pod hali birorta node'ga joylashtirilmagan. Sababi klasterda CPU/RAM yetishmasligi, `nodeSelector`/`affinity` mos kelmasligi yoki PVC ulanmayotgani bo'lishi mumkin. `kubectl describe pod` dagi `Events` qismidan ko'rinadi.
- **`CrashLoopBackOff`:** Konteyner ishga tushib, xato bilan yiqilyapti va K8s uni qayta-qayta restart qilyapti. Sababini `kubectl logs <pod> --previous` va `kubectl describe pod` bilan aniqlanadi (kod xatosi, noto'g'ri ENV, `livenessProbe` yiqilishi).

---

### 3. `[Middle+]` `Deployment` da `maxSurge: 1` va `maxUnavailable: 0` nima beradi?

**Javob:**
Zero-downtime RollingUpdate ni kafolatlaydi. `maxUnavailable: 0` tufayli K8s avval bitta yangi Pod yaratadi (`maxSurge: 1` bunga ruxsat beradi), uning `readinessProbe` si `OK` bo'lishini kutadi va shundan keyingina bitta eski Podni o'chiradi. Agar yangi versiya yiqilsa, eski Podlar o'chirilmaydi va trafik uzilmaydi.

---

### 4. `[Middle]` `ClusterIP`, `NodePort`, `LoadBalancer` va `Ingress` ning farqi nima?

**Javob:**
- `ClusterIP`: Faqat klaster ichidagi Podlar orasida aloqa uchun ichki IP/DNS.
- `NodePort`: Har bir node'da 30000-32767 oralig'ida port ochadi.
- `LoadBalancer`: Bulut provayderda tashqi IP li L4 load balancer yaratadi.
- `Ingress`: HTTP/HTTPS (L7) routing (domen, URL path bo'yicha) va TLS termination qiladi. Odatda bitta `LoadBalancer` ortida Ingress Controller (NGINX/Traefik) turadi va trafikni ichki `ClusterIP` Service larga tarqatadi.

---

### 5. `[Senior]` Pod IP lari doim o'zgarib tursa, Service trafikni qanday qilib to'g'ri Podga yuboradi?

**Javob:**
`Service` dagi `selector` ga mos keladigan va `readinessProbe` dan o'tgan barcha Pod IP lari `EndpointSlice` obyektida saqlanadi. Har bir worker node'dagi `kube-proxy` `EndpointSlice` o'zgarishlarini kuzatib boradi va node'ning `iptables` (yoki `IPVS`) qoidalarini yangilaydi. So'rov Service Virtual IP siga kelganda, kernel darajasida tirik Pod IP laridan biriga DNAT qilinadi.

---

[← Interview Mundarijasi](00-index.md) | [Keyingi: Config, Probes, Shutdown & HPA →](04-probes-scaling.md)
