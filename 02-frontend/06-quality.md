# Web sifati: accessibility, SEO, test, performance va security

Bu mavzular framework’dan qat’i nazar mahsulot boshidan e’tiborga olinadi. Hammasini release oldi checklist’iga yig‘ib, oxiriga qoldirmang.

## Foydalanish qulayligi

- Responsive/mobile-first, keyboard navigation, semantic HTML, focus/contrast, reduced motion.
- SEO: server’da render bo‘lgan asosiy mazmun, title/description, URL, metadata va kerak bo‘lsa structured data.
- Brauzer mosligi: qo‘llab-quvvatlanadigan brauzerlarni tanlab, feature support’ni tekshiring.

## Test yozish tartibi

1. Pure function va utility uchun unit test.
2. User action orqali component va API integratsiyasi uchun integration test.
3. Muhim foydalanuvchi oqimlari uchun brauzerda E2E test.
4. Visual/regression test’ni dizayn yoki risk talab qilgandagina qo‘shing.

Vitest/Jest, Testing Library, Playwright/Cypress ichidan loyihaga mosini tanlang; o‘xshash ikki vositani bir paytda o‘rganish shart emas.

## Performance

Avval o‘lchang: DevTools/Lighthouse/Core Web Vitals → waterfall/bundle → bottleneck → o‘zgarish → qayta o‘lchash. Code splitting/lazy loading, image/font optimization, caching, virtualization yoki memoization’ni muammo o‘lchov bilan tasdiqlanganda ishlating.

## Web security

XSS va output encoding, CSRF va cookie policy, CORS maqsadi/cheklovi, CSP, HTTPS/TLS, authN/authZ, token storage, dependency update, secret handling’ni o‘rganing. CORS’ni authentication deb tushuntirmang; client’da private secret saqlamang.

## Build, release, deploy

Lint/type-check/test/build → artifact → preview/staging → migration/backward compatibility → canary/rollback imkoniyati → production → logs/metrics/errors. Branch/commit uchun Git, CI/CD uchun GitHub Actions yoki GitLab CI’ni o‘rganing.

[web.dev Performance](https://web.dev/explore/learn-core-web-vitals) · [MDN Accessibility](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility) · [OWASP Top 10](https://owasp.org/www-project-top-ten/) · [roadmap.sh Frontend Performance](https://roadmap.sh/frontend-performance)
