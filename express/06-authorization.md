# Bo'lim 6: Authorization — RBAC, ABAC va Ownership

Autentifikatsiya foydalanuvchini aniqlagandan keyin, avtorizatsiya "Bu foydalanuvchi aynan shu amalni bajarishga haqlimi?" degan savolga javob beradi.

---

## 1. RBAC (Role-Based Access Control) vs ABAC (Attribute-Based Access Control)

### RBAC
Foydalanuvchiga rollar (`admin`, `moderator`, `driver`, `customer`) biriktiriladi va har bir rolga ruxsatlar to'plami beriladi. Oddiy tizimlarda rol tekshiruvi middleware ko'rinishida yoziladi:

```ts
import { Request, Response, NextFunction } from 'express';

type Role = 'admin' | 'manager' | 'user';

export function requireRole(...allowedRoles: Role[]) {
  return (req: Request, res: Response, next: NextFunction) => {
    const user = req.user; // auth middleware dan kelgan
    if (!user) {
      res.status(401).json({ error: 'Unauthorized' });
      return;
    }

    if (!allowedRoles.includes(user.role)) {
      res.status(403).json({ error: 'Forbidden' });
      return;
    }

    next();
  };
}

app.delete('/api/users/:id', requireAuth, requireRole('admin'), deleteUserHandler);
```

**RBAC cheklovi:** Tizim murakkablashganida rollar ko'payib ketadi ("role explosion"): `branch_1_manager`, `branch_2_readonly_manager` kabi rollar paydo bo'ladi.

### ABAC
ABAC faqat rolga emas, balki uchta obyektning atributlariga qaraydi:
1. **Subject (Foydalanuvchi)**: `user.id`, `user.role`, `user.department`, `user.isVerified`.
2. **Resource (Obyekt)**: `order.ownerId`, `order.status`, `order.branchId`, `order.amount`.
3. **Environment (Muhit)**: vaqt, IP manzil, qurilma turi.

Masalan: "Buyurtmani faqat uning egasi o'chira oladi, agar buyurtma `pending` holatda bo'lsa; yoki `admin` har qanday vaqtda o'chira oladi."

```ts
interface User {
  id: string;
  role: 'admin' | 'user';
}

interface Order {
  id: string;
  userId: string;
  status: 'pending' | 'paid' | 'shipped';
}

export function canCancelOrder(user: User, order: Order): boolean {
  if (user.role === 'admin') return true;
  return order.userId === user.id && order.status === 'pending';
}
```

---

## 2. Resource Ownership tekshiruvi va IDOR himoyasi

**IDOR (Insecure Direct Object Reference)** OWASP API Security Top 10 da birinchi o'rinda turadi (BOLA: Broken Object Level Authorization).

Zaiflik ko'rinishi:
`GET /api/invoices/1054` so'rovi kelganda, `requireAuth` tokenni tekshiradi, lekin `1054`-raqamli hisob-faktura rostdan ham shu foydalanuvchiga tegishlimi yo'qmi, tekshirmaydi. Hujumchi `1055`, `1056` deb raqamni o'zgartirib, boshqa mijozlarning ma'lumotini o'qib oladi.

### To'g'ri yechim: Ownership ni database so'rovida ham, policy da ham tekshirish

Eng ishonchli usul: database query ning `WHERE` qismiga `user_id` ni qo'shish yoki obyektni olib, policy funksiyasi orqali tekshirish.

```ts
// 1-usul: SQL darajasida ownership (oddiy CRUD uchun juda qulay)
app.get('/api/orders/:id', requireAuth, async (req, res) => {
  const order = await orderRepo.findByIdAndUser(req.params.id, req.user!.id);
  if (!order) {
    // 403 emas, 404 qaytarish: hujumchi bunday ID mavjudligini bilmasligi kerak
    res.status(404).json({ error: 'Order not found' });
    return;
  }
  res.json(order);
});

// 2-usul: Admin ham kirishi mumkin bo'lgan holatda Policy funksiyasi
app.patch('/api/orders/:id/cancel', requireAuth, async (req, res) => {
  const order = await orderRepo.findById(req.params.id);
  if (!order) {
    res.status(404).json({ error: 'Order not found' });
    return;
  }

  if (!canCancelOrder(req.user!, order)) {
    res.status(403).json({ error: 'Forbidden' });
    return;
  }

  const updated = await orderService.cancel(order.id);
  res.json(updated);
});
```

### Production xatolari:
1. **Faqat frontend da tugmani yashirish**: Admin panelda "O'chirish" tugmasi ko'rinmasa ham, backend da `requireRole('admin')` bo'lmasa, `curl` bilan to'g'ridan-to'g'ri `DELETE` yuborib o'chirish mumkin.
2. **401 va 403 ni chalkashtirish**: `401 Unauthorized` foydalanuvchi tizimga kirmaganini (yoki token yaroqsizligini) bildiradi. `403 Forbidden` esa foydalanuvchi kimligi aniq, lekin bu resursga huquqi yo'qligini bildiradi.
3. **JWT ichidagi rolga ko'r-ko'rona ishonish**: Agar foydalanuvchi roli `admin` dan `user` ga tushirilsa, eski JWT muddati tugamaguncha token ichida `role: 'admin'` turaveradi. Kritik amallar (pul o'tkazish, rol o'zgartirish) uchun bazadan joriy holatni tekshirish yoki qisqa Access Token TTL ishlatish kerak.

---

**Keyingi bo'lim:** [07-error-handling.md](07-error-handling.md) — Markazlashgan xatoliklarni boshqarish va RFC 9457.
