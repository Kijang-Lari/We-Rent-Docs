# Deployment dan Verifikasi Produksi

Terakhir diperbarui: 15 Desember 2026

> Path sebelumnya: `docs/10-deployment-dan-submission/deployment-dan-verifikasi-produksi.md` (file dan folder diganti nama pada 15 Desember 2026 sesuai konvensi nama file).

Dokumen ini memisahkan tiga hal yang sering tercampur: **konfigurasi yang didokumentasikan**, **perilaku yang sudah dicek**, dan **perilaku produksi yang sudah diverifikasi secara independen dengan bukti**. Dokumen ini tidak mencantumkan secret, connection string, atau host database.

## 1. Ringkasan status

| # | Aspek | Status | Dasar | Bukti formal |
|---|---|---|---|---|
| 1 | Deployment Backend (Render) `https://we-rent-backend.onrender.com` | **DEPLOYED** | Tim melaporkan deployment dan pengecekan endpoint. Observasi pada §1.1 konsisten dengan laporan tersebut. | Tanggal, penguji, dan commit yang di-deploy: **PERLU DIISI** |
| 2 | Verifikasi endpoint Backend | Sebagian: hanya `GET /products/:productId/review-summary` untuk produk `…003` yang teramati | Respons sesuai contoh di dokumentasi Backend dan data seed (lihat §1.1). Endpoint lain dan kasus error belum dicek. | Output pengecekan P-01 sampai P-03: **PERLU DIISI** |
| 3 | Deployment Frontend (Vercel) `https://we-rent-frontend-pi.vercel.app` | **DEPLOYED** | URL dapat diakses. README Frontend menyatakan versi live memakai data contoh (`NEXT_PUBLIC_USE_MOCK_API=true`). | Sumber data produksi (mock atau Backend): **PERLU KONFIRMASI** |
| 4 | Integrasi produksi Frontend → Backend | **NOT VERIFIED** | Dua URL produksi yang aktif bukan bukti integrasi. Observasi proxy Frontend pada §1.1 tidak konklusif. | P-04 sampai P-07: **PENDING** |
| 5 | Bukti tes otomatis | **NOT VERIFIED** | Hasil 61 tes FE berasal dari working tree lokal, bukan `main`. Hasil tes BE belum tercatat. | Lihat [Pengujian Frontend](../09-testing/frontend-testing.md) dan [Pengujian Backend](../09-testing/backend-testing.md) |
| 6 | Bukti tes manual dan end-to-end | **PENDING** | Template M-01…M-14, P-01…P-08, dan [KAN-19](../09-testing/kan-19-polling-verification.md) belum berisi hasil. Penerimaan email Formspree dilaporkan dikonfirmasi pengguna, tanpa bukti terlampir. | **PERLU DIISI** |
| 7 | SSE | Koneksi: endpoint `/products/:productId/review-summary/events` tersedia. Publikasi event: **NOT IMPLEMENTED**, karena `publish()` tidak dipanggil oleh alur perubahan review mana pun. | Kode Backend (`src/reviews/review-events.service.ts`, `reviews.service.ts`). Tes Backend memanggil `publish()` secara langsung. | — |

Sumber URL:

- Backend: [`docs/frontend-integration.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/docs/frontend-integration/docs/frontend-integration.md) di repository Backend, **hanya di branch `docs/frontend-integration`** (belum di-merge ke `main` per fetch terakhir pada clone lokal). Pengaturan Render juga dijelaskan di [`docs/database.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md) (ada di `main`), bagian *Deploying to Render*.
- Frontend: [README Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/README.md), bagian *Live demo*.

### 1.1 Log observasi

Observasi berikut dilakukan saat audit dokumentasi dengan request `GET` baca-saja. Observasi ini **bukan** bukti pengujian tim dan tidak menggantikan checklist §4.

