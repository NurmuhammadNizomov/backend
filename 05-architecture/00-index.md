# 5-bosqich: arxitektura va taqsimlangan tizimlar

Murakkablikni arxitektura uchun emas, mahsulot muammosi uchun qo‘shing. Avval bitta deploy qilinadigan modular monolith va ishonchli SQL transaction; keyin kerak bo‘lsa navbat, cache, event va servis chegaralari.

## Ketma-ketlik

1. [System design](system-design/00-index.md): user/API/data/traffic/failure/availability trade-off.
2. Modular monolith, layered/hexagonal boundary, dependency direction, DDD vocabulary.
3. Redis/cache, idempotency, rate limit, retry/backoff, timeout/circuit breaker.
4. [RabbitMQ](rabbitmq/00-index.md) yoki [Kafka](kafka/00-index.md) — event va task queue farqini tushunib tanlang.
5. Event-driven patterns: outbox, saga, dead letter, ordering, delivery semantics.
6. [Temporal](temporal/00-index.md) — uzoq ishlaydigan, nosozlikdan tiklanishi kerak workflow’lar uchun.
7. Microservices, partitioning, capacity planning va observability’ni tizimdagi scale yoki nosozlik ehtiyojini ko‘rgach o‘rganing.

Frontend architecture va system design [frontend bo‘limida](../02-frontend/05-architecture.md).
