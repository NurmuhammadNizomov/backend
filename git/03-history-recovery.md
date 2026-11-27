# Bo'lim 3: Tarixni Tiklash va Diagnostika — Reflog, Bisect, Worktree

## 1. `reset` vs `revert`

- **`git reset`**: branch ko'rsatkichini orqaga qaytaradi (tarixni o'zgartiradi):
  - `--soft`: commitni bekor qiladi, o'zgarishlar Staging'da qoladi.
  - `--mixed` (default): Staging'ni ham tozalaydi, o'zgarishlar Working Directory'da qoladi.
  - `--hard`: Working Directory'dagi o'zgarishlarni ham o'chiradi.
- **`git revert <hash>`**: eski commitni bekor qiluvchi **yangi commit** yaratadi. Umumiy branchlarda xavfsiz usul shu.

## 2. `git reflog` — Yo'qolgan Commitni Tiklash

`reset --hard` yoki noto'g'ri `rebase` dan keyin ham commitlar darhol o'chmaydi (GC ishlaguncha ~30-90 kun saqlanadi).

```bash
git reflog
git checkout -b recovered-work HEAD@{2}
```

## 3. `git bisect` — Bug Kiritgan Commitni Topish

1000 ta commit orasidan qaysi biri testni sindirganini binary search bilan ~10 qadamda topadi:

```bash
git bisect start
git bisect bad HEAD
git bisect good v1.4.0
# Yoki avtomatik skript bilan:
git bisect run npm test
```

## 4. `git worktree`

Bir vaqtda ikkita branchda (masalan, `main` da hotfix va `feat/x` da katta vazifa) `node_modules` yoki build keshini buzmasdan ishlash uchun alohida papka ochadi:

```bash
git worktree add ../backend-hotfix hotfix/auth
```
