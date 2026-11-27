# Bo'lim 9: Monitoring & Observability — Prometheus, Grafana, Loki va Alerting

[← Oldingi bo'lim: Secrets Management](08-secrets-security.md) | [Interview Savollari →](interview/00-index.md)

Kod production'ga chiqqandan keyin CI/CD ishi tugamaydi. Tizim sog'lom ishlayaptimi, qaysi endpoint sekinlashdi, nega 500 xato chiqyapti? Buni bilish uchun **Observability** kerak.

---

## 1. Observabilityning 3 Ustuni

1. **Metrics (Prometheus):** Vaqt bo'yicha raqamli o'lchovlar (CPU, RAM, RPS, HTTP 5xx soni, P99 latency). Arzon saqlanadi, tez hisoblanadi, alerting uchun asos.
2. **Logs (Grafana Loki / ELK):** Aniq hodisalar haqida strukturalangan JSON yozuvlar (`{"level":"error","traceId":"abc","orderId":42,"msg":"payment timeout"}`).
3. **Traces (OpenTelemetry / Jaeger / Tempo):** Bitta foydalanuvchi so'rovining bir nechta mikroservislar (`API Gateway -> Orders -> Payment -> Postgres`) bo'ylab o'tish yo'li va har bir qadamga ketgan vaqt.

---

## 2. Prometheus: Pull Model, RED/USE Metodlari va Config

Prometheus pull modelida ishlaydi: u har 15 soniyada servislarning `/metrics` endpointidan (HTTP) ma'lumotlarni yig'ib (scrape) oladi.

Backend servislar uchun **RED** metodi:
- **R**ate: Sekundiga so'rovlar soni (RPS).
- **E**rrors: Xato so'rovlar ulushi (5xx rate).
- **D**uration: So'rovlar davomiyligi (P50, P95, P99 histogram).

Infratuzilma (Node, DB, Redis) uchun **USE** metodi: **U**tilization, **S**aturation, **E**rrors.

### `prometheus.yml` va Alerting Qoidasi Namunasi

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alerts.yml

scrape_configs:
  - job_name: "orders-api"
    metrics_path: /metrics
    static_configs:
      - targets: ["orders-api-svc.prod.svc.cluster.local:80"]
```

Kubernetes'da `kube-prometheus-stack` bilan `ServiceMonitor` ishlatiladi:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: orders-api-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: orders-api
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```

### Muhim PromQL So'rovlari (Grafana va Alertlar uchun)

```promql
# 1. Oxirgi 5 daqiqadagi RPS
sum(rate(http_requests_total{job="orders-api"}[5m]))

# 2. 5xx error rate foizda (Alert: > 1% bo'lsa)
sum(rate(http_requests_total{job="orders-api", status=~"5.."}[5m]))
/
sum(rate(http_requests_total{job="orders-api"}[5m])) * 100

# 3. P99 Latency (sekundda)
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{job="orders-api"}[5m])) by (le))
```

Alert rule (`/etc/prometheus/alerts.yml`):
```yaml
groups:
  - name: api-alerts
    rules:
      - alert: HighErrorRate
        expr: |
          (sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) > 0.01
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "5xx error rate 1% dan oshdi"
```

---

## 3. Loki (Log Aggregation)

Elasticsearch (ELK) barcha log matnini to'liq indekslagani uchun juda ko'p RAM va disk yeydi. **Grafana Loki** esa faqat metadata label'larni (`namespace`, `pod`, `app`, `level`) indekslaydi, log matnini esa siqilgan holda S3/diskda saqlaydi. Natijada xarajati ancha arzon va Grafana ichida Prometheus metrikalari bilan birga ko'rinadi.

LogQL so'rovi namunasi:
```logql
{namespace="prod", app="orders-api"} | json | level="error" | line_format "{{.traceId}} {{.msg}}"
```

---

## 4. DORA Metrics (CI/CD Samaradorligini O'lchash)

Engineering jamoa va CI/CD jarayoni qanchalik samarali ekanini 4 ta DORA metrikasi ko'rsatadi:

| Metrika | Nimani o'lchaydi | Elite jamoa ko'rsatkichi |
| :--- | :--- | :--- |
| **Deployment Frequency** | Production'ga necha marta deploy qilinadi | Kuniga bir necha marta (on-demand) |
| **Lead Time for Changes** | Commit dan production'gacha ketadigan vaqt | 1 soatdan kam |
| **Change Failure Rate** | Necha foiz deploy muammo/rollback keltirib chiqaradi | 0-15% |
| **MTTR (Mean Time to Recovery)** | Production yiqilganda tiklashga ketadigan vaqt | 1 soatdan kam |

---

[← Oldingi bo'lim: Secrets Management](08-secrets-security.md) | [Interview Savollari →](interview/00-index.md)
