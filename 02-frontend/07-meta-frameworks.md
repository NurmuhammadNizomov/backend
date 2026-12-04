# Next.js va Nuxt: React/Vue’dan keyin

Next.js — React ekotizimi, Nuxt — Vue ekotizimi. Avval component/state/routing/API va browser rendering tushunchalarini oling; keyin meta-framework konvensiyalarini o‘rganing.

## Umumiy tushunchalar

CSR/SSR/SSG/ISR qaysi muammoni hal qiladi; routing, server/client code chegarasi, data fetching, cache/revalidation, metadata/SEO, error/loading UI, auth va deploy. “SSR har doim tezroq” yoki “SSG hamma saytga mos” deb umumlashtirmang: interaktivlik, yangilanish talabi, traffic va infra xarajatini hisobga oling.

## Next.js yo‘li

1. App Router, file conventions, layouts/loading/error, Server/Client Components.
2. Data fetching va cache semantikasini o‘rganing; browser’da ishlaydigan kodni server’da ishlaydigan koddan ajrating.
3. Form/action/auth, route handlers, metadata/image/font optimization.
4. Production build, deploy, cache invalidation va upgrade policy.

[Next.js App Router rasmiy qo‘llanma](https://nextjs.org/docs/app) · [Support policy](https://nextjs.org/support-policy)

## Nuxt yo‘li

1. File-based routing, app/pages/layouts, auto-import va config.
2. `useFetch` / `useAsyncData` / `$fetch` vazifasi, SSR hydration va server routes.
3. Hybrid rendering, route rules, metadata, auth, error/loading.
4. Build/deploy adapter va migration notes.

[Nuxt 4 official docs](https://nuxt.com/docs/4.x/getting-started/introduction) · [Nuxt data fetching](https://nuxt.com/docs/4.x/getting-started/data-fetching)

Versiyalar tez o‘zgaradi. Tutorial boshlashdan oldin [SOURCES’dagi versiya qaydlarini](../SOURCES.md) tekshiring. Bu material oxirgi marta 2026-12-05 sanasida ko‘rib chiqilgan.
