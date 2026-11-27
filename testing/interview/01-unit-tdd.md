# Testing Interview Savollari: Strategy, Unit Testing, Test Doubles & TDD (Bo'lim 1-4)

[← Interview Mundarijasi](00-index.md) | [Keyingi: Integration, Testcontainers & E2E →](05-integration-e2e.md)

---

### 1. `[Junior+]` Backend loyihasida nega Testing Piramidasi o'rniga ko'proq Testing Trophy tavsiya etiladi?

**Javob:**
Backend API'larda asosiy xatolar kodning ichidagi matematikada emas, modullararo chegaralarda chiqadi: SQL so'rovining xatosi, transaction izolyatsiyasi, validation yoki serialization. Unit testlar DB'ni mock qilgani uchun bu xatolarni ko'rmaydi. Testing Trophy esa asosiy urg'uni **Integration testlarga** (real PostgreSQL/Redis bilan) va **Static Analysis** ga (TypeScript strict, linter) beradi, unit testlarni esa murakkab biznes qoidalari va hisob-kitoblar uchun qoldiradi.

---

### 2. `[Middle]` Solitary va Sociable unit testlarning farqi nimada? Qaysi birini tanlash ma'qul?

**Javob:**
- **Solitary (London school):** Test qilinayotgan classning barcha bog'liqliklari (hatto ichki helper va domain servislari ham) mock qilinadi.
- **Sociable (Classicist school):** Faqat tashqi va sekin chegaralar (DB, HTTP client, email, clock) almashtiriladi, ichki domain obyektlari real ishlaydi.

Backend'da **Sociable** yondashuv afzalroq, chunki ichki kodni refactor qilganingizda testlar sinib ketmaydi (implementation details'ga bog'lanib qolmaydi).

---

### 3. `[Middle]` Stub, Mock, Spy va Fake o'rtasidagi farqni misol bilan tushuntiring.

**Javob:**
- **Stub:** Oldindan belgilangan tayyor javobni qaytaradi (`getRate: () => 12800`), mantiq saqlamaydi.
- **Spy:** Real funksiyani o'rab olib, u necha marta va qanday argumentlar bilan chaqirilganini yozib boradi.
- **Mock:** Oldindan kutilgan chaqiruvlarni belgilab, test oxirida aynan shu chaqiruvlar bajarilganini tekshiradi.
- **Fake:** Haqiqiy komponentning soddalashtirilgan, ishlaydigan varianti (masalan, `Map` asosidagi `InMemoryUserRepository`).

---

### 4. `[Middle+]` 100% Code Coverage bo'lsa ham kodda bug bo'lishi mumkinmi?

**Javob:**
Ha. Line coverage faqat qatorlar **bajarilganini** o'lchaydi, mantiq to'g'ri **tekshirilganini** emas. Masalan, `assert` yozmasdan funksiyani chaqirib qo'yish ham 100% coverage beradi. Shuningdek, boundary holatlar (`0`, manfiy son, `null`, float yaxlitlash) tekshirilmasa ham barcha qatorlar bajarilishi mumkin. Testlar sifatini o'lchash uchun **Mutation testing** (Stryker) ishlatiladi.

---

### 5. `[Middle]` Vaqt (`Date.now()`) va `Math.random()` ga bog'liq funksiyani qanday deterministic test qilasiz?

**Javob:**
Ikki yo'l bor:
1. Test runner'ning fake timerlaridan foydalanish (`vi.useFakeTimers()`, `vi.setSystemTime(...)`).
2. Vaqt va random generatsiyasini Dependency Injection orqali `Clock` yoki `IdGenerator` interfeysi sifatida uzatish. Testda doimiy qiymat qaytaradigan stub beriladi. Bu usul testlarni parallel yuritishda ham muammo chiqarmaydi.

---

### 6. `[Senior]` Over-mocking qanday muammolarga olib keladi va uni qanday oldini olasiz?

**Javob:**
Over-mocking'da har bir ichki metod mock qilinib, `expect(repo.save).toHaveBeenCalledBefore(...)` kabi ichki tartib tekshiriladi. Bu **fragile testlar** keltirib chiqaradi: kodni refactor qilganda biznes natija o'zgarmasa ham testlar qizaradi. Qolaversa, mock o'zingiz yozgan javobni qaytargani uchun real integratsiya xatolari yashirinib qoladi. Yechim: faqat tashqi I/O chegaralarini (tashqi API, DB) **Fake** yoki **Testcontainers** bilan almashtirish, ichki domain mantiqni real holatda testlash.

---

[← Interview Mundarijasi](00-index.md) | [Keyingi: Integration, Testcontainers & E2E →](05-integration-e2e.md)
