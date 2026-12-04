# Git tag va release

Tag Git tarixidagi ma’lum commit’ga nom beradi. Annotated tag muallif, sana, izoh va signature saqlaydi; release uchun shu turini ishlating. GitHub Release esa tag’ga bog‘langan izoh, asset va release sahifasidir.

## Jarayon

1. Main branch’dagi release commitni tanlang; CI yashil va `CHANGELOG`/migratsiya tayyor.
2. [Semantic Versioning](https://semver.org/): `MAJOR.MINOR.PATCH` — breaking change, backward-compatible feature, bug fix.
3. Tag yarating: `git tag -a v1.0.0 -m "Release v1.0.0"`.
4. Tekshiring: `git show v1.0.0`, `git tag --list`.
5. Yuboring: `git push origin v1.0.0`; barcha teglar uchun faqat kerak bo‘lsa `git push --tags`.
6. GitHub’da tag asosida Release/notes yozing va keyingi versiya uchun migration guide kiriting.

Tag push qilingandan keyin commitni almashtirib, o‘sha tag nomini boshqa narsaga qayta ishlatmang. Xato release bo‘lsa, yangi versiya chiqaring yoki repo policy bo‘yicha release’ni supersede qiling.

[Git book: tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging) · [GitHub Releases](https://docs.github.com/repositories/releasing-projects-on-github/about-releases)
