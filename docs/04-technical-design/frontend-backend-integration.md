# Integrasi Frontend dan Backend

Terakhir diperbarui: 15 Desember 2026

> Nama file sebelumnya: `integrasi-frontend-backend.md` (diganti nama pada 15 Desember 2026 sesuai konvensi nama file).

Dokumen ini membandingkan **kontrak yang disepakati** dengan **implementasi aktual** di repository Frontend dan Backend. Tujuannya agar tim dapat melihat perbedaan secara eksplisit, bukan menyelesaikannya diam-diam. Dokumen ini tidak menetapkan keputusan baru.

## 1. Sumber dan cara membaca

| Lapisan | Sumber |
|---|---|
| Kontrak yang disepakati (rencana) | [Team 1 Merged Implementation Specification](Team1-Merged-Implementation-Specification.md) §2, §10, §11 dan [Keputusan Teknis Team 1](../05-decisions/Team1-Technical-Decisions.md) |
| Implementasi Backend | Clone lokal [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend), branch `main` (commit `8bc7ea8`) ditambah satu commit dokumentasi di branch `docs/frontend-integration` (commit `15a402c`). Kode `src/` dan `prisma/` sama di kedua commit. |
| Implementasi Frontend | Clone lokal [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend), branch `main` |

Label yang dipakai:

| Label | Arti |
|---|---|
| **VERIFIED (kode)** | Dicek langsung di source code pada 14 Desember 2026. Ini bukan bukti bahwa perilaku sudah diuji atau berjalan di produksi. |
| **DIDOKUMENTASIKAN** | Dinyatakan dalam dokumentasi tim, belum dicek ulang secara independen. |
| **NOT VERIFIED** | Belum ada bukti. |
| **PERLU KONFIRMASI** | Rencana dan implementasi berbeda; tim perlu memutuskan mana yang berlaku. |

## 2. Endpoint

| Endpoint | Di rencana | Backend (VERIFIED kode) | Dipakai Frontend (VERIFIED kode) |
|---|---|---|---|
| `GET /products/:productId/review-summary` | Ya | Ya, publik, 404 jika produk tidak ada | Ya |
| `GET /products/:id` | Tidak disebut | Ya, 400 jika bukan UUID, 404 jika tidak ada | Ya (detail produk) |
| `GET /products?page=&limit=` | Tidak disebut | Ya | Tidak |
| `GET /products/:productId/review-summary/events` (SSE) | Hanya sebagai jalur upgrade, dengan path `/products/:productId/review-events` | Koneksi tersedia. Publikasi event **NOT IMPLEMENTED**: method `publish()` tidak dipanggil oleh alur perubahan review mana pun | Ya, hanya jika `NEXT_PUBLIC_REALTIME_MODE` bukan `polling` |
| `GET /` | Tidak disebut | Teks `Hello World!` (dipakai sebagai health check di dokumentasi Render) | Tidak |

Tidak ada autentikasi dan tidak ada endpoint untuk membuat review di Backend (VERIFIED kode).

## 3. Bentuk respons review summary

Rencana (Merged Spec §10.2):

```json
{
  "productId": "product-123",
  "reviewCount": 24,
  "fitSummary": {
    "totalResponses": 20,
    "overallFit": "TRUE_TO_SIZE",
    "distribution": {
      "runsSmall":  { "count": 3,  "percentage": 15 },
      "trueToSize": { "count": 14, "percentage": 70 },
      "runsLarge":  { "count": 3,  "percentage": 15 }
    }
  }
}
```

Implementasi Backend (contoh dari dokumentasi Backend `docs/api.md`, bentuknya VERIFIED terhadap DTO `src/reviews/dto/review-summary-response.dto.ts`):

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

Yang sama di rencana dan implementasi (VERIFIED kode): nama `reviewCount`, `fitSummary.totalResponses`, `fitSummary.overallFit`; nilai `overallFit` (`RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`, `MIXED`, `null`); seri menghasilkan `MIXED`; tanpa fit feedback menghasilkan `totalResponses = 0` dan `overallFit = null`; tidak ada field `status`.

## 4. Perbedaan yang PERLU KONFIRMASI

