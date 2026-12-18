# Arsitektur

Terakhir diperbarui: 18 Desember 2026

Dokumen ini menjelaskan bagaimana Frontend dan Backend Team 1 bekerja bersama. Detail implementasi tiap aplikasi ada di repository masing-masing (lihat [bagian 10](#10-dokumentasi-detail)).

## 1. Basis bukti

Fakta dengan label **E2** di dokumen ini dibaca langsung dari kode pada commit berikut. Lihat [CONTRIBUTING.md](../CONTRIBUTING.md#5-level-bukti) untuk arti level bukti.

| Repository | Branch | Commit | Catatan |
|---|---|---|---|
| We-Rent-Frontend | `main` | `843b0e28f4b468946ec81f07d65aa5e66236aad8` | `main` pada 14 Desember 2026. Belum dicocokkan dengan `main` terbaru |
| We-Rent-Backend | `docs/add-backend-erd` | `67665e10f12875dbb5be3f63c738fddba1fb9c22` | **Bukan `main`.** Branch ini dibuat di atas `main` `8bc7ea83ce03610d6cf2554d11d5ad16ddb3dda8` dengan dua commit dokumentasi. Fakta kode Backend belum diverifikasi di `main` |

Fakta Backend di bawah berlaku untuk branch tersebut sampai dicocokkan dengan `main` Backend terbaru.

Pengecualian: fakta di [bagian 6](#6-pembaruan-otomatis-polling-dan-sse) (polling dan SSE) diperiksa ulang pada 18 Desember 2026 di commit berikut.

| Repository | Branch | Commit | Catatan |
|---|---|---|---|
| We-Rent-Frontend | `main` | `5c4b7a51737741f2d8edbd479e2a356b0939453c` | Commit `main` berikutnya, `beb9ced`, hanya mengubah README |
| We-Rent-Backend | `main` | `e49660577dd3345d7c73858d4418d56db3f65875` | — |

## 2. Technology stack

| Bagian | Teknologi yang dipakai | Bukti |
|---|---|---|
| Frontend | Next.js (App Router), React, TypeScript, Tailwind CSS, TanStack Query, shadcn/ui, Vitest + Testing Library | E2: `package.json` Frontend |
| Backend | NestJS 11, TypeScript, Prisma 7 dengan `@prisma/adapter-pg`, Swagger (`@nestjs/swagger`), Jest | E2: `package.json` Backend |
| Database | PostgreSQL di Supabase | E2: `prisma/schema.prisma`; E1: `docs/database.md` Backend |
| Hosting | Frontend di Vercel, Backend di Render | E1: dokumentasi Frontend dan Backend |

Beberapa dependency Frontend memakai versi `latest` di `package.json`. Gunakan `package-lock.json` (`npm ci`) agar versi konsisten. Status persetujuan SDC ada di [decisions.md §2](decisions.md#2-persetujuan-sdc-untuk-technology-stack).

## 3. Gambaran umum

```text
Browser
  │  GET /api/backend/products/...
  ▼
Frontend (Next.js, Vercel)
  │  rewrite /api/backend/products/:path* → ${API_BASE_URL}/products/:path*
  ▼
Backend (NestJS, Render)
  │  Controller → Service → Repository → PrismaService
  ▼
PostgreSQL (Supabase, database milik Team 1)
```

Browser tidak memanggil Backend secara langsung. Frontend memakai proxy Next.js: request ke `/api/backend/products/...` diteruskan di sisi server ke `API_BASE_URL` (E2: `next.config.ts`, `.env.example` Frontend). Karena itu hosting Frontend harus menjalankan server Next.js; static export tidak menyediakan proxy ini.

Backend juga mendukung pemanggilan langsung dari browser jika origin Frontend dimasukkan ke `CORS_ORIGINS` (E2: `src/main.ts`). Konfigurasi Frontend saat ini tidak memakai cara tersebut.

### Endpoint Backend

Semua endpoint publik dan tanpa autentikasi (E2). Pada Backend `main` `e496605` ada dua endpoint tulis review; endpoint lain hanya-baca.

| Endpoint | Fungsi | Error |
|---|---|---|
| `GET /` | Teks `Hello World!`; dipakai sebagai health check Render | — |
| `GET /products?page=1&limit=20` | Daftar produk terbaru dengan metadata pagination | `400` jika `page` atau `limit` bukan bilangan bulat, `page` < 1, atau `limit` di luar 1–50 |
| `GET /products/:id` | Detail produk | `400` jika `id` bukan UUID; `404` jika tidak ditemukan |
| `GET /products/:productId/review-summary` | Jumlah review dan ringkasan fitting | `404` jika produk tidak ditemukan, termasuk ID yang bukan UUID |
| `GET /products/:productId/review-summary/events` | Stream SSE | Lihat [bagian 6](#6-pembaruan-otomatis-polling-dan-sse) |
| `POST /products/:productId/reviews` | Membuat review dengan `fitFeedback`, lalu mengirim event SSE (Backend `main` `e496605`) | `400` jika ID atau body tidak valid; `404` jika produk tidak ditemukan |
| `PATCH /products/:productId/reviews/:reviewId` | Mengubah `fitFeedback` review; event SSE hanya dikirim jika nilainya berubah (Backend `main` `e496605`) | `400` jika ID atau body tidak valid; `404` jika review tidak ada pada produk tersebut |
| `GET /docs`, `GET /docs-json` | Swagger UI dan spesifikasi OpenAPI | — |

Sumber: `src/app.controller.ts`, `src/products/products.controller.ts`, `src/reviews/reviews.controller.ts`, `src/main.ts`.

Frontend memakai tiga endpoint: detail produk, review summary, dan (opsional) stream SSE. Proxy hanya mencakup prefix `/products`.

### Route Frontend

| Route | Fungsi |
|---|---|
| `/` | Redirect ke `/products/00000000-0000-4000-a000-000000000002` |
| `/products/[productId]` | Detail produk, biaya sewa, review summary, dan fitting |
| `/products/[productId]/reviews` | Halaman review: fitting, serta filter dan kartu review contoh (mode mock) |

Sumber: E2, `src/app/` Frontend.

### Struktur kode Frontend

```text
src/app/                         Route, layout, dan CSS global
  page.tsx                       Redirect ke produk default
  products/[productId]/          Detail produk dan subroute reviews
src/features/reviews/
  components/                    Halaman produk, halaman reviews, ringkasan, formulir support
  hooks/                         useReviewSummary dan tesnya
  services/                      API produk, validasi summary, konfigurasi, klien SSE
  types/                         Tipe review summary
  data/                          Review contoh untuk mode mock
src/lib/                         QueryProvider dan utility
src/components/ui/               Komponen UI bersama (shadcn/ui)
src/test/                        Setup pengujian
public/                          Gambar (public/images/werent) dan font Montserrat (public/fonts)
docs/                            Dokumentasi dan bahan koordinasi (termasuk docs/seed/)
```

Alur data produk: route meneruskan ID produk → query `['product', productId]` → `getProduct` → API atau mock → tampilan produk.

Alur data ringkasan: komponen → `useReviewSummary` → query `['review-summary', productId]` → REST → validasi dan adaptasi respons → count dan fitting. Lihat [bagian 4](#4-kontrak-review-summary) dan [bagian 6](#6-pembaruan-otomatis-polling-dan-sse).

### Alur pengguna

1. Buka detail produk dan tunggu data selesai dimuat. Jika request gagal, tombol **Try again** tersedia.
2. Periksa nama, gambar, harga, dan durasi sewa. Jika gambar gagal dimuat, UI menampilkan keterangan bahwa gambar tidak tersedia.
3. Baca jumlah review. Nilai nol menampilkan **Be the first to review**; loading dan error tidak dianggap nol.
4. Baca fitting: Runs small, True to size, Runs large, atau Mixed fit. Jika belum ada jawaban fitting, grafik disembunyikan dan bantuan ukuran ditampilkan.
5. Buka halaman reviews melalui tautan review. Dalam mode mock tersedia filter rating dan foto, urutan terbaru, teks dan foto yang dapat diperluas, serta penutupan foto dengan tombol tutup atau Escape.
6. Dalam mode API, count positif tidak berarti detail review tersedia. Halaman reviews menampilkan **Review details are currently unavailable.**
7. Untuk bantuan ukuran, pilih **Contact customer support**, isi email dan pertanyaan, lalu kirim (lihat [bagian 8](#8-cta-customer-support)).

Fitur yang belum tersedia (E2): tombol **ADD** untuk checkout dinonaktifkan ("Checkout is not available yet"), tombol suka hanya mengubah state lokal dan tidak disimpan, dan tidak ada form pembuatan review.

## 4. Kontrak review summary

### Rencana (D-03)

```json
{
  "productId": "product-123",
  "reviewCount": 24,
  "fitSummary": {
    "totalResponses": 20,
    "overallFit": "TRUE_TO_SIZE",
    "distribution": {
      "runsSmall": { "count": 3, "percentage": 15 },
      "trueToSize": { "count": 14, "percentage": 70 },
      "runsLarge": { "count": 3, "percentage": 15 }
    }
  }
}
```

### Implementasi Backend (E2)

Contoh berikut untuk produk seed `…003` (7 review, 6 dengan fit feedback). Nilainya mengikuti algoritma di `src/reviews/fit-summary.ts`.

```json
{
  "productId": "00000000-0000-4000-a000-000000000003",
  "reviewCount": 7,
  "fitSummary": {
    "totalResponses": 6,
    "overallFit": "TRUE_TO_SIZE",
    "distribution": {
      "RUNS_SMALL": { "count": 1, "percentage": 16.67 },
      "TRUE_TO_SIZE": { "count": 4, "percentage": 66.67 },
      "RUNS_LARGE": { "count": 1, "percentage": 16.66 }
    }
  }
}
```

Yang sama antara rencana dan implementasi: nama `reviewCount`, `fitSummary.totalResponses`, `fitSummary.overallFit`; nilai `overallFit` (`RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`, `MIXED`, atau `null`); tidak ada field `status`.

Yang berbeda: key di dalam `distribution` (D-V1) dan presisi persentase (D-V2). Lihat [decisions.md §4](decisions.md#4-deviasi-implementasi).

### Cara Frontend membaca respons (E2)

- `normalizeReviewSummary` (`src/features/reviews/services/fit-summary.ts`) menerima key camelCase maupun key enum dari Backend, lalu mengubahnya ke model UI camelCase.
- Validasi: `reviewCount` bilangan bulat ≥ 0; `totalResponses` ≤ `reviewCount`; jumlah count sama dengan `totalResponses`; `overallFit` sesuai kategori terbanyak; setiap persentase berselisih paling banyak 0,51 dari nilai pasti. Frontend memakai nilai dari Backend dan tidak menghitung ulang distribusi.
- Jika bagian fitting tidak valid, `reviewCount` yang valid tetap ditampilkan dan grafik disembunyikan.
- Persentase ditampilkan apa adanya (`{value}%`), misalnya "16.67%".
- Request memiliki timeout 10 detik. Respons non-200 ditampilkan sebagai error, bukan sebagai jumlah 0.

### Kontrak detail produk (E2)

`GET /products/:id` dipakai untuk bagian detail produk. Contoh bentuk respons yang diterima Frontend:

```json
{
  "id": "00000000-0000-4000-a000-000000000002",
  "name": "Blush Pink Ruffle Kaftan",
  "description": "<deskripsi produk>",
  "rentalPrice": 300000,
  "rentalDurationDays": 4,
  "imageUrl": "<URL gambar>"
}
```

Nama, harga, dan durasi di atas mengikuti seed `…002` menurut `docs/database.md` Backend; seed mengisi `description` dan `imageUrl` (URL gambar Unsplash). Kedua field itu boleh `null`. Backend juga mengirim `createdAt`.

Validasi di `getProduct` (`src/features/reviews/services/product.service.ts`): `id` harus sama dengan ID yang diminta; `name` berupa string; `description` dan `imageUrl` string atau `null`; `rentalPrice` angka finite dan tidak negatif; `rentalDurationDays` bilangan bulat positif. Request memiliki timeout 10 detik dan dapat dibatalkan. Respons yang tidak memenuhi syarat ditampilkan sebagai error.

### Respons minimal review summary

Frontend menerima `{"reviewCount": 0}` sebagai respons minimal. `productId` opsional, tetapi jika dikirim harus sama dengan ID yang diminta. `fitSummary` boleh tidak ada atau `null`; dalam kondisi itu Frontend tetap menampilkan jumlah review tanpa membuat distribusi fitting palsu (E2: `review-summary.service.ts`).

### Tampilan per kondisi

| Kondisi | `reviewCount` | `totalResponses` | `overallFit` | Tampilan |
|---|---:|---:|---|---|
| Tidak ada review | 0 | 0 | `null` | "Be the first to review" dan CTA customer support |
| Ada review, tanpa fit feedback | > 0 | 0 | `null` | Jumlah review; bagian fitting menampilkan CTA customer support |
| Satu kategori tertinggi | > 0 | > 0 | kategori itu | Label overall fit dan distribusi |
| Kategori tertinggi seri | > 0 | > 0 | `MIXED` | "Mixed fit reviews" dan distribusi |
| Loading / error | — | — | — | Skeleton / pesan error dengan retry, bukan angka 0 |

## 5. Aturan agregasi

Implementasi Backend (E2: `src/reviews/reviews.service.ts`, `reviews.repository.ts`, `fit-summary.ts`):

- **`reviewCount`**: semua baris `Review` untuk produk tersebut, termasuk yang `fitFeedback`-nya `null`.
- **`totalResponses`**: hanya review dengan `fitFeedback` terisi. Ini penyebut persentase, bukan `reviewCount`.
- **Persentase**: dihitung dalam satuan 0,01% dengan metode *largest remainder* (Hamilton). Setiap kategori mendapat bagian dasarnya, lalu sisa satuan dibagikan ke kategori dengan sisa pembagian terbesar. Jika sisa sama, urutan prioritasnya `RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`. Total selalu tepat 100.00 jika `totalResponses > 0`; semua 0 jika tidak ada respons.
- **`overallFit`**: kategori dengan count tertinggi; `MIXED` jika lebih dari satu kategori tertinggi; `null` jika tidak ada respons.
- Tidak ada batas minimum jumlah respons.
- Setiap request menghitung dari data terbaru; tidak ada cache di Backend.

Rencana awal memakai `Math.round(count / totalResponses * 100)` sehingga total bisa 99 atau 101 (Merged Specification §9.3). Rencana itu tidak dipakai di kode (D-V2).

## 6. Pembaruan otomatis: polling dan SSE

Status produksi (18 Desember 2026): polling dan SSE berjalan **bersamaan**. Bukti produksi ada di [deployment.md §5](deployment.md#5-checklist-verifikasi-produksi) (P-06 dan P-09). Penggunaan SSE adalah deviasi dari keputusan D-02 yang hanya menyebut polling (D-V3).

### Polling (dipakai)

`useReviewSummary` (E2: `src/features/reviews/hooks/use-review-summary.ts`) memakai TanStack Query dengan:

- `refetchInterval` dari `NEXT_PUBLIC_POLLING_INTERVAL_MS` (default 10 000 ms; nilai tidak valid kembali ke 10 000). Interval ini **selalu aktif**, juga saat SSE tersambung.
- Refetch saat tab kembali fokus dan saat jaringan pulih.
- Tanpa retry otomatis untuk request yang gagal.
- Komponen dengan produk yang sama berbagi cache `['review-summary', productId]`. Data baru menggantikan data lama; count tidak pernah ditambah di sisi Frontend.

### SSE (dipakai bersama polling)

- Backend menyediakan `GET /products/:productId/review-summary/events`. `ReviewsService` memanggil `ReviewEventsService.publish()` setelah review berhasil dibuat (`POST /products/:productId/reviews`) atau diubah (`PATCH /products/:productId/reviews/:reviewId`). `PATCH` yang tidak mengubah `fitFeedback` tidak mengirim event (E2, Backend `main` `e496605`: `src/reviews/reviews.service.ts`, `reviews.controller.ts`).
- Frontend membuka koneksi SSE (`review-summary.events.ts`) kecuali mode mock aktif, `NEXT_PUBLIC_REALTIME_MODE` bernilai `polling`, atau browser tidak mendukung `EventSource`. `.env.example` memakai `polling`; produksi memakai `sse` (laporan tim, 18 Desember 2026).
- Event SSE hanya sinyal. Event `review-summary.updated` atau `message` dengan `productId` yang sesuai membuat Frontend meng-invalidate query TanStack dan mengambil ulang `GET /products/:productId/review-summary`. Angka tetap berasal dari endpoint REST yang sama. Frontend juga mengambil ulang summary setiap kali koneksi SSE terbuka.
- Satu stream per produk dibagi antarkomponen dan ditutup setelah komponen terakhir dilepas.
- Reconnect memakai mekanisme bawaan `EventSource` di browser; tidak ada logika backoff khusus di kode `main`.

Karena polling tetap berjalan, pembaruan produksi pada 18 Desember 2026 (produk `…004`, 11 → 12 review) terjadi saat kedua mekanisme aktif. Pembaruan itu tidak dapat dikaitkan ke SSE saja.

Hal berikut belum diverifikasi:

- Respons SSE memakai heartbeat berkala agar koneksi tidak ditutup hosting saat idle.
- Proxy atau hosting tidak melakukan buffering yang menunda event.
- Skenario event duplikat, event untuk produk lain, dan putus-sambung koneksi di produksi (M-07 di [testing.md](testing.md#5-pengujian-manual)).
- `EventSource` bawaan browser tidak dapat mengirim header `Authorization`. Jika endpoint kelak memerlukan autentikasi, cara lain harus disepakati.

### Rencana optimasi (belum diimplementasikan)

- SSE menjadi mekanisme pembaruan utama.
- Polling hanya berjalan saat koneksi SSE terputus.
- Polling berhenti otomatis setelah SSE tersambung kembali.
- Tujuannya mengurangi request API yang tidak perlu dan beban server.

Rencana ini belum ada di kode `main` dan belum diputuskan secara formal.

## 7. Database Team 1

Team 1 merancang dan menjalankan database sendiri. Tidak ada pemakaian database bersama atau kolaborasi database dengan Team 2. Skema hanya berisi data yang dibutuhkan Team 1; rating, teks review, dan media tidak termasuk.

Sumber: konfirmasi tim (15 Desember 2026); E2: `prisma/schema.prisma` dan folder `prisma/migrations/`.

![ERD Backend Team 1](assets/backend-data-model-erd.svg)

Gambar ERD juga tersedia sebagai [PNG](assets/backend-data-model-erd.png). Repository Backend memiliki salinan ERD di `docs/assets/` pada branch `docs/add-backend-erd`; keberadaannya di `main` Backend belum dikonfirmasi.

### Model `Product`

| Field | Tipe Prisma | Tipe PostgreSQL | Nullable | Default | Keterangan |
|---|---|---|---|---|---|
| `id` | `String` | `TEXT` | Tidak | `@default(uuid())` | Primary key (`Product_pkey`) |
| `name` | `String?` | `TEXT` | Ya | — | Nama produk |
| `description` | `String?` | `TEXT` | Ya | — | Deskripsi produk |
| `rentalPrice` | `Int?` | `INTEGER` | Ya | — | Harga sewa. Dokumentasi Backend menyebut satuannya rupiah utuh untuk satu periode sewa; skema tidak menyimpan satuan |
| `rentalDurationDays` | `Int?` | `INTEGER` | Ya | — | Lama satu periode sewa (hari) |
| `imageUrl` | `String?` | `TEXT` | Ya | — | URL gambar produk |
| `createdAt` | `DateTime` | `TIMESTAMP(3)` | Tidak | `now()` / `CURRENT_TIMESTAMP` | Waktu pembuatan baris; dipakai untuk mengurutkan daftar produk (terbaru dulu) |
| `reviews` | `Review[]` | — | — | — | Field relasi Prisma, bukan kolom database |

Field detail produk nullable karena ditambahkan setelah tabel `Product` dibuat, sehingga baris lama tetap valid. Respons API meneruskan `null` apa adanya.

### Model `Review`

| Field | Tipe Prisma | Tipe PostgreSQL | Nullable | Default | Keterangan |
|---|---|---|---|---|---|
| `id` | `String` | `TEXT` | Tidak | `@default(uuid())` | Primary key (`Review_pkey`) |
| `productId` | `String` | `TEXT` | Tidak | — | Foreign key ke `Product.id` (`Review_productId_fkey`), memiliki index |
| `fitFeedback` | `FitFeedback?` | `"FitFeedback"` (enum) | Ya | — | Jawaban fit dari reviewer. `null` berarti tidak ada jawaban: review tetap dihitung di `reviewCount`, tetapi tidak masuk distribusi |
| `createdAt` | `DateTime` | `TIMESTAMP(3)` | Tidak | `now()` / `CURRENT_TIMESTAMP` | Waktu pembuatan review |
| `product` | `Product` | — | — | — | Field relasi Prisma, bukan kolom database |

`Review` tidak memiliki kolom rating, teks review, nama reviewer, media, status moderasi, atau `deletedAt`.

Enum `FitFeedback` (tipe enum PostgreSQL `"FitFeedback"`): `RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`. Nilai `MIXED` bukan bagian enum database; nilai itu hanya ada di enum aplikasi `OverallFit` (`src/reviews/dto/review-summary-response.dto.ts`) sebagai hasil perhitungan.

### Relasi, key, dan constraint

| Item | Detail |
|---|---|
| Relasi | `Product` 1 — 0..N `Review`. Setiap review wajib terhubung ke tepat satu produk (`productId` NOT NULL) |
| Primary key | `Product.id` (`Product_pkey`), `Review.id` (`Review_pkey`) |
| Foreign key | `Review.productId` → `Product.id` (`Review_productId_fkey`), `ON DELETE RESTRICT ON UPDATE CASCADE` |
| Index | `Review_productId_idx` pada `Review.productId`; mendukung kedua query yang memfilter berdasarkan produk |
| Unique constraint | Tidak ada selain primary key |
| Default database | `CURRENT_TIMESTAMP` untuk `Product.createdAt` dan `Review.createdAt` |
| Default aplikasi | `@default(uuid())` untuk `id` kedua model. UUID dibuat Prisma Client; kolom `id` di database tidak memiliki `DEFAULT` |

### Keamanan di luar `schema.prisma`

Migrasi `20261211110000_secure_team1_tables` menambahkan pengaturan yang tidak dapat ditulis di skema Prisma:

- Row Level Security diaktifkan tanpa policy pada `Product`, `Review`, dan tabel internal Prisma `_prisma_migrations` (jika tabel itu ada).
- Semua hak akses role Supabase `anon` dan `authenticated` dicabut dari ketiga tabel tersebut, jika role itu ada.
- Data Team 1 hanya disajikan oleh Backend melalui koneksi databasenya sendiri.

`_prisma_migrations` menyimpan riwayat migrasi Prisma; tabel ini bukan model aplikasi, sehingga tidak ada di ERD.

### Cara data dipakai review summary

| Langkah | Jenis | Implementasi |
|---|---|---|
| 1. Pastikan produk ada | Query database | `findProductById`: `product.findUnique` berdasarkan `id`; jika tidak ada, respons `404` |
| 2. Hitung `reviewCount` | Query database | `countByProductId`: `review.count` untuk `productId`, termasuk `fitFeedback = null` |
| 3. Ambil fit feedback | Query database | `findFitFeedbackByProductId`: `review.findMany` dengan `fitFeedback: { not: null }`, hanya kolom `fitFeedback` |
| 4. Hitung `totalResponses`, count, persentase, dan `overallFit` | Perhitungan aplikasi | `calculateFitSummary` dan `allocatePercentages` di `src/reviews/fit-summary.ts` |

Langkah 1–3 ada di `src/reviews/reviews.repository.ts`. Database hanya menyimpan baris `Product` dan `Review`; semua nilai ringkasan dihitung ulang pada setiap request.

### Migrasi

Isi migrasi diperiksa di branch Backend `docs/add-backend-erd` (lihat [bagian 1](#1-basis-bukti)). Keberadaan file yang sama di `main` Backend: `NOT VERIFIED`.

| Migrasi (`prisma/migrations/<nama>/migration.sql`) | Isi |
|---|---|
| `20261211094500_init_team1_review_summary` | Enum `FitFeedback`, tabel `Product` (hanya `id`), tabel `Review`, index, dan foreign key |
| `20261211110000_secure_team1_tables` | Row Level Security dan pencabutan akses Data API (lihat di atas) |
| `20261211140000_add_product_details` | Menambahkan `name`, `description`, `rentalPrice`, `rentalDurationDays`, `imageUrl`, dan `createdAt` ke `Product` |

Status migrasi pada database yang sebenarnya: `NOT VERIFIED`.

### Implementasi saat ini (default Prisma, bukan keputusan tim)

- `id` bertipe `TEXT` dan diisi UUID oleh Prisma Client. Database tidak membatasi format; baris yang dimasukkan di luar Prisma harus menyertakan `id`.
- Relasi `Review` → `Product` memakai `ON DELETE RESTRICT`. Produk yang punya review tidak dapat dihapus. API saat ini tidak punya endpoint hapus.
- `createdAt` bertipe `TIMESTAMP(3)` tanpa zona waktu. Timestamp tidak ditampilkan ke pengguna.

### Data demo (seed)

`prisma/seed.ts` memasukkan 6 produk demo (`00000000-0000-4000-a000-000000000001` sampai `…006`) dan 34 review yang mencakup semua skenario: dominan tiap kategori, seri (`…005`), dan tanpa fit feedback (`…006`). Rincian per produk ada di [`docs/database.md` Backend](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md). Sumber review demo adalah fixture di repository Frontend (`docs/seed/`).

Tidak ada endpoint pembuatan review. Review baru hanya dapat ditambahkan langsung ke database.

## 8. CTA customer support

Saat tidak ada fit feedback, Frontend menampilkan tombol **Contact customer support** yang membuka formulir bantuan ukuran (E2: `src/features/reviews/components/fit-support.tsx`).

- Formulir mengirim email, pertanyaan, `productId`, `productUrl`, dan subjek ke Formspree dengan `POST`.
- Tujuan pengiriman diambil dari `NEXT_PUBLIC_FORMSPREE_ENDPOINT`. Jika tidak diisi, dipakai `https://formspree.io/f/xdegnwoz`. Karena variabel `NEXT_PUBLIC_*` dibundel saat build, perubahan memerlukan build ulang.
- Ada field honeypot `_gotcha`, timeout 20 detik, status sending/success/error, dan input tetap tersimpan saat gagal.
- Status sukses hanya berarti Formspree menerima request. Penerimaan email di inbox: `NOT VERIFIED`.

Rencana awal memakai URL di `NEXT_PUBLIC_CUSTOMER_SUPPORT_URL` (deviasi D-V6).

## 9. Mode mock dan environment

### Mode mock (E2)

Frontend memakai data contoh **kecuali `NEXT_PUBLIC_USE_MOCK_API` bernilai persis `false`**. Jika variabel tidak diisi, mode mock aktif.

Dalam mode mock, review summary berisi 24 review dan 20 respons fit (3/14/3, atau 15/70/15 persen) dengan jeda 500 ms. Produk memakai data contoh "Black Kaftan with Embellishment". Tidak ada request ke Backend, tetapi formulir support tetap mengirim ke Formspree. Daftar dan filter review di halaman reviews hanya tersedia sebagai demo mock.

### Environment variable

Hanya nama variabel. Nilai diambil dari `.env.example` di setiap repository.

| Repository | Variabel | Fungsi |
|---|---|---|
| Backend | `PORT` | Port aplikasi. `.env.example`: `3001`. Tanpa nilai: `3000`. Di Render diatur otomatis |
| Backend | `DATABASE_URL` | Koneksi database untuk aplikasi dan seed |
| Backend | `DIRECT_URL` | Opsional; koneksi untuk Prisma CLI (migrasi) |
| Backend | `CORS_ORIGINS` | Origin browser yang diizinkan, dipisah koma. Kosong berarti request lintas origin ditolak |
| Frontend | `API_BASE_URL` | Tujuan proxy di sisi server. Default `http://localhost:3002` |
| Frontend | `NEXT_PUBLIC_API_BASE_URL` | Prefix request browser, `/api/backend` |
| Frontend | `NEXT_PUBLIC_USE_MOCK_API` | `false` persis untuk memakai Backend |
| Frontend | `NEXT_PUBLIC_REALTIME_MODE` | `polling` mematikan SSE. Produksi: `sse` (laporan tim, 18 Desember 2026) |
| Frontend | `NEXT_PUBLIC_POLLING_INTERVAL_MS` | Interval polling, default `10000` |
| Frontend | `NEXT_PUBLIC_API_WITH_CREDENTIALS` | `true` mengirim cookie lintas origin |
| Frontend | `NEXT_PUBLIC_FORMSPREE_ENDPOINT` | Tujuan formulir support |

Default port Frontend (`3002`) tidak sama dengan port Backend di `.env.example` (`3001`). Cara menyamakannya ada di [local-development.md](local-development.md#3-port).

## 10. Dokumentasi detail

| Topik | Dokumen | Lokasi |
|---|---|---|
| Setup dan fitur Frontend | [README Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/README.md) | `main` Frontend |
| Kontrak review summary dan SSE versi Frontend | [`docs/review-count-backend-contract.md`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/docs/review-count-backend-contract.md) | `main` Frontend |
| Referensi API Backend | [`docs/api.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/api.md) | `main` Backend |
| Database, migrasi, seed, Render | [`docs/database.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md) | `main` Backend |
| Integrasi Frontend dari sisi Backend | [`docs/frontend-integration.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/docs/frontend-integration/docs/frontend-integration.md) | Hanya di branch `docs/frontend-integration` |
| Swagger | `/docs` pada Backend yang sedang berjalan | — |
