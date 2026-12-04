# Bo'lim 4: Cloud Modellari, AWS IAM, Federated Access, CloudWatch va Flow Logs

Bulut xizmatlarini to'g'ri tasniflash, foydalanuvchi huquqlarini eng kam imtiyoz (Least Privilege) tamoyili bilan cheklash va tarmoq/ilova holatini kuzatish har qanday AWS tizimining asosidir.

---

## 1. Cloud Service Modellari (IaaS, PaaS, SaaS, DaaS)

| Model | Nima boshqariladi (AWS vs Mijoz) | AWS dagi misollar |
|---|---|---|
| **IaaS** (Infrastructure as a Service) | AWS jismoniy server, tarmoq va diskni beradi; siz OS, runtime va ilovani boshqarasiz | EC2, VPC, EBS, Load Balancer (ELB), Route 53 (tarmoq/DNS infratuzilmasi) |
| **PaaS** (Platform as a Service) | AWS OS va runtime ni boshqaradi; siz faqat kod va konfiguratsiyani berasiz | Elastic Beanstalk, AWS App Runner, RDS |
| **SaaS** (Software as a Service) | Tayyor dastur, brauzer/API orqali ishlatiladi | Amazon WorkMail, AWS QuickSight, Gmail/Slack |
| **DaaS** (Desktop as a Service / Data as a Service) | Bulutdagi virtual ish stoli yoki tayyor ma'lumot xizmati | Amazon WorkSpaces, AWS Data Exchange |

*(Izoh: Intervyu savollarida DNS va Load Balancer ba'zan umumiy IaaS infratuzilma xizmatlari sifatida so'raladi.)*

---

## 2. AWS IAM (Identity and Access Management) va Federated Access

**AWS IAM** resurslarga kim va nima qila olishini aniq (**granular**) darajada boshqaradi:
- **Users & Groups**: Shaxsiy loginlar va ularni guruhlash.
- **Policies (JSON)**: Aniq `Allow` / `Deny` ruxsat hujjatlari.
- **IAM Roles**: Uzoq muddatli parol yoki kalitsiz (access key), EC2/Lambda/ECS kabi xizmatlarga vaqtinchalik ruxsat berish uchun ishlatiladi.
- **Federated Access (STS)**: Tashqi tizimlar (Google Workspace, Okta, Active Directory SAML 2.0 / OIDC) foydalanuvchilariga alohida IAM User ochmasdan, AWS STS orqali **vaqtinchalik** kirish tokeni berish imkoniyati.

### Power User Access vs Administrator Access
- **Administrator Access (`AdministratorAccess`)**: Akkauntdagi **barcha** resurslarni yaratish, o'chirish, ko'rish hamda boshqa foydalanuvchilarga ruxsat va IAM rollar biriktirish huquqiga ega.
- **Power User Access (`PowerUserAccess`)**: Barcha AWS xizmatlari va resurslarini (EC2, S3, RDS va hokazo) to'liq boshqaradi, **lekin IAM foydalanuvchilari, guruhlari va ruxsatlarini boshqara olmaydi**.

---

## 3. IAM Password Policy

Xavfsizlikni oshirish uchun IAM akkauntida foydalanuvchi parollariga quyidagi siyosatlarni o'rnatish mumkin:
1. **Minimal uzunlik**: Parol uzunligini majburiy belgilash (masalan, kamida 12-14 belgi).
2. **Belgi turlari**: Katta harflar, kichik harflar, raqamlar va maxsus belgilar (non-alphanumeric) kiritish talabi.
3. **Parol muddati (Expiration)**: Belgilangan kundan keyin parolni avtomatik eskirishini yoqish (masalan, 90 kun).
4. **Qayta ishlatishni taqiqlash**: Oldingi `N` ta (masalan, oxirgi 5 ta) parolni takror qo'yishni bloklash.
5. **Keyingi kirishda almashtirish**: Birinchi marta kirganda yoki parol eskirganda administrator aralashuvisiz/orqali yangi parol o'rnatishni majburlash.

---

## 4. Monitoring: CloudWatch va VPC Flow Logs

AWS da tizim va tarmoqni kuzatish ikki asosiy vosita orqali bajariladi:

- **Amazon CloudWatch**:
  - EC2 CPU yuklamasi, tarmoq trafigi, RDS ulanishlari va disk IOPS kabi **metrikalarni** yig'adi.
  - Belgilangan chegaradan oshganda **CloudWatch Alarms** ishga tushadi (masalan, CPU > 80% bo'lsa SNS xabar yuborish yoki Auto Scaling ni chaqirish).
  - Ilova va tizim loglarini **CloudWatch Logs** da saqlaydi.
- **VPC Flow Logs**:
  - VPC, Subnet yoki alohida tarmoq interfeysi (ENI) orqali kirib-chiqayotgan barcha **IP trafigini** (`ACCEPT` yoki `REJECT`, manba/maqsad IP, port, protokol) yozib boradi.
  - Security Group yoki Network ACL nega so'rovni bloklayotganini diagnostika qilish va shubhali tarmoq faolligini aniqlash uchun ishlatiladi.

---

**Keyingi qism:** [interview/00-index.md](interview/00-index.md) — AWS bo'yicha 34 ta intervyu savoli.
