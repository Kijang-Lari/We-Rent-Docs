# Deployment

Terakhir diperbarui: 15 Desember 2026

Dokumen ini menjelaskan di mana aplikasi Team 1 berjalan, bagaimana konfigurasinya, dan apa saja yang harus dicek sebelum produksi dianggap terverifikasi. Dokumen ini tidak memuat secret, connection string, atau host database.

## 1. Arsitektur deployment

| Komponen | Platform | URL | Sumber URL |
|---|---|---|---|
| Frontend | Vercel | https://we-rent-frontend-pi.vercel.app | README Frontend di `main` (E1) |
| Backend | Render (Web Service) | https://we-rent-backend.onrender.com | `docs/frontend-integration.md` Backend, yang hanya ada di branch `docs/frontend-integration` dan belum dikonfirmasi ada di `main` Backend (E1) |
| Database | Supabase (PostgreSQL), milik Team 1 | — | `docs/database.md` Backend |

Kedua URL di atas adalah URL yang didokumentasikan. Belum ada pemeriksaan bertanggal yang tercatat (P-01 dan P-04 masih `NOT VERIFIED`).

Kedua aplikasi dilaporkan tim sudah ter-deploy (E1). Verifikasi produksi dengan bukti (E4) belum ada: commit yang ter-deploy, konfigurasi environment yang terpasang, dan integrasi Frontend ke Backend di produksi masih `NOT VERIFIED`. Status terkini ada di tabel status [README](../README.md).

Jika Backend memakai paket gratis Render, request pertama setelah idle dapat lambat.

## 2. Backend di Render

Konfigurasi menurut `docs/database.md` Backend (E1):

| Pengaturan | Nilai |
|---|---|
| Build command | `npm ci && npx prisma generate --config prisma7.config.ts && npm run build` |
| Start command | `npm run start:prod` (menjalankan `dist/src/main.js`) |
| Health check | `GET /` |
| Node.js | `^22.12.0` dari `engines` di `package.json` |

Jangan mengisi `NODE_ENV=production` untuk build, karena `npm ci` akan melewati dev dependency yang dibutuhkan build (`prisma`, `@nestjs/cli`, `typescript`).

| Variabel di Render | Wajib | Isi |
|---|---|---|
| `DATABASE_URL` | Ya | Connection string Supabase **Session pooler** |
| `CORS_ORIGINS` | Ya | Origin Frontend yang sudah diverifikasi, dipisah koma |
| `PORT` | Tidak | Diatur Render |
| `DIRECT_URL` | Tidak | Dikosongkan; migrasi tidak dijalankan dari Render |

Alasan memakai session pooler: Render memakai jaringan IPv4, sedangkan host langsung Supabase hanya IPv6 tanpa add-on. Session mode juga mendukung prepared statement, sedangkan transaction mode (port 6543) tidak. Rincian dan hal yang perlu diawasi saat deploy pertama ada di [`docs/database.md` Backend](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md).

### Migrasi produksi

Migrasi tidak berjalan otomatis saat build atau start. Jalankan manual dari komputer developer, dengan persetujuan Backend Lead:

```bash
npx prisma migrate status --config prisma7.config.ts   # hanya membaca
npx prisma migrate deploy --config prisma7.config.ts   # menulis
```

Status migrasi pada database produksi: `NOT VERIFIED`.

## 3. Frontend di Vercel

Kebutuhan (E2: `next.config.ts` dan `.env.example` Frontend):

- Hosting harus menjalankan server Next.js agar proxy `/api/backend/*` bekerja. Static export saja tidak cukup.
- `API_BASE_URL` harus menunjuk Backend produksi (`https://we-rent-backend.onrender.com`).
- `NEXT_PUBLIC_USE_MOCK_API` harus bernilai persis `false`. Jika tidak diisi, Frontend memakai data mock.
- `NEXT_PUBLIC_REALTIME_MODE=polling` dan `NEXT_PUBLIC_POLLING_INTERVAL_MS` sesuai keputusan D-02.
- Variabel `NEXT_PUBLIC_*` dibundel saat build. Setiap perubahan memerlukan build dan deploy ulang.

Urutan build:

1. `npm ci`.
2. Atur environment produksi.
3. Jalankan lint, typecheck, dan tes ([testing.md](testing.md)).
4. `npm run build` (script proyek memakai `next build --webpack`).
5. `npm start` atau start command bawaan platform.

