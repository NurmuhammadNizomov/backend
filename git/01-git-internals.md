# Bo'lim 1: Git Ichki Tuzilishi — Blob, Tree, Commit, HEAD va Refs

Git fayllar orasidagi farqni (diff) emas, har bir commitda loyihaning to'liq holati (snapshot) ni saqlaydi. O'zgarmagan fayllar qayta nusxalanmaydi, ularga avvalgi obyektga havola beriladi.

## 1. Git Obyekt Modeli (`.git/objects`)

Git ichida to'rtta asosiy obyekt turi bor:
- **Blob**: fayl tarkibi (fayl nomi va huquqlari blob ichida saqlanmaydi).
- **Tree**: papka tuzilishi. Har bir yozuvda fayl nomi, huquqlar (`100644`, `100755`) va blob yoki boshqa tree'ga SHA-1 havola turadi.
- **Commit**: tree obyektiga havola, parent commit(lar), muallif va commit xabari.
- **Annotated Tag**: aniq commitga ishora qiluvchi imzolangan yoki izohli belgi.

```bash
git cat-file -t HEAD      # obyekt turi: commit
git cat-file -p HEAD      # tree va parent hashlarini ko'rish
```

## 2. Uchta Zona: Working Tree, Index (Staging), Repository

1. **Working Directory**: diskdagi tahrirlanayotgan fayllar.
2. **Staging Area (`.git/index`)**: keyingi commitga kiradigan snapshot tayyorlanadigan binar fayl. `git add` blob yaratadi va index'ni yangilaydi.
3. **Repository (`.git/objects`)**: `git commit` index'dagi holatdan `tree` va `commit` obyektlarini yozadi.

## 3. `HEAD` va Refs

Branch bu og'ir nusxa emas, shunchaki `.git/refs/heads/<branch>` faylida saqlanadigan 40 belgili commit hashidir. `HEAD` esa odatda joriy branchga ishora qiluvchi simvolik havola (`ref: refs/heads/main`). Agar `git checkout <commit-hash>` qilsangiz, `HEAD` to'g'ridan-to'g'ri commitga qaraydi va bu holat **detached HEAD** deyiladi.
