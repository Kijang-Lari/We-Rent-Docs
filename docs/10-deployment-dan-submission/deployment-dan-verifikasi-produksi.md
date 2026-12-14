# Deployment dan Verifikasi Produksi

Terakhir diperbarui: 14 Desember 2026

Dokumen ini memisahkan tiga hal yang sering tercampur: **konfigurasi yang didokumentasikan**, **perilaku yang sudah dicek**, dan **perilaku produksi yang sudah diverifikasi secara independen dengan bukti**. Dokumen ini tidak mencantumkan secret, connection string, atau host database.

## 1. Ringkasan status

| Komponen | URL yang didokumentasikan | Status | Bukti |
|---|---|---|---|
| Backend (Render) | `https://we-rent-backend.onrender.com` | **Deployment dan pengecekan endpoint dilaporkan sudah dilakukan sebelumnya** oleh tim. Dokumentasi Backend menampilkan contoh respons review summary "from production". | Tanggal, penguji, commit yang di-deploy, dan output pengecekan: **PERLU DIISI** |
| Frontend (Vercel) | `https://we-rent-frontend-pi.vercel.app` | **URL didokumentasikan.** README Frontend menyatakan versi live memakai data contoh (`NEXT_PUBLIC_USE_MOCK_API=true`) karena backend belum terhubung. | Konfigurasi environment produksi saat ini: **NOT VERIFIED** |
| Integrasi produksi FE → BE | — | **NOT VERIFIED.** Belum ada bukti bahwa Frontend produksi mengambil data dari Backend produksi. | **PENDING** |

Sumber URL:

- Backend: [`docs/frontend-integration.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/docs/frontend-integration/docs/frontend-integration.md) di repository Backend, **hanya di branch `docs/frontend-integration`** (belum di-merge ke `main` per fetch terakhir pada clone lokal). Pengaturan Render juga dijelaskan di [`docs/database.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md) (ada di `main`), bagian *Deploying to Render*.
- Frontend: [README Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/README.md), bagian *Live demo*.

## 2. Konfigurasi yang didokumentasikan

Status seluruh bagian ini: **DIDOKUMENTASIKAN**, belum dicek ulang pada dashboard platform.

### Backend di Render

Menurut `docs/database.md` di repository Backend:

| Pengaturan | Nilai |
|---|---|
| Build command | `npm ci && npx prisma generate --config prisma7.config.ts && npm run build` |
| Start command | `npm run start:prod` |
| Health check | `GET /` |
| Node.js | `^22.12.0` (dari `engines` di `package.json`) |
| Environment | `DATABASE_URL` (Supabase session pooler), `CORS_ORIGINS`; `PORT` diatur Render |
| Migrasi | Tidak dijalankan otomatis saat build. Dijalankan manual dengan `prisma migrate deploy` setelah persetujuan tim. |

Catatan: jika service Render memakai paket gratis, request pertama setelah idle dapat lambat.

### Frontend di Vercel

Menurut [panduan Frontend](../07-frontend/panduan-frontend.md) §7: hosting harus menjalankan server Next.js agar proxy `/api/backend/*` bekerja, dan `API_BASE_URL` harus menunjuk ke Backend produksi. Nilai environment yang sebenarnya terpasang di Vercel: **NOT VERIFIED**.

## 3. Hal yang PERLU KONFIRMASI sebelum verifikasi produksi

- Cara Frontend memanggil Backend di produksi: melalui proxy Next.js (`API_BASE_URL`) seperti di kode Frontend, atau langsung dari browser (`NEXT_PUBLIC_API_BASE_URL` + `CORS_ORIGINS`) seperti disarankan panduan integrasi Backend.
- Nilai `NEXT_PUBLIC_USE_MOCK_API` di Vercel. Mode mock harus dimatikan (`false`) agar data berasal dari Backend.
- Product ID untuk demo. README Frontend memakai `product-123` (mode mock), sedangkan Backend memakai UUID demo `00000000-0000-4000-a000-000000000001` sampai `…006`, dan route `/` Frontend mengarah ke `…002`.

## 4. Checklist verifikasi produksi

Isi kolom bukti dengan tautan screenshot, rekaman, atau output (tanpa token dan data pribadi). Status awal semua baris: **PENDING**.

| # | Pemeriksaan | Hasil yang diharapkan | Status | Bukti |
|---|---|---|---|---|
| P-01 | `GET /` di Backend produksi | `Hello World!` | PENDING | PERLU DIISI |
| P-02 | `GET /products/00000000-0000-4000-a000-000000000003/review-summary` | Respons sesuai [Integrasi](../04-technical-design/integrasi-frontend-backend.md) §3 | PENDING | PERLU DIISI |
| P-03 | Commit Backend yang ter-deploy | Sama dengan commit yang dikumpulkan | PENDING | PERLU DIISI |
| P-04 | Halaman produk Frontend produksi | Request di tab Network menuju Backend (langsung atau via proxy), bukan data mock | PENDING | PERLU DIISI |
| P-05 | Jumlah review dan fitting di Frontend produksi | Sama dengan respons P-02 untuk produk yang sama | PENDING | PERLU DIISI |
| P-06 | Polling di produksi | Perubahan data Backend tampil tanpa reload, dalam interval polling | PENDING | PERLU DIISI |
| P-07 | Commit Frontend yang ter-deploy | Sama dengan commit yang dikumpulkan | PENDING | PERLU DIISI |
| P-08 | Tampilan mobile di produksi | Lihat [Pengujian Frontend](../09-testing/pengujian-frontend.md) M-12 | PENDING | PERLU DIISI |

Untuk P-06, perubahan data harus dilakukan pada database testing atau dengan persetujuan tim, karena database Supabase dipakai bersama.

## 5. Rollback

Deploy ulang commit terakhir yang sudah diverifikasi beserta environment yang sesuai. Build atau deploy yang berhasil tidak membuktikan koneksi Frontend ke Backend berhasil.