| # | Topik | Rencana | Implementasi aktual | Dampak saat ini |
|---|---|---|---|---|
| 1 | Polling vs SSE | Polling 10 detik; SSE tidak dipakai | BE menyediakan endpoint SSE tanpa event. FE mendukung mode `sse` dengan polling sebagai cadangan. `.env.example` FE memakai `polling`. | Tidak ada pembaruan push. Pembaruan hanya terjadi melalui polling. |
| 2 | Nama key distribusi | `runsSmall`, `trueToSize`, `runsLarge` | BE mengirim `RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`. Adapter FE (`normalizeReviewSummary` di `src/features/reviews/services/fit-summary.ts`) menerima kedua format dan mengubah key enum ke model UI camelCase (`ReviewSummaryResponse`). | Berfungsi melalui adapter (VERIFIED kode, belum diuji integrasi); kontrak tertulis tidak sesuai respons BE. |
| 3 | Presisi persentase | Bilangan bulat | Hingga dua desimal, total tepat 100.00 (metode largest remainder) | FE menerima nilai desimal. Pembulatan untuk tampilan perlu disepakati. |
| 4 | Path SSE | `/products/:productId/review-events` | `/products/:productId/review-summary/events` | Hanya relevan jika SSE diaktifkan. |
| 5 | Framework pengujian FE | Jest + RTL + Playwright | Vitest + Testing Library; tidak ada Playwright | Lihat [Pengujian Frontend](../09-testing/frontend-testing.md). |
| 6 | Env CTA support | `NEXT_PUBLIC_CUSTOMER_SUPPORT_URL` | `NEXT_PUBLIC_FORMSPREE_ENDPOINT` (formulir Formspree) | CTA berupa formulir, bukan tautan. |
| 7 | Port Backend lokal | Tidak ditetapkan | Dokumentasi BE memakai `3001`; default `API_BASE_URL` di `.env.example` dan `next.config.ts` FE adalah `http://localhost:3002`. Tanpa `PORT`, BE berjalan di `3000`. | Pengembang perlu menyamakan nilai secara manual. |
| 8 | Cara FE memanggil BE | Tidak ditetapkan | FE memakai proxy Next.js (`/api/backend/products/*` → `API_BASE_URL`). Panduan integrasi BE menyarankan FE memanggil BE langsung lewat `NEXT_PUBLIC_API_BASE_URL` dengan CORS. | Kedua cara dapat berjalan. Konfigurasi produksi yang dipakai NOT VERIFIED. |
| 9 | Review yang dihitung | ASUMSI: hanya review yang tampil ke pengguna | Skema `Review` tidak memiliki status moderasi atau `deletedAt`, sehingga semua review dihitung | Sesuai skema saat ini; asumsi produk tetap perlu dikonfirmasi. |

## 5. Konfigurasi environment (nama variabel saja)

Nilai rahasia tidak dicantumkan. Sumber: `.env.example` di masing-masing repository.

| Repository | Variabel |
|---|---|
| Backend | `PORT`, `DATABASE_URL`, `DIRECT_URL`, `CORS_ORIGINS` |
| Frontend | `API_BASE_URL`, `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_FORMSPREE_ENDPOINT`, `NEXT_PUBLIC_REALTIME_MODE`, `NEXT_PUBLIC_POLLING_INTERVAL_MS`, `NEXT_PUBLIC_USE_MOCK_API`, `NEXT_PUBLIC_API_WITH_CREDENTIALS` |

## 6. Status pengujian integrasi

Pengujian integrasi FE + BE (lokal maupun produksi) **NOT VERIFIED**. Unit test di masing-masing repository tidak membuktikan integrasi. Skenario manual ada di [Pengujian Frontend](../09-testing/frontend-testing.md) §3 (M-02 sampai M-09, M-14) dan belum memiliki hasil tercatat. Prosedur polling FE + BE ada di [Verifikasi polling KAN-19](../09-testing/kan-19-polling-verification.md) (PENDING).

Status integrasi produksi (Frontend di Vercel ke Backend di Render): **NOT VERIFIED**. Observasi baca-saja saat audit dan statusnya dicatat di [Deployment dan Verifikasi Produksi](../10-deployment-and-submission/deployment-and-production-verification.md) §1.

## 7. Rujukan detail

- Backend, di `main`: [`docs/api.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/api.md), [`docs/database.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/database.md)
- Backend, **hanya di branch `docs/frontend-integration`** (belum di-merge ke `main` per fetch terakhir pada clone lokal): [`docs/frontend-integration.md`](https://github.com/Kijang-Lari/We-Rent-Backend/blob/docs/frontend-integration/docs/frontend-integration.md). Branch ini juga memperbarui `docs/api.md`.
- Frontend, di `main`: [`docs/review-count-backend-contract.md`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/docs/review-count-backend-contract.md). Salinan referensi di repository ini: [snapshot kontrak](../07-frontend/review-count-backend-contract.md).
- Data model Backend: [Backend Data Model (ERD)](data-model-backend.md).
