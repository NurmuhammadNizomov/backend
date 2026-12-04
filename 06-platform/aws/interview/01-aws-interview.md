# AWS Interview Savollari (34 ta Savol)

---

### 1. EC2 nima? `[Junior+]`
**Javob:** **EC2 (Elastic Compute Cloud)** — bulutdagi virtual server (VM). Unda OS darajasida to'liq boshqaruv (root ruxsat, paket o'rnatish, tarmoq va disk tanlash) mavjud bo'lib, apparat sotib olmasdan foydalangan vaqtingizga qarab to'laysiz.

---

### 2. AWS Snowball nima uchun kerak? `[Junior+]`
**Javob:** **Snowball** — terabaytlab yoki petabaytlab ma'lumotlarni oddiy internet orqali yuklamasdan (haftalab kutmasdan), AWS yuboradigan himoyalangan jismoniy qurilmaga ko'chirib S3 ga olib kirish va chiqarish xizmati.

---

### 3. Amazon CloudWatch nima vazifa bajaradi? `[Junior+]`
**Javob:** **CloudWatch** AWS resurslarining (EC2 CPU, RDS, ELB, Lambda) metrikalari va loglarini kuzatadi. Belgilangan shartlar bajarilganda (masalan, CPU > 80%) **Alarm** ishga tushirib, xabarnoma yuboradi yoki Auto Scaling ni tetiklaydi.

---

### 4. Elastic Transcoder nima (va hozir uning o'rnida nima ishlatiladi)? `[Junior+]`
**Javob:** **Elastic Transcoder** — S3 dagi video fayllarning formati va o'lchamini (smartfon, planshet, noutbuk ekranlariga moslab) o'zgartirish xizmati. Zamonaviy loyihalarda AWS uning o'rniga ko'proq imkoniyatli **AWS Elemental MediaConvert** xizmatini tavsiya qiladi.

---

### 5. VPC (Virtual Private Cloud) nima? `[Junior+]`
**Javob:** **VPC** — AWS ichida sizning akkauntingiz uchun mantiqan ajratilgan shaxsiy virtual tarmoq. Ichida xususiy IP diapazoni (CIDR), subnetlar, Route Table, Internet Gateway va firewalllar (Security Group / NACL) mustaqil sozlanadi.

---

### 6. DNS va Load Balancer qaysi Cloud Service turiga kiradi? `[Junior+]`
**Javob:** Ular **IaaS** (Infrastructure as a Service — boshqariladigan tarmoq infratuzilmasi) toifasiga kiradi.

---

### 7. Amazon S3 da qanday Storage Klasslar mavjud? `[Junior+]`
**Javob:**
- **S3 Standard**: Faol, tez-tez kiriladigan fayllar.
- **S3 Intelligent-Tiering**: Kirish tezligiga qarab avtomatik arzon qatlamga o'tkazadi.
- **S3 Standard-IA** va **One Zone-IA**: Kam o'qiladigan, lekin kerak bo'lganda tez olinadigan ma'lumotlar.
- **S3 Glacier** (Instant Retrieval, Flexible Retrieval, Deep Archive): Uzoq muddatli eng arzon arxiv.
*(Eslatma: Reduced Redundancy Storage hozirda eskirgan/legacy hisoblanadi.)*

---

### 8. T2 (va T3) instance lar qanday ishlaydi? `[Junior+]`
**Javob:** Bular **burstable** instance oilasi: doimiy past-o'rtacha yuklama (**baseline performance**) uchun arzon narx beradi, trafik ko'payganda esa jamg'arilgan **CPU Credits** hisobiga yuqori unumdorlikka (**burst**) chiqadi.

---

### 9. AWS da Key-Pairs nima? `[Junior+]`
**Javob:** EC2 virtual mashinalariga xavfsiz kirish (Linux SSH yoki Windows parol deshifrlash) uchun **Public Key** (EC2 da saqlanadi) va **Private Key** (foydalanuvchida saqlanadigan `.pem` fayl) juftligi.

---

### 10. Bitta VPC ichida nechtagacha Subnet ochish mumkin? `[Junior+]`
**Javob:** Default kvota bo'yicha har bir VPC da **200 ta** subnet yaratish mumkin (kerak bo'lsa AWS Support orqali oshirish so'raladi).

---

### 11. Cloud Service larning asosiy turlarini sanang. `[Junior+]`
**Javob:**
1. **IaaS** (Infrastructure as a Service) — EC2, VPC, EBS
2. **PaaS** (Platform as a Service) — Elastic Beanstalk, App Runner
3. **SaaS** (Software as a Service) — tayyor bulut dasturlari
4. **DaaS** (Desktop/Data as a Service) — Amazon WorkSpaces

---

### 12. Amazon S3 nima? `[Junior+]`
**Javob:** **Simple Storage Service** — internet orqali istalgan hajmdagi fayllarni yuqori chidamlilik (99.999999999%) bilan saqlash va olish uchun obyekt ombori. To'lov haqiqatda ishlatilgan hajm va trafik (**pay-as-you-go**) bo'yicha olinadi.

