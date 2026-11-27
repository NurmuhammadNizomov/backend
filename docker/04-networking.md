# Bo'lim 4: Docker Networking — Bridge, Host, Overlay va Container DNS

[← Oldingi bo'lim: Multi-Stage Builds](03-multistage-builds.md) | [Keyingi bo'lim: Volumes va Storage →](05-volumes-storage.md)

Konteynerlar bir-birini qanday topadi, nega `localhost:5432` konteyner ichida ishlamaydi va Docker DNS qanday ishlaydi? Bu bo'limda Docker tarmoq drayverlari va paketlar yo'nalishini ko'ramiz.

---

## 1. Default Bridge vs User-Defined Bridge

Docker o'rnatilganda avtomatik ravishda `bridge` (hostda `docker0` interfeysi) tarmog'ini yaratadi. Agar `--network` ko'rsatmasdan `docker run` qilsangiz, konteyner shu default `bridge` tarmog'iga ulanadi.

**Default `bridge` muammolari:**
1. Konteynerlar bir-birini **nomi bo'yicha topa olmaydi** (DNS yo'q). Faqat IP manzil orqali bog'lanish mumkin, konteyner qayta ishga tushganda esa IP o'zgaradi.
2. Barcha default bridge'dagi konteynerlar bir-birini IP orqali ko'radi (tarmoq izolyatsiyasi yo'q).

**User-Defined Bridge (Tavsiya etiladigan usul):**
```bash
docker network create backend-net

docker run -d --name postgres --network backend-net postgres:16
docker run -d --name api --network backend-net my-api:1.0
```

User-defined bridge'ning asosiy afzalligi: **Embedded DNS server (`127.0.0.11`)**.
`api` konteyneri `postgres:5432` ga murojaat qilganda, konteyner ichidagi `/etc/resolv.conf` so'rovni `127.0.0.11` ga yuboradi. Docker daemon `postgres` nomini uning joriy ichki IP manziliga (masalan `172.18.0.2`) tarjima qilib beradi. Konteyner qayta ishga tushib IP o'zgarsa ham, `postgres` nomi doim to'g'ri IP ga olib boradi.

---

## 2. Asosiy Tarmoq Drayverlari

| Drayver | Tavsif | Qachon ishlatiladi |
| :--- | :--- | :--- |
| **`bridge`** | Virtual switch (`veth` juftliklari + NAT). Konteynerlar o'z subnet'ida (masalan `172.18.0.0/16`) yashaydi. | Standart barcha backend ilovalar va Docker Compose. |
| **`host`** | Tarmoq namespace'i izolyatsiya qilinmaydi. Konteyner host tarmog'ini to'g'ridan-to'g'ri ishlatadi (`-p` kerak emas). | Juda yuqori tarmoq unumdorligi kerak bo'lganda (NAT overhead'siz) yoki host tarmoq monitoringi (Prometheus node_exporter). Faqat Linuxda to'liq ishlaydi. |
| **`none`** | Konteynerda faqat `lo` (loopback) interfeysi bo'ladi, tashqi tarmoq umuman yo'q. | Internet/tarmoq kerak bo'lmagan xavfsiz batch joblar, fayl konvertatsiyasi. |
| **`overlay`** | Bir nechta Docker hostlar orasida VXLAN tunnel orqali umumiy virtual tarmoq. | Docker Swarm multi-node klasterlari. |

---

## 3. Port Mapping (`-p`) va Xavfsizlik Xatosi

Konteyner portini hostga chiqarish:

```bash
# Hostning BARCHA interfeyslarida (0.0.0.0) 8080 portni ochadi
docker run -d -p 8080:3000 my-api
```

**Production'dagi jiddiy xavf:**
Linuxda Docker `-p 8080:3000` berganda `iptables` ning `DOCKER` zanjiriga to'g'ridan-to'g'ri ruxsat qoidasi qo'shadi. Bu `UFW` (Uncomplicated Firewall) qoidalarini chetlab o'tadi! Agar siz PostgreSQL ni `-p 5432:5432` bilan ishga tushirib, UFW da 5432 ni yopgan bo'lsangiz ham, internetdan `server-ip:5432` ga ulanish ochiq qolishi mumkin.

**Yechim:**
Agar port faqat localhost (masalan Nginx reverse proxy) uchun kerak bo'lsa, albatta `127.0.0.1` ga bog'lang:

```bash
# Faqat localhost dan kirish mumkin, tashqaridan yopiq
docker run -d -p 127.0.0.1:3000:3000 my-api
```

Yoki konteynerlar bir tarmoqda bo'lsa (masalan Nginx va API bitta Docker network'da), API uchun umuman `-p` yozish shart emas. Nginx `proxy_pass http://api:3000;` orqali ichki tarmoqdan ulanadi.

---

## 4. `host.docker.internal` va Konteynerdan Hostga Ulanish

Konteyner ichida `localhost` yoki `127.0.0.1` konteynerning **o'zini** anglatadi, host mashinani emas. Agar konteyner ichidagi ilova hostda (Docker'dan tashqarida) ishlab turgan PostgreSQL ga ulanishi kerak bo'lsa:

- **macOS / Windows (Docker Desktop):** `host.docker.internal` avtomatik ishlaydi.
- **Linux:** Avtomatik qo'shilmaydi, run vaqtida flag berish kerak:

```bash
docker run --add-host=host.docker.internal:host-gateway my-api
```

Docker Compose da esa:
```yaml
services:
  api:
    image: my-api
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

---

## 5. Tarmoqni Debug Qilish

Konteynerlar bir-birini ko'rmayotganda:

```bash
# Konteyner qaysi tarmoqda va IP si nima
docker inspect -f '{{range .NetworkSettings.Networks}}{{.NetworkID}} -> {{.IPAddress}}{{end}}' api

# Tarmoq ichidagi barcha konteynerlarni ko'rish
docker network inspect backend-net

# DNS va ulanishni tekshirish (agar image da shell bo'lsa)
docker exec -it api sh -c "getent hosts postgres && nc -zv postgres 5432"
```

Agar production image (masalan `distroless`) ichida `curl`, `nc` yoki `sh` bo'lmasa, `nicolaka/netshoot` konteynerini o'sha tarmoqqa (yoki o'sha konteynerning network namespace'iga) ulab tekshirish mumkin:

```bash
docker run --rm -it --network container:api nicolaka/netshoot ss -tulpn
```

---

[← Oldingi bo'lim: Multi-Stage Builds](03-multistage-builds.md) | [Keyingi bo'lim: Volumes va Storage →](05-volumes-storage.md)
