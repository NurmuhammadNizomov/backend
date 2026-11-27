# Bo'lim 1: EC2, AMI, Instance Turlari, Narx Modellari va Auto Scaling

**EC2 (Elastic Compute Cloud)** — bulutdagi virtual mashina (VM) bo'lib, unda operatsion tizim (OS), dasturiy muhit va tarmoq sozlamalari ustidan to'liq nazoratga ega bo'lasiz. Xuddi o'z serveringiz kabi ishlaydi, lekin apparat qismini sotib olmasdan, foydalangan soatingizga qarab (**pay-as-you-go**) to'laysiz.

---

## 1. AMI (Amazon Machine Image) va Key-Pairs

**AMI** — EC2 instance ishga tushirish uchun shablon. U uchta asosiy qismdan iborat:
1. Root volume shabloni (OS va oldindan o'rnatilgan dasturlar: Linux/Ubuntu, Nginx, ilova kodi).
2. Launch permissions: qaysi AWS akkauntlari shu AMI dan foydalanishi mumkinligi.
3. Block device mapping: instance ishga tushganda unga qaysi disklar (EBS yoki Instance Store) ulanishini belgilaydigan xarita.

**Key-Pairs**: Virtual mashinaga xavfsiz kirish (SSH / Windows RDP parolini deshifrlash) uchun kriptografik kalitlar juftligi:
- **Public Key**: AWS tomonidan EC2 ichida (`~/.ssh/authorized_keys`) saqlanadi.
- **Private Key** (`.pem` / `.ppk`): Faqat foydalanuvchida saqlanadi va ulanish paytida shaxsni tasdiqlaydi.

---

## 2. EC2 Instance Turlari va T2/T3 Burstable Oilasi

Vazifaning xarakteriga qarab AWS bir nechta apparat oilalarini taklif qiladi:

| Oila turi | Nima uchun optimallashtirilgan | Misol vazifalar |
|---|---|---|
| **General Purpose** (`t3`, `m6i`) | CPU, RAM va tarmoq balansi | Web serverlar, mikroservislar, backend API |
| **Compute Optimized** (`c6i`, `c7g`) | Yuqori CPU unumdorligi | Video kodlash, gaming server, ilmiy hisoblar |
| **Memory Optimized** (`r6i`, `x2gd`) | Katta hajmdagi tezkor xotira (RAM) | Redis/Memcached kesh, og'ir SQL/analytics DB |
| **Storage Optimized** (`i4i`, `d3`) | Yuqori disk IOPS va ketma-ket o'qish/yozish | OpenSearch, Cassandra, ClickHouse, Data warehousing |
| **Accelerated Computing** (`p5`, `g5`) | GPU va maxsus protsessorlar | ML/AI modellar o'qitish, 3D rendering |

### T2 / T3 Instances (Burstable Performance)
**T2** (va zamonaviy **T3/T4g**) instancelari doimiy 100% CPU ishlatmaydigan ilovalar uchun yaratilgan. Ular mo'tadil bazaviy CPU unumdorligini (**baseline performance**) ta'minlaydi, lekin trafik keskin oshgan paytlarda jamg'arilgan **CPU Credits** hisobiga yuqori tezlikka (**burst**) chiqa oladi.

---

## 3. Narx Modellari (Pricing Models)

| Model | Qanday ishlaydi | Afzalligi | Qachon ishlatiladi |
|---|---|---|---|
| **On-Demand** | Kerak paytda yoqiladi, soniya/soatiga qat'iy narx | Moslashuvchan, majburiyatsiz | Test muhitlar, qisqa muddatli yuklama, oldindan bilib bo'lmaydigan trafik |
| **Spot Instances** | AWS ning bo'sh qolgan quvvatlari kimoshdi (bozor narxi) asosida | On-Demand dan 70-90% arzon | CI/CD runnerlar, batch ishlov berish, stateless workerlar (AWS 2 daqiqa oldin ogohlantirib olib qo'yishi mumkin) |
| **Reserved / Savings Plans** | 1 yoki 3 yillik majburiyat | Katta chegirma (30-72%) | Doimiy 24/7 ishlaydigan production database va asosiy servislar |

---

## 4. Stop vs Terminate va Private IP Xulqi

### Stopping vs Terminating an EC2 Instance
- **Stop (To'xtatish)**: Kompyuterni o'chirish (`Shutdown`) bilan bir xil. Instance ga ulangan EBS disklari va ma'lumotlar **saqlanib qoladi**, faqat hisoblash (CPU/RAM) uchun haq olinmaydi (EBS hajmi uchun to'lov davom etadi). Keyinroq qayta `Start` qilish mumkin.
- **Terminate (O'chirish)**: Instance ni butunlay yo'q qilish. Root EBS disk odatiy sozlama (`DeleteOnTermination=true`) bo'yicha o'chib ketadi va instance ni qayta tiklab bo'lmaydi.

### Private IP Address o'zgaradimi?
- EC2 instance VPC ichida ishga tushganda uning asosiy tarmoq interfeysiga (`eth0`) tayinlangan **Primary Private IPv4** manzili instance ning butun hayot sikli (Stop/Start) davomida saqlanib qoladi va uni to'g'ridan-to'g'ri almashtirib bo'lmaydi.
- *Eslatma*: Public IPv4 (agar Elastic IP bo'lmasa) instance Stop qilinib qayta Start qilinganda o'zgaradi; qo'shimcha (Secondary) Private IP manzillarni esa Network Interface orqali qo'shish yoki ko'chirish mumkin.

---

## 5. Auto Scaling Lifecycle Hooks

Auto Scaling guruhi yuklamaga qarab yangi EC2 ochganda (**scale-out**) yoki ortiqchasini o'chirayotganda (**scale-in**), **Lifecycle Hooks** instance ni darhol ishga tushirish yoki o'chirishdan oldin qo'shimcha kutish holatida (`Pending:Wait` yoki `Terminating:Wait`) ushlab turadi.

Bu vaqt quyidagi amallarni tugatish uchun kerak:
- **Scale-out paytida**: Katta kod/konteyner obrazini yuklab olish, konfiguratsiya skriptlarini yakunlash va instance sog'lom bo'lgachgina Load Balancer trafikiga qo'shish.
- **Scale-in paytida**: Server o'chib ketishidan oldin loglarni S3 ga yuborish, joriy HTTP/WebSocket sessiyalarni tugatish (graceful shutdown).

---

**Keyingi bo'lim:** [02-storage-s3-ebs-transfer.md](02-storage-s3-ebs-transfer.md) — S3 storage klasslari, Multipart Upload, EBS vs Instance Store, Snowball va RTO/RPO.
