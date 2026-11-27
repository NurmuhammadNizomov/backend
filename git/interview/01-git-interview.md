# Git Interview Savollari

### 1. `[Middle]` `git merge` va `git rebase` o'rtasidagi asosiy farq nima va qaysi holatda qaysi biri ishlatiladi?
**Javob:** `merge` ikki branch tarixini saqlab yangi merge commit yaratadi. `rebase` esa joriy branchdagi commitlarni maqsad branch uchiga yangi SHA-1 hashlar bilan qayta yozadi va tarixni chiziqli qiladi. Shaxsiy feature branch'ni yangilashda `rebase`, umumiy `main`/`develop` ga birlashtirishda esa `merge` (yoki PR squash-merge) xavfsizroq.

### 2. `[Middle+]` `git push --force` va `git push --force-with-lease` farqi nima?
**Javob:** `--force` remote branchdagi barcha o'zgarishlarni so'rovsiz ustidan yozib yuboradi. `--force-with-lease` esa avval remote uch nuqta siz oxirgi fetch qilgan holatda ekanini tekshiradi; agar hamkasbingiz u yerga yangi commit push qilgan bo'lsa, pushni rad etadi.

### 3. `[Middle]` `git reset` turlari (`--soft`, `--mixed`, `--hard`) va `git revert` qachon ishlatiladi?
**Javob:** `reset` branch ko'rsatkichini orqaga suradi: `--soft` o'zgarishlarni Staging'da qoldiradi, `--mixed` Working Directory'ga tushiradi, `--hard` hammasini o'chiradi. `revert` tarixni o'zgartirmasdan teskari commit qo'shadi, shuning uchun allaqachon push qilingan umumiy branchlarda faqat `revert` ishlatiladi.

### 4. `[Senior]` `git reset --hard` qilib yuborilgan commitni qanday qaytarish mumkin?
**Javob:** `git reflog` orqali `HEAD` ning oldingi pozitsiyalari ro'yxatini ko'rib, kerakli `HEAD@{n}` hashidan yangi branch (`git checkout -b fix HEAD@{n}`) ochiladi. Blob va commit obyektlari Git GC ishlaguncha `.git/objects` ichida saqlanadi.

### 5. `[Senior]` Production'ga secret kalit commit qilib push qilinsa nima qilish kerak?
**Javob:** Birinchi qadam har doim kalitni provider tomondan **revoke / rotate** qilish. Chunki tarixni `git filter-repo` bilan tozalab force-push qilsangiz ham, kimdir repo'ni allaqachon pull qilgan yoki botlar skanerlashga ulgurgan bo'lishi mumkin.
