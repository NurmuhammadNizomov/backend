# Bo'lim 2: Branching, Merge vs Rebase va Cherry-Pick

## 1. Merge Strategiyalari

- **Fast-Forward**: maqsad branchda (`main`) siz branch ochganingizdan beri yangi commit bo'lmasa, Git shunchaki `main` ko'rsatkichini oldinga surib qo'yadi.
- **3-Way Merge**: ikkala branchda ham yangi commitlar bo'lsa, Git umumiy ajdod (merge base) va ikkita uch nuqtani solishtirib yangi merge commit yaratadi.

## 2. `git rebase` va Interactive Rebase

`git rebase main` sizning branchingizdagi commitlarni `main` ning eng oxirgi commitidan keyin qayta qo'yib chiqadi. Tarix chiziqli (linear) ko'rinishga keladi, lekin har bir ko'chirilgan commit **yangi SHA-1 hash** oladi.

```bash
# Oxirgi 4 ta commitni tartibga keltirish (squash, fixup, reword)
git rebase -i HEAD~4
```

**Asosiy qoida**: boshqalar ishlayotgan umumiy branch (`main`, `develop`) da hech qachon `rebase` qilmang. Shaxsiy feature branch'ni remote'ga qayta yozishda `--force` o'rniga `--force-with-lease` ishlating — bu kimdir sizdan keyin push qilgan bo'lsa ustidan yozib yuborishni to'xtatadi.

## 3. `git cherry-pick`

Boshqa branchdagi faqat bitta aniq commitni (masalan, hotfix'ni) joriy branchga ko'chirish uchun ishlatiladi:

```bash
git cherry-pick <commit-hash>
```
