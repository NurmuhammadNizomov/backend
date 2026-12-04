# Git — Mavzular Rejasi

### Birinchi hafta
- Har kuni `status` → `add` → `commit` → `push` jarayonini ishlating; feature branch ochib GitHub Pull Request yuboring.
- `.gitignore`, `README.md` va remote tushunchalarini o‘rganing.

---

### `01-git-internals.md` — Git Ichki Tuzilishi
- `.git/objects`: `blob`, `tree`, `commit`, `tag` va SHA-1/SHA-256 xeshlash
- Working Directory → Staging Area (Index) → Repository
- `HEAD`, `refs/heads/*`, detached HEAD holati

### `02-branching-rebase.md` — Merge, Rebase va Cherry-Pick
- Fast-forward vs 3-way merge
- `git rebase` va `git rebase -i` (`squash`, `fixup`, `reword`, `drop`)
- Golden rule of rebasing (umumiy branchlarga `push --force` emas, `--force-with-lease`)
- `git cherry-pick` va conflict hal qilish

### `03-history-recovery.md` — Reflog, Bisect va Worktree
- `git reset` (`--soft`, `--mixed`, `--hard`) vs `git revert`
- `git reflog` bilan o'chib ketgan commitlarni qaytarish
- `git bisect` (binary search orqali bug kiritgan commitni topish)
- `git worktree` (bir vaqtda bir nechta branchda ishlash)

### `04-workflows-hooks.md` — Workflows va Hooks
- Trunk-Based Development vs GitFlow
- Annotated tag, SemVer, changelog ба GitHub Release — `05-tags-releases.md`
- Conventional Commits, `husky`, `lint-staged`, `commitlint`
- `.gitignore`, katta fayllar (LFS) va secretlar tarixga tushib qolganda tozalash
