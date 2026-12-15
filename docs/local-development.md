# Pengembangan Lokal

Terakhir diperbarui: 15 Desember 2026

Panduan ini menjelaskan cara menjalankan Backend dan Frontend bersama di komputer sendiri. Perintah dijalankan di repository aplikasi masing-masing, bukan di repository ini. Detail tambahan ada di [README Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/README.md) dan [`docs/database.md` Backend](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md).

> **Status panduan.** Langkah-langkah di sini disusun dari dokumentasi Frontend dan Backend serta pemeriksaan kode (E1 dan E2). Panduan ini belum divalidasi dengan menjalankan setup lengkap dari awal sampai akhir, sehingga belum menjadi bukti pengujian (E3). Jika menemukan langkah yang tidak sesuai, mohon perbarui dokumen ini.

## 1. Prasyarat

- Git dan npm.
- Node.js `^22.12.0`. Versi ini diwajibkan Backend melalui `engines` di `package.json`. Pakai versi yang sama untuk Frontend agar lingkungan tim seragam.
- Akses ke nilai `DATABASE_URL` database Team 1. Minta ke Backend Lead melalui kanal aman; jangan pernah commit nilainya.

## 2. Menjalankan Backend

```bash
git clone https://github.com/Kijang-Lari/We-Rent-Backend.git
cd We-Rent-Backend
npm ci
cp .env.example .env
```

Isi `.env`:

| Variabel | Nilai lokal |
|---|---|
| `PORT` | `3001` |
| `DATABASE_URL` | Dari Backend Lead |
| `DIRECT_URL` | Opsional; hanya untuk Prisma CLI |
| `CORS_ORIGINS` | `http://localhost:3000` (tidak diperlukan jika Frontend memakai proxy) |

Buat Prisma Client (folder `generated/prisma` tidak disimpan di Git), lalu jalankan aplikasi:

```bash
npx prisma generate --config prisma7.config.ts
npm run start:dev
```

Cek dengan membuka `http://localhost:3001/` (harus menampilkan `Hello World!`) dan Swagger di `http://localhost:3001/docs`.

Semua perintah Prisma CLI memerlukan `--config prisma7.config.ts`.

### Database, migrasi, dan seed

```bash
# Hanya membaca
npx prisma validate --config prisma7.config.ts
npx prisma migrate status --config prisma7.config.ts
npm run seed                       # dry run: memeriksa data dan mencetak rencana

# Menulis ke database: minta persetujuan Backend Lead terlebih dahulu
npx prisma migrate deploy --config prisma7.config.ts
npm run seed -- --apply
```

Database atau lingkungan testing yang terpisah belum didokumentasikan atau dikonfirmasi. Belum diketahui juga apakah `DATABASE_URL` untuk pengembangan lokal sama dengan database yang dipakai Backend produksi. Karena itu, setiap operasi tulis ke database memerlukan persetujuan eksplisit dari Backend Lead sampai lingkungannya dikonfirmasi.

Jangan jalankan `prisma migrate dev`, `prisma db push`, atau `prisma migrate reset` pada database Team 1. Perintah tersebut dapat menghapus data. Aturan lengkap dan mode rekonsiliasi seed lama ada di `docs/database.md` Backend.

Produk demo setelah seed: `00000000-0000-4000-a000-000000000001` sampai `…006`.

## 3. Port

| Aplikasi | Port | Sumber |
|---|---|---|
| Frontend (`npm run dev`) | `3000` | Default Next.js |
| Backend | `3001` | `PORT` di `.env.example` Backend. Tanpa `PORT`, Backend memakai `3000` dan bentrok dengan Frontend |
| Tujuan proxy Frontend | `3002` | Default `API_BASE_URL` di `.env.example` dan `next.config.ts` Frontend |

Default Frontend (`3002`) tidak sama dengan port Backend (`3001`). Saat menjalankan keduanya, **isi `API_BASE_URL=http://localhost:3001` di `.env.local` Frontend.**

## 4. Menjalankan Frontend

```bash
git clone https://github.com/Kijang-Lari/We-Rent-Frontend.git
cd We-Rent-Frontend
npm ci
cp .env.example .env.local
```

Isi `.env.local` untuk terhubung ke Backend lokal:

```env
API_BASE_URL=http://localhost:3001
NEXT_PUBLIC_API_BASE_URL=/api/backend
NEXT_PUBLIC_USE_MOCK_API=false
NEXT_PUBLIC_REALTIME_MODE=polling
NEXT_PUBLIC_POLLING_INTERVAL_MS=10000
```

Lalu jalankan:

```bash
npm run dev
```

Buka `http://localhost:3000`. Halaman `/` diarahkan ke `/products/00000000-0000-4000-a000-000000000002`. Untuk produk lain, buka `/products/<id-produk-seed>`.

