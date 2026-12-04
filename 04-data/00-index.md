# 4-bosqich: ma’lumotlar va bazalar

Avval data model, query, transaction va index nima uchun kerakligini tushuning; keyin baza tanlang. “SQLmi yoki NoSQLmi?” degan umumiy javob yo‘q — tanlov access pattern va consistency talabiga bog‘liq.

## O‘rganish ketma-ketligi

1. [SQL’ni PostgreSQL’da o‘rganish](sql/00-index.md): schema/table/key, SELECT/WHERE/JOIN/GROUP BY, INSERT/UPDATE/DELETE.
2. [PostgreSQL kursi](postgresql/00-index.md): transaction, index, EXPLAIN, migration va production ishlashi.
3. [NoSQL](nosql/00-index.md): relational yondashuv bilan solishtiring, keyin [MongoDB](nosql/01-document-mongodb.md).
4. [Redis](redis/00-index.md): cache/session/queue uchun yordamchi storage; persistence va eviction.
5. Ish yoki ma’lumot turi talab qilsa ClickHouse yoki OpenSearch’ga o‘ting.

## Mentor topshirig‘i

Kichik e-commerce modeli yarating: users, products, orders. SQL’da query yozing, foreign key va unique constraint qo‘shing, transaction ichida order yarating, migration va rollback qiling. So‘ng MongoDB’da shu ma’lumotni qanday modellashtirishingizni chizing; qaysi query osonlashishi yoki qaysi o‘zgarish qimmatlashishini tushuntiring.
