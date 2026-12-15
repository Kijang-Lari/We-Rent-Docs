# Ringkasan Backend

Terakhir diperbarui: 15 Desember 2026

> Nama file sebelumnya: `ringkasan-backend.md` (diganti nama pada 15 Desember 2026 sesuai konvensi nama file).

Ringkasan ini memudahkan pembaca dokumentasi pusat memahami Backend tanpa membuka source code. Detail implementasi tetap bersumber dari repository [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend). Semua fakta di bawah dicek terhadap clone lokal pada 14 Desember 2026 (branch `main`, commit `8bc7ea8`), kecuali bagian yang diberi label lain.

## 1. Teknologi

| Komponen | Implementasi | Sumber |
|---|---|---|
| Framework | NestJS 11 (TypeScript) | `package.json` |
| ORM | Prisma 7 dengan driver adapter `@prisma/adapter-pg` | `package.json`, `prisma7.config.ts` |
| Database | PostgreSQL. Dokumentasi Backend menyebut Supabase sebagai provider. | `prisma/schema.prisma`, `docs/database.md` |
| Dokumentasi API | Swagger UI di `/docs`, OpenAPI JSON di `/docs-json` | `src/main.ts` |
| Pengujian | Jest dan ts-jest | `package.json` |

Persetujuan SDC untuk stack ini: **PERLU DIISI** (belum ada bukti).

## 2. Arsitektur

Alur layer sesuai rencana: Controller → Service → Repository → `PrismaService` → PostgreSQL.

```text
src/
├── main.ts            Bootstrap, CORS dari CORS_ORIGINS, Swagger
├── prisma/            PrismaModule dan PrismaService
├── products/          Endpoint daftar dan detail produk
└── reviews/           Endpoint review summary, agregasi fit, dan SSE
prisma/
├── schema.prisma      Model Product dan Review, enum FitFeedback
├── migrations/        3 migrasi (11 Desember 2026)
└── seed.ts            Seed demo: 6 produk dan 34 review (menurut docs/database.md)
```

## 3. Endpoint

Semua endpoint publik, hanya-baca, tanpa autentikasi.

| Endpoint | Fungsi |
|---|---|
| `GET /` | Teks `Hello World!` |
| `GET /products?page=1&limit=20` | Daftar produk dengan pagination |
| `GET /products/:id` | Detail produk |
| `GET /products/:productId/review-summary` | Jumlah review dan ringkasan fit |
| `GET /products/:productId/review-summary/events` | Stream SSE. Endpoint ada, tetapi belum ada kode yang mengirim event. |

Bentuk respons dan perbedaannya dari kontrak yang disepakati: lihat [Integrasi Frontend dan Backend](../04-technical-design/frontend-backend-integration.md).

## 4. Data model

Dari `prisma/schema.prisma`:

- `Product`: `id` (UUID), `name`, `description`, `rentalPrice`, `rentalDurationDays`, `imageUrl` (semuanya nullable), `createdAt`.
- `Review`: `id`, `productId` (relasi ke `Product`), `fitFeedback` (enum `FitFeedback`, nullable), `createdAt`. Index pada `productId`.
- Enum `FitFeedback`: `RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`.

Rating, teks review, dan media tidak termasuk skema Team 1. Review tanpa `fitFeedback` tetap dihitung dalam `reviewCount`, tetapi tidak masuk distribusi fit.

## 5. Environment variable

Nama variabel dari `.env.example` (nilai tidak dicantumkan): `PORT`, `DATABASE_URL`, `DIRECT_URL`, `CORS_ORIGINS`. File `.env` sudah dikecualikan melalui `.gitignore`.

## 6. Dokumentasi di repository Backend

| Dokumen | Isi | Ketersediaan |
|---|---|---|
| [`docs/api.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/api.md) | Referensi endpoint, aturan pembulatan persentase, contoh respons | Ada di `main`. Branch `docs/frontend-integration` berisi versi yang diperbarui. |
| [`docs/database.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md) | Skema, keamanan Supabase, migrasi, seed, deployment Render | Ada di `main` |
| [`docs/frontend-integration.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/docs/frontend-integration/docs/frontend-integration.md) | URL dasar, CORS, polling, keterbatasan SSE | **Hanya di branch `docs/frontend-integration`**; belum di-merge ke `main` per fetch terakhir pada clone lokal |
| `README.md` | Masih berupa template bawaan NestJS | Ada di `main`; **PERLU DIISI** dengan panduan proyek |
| `docs/assets/backend-data-model-erd.svg` dan `.png` | Salinan gambar ERD dari repository dokumentasi | Hanya di branch lokal `docs/add-backend-erd` (dibuat di atas `docs/frontend-integration`); status push dan merge **PERLU KONFIRMASI** |

Dokumen kanonis untuk data model adalah [Backend Data Model (ERD)](../04-technical-design/data-model-backend.md) di repository dokumentasi. Jika salinan gambar di repository Backend dipertahankan, keduanya perlu diperbarui bersamaan agar tidak berbeda.

## 7. Hal yang masih terbuka

- `README.md` Backend belum menjelaskan proyek, setup, environment, dan endpoint: **PERLU DIISI**.
- SSE: koneksi ke endpoint tersedia, tetapi publikasi event **NOT IMPLEMENTED** (`publish()` tidak dipanggil oleh alur perubahan review mana pun, dan tidak ada endpoint pembuatan review). Arah polling atau SSE: **PERLU KONFIRMASI**.
- Port lokal: dokumentasi BE `3001`, default FE `3002`: **PERLU KONFIRMASI**.
- Status pengujian: lihat [Pengujian Backend](../09-testing/backend-testing.md).
- Status deployment: lihat [Deployment dan Verifikasi Produksi](../10-deployment-and-submission/deployment-and-production-verification.md).
