# Interview: Bo'lim 1-3 — CAP/PACELC, Load Balancing & Consistency

---

### 1. CAP va PACELC teoremalari o'rtasidagi farq nimada? `[Middle+]`

**Javob:**
CAP faqat tarmoq uzilishi (**P**) sodir bo'lganda **C** (Consistency) va **A** (Availability) o'rtasidagi tanlovni tasvirlaydi. **PACELC** esa tarmoq normal ishlayotgan paytda (**E**lse) ham **L**atency (tezlik) va **C**onsistency o'rtasida tanlov borligini ko'rsatadi. Masalan, DynamoDB tarmoq uzilganda AP, normal holatda esa tezlikni (L) tanlaydi (PA/EL).

---

### 2. L4 va L7 Load Balancer farqi nimada? Qachon qaysi biri ishlatiladi? `[Middle]`

**Javob:**
- **L4 (TCP/UDP)**: Faqat IP va portni ko'radi, HTTP paketni ochmaydi. Juda tez, minimal kechikish, TLS passthrough qiladi.
- **L7 (HTTP/gRPC)**: URL, header, cookie va body ni o'qiydi. Shu sababli path-based routing (`/api` -> service A), rate limiting va TLS termination qila oladi.

---

### 3. Oddiy `hash(key) % N` o'rniga nima uchun Consistent Hashing ishlatiladi? Virtual Nodes nima beradi? `[Senior]`

**Javob:**
`hash(key) % N` da serverlar soni (`N`) o'zgarsa (masalan, 1 ta Redis node o'chsa), deyarli barcha kalitlar boshqa serverga ko'chib ketadi va keshdan foyda qolmaydi (Cache Stampede). **Consistent Hashing** kalit va serverlarni Hash Ring aylanaga qo'yadi: node o'chsa faqat `1/N` qism kalit ko'chadi. **Virtual Nodes** esa har bir fizik serverni aylanada 100+ nuqtaga joylashtirib, yuklamaning notekis taqsimlanishini (hot-spot) bartaraf etadi.

---

### 4. Taqsimlangan tizimda `UUIDv4` o'rniga nega `UUIDv7` yoki `Snowflake ID` afzal? `[Middle+]`

**Javob:**
`UUIDv4` to'liq tasodifiy bo'lgani uchun PostgreSQL B-Tree indeksining har xil joylariga yoziladi, bu esa sahifa bo'linishi (page splits) va disk I/O sekinlashuviga olib keladi. `UUIDv7` (48-bit timestamp + random) va `Snowflake ID` (64-bit) vaqt bo'yicha o'suvchi (monotonically increasing) bo'lgani uchun B-Tree oxiriga ketma-ket qo'shiladi va insert tezligi yuqori bo'ladi.
