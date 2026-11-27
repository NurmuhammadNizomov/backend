# Kubernetes Interview Savollari: Config, Probes, Shutdown & HPA (Bo'lim 4-6)

[← Oldingi: Architecture & Networking](01-core-networking.md) | [Interview Mundarijasi →](00-index.md)

---

### 1. `[Middle]` `Deployment` va `StatefulSet` ning farqi nima? Qachon `StatefulSet` kerak?

**Javob:**
`Deployment` stateless ilovalar uchun: Pod nomlari tasodifiy, disk umumiy yoki yo'q, istalgan tartibda yaratiladi va o'chiriladi. `StatefulSet` esa PostgreSQL, Kafka, ClickHouse kabi stateful tizimlar uchun:
1. Podlar barqaror nom (`pg-0`, `pg-1`) va Headless Service orqali barqaror DNS (`pg-0.pg-headless`) oladi.
2. Har bir Pod `volumeClaimTemplates` orqali o'zining shaxsiy PersistentVolumeClaim (PVC) siga ega bo'ladi va qayta yaralsa ham o'sha diskka ulanadi.
3. Ketma-ket (`0 -> 1 -> 2`) yaratiladi va teskari tartibda o'chiriladi.

---

### 2. `[Middle+]` `livenessProbe`, `readinessProbe` va `startupProbe` ning farqi nima?

**Javob:**
- `startupProbe`: Sekin ishga tushadigan ilova tayyor bo'lguncha qolgan ikki probe'ni to'xtatib turadi.
- `readinessProbe`: Pod trafik qabul qilishga tayyormi? Yiqilsa Pod Service `EndpointSlice` dan chiqariladi (trafik bermaydi), lekin restart qilinmaydi. DB/Redis ulanishini shu yerda tekshirish mumkin.
- `livenessProbe`: Ilova deadlock ga tushib qolmadimi? Yiqilsa K8s konteynerni restart qiladi. Bu yerda tashqi DB ni tekshirish xavfli (DB qisqa uzilsa hamma Podlar bir vaqtda restart bo'ladi).

---

### 3. `[Senior]` Kubernetes'da Pod o'chirilganda graceful shutdown qanday ketma-ketlikda sodir bo'ladi?

**Javob:**
Pod `Terminating` bo'lganda ikki jarayon parallel boshlanadi: Control Plane Pod IP sini `EndpointSlice` dan o'chiradi (`kube-proxy`/Ingress yangilanishi 1-3 soniya oladi) va `kubelet` `preStop` hook ni ishga tushiradi. `preStop` da `sleep 5` qo'yilsa, `SIGTERM` 5 soniya kechiktiriladi; bu vaqtda tarmoq qoidalari yangilanib yangi trafik kelmaydi. Keyin `SIGTERM` keladi, ilova ochiq so'rovlarni va DB pool'ni yopib `exit(0)` qiladi. Agar `terminationGracePeriodSeconds` (masalan 30s) ichida tugamasa, `SIGKILL` yuboriladi.

---

### 4. `[Middle+]` `resources.requests` va `resources.limits` ning farqi nima? CPU va Memory limitdan oshganda nima sodir bo'ladi?

**Javob:**
`requests` scheduler Podni node'ga joylashtirishi va HPA foiz hisoblashi uchun kafolatlangan minimal resurs. `limits` esa cgroups dagi qat'iy maksimal chegara.
- **Memory** limitdan oshsa: konteyner `OOMKilled` (Exit 137) bilan o'ldiriladi.
- **CPU** limitdan oshsa: konteyner o'ldirilmaydi, lekin cgroups uni **CPU throttling** qiladi (keyingi davrgacha kutadi), bu esa API latency ni oshirishi mumkin.

---

### 5. `[Middle]` ConfigMap/Secret yangilanganda Pod ichidagi environment variable lar avtomatik yangilanadimi?

**Javob:**
Yo'q. `envFrom` yoki `env` orqali berilgan qiymatlar faqat Pod start paytida o'qiladi, shuning uchun Podlarni restart (`kubectl rollout restart`) qilish kerak. Agar ConfigMap/Secret **volume** sifatida fayl qilib mount qilingan bo'lsa, K8s faylni ~1 daqiqa ichida Pod ichida yangilaydi (ilova faylni qayta o'qiy olsa restart shart emas).

---

### 6. `[Middle]` Helm da `--atomic` flagi nima vazifa bajaradi?

**Javob:**
`helm upgrade --install --atomic` agar yangi release deploy paytida xatoga uchrasa (masalan Podlar `timeout` ichida `Ready` bo'lmasa), Helm avtomatik ravishda oldingi ishlayotgan release holatiga rollback qiladi.

---

[← Oldingi: Architecture & Networking](01-core-networking.md) | [Interview Mundarijasi →](00-index.md)
