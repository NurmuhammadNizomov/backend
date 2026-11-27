# Bo'lim 3: Services (ClusterIP, NodePort, LoadBalancer) va Ingress

[← Oldingi bo'lim: Pods va Deployments](02-pods-deployments.md) | [Keyingi bo'lim: ConfigMaps, Secrets va StatefulSets →](04-config-statefulsets.md)

Podlar doim o'lib-tirilib turadi va har safar yangi IP manzil oladi. Boshqa servis Pod IP sini kodga yozib qo'ya olmaydi. Shu muammoni `Service` hal qiladi: u `label selector` orqali tirik va `Ready` bo'lgan Podlarni topadi va ularga yagona barqaror ichki DNS nomi hamda Virtual IP (VIP) beradi.

---

## 1. Service Turlari

| Turi | Vazifasi | Qachon ishlatiladi |
| :--- | :--- | :--- |
| **`ClusterIP`** (default) | Faqat klaster ichidan ko'rinadigan ichki IP va DNS (`orders-svc.prod.svc.cluster.local`). | Barcha ichki mikroservislar, DB lar va Ingress ortidagi API lar. |
| **`NodePort`** | Har bir worker node'ning tashqi IP sida ma'lum portni (`30000-32767`) ochadi. | Lokal test (Minikube/Kind) yoki o'z balanseringiz ortida. Production'da to'g'ridan-to'g'ri tavsiya etilmaydi. |
| **`LoadBalancer`** | Bulut provayderda (AWS NLB/ALB, GCP LB) tashqi public IP bilan Load Balancer yaratadi. | Ingress Controller'ga tashqi trafik kiritish yoki TCP/gRPC servisni to'g'ridan-to'g'ri chiqarish. |
| **`ExternalName`** | Tashqi domen uchun DNS CNAME alias beradi. | Klasterdan tashqaridagi RDS/Managed DB ga klaster ichki nomi bilan ulanish. |

---

## 2. Service va EndpointSlice Qanday Ishlaydi?

```yaml
apiVersion: v1
kind: Service
metadata:
  name: users-svc
  namespace: prod
spec:
  type: ClusterIP
  selector:
    app: users-api
  ports:
    - name: http
      port: 80         # Service ga murojaat qilinadigan port
      targetPort: 3000 # Pod ichidagi konteyner porti
```

`Service` yaratilganda, klasterdagi `EndpointSlice` kontrolleri `app: users-api` label'iga ega va `readinessProbe` dan o'tgan barcha Podlarning IP larini ro'yxatga oladi. Har bir node'dagi `kube-proxy` bu ro'yxatni `iptables`/`IPVS` ga yozadi.

Boshqa Pod (masalan `orders-api`) `http://users-svc` ga so'rov yuborganda:
- Bir xil namespace'da bo'lsa: `http://users-svc` yetarli.
- Boshqa namespace'da bo'lsa: `http://users-svc.prod.svc.cluster.local`.

Tekshirish:
```bash
kubectl get endpointslices -l kubernetes.io/service-name=users-svc -n prod
```

---

## 3. Ingress Controller va TLS Termination

Har bir mikroservis uchun alohida `LoadBalancer` ochish qimmat (har bir AWS LB pul turadi) va boshqarish qiyin. Buning o'rniga bitta `LoadBalancer` ortiga **Ingress Controller** (masalan `ingress-nginx` yoki `traefik`) qo'yiladi.

Ingress ikki qismdan iborat:
1. **Ingress Controller:** Klasterda ishlaydigan haqiqiy reverse proxy Podlari (NGINX/Envoy/Traefik).
2. **Ingress Resource:** Routing qoidalarini (qaysi domen/path qaysi Service'ga borishi) belgilovchi YAML.

To'liq `Ingress` YAML (NGINX + Let's Encrypt TLS):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api-gateway
  namespace: prod
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/limit-rps: "50"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.mysite.uz
      secretName: api-mysite-tls
  rules:
    - host: api.mysite.uz
      http:
        paths:
          - path: /users
            pathType: Prefix
            backend:
              service:
                name: users-svc
                port:
                  number: 80
          - path: /orders
            pathType: Prefix
            backend:
              service:
                name: orders-svc
                port:
                  number: 80
```

Bu yerda TLS/HTTPS shifrlash Ingress darajasida tugaydi (**TLS termination**), ichki `users-svc` va `orders-svc` ga esa oddiy HTTP bilan boradi (yoki service mesh bilan mTLS qilinadi). `cert-manager` esa `api-mysite-tls` sertifikatini avtomatik olib, muddati tugashidan oldin yangilab turadi.

---

[← Oldingi bo'lim: Pods va Deployments](02-pods-deployments.md) | [Keyingi bo'lim: ConfigMaps, Secrets va StatefulSets →](04-config-statefulsets.md)
