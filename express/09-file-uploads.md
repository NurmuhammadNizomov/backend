# Bo'lim 9: File Upload, Streaming va Multer/Busboy

Fayl yuklash HTTP da `multipart/form-data` protokoli orqali ishlaydi. Har bir maydon va fayl maxsus `boundary` satri bilan ajratilgan qismlar (parts) shaklida oqib keladi.

---

## 1. `multer` (disk vs memory) vs `busboy` (pure streaming)

Express `express.json()` bilan `multipart/form-data` ni o'qimaydi. Buning uchun `multer` yoki `busboy` ishlatiladi.

1. **`multer.memoryStorage()`**: Faylni to'liq RAM ga (`Buffer`) yuklaydi.
   - **Xavfi:** Bir vaqtda 20 ta foydalanuvchi 50 MB lik fayl yuklasa, 1 GB RAM band bo'ladi va Node.js OOM bilan qulaydi. Faqat juda kichik fayllar (1-2 MB) uchun ishlatish mumkin.
2. **`multer.diskStorage()`**: Faylni vaqtinchalik diskka yozadi (`os.tmpdir()`). RAM tejaladi, lekin katta yuklamada disk I/O sekinlashadi va xato yuz berganda vaqtinchalik fayllarni tozalash (`fs.unlink`) esdan chiqishi mumkin.
3. **`busboy` (Pure streaming)**: `multer` ning o'zi ham ichkarida `busboy` ishlatadi. Agar faylni server diskiga saqlamasdan to'g'ridan-to'g'ri S3/MinIO ga stream qilish kerak bo'lsa, `busboy` eng kam xotira sarflaydi.

```ts
import express from 'express';
import Busboy from 'busboy';
import { Upload } from '@aws-sdk/lib-storage';
import { s3Client } from './s3';

app.post('/upload-stream', (req, res, next) => {
  const busboy = Busboy({
    headers: req.headers,
    limits: { fileSize: 50 * 1024 * 1024, files: 1 },
  });

  let uploadPromise: Promise<unknown> | null = null;

  busboy.on('file', (_fieldname, fileStream, info) => {
    const upload = new Upload({
      client: s3Client,
      params: {
        Bucket: 'my-bucket',
        Key: `uploads/${Date.now()}-${path.basename(info.filename)}`,
        Body: fileStream,
      },
    });
    uploadPromise = upload.done();
  });

  busboy.on('finish', async () => {
    try {
      await uploadPromise;
      res.status(201).json({ ok: true });
    } catch (err) {
      next(err);
    }
  });

  busboy.on('error', next);
  req.pipe(busboy);
});
```

---

## 2. MIME-type Spoofing va Magic Bytes tekshiruvi

Foydalanuvchi `malware.exe` yoki `shell.php` faylining nomini `avatar.jpg` ga o'zgartirib, `Content-Type: image/jpeg` qilib yuborishi mumkin. `file.mimetype` va `file.originalname` faqat mijoz yuborgan matnga tayanadi, ularga ishonib bo'lmaydi.

Haqiqiy fayl turini aniqlash uchun faylning boshidagi **magic bytes** (fayl signaturasi) tekshiriladi (`file-type` kutubxonasi yordamida):

```ts
import multer from 'multer';
import { fileTypeFromBuffer } from 'file-type';

const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fileSize: 5 * 1024 * 1024 }, // 5 MB
});

const ALLOWED_MIMES = new Set(['image/jpeg', 'image/png', 'image/webp']);

app.post('/avatar', upload.single('avatar'), async (req, res) => {
  if (!req.file) {
    res.status(400).json({ error: 'File required' });
    return;
  }

  // Magic bytes orqali haqiqiy turni aniqlash
  const detected = await fileTypeFromBuffer(req.file.buffer);
  if (!detected || !ALLOWED_MIMES.has(detected.mime)) {
    res.status(400).json({ error: 'Invalid file type' });
    return;
  }

  // Xavfsiz nom: hech qachon originalname ni to'g'ridan-to'g'ri ishlatmang (Path Traversal xavfi)
  const safeKey = `avatars/${crypto.randomUUID()}.${detected.ext}`;
  await storage.save(safeKey, req.file.buffer);

  res.json({ key: safeKey });
});
```

---

## 3. S3 Presigned URLs: Katta fayllar uchun eng to'g'ri arxitektura

Node.js serverini katta video yoki arxiv fayllar bilan band qilish samarasiz. Buning o'rniga **Presigned URL** ishlatiladi:

1. Mijoz Express ga so'rov yuboradi: `POST /api/uploads/presign` (`{ contentType: 'video/mp4', size: 104857600 }`).
2. Express foydalanuvchi huquqini, fayl hajmini va turini tekshiradi, S3 SDK dan 5 daqiqalik `PutObjectCommand` presigned URL yaratib beradi.
3. Mijoz faylni to'g'ridan-to'g'ri S3 ga `PUT` qiladi. Express serveri trafikdan butunlay ozod bo'ladi.

```ts
import { PutObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

app.post('/api/uploads/presign', requireAuth, async (req, res) => {
  const key = `videos/${req.user!.id}/${crypto.randomUUID()}.mp4`;
  const command = new PutObjectCommand({
    Bucket: process.env.S3_BUCKET!,
    Key: key,
    ContentType: 'video/mp4',
    ContentLength: req.body.size,
  });

  const uploadUrl = await getSignedUrl(s3Client, command, { expiresIn: 300 });
  res.json({ uploadUrl, key });
});
```

### Production xatolari:
1. **Path Traversal**: `req.file.originalname` ichida `../../etc/passwd` bo'lishi mumkin. Har doim `crypto.randomUUID()` bilan yangi fayl nomi yarating.
2. **SVG yuklashga ruxsat berish**: SVG bu XML matn va ichida `<script>alert(1)</script>` bo'lishi mumkin. Agar SVG yuklanib, o'sha domendan ochilsa, Stored XSS ga olib keladi.

---

**Keyingi bo'lim:** [10-architecture.md](10-architecture.md) — Layered & Clean Architecture, DI va `AsyncLocalStorage`.
