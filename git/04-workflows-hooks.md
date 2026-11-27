# Bo'lim 4: Team Workflows, Hooks va Repository Gigiyenasi

## 1. Trunk-Based Development vs GitFlow

- **Trunk-Based Development (TBD)**: hamma `main` (trunk) ga qisqa umrli branchlar (`1–2` kun) orqali tez-tez merge qiladi, tugallanmagan funksiyalar **Feature Flag** ortiga yashiriladi. CI/CD va zamonaviy backend jamoalarida asosiy standart.
- **GitFlow**: `main`, `develop`, `release/*`, `hotfix/*` branchlari bilan uzoq reliz siklli loyihalar (masalan, qat'iy versiyalanadigan desktop/on-prem dasturlar) uchun mos.

## 2. Git Hooks va Conventional Commits

Loyiha sifatini commit paytida tekshirish:
- `pre-commit` (`husky` + `lint-staged`): faqat stage qilingan fayllarda linter/formatter yurgizadi.
- `commit-msg` (`commitlint`): `feat:`, `fix:`, `refactor:`, `docs:` kabi formatni majburlaydi — bu avtomatik changelog va SemVer relizlar yaratishga imkon beradi.

## 3. Secretlar va Katta Fayllar

`.env`, API kalitlar yoki katta binar fayllar (`.apk`, `.zip`) repo tarixiga tushmasligi uchun `.gitignore` boshidan sozlanadi. Agar secret tasodifan commit bo'lib qolsa, shunchaki keyingi commitda o'chirish yetarli emas (tarixda qoladi): kalitni zudlik bilan revoke qilib, tarixni `git filter-repo` bilan tozalash kerak.
