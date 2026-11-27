# AWS — Mavzular Rejasi

---

### `01-compute-ec2-autoscaling.md` — EC2 va Auto Scaling
- EC2 virtual mashinalari va AMI tarkibi (root volume template, permissions, block device mapping)
- SSH Key-Pairs (Public + Private key)
- Instance oilalari (General Purpose, Compute/Memory/Storage Optimized, Accelerated Computing) va Burstable `T2`/`T3`
- Narx modellari: On-Demand, Spot Instances va Reserved Instances / Savings Plans
- EC2 Stop vs Terminate farqi, Primary vs Secondary Private IP xulqi
- Auto Scaling Lifecycle Hooks (scale-in / scale-out kutish vaqti)

### `02-storage-s3-ebs-transfer.md` — S3, EBS va Ma'lumot Uzatish
- Amazon S3 REST API va AWS SDK, Storage Klasslari (Standard, Standard-IA, Intelligent-Tiering, Glacier oilasi)
- Katta fayllar yuklash: S3 Multipart Upload (>100 MB tavsiya, >5 GB majburiy)
- EBS (doimiy blok disk) vs Instance Store (vaqtinchalik fizik disk)
- AWS Snowball va Media transcoding (Elastic Transcoder -> AWS Elemental MediaConvert)
- DB Consistency modellari (Eventual vs Strong) va Backup metrikalari (RTO vs RPO)

### `03-networking-vpc-route53-cloudfront.md` — Tarmoq va CDN
- AWS Region vs Availability Zone (AZ) va yuqori mavjudlik (HA)
- VPC izolyatsiyasi, Subnetlar kvotasi (default 200 ta/VPC), IGW va NAT
- Route 53 global DNS (low latency va failover) va CloudFront Geo-Targeting
- Load Balancer Connection Draining / Deregistration Delay
- Stateful Security Groups vs Stateless Network ACLs

### `04-iam-monitoring-cloud-models.md` — Cloud Modellari, IAM va Monitoring
- IaaS, PaaS, SaaS va DaaS modellari (DNS va Load Balancer o'rni)
- AWS IAM imkoniyatlari, Roles, Federated Access (STS) va `PowerUserAccess`
- IAM Password Policy qoidalari
- Amazon CloudWatch (metrics, alarms, logs) va VPC Flow Logs

**Keyingi qism:** [interview/00-index.md](interview/00-index.md) — AWS bo'yicha 34 ta intervyu savoli.