**Keadaan produksi Frontend saat ini.** README Frontend menyatakan versi live memakai data contoh (`NEXT_PUBLIC_USE_MOCK_API=true`) karena Backend belum terhubung. Nilai environment yang benar-benar terpasang di Vercel belum diperiksa: `NOT VERIFIED`. Pemeriksaan ini (P-04) dilakukan oleh Anton (Frontend Lead), dengan syarat akses ke project Vercel sudah dipastikan.

## 4. ID produk untuk demo

| Mode | ID produk |
|---|---|
| Mock | Apa saja, misalnya `product-123` seperti tautan demo di README Frontend |
| Backend | Produk seed `00000000-0000-4000-a000-000000000001` sampai `…006`. Route `/` Frontend mengarah ke `…002` |

`product-123` hanya berfungsi dalam mode mock. Dengan Backend, `GET /products/product-123` ditolak karena bukan UUID.

## 5. Checklist verifikasi produksi

Isi kolom bukti dengan tautan screenshot, rekaman, atau output tanpa token dan data pribadi.

| # | Pemeriksaan | Hasil yang diharapkan | Status | Bukti |
|---|---|---|---|---|
| P-01 | `GET /` di Backend produksi | `Hello World!` | `NOT VERIFIED` | — |
| P-02 | `GET /products/00000000-0000-4000-a000-000000000003/review-summary` | Respons sesuai [architecture.md §4](architecture.md#4-kontrak-review-summary) | `NOT VERIFIED` | — |
| P-03 | Commit Backend yang ter-deploy | Sama dengan commit yang dikumpulkan | `NOT VERIFIED` | — |
| P-04 | Halaman produk Frontend produksi | Request di tab Network menuju Backend (langsung atau via proxy), bukan data mock | `NOT VERIFIED` | — |
| P-05 | Jumlah review dan fitting di Frontend produksi | Sama dengan respons P-02 untuk produk yang sama | `NOT VERIFIED` | — |
| P-06 | Polling di produksi | Perubahan data Backend tampil tanpa reload, dalam interval polling | `NOT VERIFIED` | — |
| P-07 | Commit Frontend yang ter-deploy | Sama dengan commit yang dikumpulkan | `NOT VERIFIED` | — |
| P-08 | Tampilan mobile di produksi | Lihat M-12 di [testing.md](testing.md#5-pengujian-manual) | `NOT VERIFIED` | — |

### Cara menjalankan P-06

P-06 membutuhkan perubahan data review agar polling dapat diamati. Urutan pilihan:

1. **Utamakan lingkungan testing terpisah.** Jalankan Frontend dan Backend dengan konfigurasi produksi, tetapi arahkan Backend ke database testing. Prosedurnya sama dengan [KAN-19](testing.md#6-verifikasi-polling-kan-19). Catatan: database testing terpisah belum didokumentasikan atau dikonfirmasi. Sampai dikonfirmasi, setiap penulisan data memerlukan persetujuan eksplisit dari Backend Lead.
2. **Hanya jika verifikasi di produksi benar-benar tidak dapat dihindari**, semua syarat berikut wajib dipenuhi sebelum ada data yang ditulis:
   - Persetujuan eksplisit dari Backend Lead (Kevin Langga), tercatat di tiket atau PR.
   - Satu review pengujian yang terisolasi pada produk demo, dengan ID yang dicatat sebelumnya.
   - Rencana pembersihan tertulis: perintah atau langkah untuk menghapus tepat review tersebut, dan siapa yang menjalankannya.
   - Konfirmasi bahwa tidak ada data pengguna nyata yang tersentuh.
   - Setelah selesai: review pengujian dihapus, summary diperiksa kembali ke baseline, dan hasilnya dicatat sebagai bukti.

Jangan menulis ke database produksi untuk keperluan lain atau tanpa syarat di atas.

Dua URL produksi yang bisa dibuka bukan bukti integrasi. Integrasi dianggap terverifikasi setelah P-04 sampai P-06 punya bukti.

## 6. Rollback

Deploy ulang commit terakhir yang sudah terverifikasi beserta environment yang sesuai. Build atau deploy yang berhasil tidak membuktikan Frontend terhubung ke Backend.
