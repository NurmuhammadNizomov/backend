# Bo'lim 2: S3, Storage Klasslari, EBS vs Instance Store, Snowball va Consistency

AWS da ma'lumot saqlash obyekt (Object Storage — S3), blok (Block Storage — EBS) va jismoniy ko'chirish (Snowball) qatlamlariga ajratiladi.

---

## 1. Amazon S3 (Simple Storage Service)

**S3** — istalgan hajmdagi fayllarni (obyektlarni) internet orqali saqlash va olish uchun obyekt ombori. Narxi saqlangan hajm va so'rovlar soniga (**pay-as-you-go**) qarab hisoblanadi.

- **S3 bilan qanday bog'laniladi?** S3 **REST xizmati** bo'lib, so'rovlar HTTP/HTTPS REST API orqali yoki uni o'rab turuvchi rasmiy **AWS SDK** kutubxonalari (`@aws-sdk/client-s3`, `aws-sdk-go-v2`, `boto3`) yordamida yuboriladi.

### S3 Storage Classes (Saqlash Klasslari)

| Klass | Maqsad va kirish tezligi | Xususiyat |
|---|---|---|
| **S3 Standard** | Tez-tez o'qiladigan faol ma'lumotlar | Millisekundlik kirish, 3+ AZ da zaxiralash |
| **S3 Intelligent-Tiering** | Kirish chastotasi noma'lum ma'lumotlar | Foydalanishga qarab obyektlarni avtomatik arzon qatlamga o'tkazadi |
| **S3 Standard-IA** (Infrequent Access) | Kam o'qiladigan, lekin kerak bo'lganda darhol olinadigan fayllar | Saqlash arzonroq, har bir yuklab olish (retrieval) uchun to'lov bor |
| **S3 One Zone-IA** | Qayta tiklash mumkin bo'lgan kam foydalaniladigan fayllar | Faqat bitta Availability Zone da saqlanadi (arzonroq) |
| **S3 Glacier** (Instant / Flexible / Deep Archive) | Uzoq muddatli arxiv (loglar, yuridik hujjatlar, backup) | Eng arzon narx; tiklash millisekunddan (Instant) 12 soatgacha (Deep Archive) olishi mumkin |

*Tarixiy eslatma:* Eski materiallarda uchraydigan **S3 Reduced Redundancy Storage (RRS)** hozirda eskirgan (deprecated) hisoblanadi — AWS uning o'rniga Standard yoki One Zone-IA ni tavsiya qiladi.

### Katta fayllarni yuklash (>100 MB): Multipart Upload
100 MB dan katta fayllarni (5 GB dan kattasi uchun esa majburiy) oddiy bitta `PUT` so'rovi bilan yuklash tarmoq uzilsa hammasini boshidan boshlashga olib keladi. **Multipart Upload** faylni kichik bo'laklarga (chunks) ajratib yuboradi:
- Bo'laklarni **parallel** yuklash tezlikni bir necha barobar oshiradi.
- Bitta bo'lak uzilsa, faqat o'sha bo'lak qayta yuboriladi.
- Yuklash tugagach S3 barcha bo'laklarni bitta obyektga birlashtiradi.

---

## 2. EBS Volume vs Instance Store Volume

EC2 mashinalariga ikki xil blok xotira ulanishi mumkin:

| Xususiyat | Instance Store Volume | Amazon EBS (Elastic Block Store) |
|---|---|---|
| **Joylashuvi** | EC2 ishlayotgan fizik xost diskida | Tarmoq orqali ulanadigan mustaqil storage |
| **Saqlanishi (Persistence)** | **Vaqtinchalik (Ephemeral)**. Instance Stop yoki Terminate bo'lsa, apparat buzilsa ma'lumot **o'chadi** | **Doimiy (Persistent)**. Instance o'chirilganda ham ma'lumot saqlanadi |
| **Ishlatilishi** | Kesh, bufer, vaqtinchalik fayllar | OS root diski, ma'lumotlar bazasi fayllari, snapshotlar |

---

## 3. AWS Snowball va Media Transcoding

- **AWS Snowball**: Terabaytlab yoki petabaytlab ma'lumotni oddiy internet kanali orqali AWS ga ko'chirish haftalab vaqt olganda ishlatiladigan maxsus himoyalangan fizik qurilma (va servis). Siz buyurtma berasiz, AWS qurilmani yuboradi, lokal tarmoqdan ma'lumotlarni ko'chirib qaytarasiz va AWS uni S3 ga yuklaydi.
- **Elastic Transcoder (va MediaConvert)**: Videolarni turli qurilmalar (telefon, planshet, noutbuk) o'lchami va formatiga (HLS, MP4) o'girish (transcoding) xizmati. *Muhim izoh:* Elastic Transcoder eski avlod xizmati bo'lib, zamonaviy tizimlarda AWS uning o'rniga **AWS Elemental MediaConvert** dan foydalanishni tavsiya qiladi.

---

## 4. Database Consistency Modellari (Eventual vs Strong)

Taqsimlangan ma'lumotlar bazalarida (masalan, **Amazon DynamoDB** va S3 replikatsiyalarida) ikki xil izchillik modeli qo'llaniladi:

1. **Eventual Consistency**: Yozish amalidan keyin barcha nusxalar (replicas) qisqa vaqtdan so'ng sinxronlanadi. Darhol qilingan o'qish so'rovlari hali yangilanmagan eski ma'lumotni qaytarishi mumkin, lekin tezlik (throughput) yuqori va arzon. Masalan, ijtimoiy tarmoq postlari yoki layklar soni bir necha millisekund kech ko'rinishi muammo emas.
2. **Strong Consistency**: Yozish tugashi bilan barcha o'qish so'rovlari **mutlaq eng oxirgi** ma'lumotni qaytarishini kafolatlaydi. Balans, to'lovlar va inventar hisobida qo'llaniladi (tarmoq uzilishi paytida kechikish yoki rad etish hisobiga).

*Yangilanish:* 2020-yil dekabrdan boshlab Amazon S3 barcha `PUT` va `DELETE` amallari uchun ham **Strong Read-After-Write Consistency** ni ta'minlaydi (yangi yozilgan yoki o'zgartirilgan obyekt darhol hamma joyda ko'rinadi).

---

## 5. RTO vs RPO (Disaster Recovery Metrikalari)

Tizim ishdan chiqqanda tiklash rejasini tuzishda ikki asosiy chegara belgilanadi:

- **RTO (Recovery Time Objective)**: Xizmat uzilgan vaqtdan boshlab to'liq qayta ishga tushguncha ruxsat etilgan **maksimal to'xtash vaqti** (masalan, `RTO = 15 daqiqa` — "ilova 15 daqiqadan ko'p ishlamay turmasligi shart").
- **RPO (Recovery Point Objective)**: Oxirgi zaxira nusxasi (backup/snapshot) olingandan keyin uzilish sodir bo'lguncha **yo'qotilishiga chidash mumkin bo'lgan maksimal ma'lumot vaqti** (masalan, `RPO = 5 daqiqa` bo'lsa, zaxiralash yoki replikatsiya kamida har 5 daqiqada qilinishi kerak).

---

**Keyingi bo'lim:** [03-networking-vpc-route53-cloudfront.md](03-networking-vpc-route53-cloudfront.md) — Region, AZ, VPC, Route 53, CloudFront, Connection Draining va Firewalllar.
