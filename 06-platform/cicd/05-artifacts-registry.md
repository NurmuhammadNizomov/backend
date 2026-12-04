# Bo'lim 5: Container Registry, Image Tagging (SemVer/SHA) va Artifact Signing

[← Oldingi bo'lim: Quality Gates](04-quality-gates.md) | [Keyingi bo'lim: Deployment Strategiyalari →](06-deployment-strategies.md)

CI bosqichi tugagach, kod Docker image ko'rinishida Container Registry (GHCR, AWS ECR, GitLab Registry, Docker Hub) ga joylanadi. Bu yerda eng muhim ikki tamoyil bor: immutability (o'zgarmaslik) va "Build once, deploy everywhere".

---

## 1. Nega `latest` Tegi Production'da Taqiqlangan?

Production YAML da `image: my-org/orders-api:latest` yozish jiddiy muammolarga olib keladi:
1. **Qaysi versiya ishlayotganini bilib bo'lmaydi:** `latest` bu harakatlanuvchi ko'rsatkich. Node-1 da kechagi `latest`, Node-2 da bugungi `latest` ishlab turishi mumkin (yangi Pod scale bo'lganda boshqa kod bilan chiqadi!).
2. **Rollback qilib bo'lmaydi:** `latest` ustiga yangi image yozilgach, eski `latest` yo'qoladi.
3. **Kubelet `imagePullPolicy` muammosi:** Agar tag o'zgarmasa, K8s keshdagi eski image'ni ishlataverishi mumkin.

### To'g'ri Tagging Strategiyasi (Immutable Tags):

Har bir image ga **Git Commit SHA** (yoki SemVer + SHA) tegi beriladi:
- `ghcr.io/org/orders-api:sha-a1b2c3d` (har bir `main` push uchun)
- `ghcr.io/org/orders-api:v1.4.2` (release tag bo'lganda)

Eng ishonchli usul: Kubernetes'da image'ni **digest** (`@sha256:...`) bilan ishlatish. Tag ham o'zgartirilishi mumkin, lekin SHA256 digest matematikasini o'zgartirib bo'lmaydi.

---

## 2. "Build Once, Deploy Everywhere" Tamoyili

Ba'zi jamoalar staging uchun `Dockerfile.staging` bilan alohida image, production uchun `Dockerfile.prod` bilan yana alohida image build qiladi. Bu xato!
Sababi staging'da test qilingan binary/image bilan production'ga borgan image har xil bo'lib qoladi.

**To'g'ri yondashuv:**
1. CI faqat **bitta** immutable image (`sha-a1b2c3d`) build qiladi.
2. O'sha image staging'da test qilinadi.
3. Tasdiqlangach, **xuddi o'sha** `sha-a1b2c3d` image production'ga deploy qilinadi.
4. Muhitlar orasidagi farq (DB URL, API keys, log level) faqat runtime'da `ConfigMap` va `Secret` orqali beriladi.

---

## 3. Vulnerability Scanning va Artifact Signing (`cosign`)

Image registry'ga push qilingandan keyin (yoki push dan oldin) uni skanerlash va imzolash (supply-chain security):

```yaml
- name: Scan image with Trivy
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ghcr.io/${{ github.repository }}:sha-${{ github.sha }}
    format: table
    exit-code: "1"
    severity: "CRITICAL,HIGH"
```

**Image Signing (Sigstore `cosign`):**
Hujumchi registry'ga kirib sizning `sha-a1b2c3d` image'ingizni almashtirib qo'ymasligi uchun, CI image'ni kriptografik imzolaydi (`cosign sign`), Kubernetes Admission Controller (Kyverno/OPA) esa faqat imzolangan image'larni klasterda ishga tushirishga ruxsat beradi.

---

[← Oldingi bo'lim: Quality Gates](04-quality-gates.md) | [Keyingi bo'lim: Deployment Strategiyalari →](06-deployment-strategies.md)
