# Ilg‘or web mavzulari va tanlovlar

Bular tanish bo‘lishi foydali, lekin junior’dan barcha kutubxona va arxitektura usullarini bilish talab qilinmaydi. Mahsulot talabiga qarab bittadan tanlang.

## Web platforma

- **Web Components:** Custom Elements, Shadow DOM, templates va CSS isolation; framework ichida/aro reusable widget kerak bo‘lganda.
- **PWA/service worker:** offline yoki installable tajriba zarur bo‘lsa; cache versiya va stale data’ni boshqaring.
- **GraphQL:** query-driven API yoki ko‘p client ehtiyoji bo‘lsa; REST’ning o‘rnini har doim bosmaydi.
- **WebSocket/SSE:** realtime ehtiyoj bo‘lsa; state sync, reconnect, auth va connection cleanup.
- **RxJS/Observable:** ko‘p event stream’ni composable boshqarish zarur bo‘lsa.

## Frontend package va release

Custom library’ni consumer ehtiyoji, public API, tree-shaking, semver, changelog, migration guide va backward compatibility bilan ishlab chiqing. Monorepo’da workspace/package manager, task cache, changeset va affected CI tushunchalarini o‘rganing. Birinchi bosqichda custom library yozish shart emas.

## Rendering va streaming

HTML streaming, suspense/loading boundary, lazy loading va hydration’ni o‘lchab o‘rganing. UI server’da render bo‘lishi barcha component’lar client’dan ajraladi degani emas; browser-only API’ni client boundary’da qoldiring.

[MDN Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components) · [MDN Service Worker](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) · [roadmap.sh Frontend](https://roadmap.sh/frontend)
