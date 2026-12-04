# Bo'lim 3: Region/AZ, VPC, Route 53, CloudFront, Load Balancing va Firewalls

AWS tarmoq arxitekturasi yuqori mavjudlik (High Availability), trafik izolyatsiyasi va foydalanuvchiga eng yaqin nuqtadan xizmat ko'rsatishga qurilgan.

---

## 1. AWS Region va Availability Zone (AZ)

- **Availability Zone (AZ)**: Bitta yoki bir nechta jismoniy data-markazlardan iborat mustaqil nuqta (alohida elektr ta'minoti, sovutish va tarmoqqa ega).
- **AWS Region**: Bir-biridan geografik masofada joylashgan, lekin past kechikishli tezkor optik tolalar bilan ulangan bir nechta Availability Zone lar to'plami (masalan, `eu-central-1` Frankfurtda 3 ta AZ mavjud).

**High Availability qanday ta'minlanadi?** VM va ma'lumotlar bazasini bitta Region ichidagi kamida 2 ta turli AZ ga joylashtirish orqali. Agar bitta data-markazda (AZ da) elektr yoki yong'in tufayli uzilish bo'lsa, ikkinchi AZ dagi serverlar mijoz so'rovlariga xizmat ko'rsatishda davom etadi.

---

## 2. VPC (Virtual Private Cloud) va Subnetlar

**VPC** — bu AWS buluti ichida faqat sizning akkauntingiz uchun mantiqan izolyatsiya qilingan shaxsiy virtual tarmoq. Uning ichida:
- Private IP diapazoni (**CIDR block**, masalan `10.0.0.0/16`)
- **Subnets** (Public subnet — Internet Gateway ga chiqishi bor; Private subnet — faqat ichki/NAT orqali chiqadi)
- **Route Tables** va **Internet Gateway (IGW)** / **NAT Gateway**
- **Security Groups** va **Network ACLs** ni o'zingiz sozlaysiz.

**Bitta VPC da nechta Subnet bo'lishi mumkin?** Default holatda bitta VPC da **200 ta** gacha subnet yaratish mumkin (bu AWS soft quota bo'lib, zarurat tug'ilganda AWS Support orqali oshirish mumkin).

---

## 3. Route 53 va CloudFront Geo-Targeting

### Amazon Route 53 qanday qilib yuqori mavjudlik va past kechikish (Low Latency) beradi?
1. **Globally Distributed DNS Servers (Anycast)**: AWS dunyo bo'ylab tarqalgan DNS serverlarga ega. Istalgan mamlakatdagi mijozning DNS so'rovi o'ziga eng yaqin Edge DNS serverga boradi.
2. **Health Checks & Failover**: Route 53 backend endpointlarning holatini tekshirib turadi; bitta region ishdan chiqsa trafikni avtomatik zaxira regionga yo'naltiradi.
3. **Latency-Based & Geolocation Routing**: Foydalanuvchi qaysi mintaqadan kirsa (masalan, Osiyodan — Singapur, AQShdan — Oregon), so'rov eng kam ping beradigan data-markazga yuboriladi.

### CloudFront Geo-Targeting (Geo-Restriction / Customization)
**CloudFront** (AWS CDN) foydalanuvchining IP manzili asosida qaysi davlatdan kirayotganini aniqlaydi va backendga `CloudFront-Viewer-Country` HTTP headerini uzatadi. Shu asosda foydalanuvchining joylashuviga mos kontent (til, valyuta, mahalliy yangiliklar) berish yoki ma'lum davlatlar uchun kirishni cheklash mumkin.

---

## 4. Load Balancing va Connection Draining (Deregistration Delay)

Load Balancer (ALB / NLB / eski Classic ELB) ortidagi EC2 instance yangilanayotganda (deploy) yoki auto-scaling sababli o'chirilayotganda, o'sha soniyada u bilan faol ishlayotgan so'rovlar (in-flight requests) bo'lishi mumkin.

**Connection Draining** (zamonaviy ALB/NLB Target Group larda nomi **Deregistration Delay**) yoqilgan bo'lsa:
1. Load Balancer chiquvchi (o'chirilayotgan) instance ga **yangi so'rov yuborishni darhol to'xtatadi**.
2. Lekin allaqachon boshlanib qolgan joriy so'rovlarni belgilangan vaqt (masalan, 300 soniya) ichida **tugatib olishiga ruxsat beradi**.
3. Shundan keyingina instance o'chiriladi. Aks holda mijozlarga darhol `502 Bad Gateway` / uzilish xatolari qaytadi.

---

## 5. Stateful vs Stateless Firewall (Security Group vs NACL)

AWS VPC da ikki darajali firewall bor:

| Xususiyat | Security Group (Stateful) | Network ACL (Stateless) |
|---|---|---|
| **Daraja** | Instance / ENI darajasida | Subnet darajasida |
| **Qoida holati (State)** | **Stateful**: Kiruvchi (Inbound) trafikga ruxsat bersangiz (masalan Port 443), uning javobi (Outbound) **avtomatik** ruxsat etiladi | **Stateless**: Inbound ham, Outbound ham **alohida** qoida bilan ruxsat etilishi shart (javob uchun ephemeral portlar 1024-65535 ochilishi kerak) |
| **Ruxsat / Taqiq** | Faqat `Allow` qoidalari | Ham `Allow`, ham `Deny` qoidalari (IP bloklash uchun qulay) |
| **Tekshirish tartibi** | Barcha qoidalar birgalikda baholanadi | Raqam tartibi bo'yicha (past raqamdan yuqoriga) birinchi mos kelgani ishlaydi |

---

**Keyingi bo'lim:** [04-iam-monitoring-cloud-models.md](04-iam-monitoring-cloud-models.md) — Cloud Modellari, AWS IAM, Federated Access, CloudWatch va Flow Logs.