Restart `npm run dev` setiap kali `.env.local` berubah.

### Demo tanpa Backend (mode mock)

Isi `NEXT_PUBLIC_USE_MOCK_API=true` (atau hapus variabelnya), lalu restart. Frontend menampilkan data contoh dan tidak memanggil Backend. Penjelasan lengkap: [architecture.md §9](architecture.md#9-mode-mock-dan-environment).

### Perintah pemeriksaan Frontend

```bash
npm run lint
npx tsc --noEmit
npm test
npm run build
npm run format:check
```

`npm run format` memformat seluruh repository; periksa diff sebelum commit.

## 5. Alur kerja Git

Aturan kerja yang disepakati (log keputusan #15):

- `main` adalah branch stabil. Perubahan implementasi tidak di-commit langsung ke `main`.
- Satu branch untuk satu task, dibuat dari `main` terbaru. Contoh: `feature/review-count`, `fix/review-empty-state`, `test/review-summary`, `docs/update-deployment-status`.
- Commit kecil dan fokus dengan [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), misalnya `feat: add fitting distribution` atau `docs: update project documentation`.
- Setiap perubahan melalui Pull Request ke `main` dengan minimal satu approval.

Langkah kerja:

1. Ambil task yang sudah di-assign di [Jira Team 1](https://setiawanhennie.atlassian.net/jira/software/projects/KAN/boards/2/backlog). Periksa deskripsi, prasyarat, dan acceptance criteria.
2. Perbarui `main` lokal, lalu buat branch task.
3. Kerjakan task dan commit secara bertahap.
4. Push branch dan buat Pull Request ke `main`.
5. PR berisi judul yang jelas, tautan task Jira, ringkasan perubahan, hasil tes yang relevan, dan screenshot atau rekaman jika mengubah UI.
6. Minta review anggota tim lain, tindak lanjuti komentar, lalu merge setelah disetujui.

Rencana tanggal, story point, dan milestone ada di [Gantt asli](reference/Team1-Gantt-Schedule.xlsx). Ringkasannya di [submission.md](submission.md#4-rencana-task-gantt).

Jika perubahan kode memengaruhi API, environment, arsitektur, atau status fitur, perbarui dokumentasi di repository ini juga. Lihat [CONTRIBUTING.md](../CONTRIBUTING.md).

## 6. Keamanan environment

- Jangan commit `.env` atau `.env.local`. Keduanya sudah diabaikan oleh `.gitignore` di kedua repository.
- Frontend tidak boleh menyimpan connection string database atau API key privat.
- Semua variabel `NEXT_PUBLIC_*` terlihat di browser. Pakai hanya untuk konfigurasi publik.
- Bagikan credential melalui kanal aman yang disepakati tim, bukan melalui repository atau chat grup.

## 7. Troubleshooting

| Gejala | Pemeriksaan |
|---|---|
| Produk gagal dimuat | Backend berjalan? `API_BASE_URL` menunjuk port yang benar? ID produk ada di database? Periksa tab Network |
| Muncul data demo padahal ingin memakai Backend | Isi `NEXT_PUBLIC_USE_MOCK_API=false` persis, lalu restart |
| Count tidak berubah | Data di Backend sudah tersimpan? Endpoint review summary mengembalikan nilai baru? Tab masih aktif? Interval polling benar? |
| Grafik fitting tidak muncul tetapi count tampil | Produk belum punya fit feedback, atau respons fitting tidak valid. Periksa `totalResponses`, `distribution`, dan `overallFit` |
| Daftar review kosong dalam mode API | Daftar review dari Backend memang belum ada. Ini bukan tanda count salah |
| Backend berjalan di port 3000 | `PORT` belum diisi di `.env` Backend |
| Request langsung dari browser diblokir CORS | Tambahkan origin Frontend ke `CORS_ORIGINS`, atau gunakan proxy `/api/backend` |
| Migrasi gagal di Supabase | Prisma CLI perlu koneksi langsung atau session pooler (port 5432) melalui `DIRECT_URL`, bukan transaction pooler (port 6543) |
| API gagal saat dibuka dari ponsel | Buka Frontend dengan IP LAN komputer, bukan `localhost`. Proxy Frontend tetap dapat meneruskan ke Backend lokal |
| Perubahan env tidak terlihat | Restart dev server. Di produksi: build dan deploy ulang |
| Formulir support gagal | Periksa endpoint Formspree, tab Network, dan koneksi. Timeout formulir 20 detik |
| Formulir sukses tetapi email tidak masuk | Periksa dashboard Formspree, alamat penerima, dan folder spam. Status sukses tidak membuktikan email terkirim |