---

### 13. Amazon Route 53 qanday qilib High Availability va Low Latency beradi? `[Middle]`
**Javob:**
- **Global Anycast DNS**: Butun dunyo bo'ylab tarqalgan DNS serverlar mijozga eng yaqin nuqtadan javob beradi.
- **Health Checks & Failover**: Server yiqilsa, trafikni sog'lom zaxira server/regionga buradi.
- **Latency / Geolocation Routing**: Mijozni unga eng yaqin regiondagi (eng kam pingli) serverga yo'naltiradi (masalan, Osiyodan — Singapur, AQShdan — Oregon).

---

### 14. Amazon S3 ga so'rov qanday yuboriladi? `[Junior+]`
**Javob:** S3 to'liq **REST API** sifatida ishlaydi. Unga to'g'ridan-to'g'ri imzolangan (SigV4) HTTP/HTTPS REST so'rov yuborish yoki rasmiy **AWS SDK** kutubxonalari orqali murojaat qilish mumkin.

---

### 15. AMI (Amazon Machine Image) tarkibiga nimalar kiradi? `[Middle]`
**Javob:**
1. Instance ning root volume shabloni (OS, ilovalar, konfiguratsiya).
2. **Launch permissions** (qaysi AWS akkauntlari ishlata olishi).
3. **Block device mapping** (ishga tushganda qaysi EBS/Instance Store disklari ulanishi).

---

### 16. EC2 instance larning qanday funksional turlari mavjud? `[Junior+]`
**Javob:** **General Purpose**, **Compute Optimized**, **Memory Optimized**, **Storage Optimized** va **Accelerated Computing** (GPU/ML).

---

### 17. Availability Zone (AZ) va Region o'rtasidagi bog'liqlik nimada? `[Junior+]`
**Javob:** **Availability Zone** — mustaqil elektr va tarmoqqa ega jismoniy data-markaz(lar). **Region** — geografik hududdagi bir nechta AZ lar to'plami. Servislarni bitta Region ichidagi bir nechta AZ ga yoyish orqali bitta data-markaz uzilganda ham ilova ishlashdan to'xtamaydi.

---

### 18. Amazon VPC ni qanday monitoring qilasiz? `[Middle]`
**Javob:**
1. **Amazon CloudWatch** (metrikalar, NAT Gateway/VPN holati, alarmlar).
2. **VPC Flow Logs** (tarmoq interfeyslaridan o'tuvchi kiruvchi/chiquvchi IP paketlarni `ACCEPT`/`REJECT` bo'yicha qayd qilish).

---

### 19. Narxiga ko'ra EC2 instance larning turlari qaysilar? `[Junior+]`
**Javob:**
1. **On-Demand**: Kerak paytda yoqiladi, oldindan majburiyat yo'q, qisqa muddat uchun qulay.
2. **Spot Instances**: AWS ning bo'sh quvvatlari katta chegirma bilan (uzilib qolishi mumkin bo'lgan vazifalar uchun).
3. **Reserved Instances (va Savings Plans)**: 1–3 yillik band qilish orqali uzoq muddatda katta tejamkorlik.

---

### 20. EC2 ni Stop qilish va Terminate qilishning farqi nimada? `[Junior+]`
**Javob:** **Stop** — VM ni o'chirish: EBS disklari va ma'lumotlar saqlanib qoladi, keyin qayta yoqish mumkin. **Terminate** — instance ni butunlay o'chirish: unga bog'langan odatiy root EBS diski ham o'chiriladi va qayta tiklab bo'lmaydi.

---

### 21. AWS ma'lumotlar bazalarida qanday Consistency modellari bor? `[Middle]`
**Javob:**
- **Eventual Consistency**: O'zgarishlar qisqa vaqtdan keyin barcha replikalarga yetib boradi; dastlabki o'qish eski qiymat berishi mumkin, lekin tez va arzon (DynamoDB default read).
- **Strong Consistency**: O'qish har doim eng oxirgi muvaffaqiyatli yozilgan ma'lumotni qaytaradi (DynamoDB `ConsistentRead: true`, shuningdek 2020-yildan beri S3 read-after-write ham strong consistency ga ega).

---

### 22. CloudFront da Geo-Targeting nima? `[Middle]`
**Javob:** Foydalanuvchining geografik joylashuvi (IP manzili) ga qarab unga moslashtirilgan kontent (mahalliy yangiliklar, til, valyuta) yetkazish yoki `CloudFront-Viewer-Country` headeri orqali backendga davlat kodini uzatish mexanizmi.

---

### 23. AWS IAM ning asosiy afzalliklari nimalar? `[Middle]`
**Javob:**
- Foydalanuvchi, guruh va rollarga **granular** (eng kichik harakat va resurs darajasigacha) ruxsat berish.
- **IAM Roles** orqali kod ichida parol/access key saqlamasdan xavfsiz ishlash.
- **Federated Access**: Korporativ SSO (SAML/OIDC) foydalanuvchilariga alohida IAM User ochmasdan vaqtinchalik ruxsat berish.

---

