# Bo'lim 10: Load, Stress & Spike Testing (`k6`) va Bottleneck Topish

[← Oldingi bo'lim: Contract Testing](09-contract-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: CI & Quality →](11-ci-quality.md)

Funksional testlar kod **to'g'ri** ishlashini tekshiradi. Yuklama testlari (Performance testing) esa tizim bir vaqtda minglab so'rov kelganda **qanchalik tez** ishlashini va **qayerda sinishini** ko'rsatadi.

---

## 1. Yuklama Testlarining 5 Turi

| Test turi | Maqsad | Qanday o'tkaziladi |
| :--- | :--- | :--- |
| **Smoke Test** | Skript va endpoint xatosiz ishlashini tekshirish | 1-5 VU (Virtual User), 1 daqiqa |
| **Load Test** | Kutilayotgan normal va peak trafikda tizim holati | Masalan 200 VU, 10-15 daqiqa |
| **Stress Test** | Tizimning sinish nuqtasini (breaking point) topish | Yuklamani bosqichma-bosqich oshirib borish (100 -> 500 -> 1500 VU) |
| **Spike Test** | To'satdan keladigan keskin sakrash (aksiya, konsert chiptasi) | 20 VU dan 10 soniyada 1000 VU ga sakrash |
| **Soak (Endurance) Test** | Uzoq vaqt davomida memory leak va pool exhaustion'ni ushlash | O'rtacha yuklama bilan 2-12 soat |

---

## 2. `k6` Bilan Ssenariy Yozish

`k6` (Grafana) Go da yozilgan, lekin test ssenariylari JavaScript'da yoziladi. Bir mashinadan o'n minglab RPS bera oladi.

```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 50 },  // Ramp-up: 50 VU ga chiqish
    { duration: '3m', target: 50 },  // Barqaror yuklama
    { duration: '30s', target: 0 },  // Ramp-down
  ],
  thresholds: {
    // 95% so'rovlar 250ms dan tez bo'lishi shart
    http_req_duration: ['p(95)<250', 'p(99)<500'],
    // Xatolik darajasi 1% dan kam bo'lishi shart
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.get('https://staging-api.example.com/api/v1/drivers/nearby?lat=41.3&lng=69.2');

  check(res, {
    'status 200': (r) => r.status === 200,
    'javob bo\'sh emas': (r) => r.body.length > 0,
  });

  sleep(1); // Foydalanuvchi pauzasi (think time)
}
```

### Muhim Metrikalar: Nega Average Latency Aldaydi?
Hech qachon **o'rtacha (average)** javob vaqtiga qarab xulosa chiqarmang. Agar 99 ta so'rov 10ms da, 1 ta so'rov 5000ms da ishlasa, o'rtacha vaqt 59ms ko'rinadi, lekin 1% foydalanuvchi 5 soniya kutmoqda. Doim **p95** va **p99** (percentile) ga qarang.

---

## 3. Bottleneck Topish: Connection Pool Exhaustion va Memory Leak

Load va Soak testlar paytida backend ko'pincha quyidagi uchta sababdan biridan yiqiladi:

1. **DB Connection Pool Exhaustion:**
   - *Belgi:* CPU 20% da turibdi, lekin `p99` latency 5-10 soniyaga chiqib ketgan va `timeout waiting for connection from pool` xatosi chiqadi.
   - *Sabab:* Sekin SQL so'rov (indeks yo'q) yoki tashqi HTTP so'rov DB tranzaksiyasi ichida qolib ketgan, natijada pool'dagi barcha connectionlar band.
2. **Memory Leak (Soak testda ko'rinadi):**
   - *Belgi:* Birinchi 20 daqiqa hammasi yaxshi, 2 soatdan keyin Node.js heap to'lib `OOMKilled` bo'ladi.
   - *Sabab:* Global `Map` yoki cache ichida tozalanmaydigan obyektlar, yopilmagan event listenerlar.
3. **Event Loop Blocking (Node.js):**
   - *Belgi:* Bitta og'ir JSON.parse, sinxron `bcrypt.hashSync` yoki regex (ReDoS) barcha boshqa so'rovlarni to'xtatib qo'yadi.

Yuklama testini har doim **monitoring (Prometheus + Grafana)** yoqilgan holatda o'tkazing: `k6` tashqaridan qancha kechikish borligini ko'rsatadi, Grafana esa buning sababi CPU, DB lock yoki Event Loop ekanini ko'rsatadi.

---

[← Oldingi bo'lim: Contract Testing](09-contract-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: CI & Quality →](11-ci-quality.md)