| Waktu | Request | Hasil teramati | Catatan |
|---|---|---|---|
| Salinan cache 14 Desember 2026, 15:19 UTC (dibaca 15 Desember 2026) | `GET https://we-rent-backend.onrender.com/products/00000000-0000-4000-a000-000000000003/review-summary` | `reviewCount` 7, `totalResponses` 6, `overallFit` `TRUE_TO_SIZE`, distribusi 1 / 4 / 1 (16.67 / 66.67 / 16.66) | Alat pengambil halaman mengembalikan salinan cache, bukan respons langsung. Kode status HTTP tidak tersedia. |
| 15 Desember 2026 | `GET https://we-rent-frontend-pi.vercel.app/products/00000000-0000-4000-a000-000000000003` | Halaman hanya menampilkan "Loading product…" | Halaman dirender di browser; sumber data tidak dapat dilihat tanpa memeriksa tab Network. |
| 15 Desember 2026 | `GET https://we-rent-frontend-pi.vercel.app/api/backend/products/00000000-0000-4000-a000-000000000003/review-summary` | Gagal dengan client error; isi respons tidak terbaca | Tidak konklusif: penyebabnya bisa alat pengambil halaman atau konfigurasi proxy. |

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

Menurut [panduan Frontend](../07-frontend/frontend-guide.md) §7: hosting harus menjalankan server Next.js agar proxy `/api/backend/*` bekerja, dan `API_BASE_URL` harus menunjuk ke Backend produksi. Nilai environment yang sebenarnya terpasang di Vercel: **NOT VERIFIED**.

## 3. Hal yang PERLU KONFIRMASI sebelum verifikasi produksi

- Cara Frontend memanggil Backend di produksi: melalui proxy Next.js (`API_BASE_URL`) seperti di kode Frontend, atau langsung dari browser (`NEXT_PUBLIC_API_BASE_URL` + `CORS_ORIGINS`) seperti disarankan panduan integrasi Backend.
- Nilai `NEXT_PUBLIC_USE_MOCK_API` di Vercel. Mode mock harus dimatikan (`false`) agar data berasal dari Backend.
- Product ID untuk demo. README Frontend memakai `product-123` (mode mock), sedangkan Backend memakai UUID demo `00000000-0000-4000-a000-000000000001` sampai `…006`, dan route `/` Frontend mengarah ke `…002`.

## 4. Checklist verifikasi produksi

Isi kolom bukti dengan tautan screenshot, rekaman, atau output (tanpa token dan data pribadi). Status awal semua baris: **PENDING**.

| # | Pemeriksaan | Hasil yang diharapkan | Status | Bukti |
|---|---|---|---|---|
| P-01 | `GET /` di Backend produksi | `Hello World!` | PENDING | PERLU DIISI |
| P-02 | `GET /products/00000000-0000-4000-a000-000000000003/review-summary` | Respons sesuai [Integrasi](../04-technical-design/frontend-backend-integration.md) §3 | PENDING | PERLU DIISI |
| P-03 | Commit Backend yang ter-deploy | Sama dengan commit yang dikumpulkan | PENDING | PERLU DIISI |
| P-04 | Halaman produk Frontend produksi | Request di tab Network menuju Backend (langsung atau via proxy), bukan data mock | PENDING | PERLU DIISI |
| P-05 | Jumlah review dan fitting di Frontend produksi | Sama dengan respons P-02 untuk produk yang sama | PENDING | PERLU DIISI |
| P-06 | Polling di produksi | Perubahan data Backend tampil tanpa reload, dalam interval polling | PENDING | PERLU DIISI |
| P-07 | Commit Frontend yang ter-deploy | Sama dengan commit yang dikumpulkan | PENDING | PERLU DIISI |
| P-08 | Tampilan mobile di produksi | Lihat [Pengujian Frontend](../09-testing/frontend-testing.md) M-12 | PENDING | PERLU DIISI |

Untuk P-06, perubahan data harus dilakukan pada database testing atau dengan persetujuan tim, karena database Supabase dipakai bersama.

## 5. Rollback

Deploy ulang commit terakhir yang sudah diverifikasi beserta environment yang sesuai. Build atau deploy yang berhasil tidak membuktikan koneksi Frontend ke Backend berhasil.