### 24. Security Group nima? `[Junior+]`
**Javob:** EC2 yoki boshqa ENI resurslari uchun qoida-asosli **virtual firewall**. Unda qaysi IP/CIDR, protokol (TCP/UDP) va portlardan kiruvchi (Inbound) hamda chiquvchi (Outbound) trafikka ruxsat berilishi belgilanadi.

---

### 25. Spot Instances va On-Demand Instances farqi nimada? `[Middle]`
**Javob:** **On-Demand** qat'iy narxda ishlaydi va siz `Terminate` qilmaguningizcha AWS uni tortib olmaydi. **Spot** esa AWS ning foydalanilmayotgan quvvatlari bo'lib, ancha arzon, lekin AWS ga quvvat kerak bo'lganda 2 daqiqalik ogohlantirish bilan to'xtatilishi mumkin (fault-tolerant, stateless ishlar uchun mos).

---

### 26. Connection Draining (Deregistration Delay) nima? `[Middle+]`
**Javob:** Load Balancer ortidagi server yangilanish yoki scale-in uchun chiqarib tashlanayotganda, unga **yangi so'rovlar yuborishni to'xtatib**, allaqachon bajarilayotgan joriy so'rovlarni belgilangan vaqt ichida tugatishga ruxsat beruvchi mexanizm (uzilishlarning oldini oladi).

---

### 27. Stateful va Stateless Firewall farqi nimada? `[Middle]`
**Javob:**
- **Stateful Firewall (Security Group)**: Ulanish holatini eslab qoladi; faqat Inbound (Port 80/443) ga ruxsat bersangiz, javob Outbound trafigini avtomatik o'tkazadi.
- **Stateless Firewall (Network ACL)**: Holatni eslamaydi; Inbound uchun ham, Outbound javob (ephemeral portlar) uchun ham **alohida** ruxsat qoidasi yozish majburiy.

---

### 28. Power User Access nima? `[Middle]`
**Javob:** `PowerUserAccess` IAM siyosati deyarli barcha AWS resurslarini (EC2, S3, DB va boshqalar) yaratish, o'zgartirish va o'chirish huquqini beradi, **lekin IAM foydalanuvchilari, guruhlari va ruxsatlarini boshqarish huquqini bermaydi** (Administrator dan farqi shu).

---

### 29. Instance Store Volume va EBS Volume farqi nimada? `[Middle]`
**Javob:** **Instance Store** — fizik xostdagi vaqtinchalik disk: instance to'xtasa (Stop) yoki o'chirilsa ma'lumot yo'qoladi. **EBS** — tarmoqqa ulangan doimiy blok disk: instance to'xtatilganda ham ma'lumotlar saqlanib qoladi va snapshot olish mumkin.

---

### 30. RTO va RPO tushunchalari nimani anglatadi? `[Middle+]`
**Javob:**
- **RTO (Recovery Time Objective)**: Uzilishdan keyin servis qancha vaqt ichida qayta tiklanishi shartligi (maksimal ruxsat etilgan downtime).
- **RPO (Recovery Point Objective)**: Uzilish paytida oxirgi zaxira nusxadan keyingi qancha vaqtlik ma'lumot yo'qolishi mumkinligi (backup tez-tezligini belgilaydi).

---

### 31. Amazon S3 ga 100 MB dan katta faylni qanday yuklash optimal? `[Middle]`
**Javob:** **Multipart Upload** mexanizmi orqali. Fayl mustaqil qismlarga bo'linadi va **parallel** yuklanadi (tezlikni oshiradi, tarmoq uzilsa faqat bitta bo'lak qayta yuboriladi), oxirida S3 qismlarni bitta obyektga birlashtiradi.

---

### 32. EC2 instance ishlayotganida yoki Stop holatida uning Private IP manzilini o'zgartirish mumkinmi? `[Middle+]`
**Javob:** Yo'q, instance ishga tushganda asosiy tarmoq interfeysiga (`eth0`) berilgan **Primary Private IPv4** manzili instance ning butun hayot sikli davomida o'zgarmaydi. (Qo'shimcha/Secondary Private IP manzillarni esa alohida biriktirish yoki ko'chirish mumkin.)

---

### 33. Auto Scaling da Lifecycle Hooks nima uchun kerak? `[Middle+]`
**Javob:** Scale-in (o'chirish) yoki scale-out (yangi qo'shish) hodisalarida instance ni darhol ishlatish yoki o'chirishdan oldin qo'shimcha **kutish oynasi** berish uchun (masalan, yangi serverda paketlar yuklanishi yoki o'chayotgan serverda loglarni S3 ga saqlab, faol ulanishlarni tugatish uchun).

---

### 34. IAM foydalanuvchi parollariga qanday siyosatlar (Password Policy) o'rnatish mumkin? `[Junior+]`
**Javob:**
- Parolning minimal uzunligi;
- Katta/kichik harflar, raqam va maxsus belgilar shartligi;
- Parolning avtomatik amal qilish muddati (expiration);
- Eski parollarni qayta ishlatishni taqiqlash;
- Keyingi kirishda parolni majburiy almashtirish.
