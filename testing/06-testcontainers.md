# Bo'lim 6: Testcontainers — Ephemeral Docker Muhitida Testlash

[← Oldingi bo'lim: Integration Testing](05-integration-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: E2E Testing →](07-e2e-testing.md)

Oldin integration test yozish uchun dasturchi kompyuterida `docker-compose up` qilib qo'yishi, CI da esa alohida servislar sozlashi kerak edi. Portlar band bo'lishi yoki eski test ma'lumotlari qolib ketishi doimiy muammo edi. **Testcontainers** bu jarayonni test kodining o'ziga olib kiradi: test ishga tushganda kerakli Docker konteynerni ko'taradi, portni dinamik oladi va test tugagach hammasini tozalaydi.

---

## 1. Testcontainers Arxitekturasi

Testcontainers quyidagi tartibda ishlaydi:

```text
[Test Runner (Vitest)]
       │
       ├──> Docker Socket (/var/run/docker.sock)
       │         ├──> [Ryuk Cleanup Container] (test to'xtasa ham konteynerlarni o'chiradi)
       │         ├──> [PostgreSQL 18 Container] (random host port: 54321 -> 5432)
       │         └──> [Redis 7 Container] (random host port: 54322 -> 6379)
```

**Ryuk daemon** muhim rol o'ynaydi: agar siz testni yarim yo'lda `Ctrl+C` bilan to'xtatsangiz yoki jarayon crash bo'lsa, Ryuk bir necha soniya ichida test yaratgan barcha konteyner va networklarni avtomatik o'chiradi.

---

## 2. `globalSetup` da Bitta Konteyner Ko'tarish

Har bir test fayli uchun alohida PostgreSQL konteyner ko'tarish juda sekin (har biri 2-4 soniya). To'g'ri yondashuv: butun test suite uchun **`globalSetup`** da bitta konteyner ko'tarish va har bir test fayli/worker ichida alohida database yoki schema bilan izolyatsiya qilish.

```ts
// tests/global-setup.ts
import { PostgreSqlContainer, StartedPostgreSqlContainer } from '@testcontainers/postgresql';

let container: StartedPostgreSqlContainer;

export async function setup() {
  container = await new PostgreSqlContainer('postgres:18-alpine')
    .withDatabase('test_db')
    .withUsername('test')
    .withPassword('test')
    .start();

  // Connection string'ni barcha test workerlarga uzatamiz
  process.env.DATABASE_URL = container.getConnectionUri();
}

export async function teardown() {
  await container?.stop();
}
```

`vitest.config.ts` da ulash:

```ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globalSetup: ['./tests/global-setup.ts'],
    testTimeout: 30_000,
  },
});
```

### Reusable Containers (Lokal Tezlik Uchun)
Lokal kompyuterda har safar test yurganda konteynerning 3 soniyada ko'tarilishini kutmaslik uchun `.withReuse()` dan foydalanish mumkin (bu rejimda Ryuk konteynerni o'chirmaydi, keyingi test uni qayta ishlatadi). CI muhitida esa har doim toza konteyner ko'tarilgani ma'qul.

---

## 3. Migratsiyalarni Test Ichida Tekshirish

Testcontainers'ning katta foydalaridan biri: sizning SQL migratsiya fayllaringiz haqiqatan ham bo'sh bazada xatosiz ishlashini har safar tekshirib beradi.

```ts
// tests/db-helper.ts
import { Pool } from 'pg';
import { migrate } from 'drizzle-orm/node-postgres/migrator'; // yoki prisma/knex/raw sql
import { drizzle } from 'drizzle-orm/node-postgres';

export async function createIsolatedTestDb(baseUri: string, dbName: string) {
  const adminPool = new Pool({ connectionString: baseUri });
  await adminPool.query(`CREATE DATABASE "${dbName}"`);
  await adminPool.end();

  const url = new URL(baseUri);
  url.pathname = `/${dbName}`;

  const pool = new Pool({ connectionString: url.toString() });
  const db = drizzle(pool);

  // Barcha migratsiyalar noldan yuritiladi
  await migrate(db, { migrationsFolder: './drizzle' });

  return {
    pool,
    db,
    cleanup: async () => {
      await pool.end();
      const dropPool = new Pool({ connectionString: baseUri });
      await dropPool.query(`DROP DATABASE IF EXISTS "${dbName}" WITH (FORCE)`);
      await dropPool.end();
    },
  };
}
```

Bu yondashuv bilan `CREATE INDEX CONCURRENTLY` xatolari, noto'g'ri foreign key tartibi yoki enum konfliktlari production'ga chiqmasdan CI da ushlanadi.

---

[← Oldingi bo'lim: Integration Testing](05-integration-testing.md) | [Mundarija](00-index.md) | [Keyingi bo'lim: E2E Testing →](07-e2e-testing.md)
