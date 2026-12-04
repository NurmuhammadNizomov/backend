# JavaScript Fullstack Developer yo‘l xaritasi

Bu roadmap bir texnologiyalar ro‘yxati emas: har bir bosqich oldingisiga tayanadi. Maqsad — web mahsulotni brauzerdan API va deploygacha tushunib qurish. React yoki Vue’dan bittasini avval chuqur o‘rganing; ikkalasini bir vaqtda boshlash shart emas.

## 0. Ish muhiti va internet poydevori

**O‘rganing:** fayl/papka, terminal, editor, browser DevTools, internet so‘rovi, URL/domain/DNS/hosting, HTTP so‘rov-javob, status code va header.

**Amaliyot:** brauzer Network panelida oddiy saytni kuzating; GitHub’da repo ochib, README yozing.

**Keyingisiga o‘tish belgisi:** request qayerdan kelib, serverga qanday borishini sodda qilib izohlay olasiz.

## 1. Git va GitHub — birinchi kundan

[Git kursi](01-foundations/git/00-index.md) bilan `status`, `add`, `commit`, `log`, `diff`, `branch`, `switch`, `merge`, `pull`, `push`ni o‘rganing. Branch, pull request, code review va conflictni kichik loyihada mashq qiling. Reflog, rebase va tag/release keyinroq.

**Loyiha:** har bir keyingi mashq alohida GitHub repo yoki tartibli monorepoda yuradi; o‘zgarishlar mazmunli commitlar bilan saqlanadi.

## 2. HTML, CSS va brauzer

[Frontend yo‘li](02-frontend/00-index.md)dagi HTML/CSS bo‘limidan semantik HTML, form, CSS box model, cascade, Flexbox, Grid, responsive/mobile-first, media query, accessibility va browser debuggingni o‘rganing. Keyin SEO asoslari, keyboard navigation va screen reader bilan tanishing.

**Loyiha:** dizayndan responsive ko‘p sahifali sayt; form validatsiyasi va klaviatura bilan to‘liq boshqarish.

## 3. JavaScript va browser API

[JavaScript kursi](01-foundations/js/00-index.md): qiymat/tur, shart/loop, funksiya, array/object, scope/closure, `this`, prototype, module, error handling. So‘ng DOM/event, fetch, Promise, async/await, event loop va browser storage.

**Loyiha:** vanilla JS’da API’dan ma’lumot olib, loading/error/empty state, qidiruv va formali UI yarating.

## 4. TypeScript va zamonaviy loyiha vositalari

[TypeScript](01-foundations/typescript/00-index.md), package manager (`npm` yoki `pnpm`dan bittasi), `package.json`, semver, environment variables, Vite, bundling/code splitting, ESLint/formatter va unit test poydevori. Git branch/PR odati davom etadi.

**Loyiha:** JavaScript loyihani strict TypeScript’ga o‘tkazing; build va lint/test komandalarini package scripts orqali ishga tushiring.

## 5. Frontend framework — avval bittasi

- **React yo‘li:** component va props → state/event → render va lifecycle tushunchasi → Hooks → forms/router → API → error/loading → test. [Ulangan React kursi](02-frontend/upstream-course/react/01-react-intro.md).
- **Vue yo‘li:** SFC/template → Composition API → reactivity → props/emits/slots → lifecycle → Vue Router → forms/API/test. [Ulangan Vue kursi](02-frontend/upstream-course/vue/01-vue-intro.md).

**Loyiha:** authsiz kichik web app: ro‘yxat, detail, qidiruv/filtr, form, responsive UI, xato/loading/empty state, test va deploy.

## 6. Data va state boshqaruvi

Avval client state bilan server state farqini aniqlang. React’da Context/Redux Toolkit/Zustand; Vue’da provide/inject, Pinia va Composition API patternlari. Server ma’lumoti uchun TanStack Query (React) yoki Vue Query; cache, invalidation, mutation va optimistic update’ni amalda ko‘ring. Forms, schema validation, pagination va WebSocket/SSE’ni ehtiyojga qarab qo‘shing.

## 7. Web arxitekturasi va production sifati

Component/modul/folder arxitekturasi → API layer → design system → monolith/modular monolith tushunchasi → FSD va monorepo. Keyin rendering tanlovi (CSR/SSR/SSG/ISR), caching, performance (Core Web Vitals/Lighthouse), accessibility/SEO, web security (XSS/CSRF/CORS/CSP/auth) va frontend test pyramid.

Microfrontend/Module Federation, custom library, Web Components, RxJS/streams va murakkab state patternlari — ularni oqlaydigan loyiha bo‘lganda o‘rganiladigan ilg‘or mavzular.

## 8. React/Vue meta-framework va deploy

Framework asosini tushungach, o‘zingiz tanlagan yo‘nalishda **Next.js (React)** yoki **Nuxt (Vue)**: routing, server/client boundary, data fetching, SSR/SSG, cache, metadata/SEO, server API/BFF, auth, error/loading boundary, deploy.

**Loyiha:** haqiqiy ehtiyojga mos web app; CI’da lint/test/build, preview deploy, environment secrets, monitoring va release notes bo‘lsin.

## 9. Backend yo‘li: Node.js

Frontend’dan API iste’mol qilishni o‘rgangach, [Node.js yo‘liga](03-backend/00-index.md) o‘ting: runtime/Event Loop → npm/ESM → Node API (`path`, `fs`, streams, timers, EventEmitter, process) → HTTP → Express yoki NestJS → REST/OpenAPI/auth → SQL/PostgreSQL → test → Redis/NoSQL → Docker/CI/CD → xavfsizlik/observability → distributed systems va system design.

Node.js ketma-ketligini [1–5 daraja mezoni](07-career/nodejs-levels.md) va Backend indeksi orqali kuzating. SQL/PostgreSQL va NoSQL’ni [ma’lumotlar bo‘limidan](04-data/00-index.md) o‘rganing.

## 10. Fullstack loyiha

Frontend va Node API’ni bitta mahsulotga ulang. SQL schema/migration/transaction, authorization, pagination, validation, logging, test, Docker va CI/CD qo‘shing. Katta tizim mavzulariga loyihada ehtiyoj paydo bo‘lganda o‘ting: microservices, queue, event-driven, scalability, reliability, cloud va system design.

## Qo‘shimcha tanlov yo‘llari

Asosiy web yo‘lini tugatgandan so‘ng, ehtiyoj bo‘lsa [React Native](02-frontend/upstream-course/) yoki desktop/webview kabi yaqin yo‘nalishlarga o‘ting. Bular web frontend poydevorini kechiktirmaydi.

## Har bosqichda mentor nazorati

Har mavzu bo‘yicha o‘zingizga so‘rang: **nimaga kerak, qanday ishlaydi, qanday xato qilinadi, qaysi holatda ishlatmayman, buni loyihamda qanday tekshiraman?** Javobni aytib bera olmasangiz, yana bitta kichik mashq qiling. Bosqichni tugatish video ko‘rish bilan emas, ishlaydigan loyiha va tushuntirish bilan o‘lchanadi.
