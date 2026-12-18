# Deployment

Terakhir diperbarui: 18 Desember 2026

Dokumen ini menjelaskan di mana aplikasi Team 1 berjalan, bagaimana konfigurasinya, dan apa saja yang harus dicek sebelum produksi dianggap terverifikasi. Dokumen ini tidak memuat secret, connection string, atau host database.

## 1. Arsitektur deployment

| Komponen | Platform | URL | Sumber URL |
|---|---|---|---|
| Frontend | Vercel | https://we-rent-frontend-pi.vercel.app | README Frontend di `main` (E1) |
| Backend | Render (Web Service) | https://we-rent-backend.onrender.com | `docs/frontend-integration.md` Backend, yang hanya ada di branch `docs/frontend-integration` dan belum dikonfirmasi ada di `main` Backend (E1) |
| Database | Supabase (PostgreSQL), milik Team 1 | — | `docs/database.md` Backend |

Kedua URL sudah diperiksa pada 17–18 Desember 2026 (P-01, P-02, P-04 di [bagian 5](#5-checklist-verifikasi-produksi)).

Frontend di produksi memakai data Backend melalui proxy `/api/backend`, dan pembaruan otomatis (polling bersama SSE) terverifikasi di produksi (E4). Commit yang ter-deploy belum tercatat (P-03, P-07), jadi hasil E4 belum dapat dikaitkan ke commit tertentu. Status terkini ada di tabel status [README](../README.md).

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
- `NEXT_PUBLIC_POLLING_INTERVAL_MS` sesuai keputusan D-02. `NEXT_PUBLIC_REALTIME_MODE=polling` hanya memakai polling; nilai lain (produksi memakai `sse`) mengaktifkan SSE yang berjalan bersamaan dengan polling (deviasi D-V3, [architecture.md §6](architecture.md#6-pembaruan-otomatis-polling-dan-sse)).
- Variabel `NEXT_PUBLIC_*` dibundel saat build. Setiap perubahan memerlukan build dan deploy ulang.

Urutan build:

1. `npm ci`.
2. Atur environment produksi.
3. Jalankan lint, typecheck, dan tes ([testing.md](testing.md)).
4. `npm run build` (script proyek memakai `next build --webpack`).
5. `npm start` atau start command bawaan platform.

**Keadaan produksi Frontend saat ini.** Environment Frontend di Vercel menurut laporan tim (E1, 18 Desember 2026):

| Variabel | Nilai |
|---|---|
| `API_BASE_URL` | `https://we-rent-backend.onrender.com` |
| `NEXT_PUBLIC_USE_MOCK_API` | `false` |
| `NEXT_PUBLIC_REALTIME_MODE` | `sse` |
| `NEXT_PUBLIC_API_BASE_URL` | `/api/backend` |
| `NEXT_PUBLIC_POLLING_INTERVAL_MS` | `10000` |

Perilaku yang dihasilkan konfigurasi ini terverifikasi di produksi: data dari Backend (P-04), polling sekitar 10 detik (P-06), dan koneksi SSE (P-09).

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
| P-01 | `GET /` di Backend produksi | `Hello World!` | E4 | 18 Desember 2026, Claude (asisten AI, atas permintaan tim): respons `Hello World!` |
| P-02 | `GET /products/00000000-0000-4000-a000-000000000003/review-summary` | Respons sesuai [architecture.md §4](architecture.md#4-kontrak-review-summary) | E4 | 17 Desember 2026, Claude: respons sesuai kontrak (7 review, 6 respons fitting). 18 Desember 2026: review summary produk `…001` sampai `…006` merespons sesuai kontrak (`…003`: 9 review, 8 respons) |
| P-03 | Commit Backend yang ter-deploy | Sama dengan commit yang dikumpulkan | `NOT VERIFIED` | Dilaporkan sudah dicek tim (E1, 17 Desember 2026); commit ID belum dicatat |
| P-04 | Halaman produk Frontend produksi | Request di tab Network menuju Backend (langsung atau via proxy), bukan data mock | E4 | 17 Desember 2026, Claude: halaman produk `…003` dan `…006` memuat data Backend; request `/api/backend/products/...` berstatus 200 |
| P-05 | Jumlah review dan fitting di Frontend produksi | Sama dengan respons P-02 untuk produk yang sama | E4 | 17 Desember 2026, Claude: produk `…003` menampilkan 7 review dan distribusi 16.67/66.67/16.66%, sama dengan P-02. Screenshot ada di [pitch deck final](../presentations/WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx) slide 6 dan 13 |
| P-06 | Polling di produksi | Perubahan data Backend tampil tanpa reload, dalam interval polling | E4 | 18 Desember 2026, Team 1 (nama penguji belum dicatat): produk `…004` berubah dari 11 ke 12 review tanpa reload setelah satu review baru dengan fit `TRUE_TO_SIZE`; distribusi 10/50/40% → 9.09/54.55/36.36%. Request `review-summary` muncul sekitar setiap 10 detik. SSE juga aktif (P-09), jadi pembaruan tidak dikaitkan ke polling saja. Screenshot belum dilampirkan |
| P-07 | Commit Frontend yang ter-deploy | Sama dengan commit yang dikumpulkan | `NOT VERIFIED` | Dilaporkan sudah dicek tim (E1, 17 Desember 2026); commit ID belum dicatat |
| P-08 | Tampilan mobile di produksi | Lihat M-12 di [testing.md](testing.md#5-pengujian-manual) | `NOT VERIFIED` | Dilaporkan sudah dicek tim (E1, 17 Desember 2026); bukti belum terlampir |
| P-09 | SSE di produksi | Tab Network menampilkan request `events` bertipe `eventsource` dengan status 200 | E4 | 18 Desember 2026, Team 1 (nama penguji belum dicatat), Chrome DevTools: request `events`, tipe `eventsource`, status 200. Screenshot belum dilampirkan |

Catatan P-06: review uji ditulis ke database produksi. Persetujuan Backend Lead, ID review uji, dan rencana pembersihan sesuai prosedur di bawah belum tercatat di dokumen ini. Per 18 Desember 2026, produk `…004` masih menampilkan 12 review.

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

Dua URL produksi yang bisa dibuka bukan bukti integrasi. Integrasi dianggap terverifikasi setelah P-04 sampai P-06 punya bukti; per 18 Desember 2026 ketiganya E4.

## 6. Rollback

Deploy ulang commit terakhir yang sudah terverifikasi beserta environment yang sesuai. Build atau deploy yang berhasil tidak membuktikan Frontend terhubung ke Backend.
