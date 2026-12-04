# Frontend arxitekturasi va system design

Arxitektura papkalar nomidan iborat emas: u tizim qismlari, ularning bog‘liqligi, ma’lumot oqimi va o‘zgarish sabablarini tashkil qilish usuli. Arxitekturadan haqiqiy muammoni kamaytirish uchun foydalaning.

## O‘rganish tartibi

1. **Loyiha tarkibi:** package manager, compiler/transpiler, bundler/dev server, API layer, state, routing, UI kit, tests, config, CI.
2. **UI va data patterns:** composition, unidirectional data flow, feature/domain grouping, dependency boundary.
3. **Monolith:** bitta deploy qilinadigan web app; modul chegarasini toza saqlash.
4. **Folder arxitektura:** route/page bo‘yicha, layer bo‘yicha, feature/domain bo‘yicha — loyiha hajmi bilan solishtiring.
5. **FSD:** layers → slices → segments, import rules/public API; `processes` eskirgan layer, yangi loyihada ishlatmang.
6. **Design system:** design token, component contract, accessibility, versioning, documentation va adoption.
7. **Monorepo/polyrepo:** shared packages, CI scope, ownership, changeset/release; monorepo o‘zi arxitektura yechimi emas.
8. **Microfrontend:** mustaqil jamoa/deploy zarurati bo‘lsa; Module Federation kabi runtime integratsiyaning versiya, CSS, auth va failure trade-off’larini hisoblang.
9. **System design:** talab → trafik/chegara → render/data/cache → API → failure/error budget → monitoring → trade-off.

## Ko‘p uchraydigan xato

Qatlamlarni ortiqcha ko‘paytirish, hamma state’ni global qilish, UI’dan HTTP’ga tartibsiz murojaat, bitta modelni server/client/form uchun ishlatish, kichik app’da FSD yoki microfrontend joriy qilish — ko‘p uchraydigan xatolar. Avval sodda tuzilma; murakkablikni foydalanuvchi ehtiyoji va o‘zgarish tezligiga qarab oshiring.

## Amaliyot

Bir app’ning folder structure va import oqimini chizing. Keyin bitta feature qo‘shish va olib tashlash uchun qaysi papkalar o‘zgarishini ko‘rsating. Kichik jamoa uchun monolith va katta mustaqil jamoalar uchun microfrontend trade-off’larini yozing.

[FSD rasmiy overview](https://feature-sliced.design/docs/get-started/overview) · [Module Federation](https://module-federation.io/) · [roadmap.sh Software Architect](https://roadmap.sh/software-architect)
