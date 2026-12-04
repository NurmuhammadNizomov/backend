# Bo'lim 8: Signals (PID 1, tini), Resource Limits (OOMKill) va Logging

[← Oldingi bo'lim: Container Security](07-security.md) | [Keyingi bo'lim: Kubernetes Asoslari →](09-kubernetes-basics.md)

Lokalda hammasi yaxshi ishlaydigan konteyner production'da restart paytida 30 soniya qotib qolishi, kutilmaganda `Exit Code 137` bilan o'lishi yoki server diskini log bilan to'ldirib qo'yishi mumkin. Bu bo'lim shu uchta runtime muammoning ildiz sababini va yechimini tushuntiradi.

---

## 1. PID 1 Muammosi va Graceful Shutdown

Linux kerneli `PID 1` (init jarayoni) ga alohida munosabatda bo'ladi: agar `PID 1` jarayoni signal handler (`SIGTERM`, `SIGINT`) ro'yxatdan o'tkazmagan bo'lsa, kernel unga kelgan `SIGTERM` ni **tashlab yuboradi** (oddiy jarayonlardan farqli ravishda o'ldirmaydi).

Konteynerda uchta keng tarqalgan xato bor:
1. **Shell form:** `CMD node dist/main.js` -> `/bin/sh` PID 1 bo'ladi, `SIGTERM` ni `node` ga uzatmaydi.
2. **`npm start`:** `CMD ["npm", "start"]` -> `npm` PID 1 bo'ladi, lekin `npm` ko'pincha signallarni child `node` jarayoniga to'g'ri uzatmaydi va zombie jarayonlar qoladi.
3. **Node.js signal handler yo'qligi:** `node` to'g'ridan-to'g'ri PID 1 bo'lganda ham, Node.js standart holatda `SIGTERM` uchun default handler ga ega emas (agar ilovada `process.on('SIGTERM', ...)` yozilmagan bo'lsa).

**To'g'ri yechim:**
1. `tini` (yoki `dumb-init`) ni PID 1 sifatida qo'yish (`docker run --init` ham shuni qiladi):

```dockerfile
FROM node:20-slim
RUN apt-get update && apt-get install -y --no-install-recommends tini \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

ENTRYPOINT ["/usr/bin/tini", "--"]
CMD ["node", "dist/main.js"]
```

`tini` PID 1 bo'lib, barcha `SIGTERM`/`SIGINT` signallarini child `node` jarayoniga uzatadi va yetim qolgan (zombie) jarayonlarni tozalab (reaping) turadi.

2. Ilova ichida `SIGTERM` ni ushlab, ochiq HTTP ulanishlarni va DB pool'ni yopish:

```typescript
const server = app.listen(3000);

const shutdown = async (signal: string) => {
  console.log(`${signal} qabul qilindi, server yopilmoqda...`);
  server.close(async () => {
    await dbPool.end();
    await redis.quit();
    process.exit(0);
  });
};

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

Natijada `docker stop` berganda konteyner 10-30 soniya osilib turib `SIGKILL` yemaydi, 1 soniyada toza yopiladi.

---

## 2. Memory Limits va OOMKill (Exit Code 137)

Konteyner `Exit Code 137` bilan to'xtasa (`128 + 9 = 137`, ya'ni `SIGKILL`), demak uni Linux OOM Killer o'ldirgan.

**Node.js dagi klassik tuzoq:**
Konteynerga `--memory=512m` limit qo'ydingiz, lekin Node.js V8 engine o'zining heap limitini (`--max-old-space-size`) konteyner cgroup dan emas, ba'zan host RAM dan (masalan 64 GB) kelib chiqib katta belgilashi yoki GC (Garbage Collector) kech ishga tushishi mumkin. Yoki V8 heap 400 MB ga yetib, ustiga C++ Buffer/native memory qo'shilganda jami 512 MB dan oshib ketadi va kernel jarayonni srazu `SIGKILL` bilan o'ldiradi.

**Yechim:**
V8 heap limitini konteyner RAM limitining ~70-75% ga sozlash (qolgan 25% V8 stack, native bufferlar va OS uchun):

```dockerfile
# 512MB konteyner uchun ~384MB heap limiti
ENV NODE_OPTIONS="--max-old-space-size=384"
CMD ["node", "dist/main.js"]
```

Tekshirish:
```bash
# Konteyner OOMKilled bo'lganini aniqlash
docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' my-api
# true 137
```

---

## 3. `json-file` Log Rotation

Docker standart holatda konteyner `stdout` va `stderr` larini `/var/lib/docker/containers/<id>/<id>-json.log` fayliga yozadi. **Standart konfiguratsiyada log hajmi cheklanmagan (`max-size` yo'q)!**

Agar ilova ko'p log yozsa (masalan debug rejim yoqilgan yoki xatolar siklga tushgan), bir necha kunda server diski 100% to'lib, butun tizim (PostgreSQL ham) ishdan chiqadi.

**Yechim 1: Global daemon darajasida (`/etc/docker/daemon.json`):**
```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "5"
  }
}
```
Keyin `sudo systemctl reload docker`. Har bir konteyner uchun maksimal `50MB * 5 = 250MB` log saqlanadi, eskilari avtomatik o'chiriladi.

**Yechim 2: Docker Compose darajasida:**
```yaml
services:
  api:
    image: my-api
    logging:
      driver: "json-file"
      options:
        max-size: "20m"
        max-file: "3"
```

Konteyner ichida logni faylga (`/app/logs/app.log`) yozmang, doim `stdout` / `stderr` ga JSON formatda chiqaring. Shunda Docker, Kubernetes va Loki/Fluentbit ularni oson yig'ib oladi.

---

[← Oldingi bo'lim: Container Security](07-security.md) | [Keyingi bo'lim: Kubernetes Asoslari →](09-kubernetes-basics.md)
