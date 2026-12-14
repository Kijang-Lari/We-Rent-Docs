# Data Model Backend (ERD)

Terakhir diperbarui: 15 Desember 2026

Dokumen ini menjelaskan struktur database yang **benar-benar diimplementasikan** di repository [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend). Ini bukan rencana desain. Data model usulan dari Sprint 0 tersimpan sebagai dokumen historis di [archive/T1-05-Review-and-Fit-Feedback-Data-Model.md](../archive/T1-05-Review-and-Fit-Feedback-Data-Model.md) dan **tidak** menggambarkan skema saat ini.

## 1. Sumber

Dicek terhadap clone lokal repository Backend pada 15 Desember 2026, branch `main` (commit `8bc7ea8`). Isi folder `prisma/` di branch `docs/frontend-integration` (commit `15a402c`) sama dengan `main`.

| Prioritas | Sumber | Path |
|---|---|---|
| 1 | Skema Prisma | [`prisma/schema.prisma`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/prisma/schema.prisma) |
| 2 | Migrasi | [`prisma/migrations/`](https://github.com/Kijang-Lari/We-Rent-Backend/tree/main/prisma/migrations), lihat §7 |
| 3 | Penggunaan data | `src/reviews/reviews.repository.ts`, `src/reviews/reviews.service.ts`, `src/reviews/fit-summary.ts`, `src/products/products.repository.ts` |

Provider database: PostgreSQL (`datasource db` di `schema.prisma` dan `migration_lock.toml`).

## 2. Diagram ERD

![ERD Backend WeRent: tabel Product dan Review, relasi satu Product ke nol atau banyak Review, dan enum FitFeedback](assets/backend-data-model-erd.svg)

Gambar di atas dibuat dari sumber Mermaid di bawah dan dicocokkan dengan `prisma/schema.prisma`. Versi PNG untuk presentasi: [`assets/backend-data-model-erd.png`](assets/backend-data-model-erd.png). Jika skema berubah, perbarui sumber Mermaid terlebih dahulu, lalu perbarui gambar.

Sumber Mermaid:

```mermaid
erDiagram
    Product ||--o{ Review : "memiliki"

    Product {
        String id PK "TEXT, @default(uuid())"
        String name "nullable"
        String description "nullable"
        Int rentalPrice "nullable"
        Int rentalDurationDays "nullable"
        String imageUrl "nullable"
        DateTime createdAt "default now()"
    }

    Review {
        String id PK "TEXT, @default(uuid())"
        String productId FK "NOT NULL, index"
        FitFeedback fitFeedback "nullable enum"
        DateTime createdAt "default now()"
    }
```

Enum `FitFeedback`: `RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE` (lihat §4).

Skema hanya memiliki dua model, `Product` dan `Review`, serta satu enum, `FitFeedback`.

## 3. Model dan field

### 3.1 `Product`

| Field | Tipe Prisma | Tipe PostgreSQL | Nullable | Default | Keterangan |
|---|---|---|---|---|---|
| `id` | `String` | `TEXT` | Tidak | `@default(uuid())` | Primary key (`Product_pkey`) |
| `name` | `String?` | `TEXT` | Ya | — | Nama produk |
| `description` | `String?` | `TEXT` | Ya | — | Deskripsi produk |
| `rentalPrice` | `Int?` | `INTEGER` | Ya | — | Harga sewa. Dokumentasi Backend menyebut satuannya rupiah utuh untuk satu periode sewa; skema tidak menyimpan satuan. |
| `rentalDurationDays` | `Int?` | `INTEGER` | Ya | — | Lama satu periode sewa (hari) |
| `imageUrl` | `String?` | `TEXT` | Ya | — | URL gambar produk |
| `createdAt` | `DateTime` | `TIMESTAMP(3)` | Tidak | `now()` / `CURRENT_TIMESTAMP` | Waktu pembuatan baris. Dipakai untuk mengurutkan daftar produk (terbaru dulu). |
| `reviews` | `Review[]` | — | — | — | Field relasi Prisma, bukan kolom database |

### 3.2 `Review`

| Field | Tipe Prisma | Tipe PostgreSQL | Nullable | Default | Keterangan |
|---|---|---|---|---|---|
| `id` | `String` | `TEXT` | Tidak | `@default(uuid())` | Primary key (`Review_pkey`) |
| `productId` | `String` | `TEXT` | Tidak | — | Foreign key ke `Product.id` (`Review_productId_fkey`), memiliki index |
| `fitFeedback` | `FitFeedback?` | `"FitFeedback"` (enum) | Ya | — | Jawaban fit dari reviewer |
| `createdAt` | `DateTime` | `TIMESTAMP(3)` | Tidak | `now()` / `CURRENT_TIMESTAMP` | Waktu pembuatan review |
| `product` | `Product` | — | — | — | Field relasi Prisma, bukan kolom database |

Model `Review` **tidak** memiliki kolom rating, teks review, nama reviewer, media, status moderasi, atau `deletedAt`. Dokumentasi Backend menyatakan data tersebut sengaja tidak termasuk skema Team 1.

### 3.3 Arti field nullable

| Field | Arti nilai `null` | Dasar |
|---|---|---|
| `Review.fitFeedback` | Reviewer tidak memberi jawaban fit. Review tetap dihitung di `reviewCount`, tetapi tidak masuk distribusi fitting. | Kode: `countByProductId` tidak memfilter `fitFeedback`; `findFitFeedbackByProductId` memakai `fitFeedback: { not: null }` |
| `Product.name`, `description`, `rentalPrice`, `rentalDurationDays`, `imageUrl` | Detail produk belum diisi. Kolom ini ditambahkan setelah tabel `Product` dibuat (migrasi `20261211140000_add_product_details`), sehingga baris lama tetap valid. | Migrasi dan `docs/database.md` di repository Backend. Respons API meneruskan `null` apa adanya. |

## 4. Enum

### `FitFeedback`

| Nilai | Arti di UI |
|---|---|
| `RUNS_SMALL` | Runs small |
| `TRUE_TO_SIZE` | True to size |
| `RUNS_LARGE` | Runs large |

Dibuat sebagai tipe enum PostgreSQL `"FitFeedback"` oleh migrasi `20261211094500_init_team1_review_summary`.

Nilai `MIXED` **bukan** bagian dari enum database. `MIXED` hanya ada di enum aplikasi `OverallFit` (`src/reviews/dto/review-summary-response.dto.ts`) dan merupakan hasil perhitungan, bukan data yang disimpan (lihat §6).

## 5. Relasi, key, index, dan constraint

| Item | Detail |
|---|---|
| Relasi | `Product` 1 — 0..N `Review`. Satu produk dapat memiliki nol atau banyak review. Setiap review wajib terhubung ke tepat satu produk (`productId` NOT NULL). |
| Primary key | `Product.id` (`Product_pkey`), `Review.id` (`Review_pkey`) |
| Foreign key | `Review.productId` → `Product.id` (`Review_productId_fkey`), `ON DELETE RESTRICT ON UPDATE CASCADE` |
| Index | `Review_productId_idx` pada `Review.productId` |
| Unique constraint | Tidak ada selain primary key |
| Default database | `Review.createdAt` dan `Product.createdAt`: `CURRENT_TIMESTAMP` |
| Default aplikasi | `id` pada kedua model: `@default(uuid())`. UUID dibuat oleh Prisma Client, **bukan** oleh database. Kolom `id` di database tidak memiliki `DEFAULT`. |

Konsekuensi `ON DELETE RESTRICT`: produk yang masih memiliki review tidak dapat dihapus sebelum review-nya dihapus. Aksi ini tidak ditulis eksplisit di `schema.prisma`; nilai tersebut adalah default Prisma untuk relasi wajib dan tercatat di migrasi.

### Pengaturan di luar `schema.prisma`

Migrasi `20261211110000_secure_team1_tables` menambahkan pengaturan keamanan yang tidak dapat ditulis di skema Prisma:

- Row Level Security diaktifkan pada `Product` dan `Review`, tanpa policy.
- Semua hak akses dicabut dari role Supabase `anon` dan `authenticated` jika role tersebut ada.
- Perlindungan yang sama diterapkan pada tabel internal Prisma `_prisma_migrations` jika tabel itu ada.

Tabel `_prisma_migrations` dibuat oleh Prisma untuk riwayat migrasi dan bukan model aplikasi, sehingga tidak dimasukkan ke ERD.

## 6. Bagaimana data mendukung review summary

Endpoint `GET /products/:productId/review-summary` memakai data di atas sebagai berikut:

| Langkah | Jenis | Implementasi |
|---|---|---|
| 1. Pastikan produk ada | Query database | `findProductById`: `product.findUnique` berdasarkan `id`. Jika tidak ada, respons 404. |
| 2. Hitung `reviewCount` | Query database | `countByProductId`: `review.count` untuk `productId`, termasuk review dengan `fitFeedback = null` |
| 3. Ambil fit feedback | Query database | `findFitFeedbackByProductId`: `review.findMany` untuk `productId` dengan `fitFeedback` tidak `null`, hanya kolom `fitFeedback` |
| 4. Hitung `totalResponses`, count per kategori, persentase, `overallFit` | **Perhitungan aplikasi** | `calculateFitSummary` dan `allocatePercentages` di `src/reviews/fit-summary.ts` |

Yang **disimpan** di database hanya baris `Product` dan `Review` (dengan `fitFeedback` per review). Nilai berikut **tidak disimpan** dan dihitung ulang pada setiap request: `reviewCount`, `totalResponses`, count dan persentase per kategori, serta `overallFit` (termasuk `MIXED` dan `null`). Index `Review_productId_idx` mendukung kedua query yang memfilter berdasarkan `productId`.

Bentuk respons API dan perbedaannya dari kontrak yang disepakati dijelaskan di [Integrasi Frontend dan Backend](frontend-backend-integration.md).

## 7. Migrasi

| Migrasi | Perubahan |
|---|---|
| [`20261211094500_init_team1_review_summary`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/prisma/migrations/20261211094500_init_team1_review_summary/migration.sql) | Membuat enum `FitFeedback`, tabel `Product` (hanya `id`), tabel `Review`, index `Review_productId_idx`, dan foreign key `Review_productId_fkey` |
| [`20261211110000_secure_team1_tables`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/prisma/migrations/20261211110000_secure_team1_tables/migration.sql) | Mengaktifkan RLS dan mencabut hak akses role Supabase Data API (lihat §5) |
| [`20261211140000_add_product_details`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/prisma/migrations/20261211140000_add_product_details/migration.sql) | Menambahkan `createdAt` (NOT NULL, default `CURRENT_TIMESTAMP`), `description`, `imageUrl`, `name`, `rentalDurationDays`, dan `rentalPrice` ke `Product` |

### Konsistensi skema dan migrasi

Struktur tabel, kolom, tipe data, nullability, default, index, foreign key, dan enum pada hasil migrasi sesuai dengan `schema.prisma`. Pengaturan keamanan seperti Row Level Security (RLS) merupakan konfigurasi tambahan yang didefinisikan melalui migrasi dan tidak direpresentasikan dalam `schema.prisma`.

Pengecekan ini dilakukan dengan membaca file. Status migrasi pada database Supabase yang sebenarnya (`prisma migrate status`) **NOT VERIFIED**.

## 8. Hal yang PERLU KONFIRMASI

| # | Topik | Keterangan |
|---|---|---|
| 1 | Model `Review` bersama Team 2 | Merged Specification (keputusan no. 20, status TERBUKA) meminta tim tidak membuat tabel `Review` kedua. Skema Team 1 hanya berisi `id`, `productId`, `fitFeedback`, dan `createdAt`. Belum jelas apakah data rating dan teks review Team 2 akan ditambahkan ke tabel ini atau disimpan di tempat lain. **PERLU KONFIRMASI** |
| 2 | Review yang dihitung | Skema tidak memiliki status moderasi atau `deletedAt`, sehingga semua baris `Review` dihitung. Asumsi rencana "hanya review yang tampil ke pengguna" belum dapat diterapkan. **PERLU KONFIRMASI** |
| 3 | Pembuatan review | Backend tidak memiliki endpoint pembuatan review. Data `Review` saat ini berasal dari seed demo (`prisma/seed.ts`). Pemilik fitur pembuatan review: **PERLU KONFIRMASI** |
| 4 | Format `id` | Kolom bertipe `TEXT` dan UUID dibuat oleh Prisma Client. `GET /products/:id` menolak ID yang bukan UUID, sedangkan database tidak membatasi format. Baris yang dimasukkan di luar Prisma harus menyertakan `id` sendiri. Apakah format UUID perlu ditegakkan di database: **PERLU KONFIRMASI** |
| 5 | Perilaku hapus produk | `ON DELETE RESTRICT` berasal dari default Prisma, bukan pilihan yang tertulis eksplisit. Apakah ini perilaku yang diinginkan: **PERLU KONFIRMASI** |
| 6 | Zona waktu `createdAt` | Kolom bertipe `TIMESTAMP(3)` tanpa zona waktu, sesuai default Prisma untuk PostgreSQL. Tidak ada dokumentasi tentang zona waktu yang dipakai. **PERLU KONFIRMASI** jika timestamp akan ditampilkan ke pengguna. |
