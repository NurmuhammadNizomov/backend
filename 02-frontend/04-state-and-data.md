# Frontend state, API va realtime

Avval state qayerda va kimga tegishli ekanini toping. Server’dan kelgan, cache qilinadigan ma’lumotni local UI state bilan bitta store’ga tiqish shart emas.

| Muammo | React’da | Vue’da | O‘rganiladigan tushuncha |
|---|---|---|---|
| Bitta component UI holati | `useState` | `ref` / `reactive` | input, modal, tab |
| Uzoq subtree dependency | Context | provide/inject | kam o‘zgaradigan qiymat; dependency scope |
| Katta client-side domain state | Redux Toolkit yoki Zustand | Pinia | normalize, actions, selectors, devtools |
| Server state | TanStack Query | TanStack Vue Query | cache key, stale time, invalidate, retry, optimistic update |
| Request tafsaga / input schemas | Fetch + Zod kabi validator | Fetch + schema validator | timeout, abort, error, parse |

## O‘rganish tartibi

1. REST/HTTP, JSON, status, auth/session, CORS va API xatolarini tushuning.
2. `loading`, `error`, `empty`, `success` holatlarning barchasini UI’da ko‘rsating.
3. Search/filter/pagination qo‘shing; debounce’ni talab bo‘lgandagina ishlating.
4. Form validation va mutation’ni qo‘llang; o‘zgargan server ma’lumotining cache’ini to‘g‘ri yangilang.
5. WebSocket/SSE’ni real-time ehtiyoj bo‘lganda qo‘shing; reconnect, auth, ordering/backpressure masalalarini o‘rganing.
6. RxJS/Observable’ni bir nechta event stream’ni birga boshqarish kerak bo‘lgan ilg‘or mavzu sifatida o‘rganing.

`WebSocket` browser va server orasidagi standart ikki tomonlama ulanish; Socket.IO reconnect va rooms kabi imkoniyatlari bor alohida protokol/abstraction. Ularni bir narsa deb hisoblamang.

## Rasmiy manbalar

[TanStack Query React](https://tanstack.com/query/latest/docs/framework/react/overview) · [Vue Query](https://tanstack.com/query/latest/docs/framework/vue/overview) · [Redux Toolkit](https://redux-toolkit.js.org/introduction/getting-started) · [Zustand](https://zustand.docs.pmnd.rs/getting-started/introduction) · [Pinia](https://pinia.vuejs.org/) · [MDN WebSocket](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket)
