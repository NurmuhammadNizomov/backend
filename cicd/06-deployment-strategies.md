# Bo'lim 6: Deployment Strategiyalari — Rolling, Blue-Green, Canary va Feature Flags

[← Oldingi bo'lim: Container Registry va Image Tagging](05-artifacts-registry.md) | [Keyingi bo'lim: DB Migrations CI/CD'da →](07-db-migrations-cicd.md)

Yangi kodni foydalanuvchilarga yetkazishning bir nechta usuli bor. Ularning har biri downtime, resurs sarfi va rollback tezligi bo'yicha farq qiladi.

---

## 1. Strategiyalar Taqqoslashi

| Strategiya | Qanday ishlaydi | Downtime | Qo'shimcha resurs | Rollback tezligi |
| :--- | :--- | :--- | :--- | :--- |
| **Recreate** | Eskisini to'liq o'chiradi -> yangisini yoqadi | Bor | 0% | Sekin (qayta deploy) |
| **Rolling Update** | Podlarni bitta-ikkitadan almashtiradi | Yo'q | ~10-25% | O'rtacha |
| **Blue-Green** | Ikki parallel muhit (Blue va Green); router/Nginx bir zumda almashtiradi | Yo'q | **100%** (2x server) | **Bir soniyada** (trafikni orqaga burish) |
| **Canary** | Avval 5% foydalanuvchiga beriladi, metrika yaxshi bo'lsa 25% -> 100% | Yo'q | ~5-20% | Juda tez |

---

## 2. Nginx Reverse Proxy Bilan Blue-Green Deploy Namunasi

Kubernetes siz oddiy VPS/VM larda ham Nginx upstream orqali zero-downtime Blue-Green deploy qilish mumkin:

```nginx
# /etc/nginx/conf.d/api-upstream.conf
# Deploy skripti bu faylni blue (3001) va green (3002) orasida almashtiradi
upstream backend_active {
    server 127.0.0.1:3001 max_fails=3 fail_timeout=10s;
    keepalive 32;
}
```

```nginx
# /etc/nginx/sites-available/api.mysite.uz
server {
    listen 443 ssl http2;
    server_name api.mysite.uz;

    ssl_certificate     /etc/letsencrypt/live/api.mysite.uz/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.mysite.uz/privkey.pem;

    location / {
        proxy_pass http://backend_active;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
    }
}
```

Deploy skripti mantiqi:
1. Hozir `blue` (3001) ishlayapti -> yangi versiya `green` (3002) da ko'tariladi.
2. `curl -f http://127.0.0.1:3002/health/ready` bilan tekshiriladi.
3. `api-upstream.conf` da port `3002` ga o'zgartiriladi va `nginx -t && systemctl reload nginx` qilinadi (`reload` ochiq ulanishlarni uzmaydi).
4. Muammo chiqsa, darhol `3001` ga qaytarilib `reload` qilinadi.

---

## 3. Canary Deploy va Argo Rollouts

Canary deployda yangi versiya kichik trafik ulushiga ochiladi:
1. Yangi `v2` Podga 5% trafik yo'naltiriladi (Ingress annotation yoki Service Mesh / Argo Rollouts orqali).
2. 10 daqiqa davomida Prometheus dan `5xx` error rate va `P99 latency` kuzatiladi.
3. Agar xato ko'paymasa, trafik 25% -> 50% -> 100% ga oshiriladi. Agar xato oshsa, avtomatik 0% ga tushiriladi.

---

## 4. Feature Flags: Deploy != Release

**Deploy** bu kodni serverga chiqarish (texnik jarayon).
**Release** bu yangi funksiyani foydalanuvchilarga yoqish (biznes jarayoni).

Feature Flag (LaunchDarkly, Unleash, yoki oddiy Redis/DB config) yordamida tugallanmagan kodni ham bemalol production'ga deploy qilish mumkin:

```typescript
if (await featureFlags.isEnabled('new-checkout-flow', { userId: req.user.id })) {
  return newCheckoutService.process(req.body);
}
return legacyCheckoutService.process(req.body);
```

Afzalligi: Agar yangi to'lov oqimida bug chiqsa, butun ilovani **rollback / redeploy qilish shart emas**, admin paneldan flagni o'chirasiz va 1 soniyada eski oqim ishlay boshlaydi.

---

[← Oldingi bo'lim: Container Registry va Image Tagging](05-artifacts-registry.md) | [Keyingi bo'lim: DB Migrations CI/CD'da →](07-db-migrations-cicd.md)
