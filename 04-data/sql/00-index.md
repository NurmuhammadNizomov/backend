# SQL poydevori

SQL relational bazalardagi jadval va ma’lumotlar bilan ishlash tili. Bu repoda SQL’ni PostgreSQL bilan birga o‘rganamiz, alohida database yo‘liga chalg‘imaymiz.

> Atamalar: **PostgreSQL** — database server; **`psql`** — unga ulanadigan terminal klienti. MySQL ham relational database bo‘lib, SQL asoslarining katta qismi o‘xshash. Dastlab alohida MySQL kursi shart emas; boshqa loyihada MySQL uchrasa, uning dialect va engine farqlarini rasmiy qo‘llanmadan tekshiring.

## O‘rganish ketma-ketligi

1. Database, table, row, column, data type, NULL.
2. Primary key, foreign key, unique key va constraint.
3. `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `LIKE`.
4. `INSERT`, `UPDATE`, `DELETE`; xavfsiz update va transaction.
5. `JOIN` (INNER/LEFT), aggregate (`COUNT`, `SUM`, `AVG`), `GROUP BY`, `HAVING`.
6. Subquery, CTE va window function.
7. Index maqsadi, `EXPLAIN`, normalization va schema migration.
8. Transaction, isolation, locking va constraint vazifasi.

## Amaliy mashq

Products/orders jadvali yarating. Sana oralig‘idagi buyurtma summasini, har bir foydalanuvchi buyurtmalari sonini va buyurtma qilmagan foydalanuvchilarni so‘rov qiling. Index qo‘shishdan oldin va keyin query plan’ni solishtiring.

[PostgreSQL SQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) · [SQLBolt](https://sqlbolt.com/)
