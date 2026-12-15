> **Catatan status dokumen (ditambahkan 14 Desember 2026)**
>
> Dokumen ini adalah **spesifikasi teknis yang disepakati** (rencana) dan tetap menjadi acuan teknis Team 1. Isi di bawah tidak diubah.
>
> Implementasi aktual di repository Frontend dan Backend **berbeda di beberapa hal** dari rencana ini, antara lain nama key distribusi, presisi persentase, endpoint SSE, framework pengujian, dan environment variable CTA support. Perbedaan tersebut belum menjadi keputusan tim dan dicatat sebagai `PERLU KONFIRMASI` di [Integrasi Frontend dan Backend](frontend-backend-integration.md). Jangan menganggap rencana ini sebagai deskripsi kode saat ini.

---

# WeRent — Team 1
## Dokumen Gabungan Backend + Frontend (Versi FE-First)

**Scope:** Number of Reviews & Overall Fitting
**Dasar penggabungan:** `Final.md` (Backend, sudah memuat BackendFile + T1-05) dan bagian Frontend dari `WeRent_Team_1_Combined_Backend_Frontend.md`
**Tanggal:** 6 Desember 2026

---

## 0. Aturan Dokumen Ini

1. Isi Backend dan Frontend digabung menjadi satu.
2. Label status yang dipakai:

| Label | Arti |
|---|---|
| **FINAL** | Diputuskan di dokumen ini dan sudah dipakai sebagai acuan kerja |
| **ASUMSI** | Dipakai dulu sebagai default, perlu dicek terhadap project nyata |
| **TERBUKA** | Belum ada jawaban; ada default sementara supaya pekerjaan tidak berhenti |

3. Teks bertanda *(catatan tambahan)* adalah usulan penulis dokumen ini, bukan isi dokumen sumber.

---

## 1. Overview dan Scope

### 1.1 Tujuan

WeRent adalah platform penyewaan pakaian. Pada Product Detail Page, calon penyewa membutuhkan informasi dari pengalaman penyewa sebelumnya sebelum memutuskan menyewa. Team 1 mengerjakan dua fitur:

1. **Number of Reviews** — jumlah review suatu produk.
2. **Overall Fitting** — ringkasan kecocokan ukuran: Runs small, True to size, Runs large.

### 1.2 In Scope

**Backend**
- Menghitung jumlah review per produk.
- Mengelompokkan fit feedback ke tiga kategori dan menghitung count serta persentase.
- Menentukan overall fit, termasuk kondisi kosong dan seri.
- Menyediakan satu endpoint summary.

**Frontend**
- Menampilkan review count dan empty state "Be the first to review".
- Memperbarui review count tanpa refresh manual.
- Menampilkan overall fitting dan visual distribusi.
- Menampilkan CTA customer support saat data fitting kosong.
- Loading, error, dan responsive mobile web.
- Integrasi review summary API.


---

## 2. Keputusan Final (Decision Log)

| No | Topik | Keputusan | Asal | Status |
|---|---|---|---|---|
| 1 | Struktur repository | **Polyrepo** (FE dan BE terpisah) | BE + FE sepakat | FINAL |
| 2 | Real-time | **Polling**; `refetchInterval` default **10 detik**, bisa diatur lewat env | FE | FINAL |
| 3 | Endpoint | `GET /products/:productId/review-summary` | BE + FE sepakat | FINAL |
| 4 | Nama field response | `reviewCount`, `fitSummary.totalResponses`, `fitSummary.distribution` | FE | FINAL |
| 5 | Tie | `overallFit: "MIXED"`, UI menampilkan "Mixed fit reviews". **Tidak ada field `status`.** | FE | FINAL |
| 6 | Data fitting kosong | `totalResponses = 0` dan `overallFit = null` → UI menampilkan CTA customer support | FE | FINAL |
| 7 | Review kosong | `reviewCount = 0` → UI menampilkan "Be the first to review" | PRD + FE | FINAL |
| 8 | Format persentase | **Bilangan bulat** (`15`, `70`) | FE | FINAL |
| 9 | Update count | Backend selalu mengirim **agregat terbaru**, bukan `+1` | BE + FE sepakat | FINAL |
| 10 | Arsitektur Backend | Controller → Service → **Repository** → PrismaService → PostgreSQL (satu repository saja) | BE | FINAL |
| 11 | Database engine | PostgreSQL | BE | FINAL |
| 12 | Fit feedback | **Nullable** (opsional) | BE | ASUMSI |
| 13 | Review yang dihitung | Hanya review yang tampil ke pengguna; cek schema untuk status moderasi atau `deletedAt` | BE | ASUMSI |
| 14 | Minimum jumlah respons | Tidak ada threshold | BE | FINAL |
| 15 | Git | `main` stabil, branch per task, PR wajib, Conventional Commits, minimal 1 approval | BE + FE | FINAL |
| 16 | Stack Frontend | Next.js, React, TypeScript, Tailwind, `fetch`, TanStack Query, Jest + RTL, Playwright | FE | FINAL (perlu persetujuan SDC) |
| 17 | Provider database | Supabase dapat dipakai | BE | ASUMSI |
| 18 | URL customer support | Env var `NEXT_PUBLIC_CUSTOMER_SUPPORT_URL`, isi placeholder dulu | FE | TERBUKA |
| 19 | PIC fitur pembuatan review | Belum ditetapkan; gunakan data seed untuk demo | BE | TERBUKA |
| 20 | Model `Review` dipakai bersama Team 2 | Periksa repository; jangan membuat tabel `Review` kedua | T1-05 | TERBUKA |
| 21 | Platform deployment Backend | Belum ditentukan | BE | TERBUKA |
| 22 | Persetujuan SDC untuk stack | Belum ada | BE + FE | TERBUKA |

---

## 3. Konflik BE vs FE dan Hasilnya

| Topik | Versi Backend | Versi Frontend | **Hasil (ngikut FE)** | Yang berubah di Backend |
|---|---|---|---|---|
| Jumlah review | `totalReviews` | `reviewCount` | `reviewCount` | Ganti nama field |
| Jumlah fit response | `responseCount` | `totalResponses` (AC juga menyebut `totalFitResponses`) | `totalResponses` | Ganti nama field |
| Distribusi | `distribution` | `distribution` (catatan koordinasi menyebut `fitDistribution`) | `distribution` | Tidak berubah |
| Tie | `overallFit: null` + `status: "TIED"` | `overallFit: "MIXED"` | `overallFit: "MIXED"` | Hapus `TIED`, kirim `MIXED` |
| Field `status` | `AVAILABLE` / `NO_DATA` / `TIED` | Tidak ada | Tidak ada | Hapus field `status` dari response |
| Membedakan kondisi | Lewat `status` | Lewat `overallFit` dan `totalResponses` | `overallFit` + `totalResponses` | Ikuti aturan di Bagian 9.5 |
| Persentase | Satu desimal (`20.0`) | Bulat (`15`) | Bulat | Bulatkan di Backend |
| Real-time | Evaluasi SSE, polling alternatif | Polling 10–30 detik, SSE jika perlu instan | Polling | Tidak perlu membuat SSE |
| Alur arsitektur FE | — | Hook/Query → API Service → REST API | Dipakai | — |

**Catatan konsistensi di dokumen FE sendiri:** AC-FE-13 memakai `totalFitResponses`, tetapi contract dan TypeScript memakai `totalResponses`. Dokumen ini memilih **`totalResponses`**, mengikuti contract.

Penyederhanaan akibat keputusan ini: kondisi data cukup dibaca dari dua field, tanpa status tambahan.

| Kondisi | `reviewCount` | `totalResponses` | `overallFit` | Tampilan Frontend |
|---|---:|---:|---|---|
| Tidak ada review | 0 | 0 | `null` | "Be the first to review" dan CTA customer support |
| Ada review, tanpa fit feedback | > 0 | 0 | `null` | Count tampil; fitting menampilkan CTA customer support |
| Ada fit feedback, satu kategori tertinggi | > 0 | > 0 | Kategori tertinggi | Label overall fit + distribusi |
| Ada fit feedback, tertinggi seri | > 0 | > 0 | `"MIXED"` | "Mixed fit reviews" + distribusi |

---

## 4. Acceptance Criteria

### 4.1 Backend

**Number of Reviews**

| ID | Kriteria |
|---|---|
| NR-01 | Backend dapat menghitung jumlah review berdasarkan Product ID. |
| NR-02 | Review yang memenuhi kriteria kelayakan dihitung sebagai satu review. |
| NR-03 | Review tanpa fit feedback tetap dihitung sebagai review. |
| NR-04 | Jika produk belum punya review, Backend mengembalikan `reviewCount: 0`. |
| NR-05 | Ketika review baru tersimpan, response berikutnya mencerminkan data terbaru. |
| NR-06 | Product ID yang tidak ditemukan ditangani dengan `404`. |

**Overall Fitting**

| ID | Kriteria |
|---|---|
| OF-01 | Backend mengelompokkan fit feedback ke tiga kategori. |
| OF-02 | Backend menghitung jumlah setiap kategori. |
| OF-03 | Backend menghitung persentase (bulat) berdasarkan `totalResponses`. |
| OF-04 | Backend menentukan kategori tertinggi jika hanya satu kategori yang tertinggi. |
| OF-05 | Jika tidak ada fit feedback, Backend mengembalikan `totalResponses: 0` dan `overallFit: null`. |
| OF-06 | Jika ada kategori tertinggi yang sama, Backend mengembalikan `overallFit: "MIXED"`. |
| OF-07 | Review tanpa fit feedback tidak masuk ke distribusi fitting. |
| OF-08 | Backend menyediakan data distribusi untuk visualisasi Frontend. |

### 4.2 Frontend

| ID | Kriteria |
|---|---|
| AC-FE-01 | Review count tampil jelas di review section ketika data diterima (contoh: `24 Reviews`). |
| AC-FE-02 | Review count terlihat di Product Detail Page tanpa membuka halaman review lengkap. |
| AC-FE-03 | Saat `reviewCount = 0`, tampil "Be the first to review", bukan "0 Reviews". |
| AC-FE-04 | Saat review baru dipublikasikan, count diperbarui tanpa manual refresh. |
| AC-FE-05 | Data yang sama diterima berulang tidak menyebabkan double-count. |
| AC-FE-06 | Loading state tampil saat data dimuat. |
| AC-FE-07 | Error state tampil saat request gagal; error tidak ditampilkan sebagai jumlah `0`. |
| AC-FE-08 | Layout responsif pada mobile web. |
| AC-FE-09 | Accessible (label, kontras, keyboard focus, screen reader). |
| AC-FE-10 | Overall fit tampil di bagian atas review section: Runs small / True to size / Runs large. |
| AC-FE-11 | Visual distribusi untuk tiga kategori (bar, progress bar, atau bentuk lain). |
| AC-FE-12 | Nilai distribusi sesuai response Backend; Frontend tidak menghitung ulang. |
| AC-FE-13 | Saat `totalResponses = 0` atau `overallFit = null`, tampil CTA customer support. |
| AC-FE-14 | CTA membuka channel atau URL customer support yang disepakati. |
| AC-FE-15 | Saat `overallFit = "MIXED"`, tampil "Mixed fit reviews". |
| AC-FE-16 | Skeleton tampil saat fitting dimuat, tanpa menampilkan data produk sebelumnya. |
| AC-FE-17 | Saat request gagal, tampil error atau fallback netral; tidak menyimpulkan "True to size". |
| AC-FE-18 | Distribusi terbaca di mobile, punya label teks, tidak bergantung pada warna saja, kontras memadai, dapat dibaca screen reader. |

---

## 5. Technology Stack

### 5.1 Backend

| Komponen | Teknologi |
|---|---|
| Framework | NestJS |
| Bahasa | TypeScript |
| ORM | Prisma |
| Database | PostgreSQL (Supabase dapat dipakai sebagai provider) |
| API | REST API |
| Validasi | `class-validator`, `class-transformer` |
| Konfigurasi | `@nestjs/config` |
| Dokumentasi API | Swagger/OpenAPI |

### 5.2 Frontend

| Komponen | Teknologi |
|---|---|
| Framework | Next.js |
| UI | React |
| Bahasa | TypeScript |
| Styling | Tailwind CSS |
| API request | Fetch API |
| Data fetching dan polling | TanStack Query |
| Component test | Jest + React Testing Library |
| E2E test | Playwright |
| Lint/format | ESLint, Prettier |
| Deployment Frontend | Vercel (jika disetujui) |

**Status:** seluruh stack di atas adalah rekomendasi dan perlu persetujuan SDC sesuai ketentuan project. Pekerjaan bisa dimulai lebih dulu dengan asumsi ini.

---

## 6. Arsitektur

### 6.1 Backend

```text
HTTP Request
     |
ReviewsController
     |
ReviewsService      (business logic)
     |
ReviewsRepository   (data access)
     |
PrismaService
     |
PostgreSQL
```

| Layer | Tanggung jawab |
|---|---|
| Controller | Menerima request, mengambil `productId`, memanggil service, mengembalikan response. Tidak berisi query atau algoritma agregasi. |
| Service | Menentukan total review, menghitung persentase, menentukan overall fit (termasuk `MIXED` dan data kosong), membentuk response summary. |
| Repository | Query `count` dan `groupBy`. |
| PrismaService | Akses Prisma Client. |
| PostgreSQL | Tabel `Product` dan `Review`. |

Repository Layer adalah rekomendasi, bukan keharusan PRD. Cukup **satu** repository untuk kebutuhan ini; tidak perlu base repository atau abstraksi generik. Jika tim memutuskan tidak memakai repository, query Prisma boleh di Service, selama Controller tetap bersih.

### 6.2 Frontend

```text
Product Detail Page
        |
Review Summary Section
        |
Review Count + Overall Fitting + Fit Distribution
        |
useReviewSummary (hook / query)
        |
review-summary.service (API service)
        |
Backend REST API
```

### 6.3 Alur Gabungan (Polling)

```text
Frontend: useQuery(refetchInterval = 10 detik)
        |
GET /products/:productId/review-summary
        |
Controller -> Service -> Repository -> Prisma -> PostgreSQL
        |
Response agregat terbaru
        |
Query cache diperbarui -> komponen render ulang
```

---

## 7. Struktur Project

### 7.1 Backend

```text
backend/
├── src/
│   ├── products/
│   │   └── products.module.ts
│   ├── reviews/
│   │   ├── reviews.module.ts
│   │   ├── reviews.controller.ts
│   │   ├── reviews.service.ts
│   │   ├── reviews.repository.ts
│   │   ├── fit-summary.ts
│   │   └── dto/
│   │       └── review-summary-response.dto.ts
│   ├── prisma/
│   │   ├── prisma.module.ts
│   │   └── prisma.service.ts
│   ├── app.module.ts
│   └── main.ts
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── test/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

Jika repository sudah memiliki modul Product dan Review, struktur yang ada menjadi acuan dan tidak digandakan.

### 7.2 Frontend

```text
frontend/
├── src/
│   ├── app/
│   │   ├── products/[productId]/
│   │   │   ├── page.tsx
│   │   │   ├── loading.tsx
│   │   │   └── error.tsx
│   │   ├── layout.tsx
│   │   └── globals.css
│   ├── features/reviews/
│   │   ├── components/
│   │   │   ├── ReviewSummarySection.tsx
│   │   │   ├── ReviewCount.tsx
│   │   │   ├── OverallFitting.tsx
│   │   │   ├── FitDistribution.tsx
│   │   │   ├── ReviewSummarySkeleton.tsx
│   │   │   └── ReviewSummaryError.tsx
│   │   ├── hooks/
│   │   │   └── useReviewSummary.ts
│   │   ├── services/
│   │   │   └── review-summary.service.ts
│   │   ├── types/
│   │   │   └── review-summary.types.ts
│   │   └── utils/
│   │       └── fit-label.ts
│   ├── components/ui/
│   ├── lib/
│   │   ├── api-client.ts
│   │   └── query-client.ts
│   └── test/
├── public/
├── .env.example
├── .gitignore
├── package.json
├── README.md
└── tsconfig.json
```

*(Catatan tambahan: `useReviewSummaryEvents.ts` yang ada di struktur FE asli tidak dimasukkan karena SSE tidak dipakai.)*

---

## 8. Data Model

### 8.1 Relasi

```mermaid
erDiagram
    PRODUCT ||--o{ REVIEW : has

    PRODUCT {
        string id PK
    }

    REVIEW {
        string id PK
        string productId FK
        FitFeedback fitFeedback "nullable"
        datetime createdAt
    }
```

- Satu Product punya nol atau banyak Review.
- Setiap Review milik satu Product.
- Satu Review punya maksimal satu nilai fit feedback.
- `FitFeedback` disimpan sebagai **enum** di Review, bukan tabel terpisah.
- Diagram ini adalah model konseptual minimum, bukan pernyataan bahwa database saat ini hanya memiliki field tersebut.

### 8.2 Data Dictionary

**Review**

| Field | Tipe | Nullable | Keterangan |
|---|---|---|---|
| `id` | Mengikuti standar project (String/UUID) | Tidak | Primary key |
| `productId` | Sama dengan tipe `Product.id` | Tidak | Foreign key |
| `fitFeedback` | Enum `FitFeedback` | **Ya** | Persepsi reviewer terhadap fit |
| `createdAt` | DateTime | Tidak | Waktu review dibuat |

Pertahankan field yang sudah ada jika tersedia (`userId`, `rating`, `comment`, status/moderasi). Jangan menambahkan field secara duplikat.

### 8.3 Enum

```prisma
enum FitFeedback {
  RUNS_SMALL
  TRUE_TO_SIZE
  RUNS_LARGE
}
```

| Tampilan UI | Enum | Key di response |
|---|---|---|
| Runs small | `RUNS_SMALL` | `runsSmall` |
| True to size | `TRUE_TO_SIZE` | `trueToSize` |
| Runs large | `RUNS_LARGE` | `runsLarge` |

`MIXED` **bukan** nilai enum database. Itu hasil perhitungan yang hanya muncul di response API.

### 8.4 Contoh Prisma Schema

Contoh minimal; **jangan menimpa** `schema.prisma` project sebelum diperiksa.

```prisma
model Product {
  id      String   @id @default(uuid())
  reviews Review[]
}

model Review {
  id          String       @id @default(uuid())
  productId   String
  fitFeedback FitFeedback?
  createdAt   DateTime     @default(now())

  product     Product      @relation(fields: [productId], references: [id])

  @@index([productId])
}
```

Jika model Product sudah ada, jangan buat yang baru. Tambahkan `reviews Review[]` ke model yang ada dan samakan tipe `productId` dengan tipe `Product.id`.

### 8.5 Catatan Migrasi

- Gunakan Prisma migration; jangan ubah database secara manual.
- Koordinasikan perubahan `Review` dengan Team 2 jika modelnya dipakai bersama.
- Jika sudah ada data Review, periksa dampak nullable sebelum migrasi.
- Jangan mengasumsikan `onDelete: Cascade` sebelum kebijakan data disepakati.
- Index `@@index([productId])` membantu query per produk.

---

## 9. Aturan Bisnis Agregasi

### 9.1 Review Count

```text
reviewCount = jumlah review yang memenuhi aturan tampil untuk productId
```

- Review harus terkait Product ID yang diminta.
- Review tanpa `fitFeedback` **tetap dihitung**.
- Jika ada status draft, hidden, rejected, atau deleted, hanya review yang boleh tampil yang dihitung.
- Kriteria yang sama harus dipakai pada query `count` dan `groupBy`.

### 9.2 Agregasi Fit

Hanya review dengan `fitFeedback` valid yang dihitung. Review dengan `fitFeedback = null` tidak masuk distribusi.

| Kategori | Count |
|---|---:|
| Runs small | 3 |
| True to size | 14 |
| Runs large | 3 |
| **totalResponses** | **20** |

### 9.3 Persentase

```text
percentage = Math.round((categoryCount / totalResponses) * 100)
```

- Contoh: 3/20 → 15, 14/20 → 70, 3/20 → 15.
- Jika `totalResponses = 0`, semua count dan persentase bernilai `0`.
- Karena dibulatkan, total persentase bisa 99 atau 101. Frontend **tidak boleh** mengasumsikan totalnya selalu 100 (AC-FE-12).

### 9.4 Overall Fit

Kategori dengan jumlah tertinggi menjadi `overallFit` jika hanya **satu** kategori yang tertinggi.

### 9.5 Seri dan Data Kosong

| Kondisi | `overallFit` |
|---|---|
| `totalResponses = 0` | `null` |
| Satu kategori tertinggi | Nilai enum kategori itu |
| Dua atau tiga kategori berbagi jumlah tertinggi | `"MIXED"` |

Contoh seri: 5 runs small, 5 true to size, 0 runs large → `"MIXED"`.

### 9.6 Pembedaan Dua Angka

```text
Total review            = 100  → reviewCount     = 100
Review dengan fit data  =  80  → totalResponses  =  80
Review tanpa fit data   =  20
```

Penyebut persentase adalah `totalResponses`, bukan `reviewCount`.

---

## 10. API Contract (Versi FE)

### 10.1 Endpoint

```http
GET /products/:productId/review-summary
```

Satu request mengembalikan review count dan fit summary.

### 10.2 TypeScript Contract

```ts
type OverallFit =
  | "RUNS_SMALL"
  | "TRUE_TO_SIZE"
  | "RUNS_LARGE"
  | "MIXED"
  | null;

interface FitDistributionItem {
  count: number;
  percentage: number;
}

interface ReviewSummaryResponse {
  productId: string;
  reviewCount: number;
  fitSummary: {
    totalResponses: number;
    overallFit: OverallFit;
    distribution: {
      runsSmall: FitDistributionItem;
      trueToSize: FitDistributionItem;
      runsLarge: FitDistributionItem;
    };
  };
}
```

Kontrak ini yang diikuti Backend (DTO) dan Frontend (types). Jangan ada versi lain.

### 10.3 Contoh Response

**Data tersedia**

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

**Belum ada review**

```json
{
  "productId": "product-123",
  "reviewCount": 0,
  "fitSummary": {
    "totalResponses": 0,
    "overallFit": null,
    "distribution": {
      "runsSmall":  { "count": 0, "percentage": 0 },
      "trueToSize": { "count": 0, "percentage": 0 },
      "runsLarge":  { "count": 0, "percentage": 0 }
    }
  }
}
```

**Ada review, belum ada fit feedback**

```json
{
  "productId": "product-123",
  "reviewCount": 10,
  "fitSummary": {
    "totalResponses": 0,
    "overallFit": null,
    "distribution": {
      "runsSmall":  { "count": 0, "percentage": 0 },
      "trueToSize": { "count": 0, "percentage": 0 },
      "runsLarge":  { "count": 0, "percentage": 0 }
    }
  }
}
```

**Seri**

```json
{
  "productId": "product-123",
  "reviewCount": 10,
  "fitSummary": {
    "totalResponses": 10,
    "overallFit": "MIXED",
    "distribution": {
      "runsSmall":  { "count": 5, "percentage": 50 },
      "trueToSize": { "count": 5, "percentage": 50 },
      "runsLarge":  { "count": 0, "percentage": 0 }
    }
  }
}
```

Bentuk response **selalu sama**; distribusi tetap dikirim dengan nilai `0` saat kosong.

### 10.4 Perilaku HTTP

| Status | Kondisi |
|---|---|
| `200 OK` | Produk ditemukan dan summary berhasil dihitung, termasuk saat belum ada review |
| `400 Bad Request` | Format Product ID tidak valid (jika format bisa divalidasi) |
| `404 Not Found` | Product ID tidak ditemukan |
| `500 Internal Server Error` | Kegagalan tak terduga |

Format error response mengikuti standar backend yang disepakati. Frontend memperlakukan semua non-`200` sebagai error state (bukan sebagai jumlah `0`).

---

## 11. Real-time: Polling

### 11.1 Keputusan

Frontend memanggil endpoint summary secara berkala memakai TanStack Query. SSE **tidak dipakai** pada implementasi awal.

```ts
useQuery({
  queryKey: ["review-summary", productId],
  queryFn: () => getReviewSummary(productId),
  refetchInterval: Number(process.env.NEXT_PUBLIC_POLLING_INTERVAL_MS ?? 10_000),
});
```

### 11.2 Tugas Backend

- Endpoint summary selalu menghitung dari data terbaru (tanpa caching yang membuat angka basi).
- Query harus ringan karena dipanggil berkala: satu `count` dan satu `groupBy` dengan index pada `productId`.
- Selalu mengirim agregat terbaru, bukan `+1`.

### 11.3 Alasan Polling

- Memakai endpoint GET yang sama, tanpa event stream.
- Tidak bergantung pada siapa yang membangun fitur pembuatan review (kebutuhan SSE adalah pemicu event saat review dibuat).
- Tidak ada risiko koneksi panjang diputus oleh platform hosting.
- Konsekuensi: ada jeda hingga sebesar interval (sekitar 10 detik). Ini disebut *near-real-time*.

### 11.4 Jalur Upgrade ke SSE (jika nanti diperlukan)

Rancangan dari dokumen FE: endpoint `GET /products/:productId/review-events`, event `review-summary.updated`, payload berupa **summary lengkap** dengan bentuk yang sama seperti 10.2. Komponen UI tidak perlu berubah karena hanya sumber datanya yang berganti.

---

## 12. Tanggung Jawab Repository, Service, dan Controller

### 12.1 Repository

```ts
@Injectable()
export class ReviewsRepository {
  constructor(private readonly prisma: PrismaService) {}

  countEligibleByProduct(productId: string) {
    return this.prisma.review.count({
      where: {
        productId,
        // Tambahkan filter status hanya jika modelnya memang punya status.
      },
    });
  }

  groupFitFeedbackByProduct(productId: string) {
    return this.prisma.review.groupBy({
      by: ["fitFeedback"],
      where: { productId /* filter yang sama dengan count */ },
      _count: { _all: true },
    });
  }
}
```

Group dengan `fitFeedback = null` diabaikan saat menghitung distribusi, tetapi recordnya tetap masuk `reviewCount`.

### 12.2 Fungsi Agregasi (*catatan tambahan: contoh implementasi*)

Fungsi murni tanpa akses database, sehingga mudah diuji.

```ts
type FitKey = "runsSmall" | "trueToSize" | "runsLarge";
type OverallFit = "RUNS_SMALL" | "TRUE_TO_SIZE" | "RUNS_LARGE" | "MIXED" | null;

const ENUM_BY_KEY: Record<FitKey, Exclude<OverallFit, "MIXED" | null>> = {
  runsSmall: "RUNS_SMALL",
  trueToSize: "TRUE_TO_SIZE",
  runsLarge: "RUNS_LARGE",
};

export function buildFitSummary(counts: Record<FitKey, number>) {
  const totalResponses = counts.runsSmall + counts.trueToSize + counts.runsLarge;
  const pct = (n: number) =>
    totalResponses === 0 ? 0 : Math.round((n / totalResponses) * 100);

  const distribution = {
    runsSmall: { count: counts.runsSmall, percentage: pct(counts.runsSmall) },
    trueToSize: { count: counts.trueToSize, percentage: pct(counts.trueToSize) },
    runsLarge: { count: counts.runsLarge, percentage: pct(counts.runsLarge) },
  };

  let overallFit: OverallFit = null;
  if (totalResponses > 0) {
    const max = Math.max(counts.runsSmall, counts.trueToSize, counts.runsLarge);
    const top = (Object.keys(counts) as FitKey[]).filter((k) => counts[k] === max);
    overallFit = top.length === 1 ? ENUM_BY_KEY[top[0]] : "MIXED";
  }

  return { totalResponses, overallFit, distribution };
}
```

### 12.3 Service

- Memeriksa produk ada (jika tidak, `NotFoundException` → `404`).
- Memanggil repository, mengubah hasil `groupBy` menjadi `counts`, lalu memanggil `buildFitSummary`.
- Membentuk objek `ReviewSummaryResponse` sesuai Bagian 10.2.

### 12.4 Controller

- `GET /products/:productId/review-summary`.
- Validasi parameter (misalnya `ParseUUIDPipe` hanya jika ID memang UUID).
- Tidak berisi query Prisma atau algoritma agregasi.

---

## 13. Testing dan Quality Assurance

### 13.1 Backend

- [ ] Review count untuk produk dengan banyak review
- [ ] Review count untuk produk tanpa review → `0`
- [ ] Review tanpa fit feedback tetap dihitung
- [ ] Distribusi ketiga kategori benar
- [ ] Persentase memakai `totalResponses` dan dibulatkan
- [ ] Produk dengan review tetapi tanpa fit feedback → `totalResponses: 0`, `overallFit: null`
- [ ] Data partial (sebagian review punya fit)
- [ ] Satu kategori tertinggi
- [ ] Seri → `"MIXED"`
- [ ] Product ID tidak ditemukan → `404`
- [ ] Format Product ID tidak valid → `400`
- [ ] Response sesuai kontrak (Bagian 10.2)

Dilakukan lewat unit test (terutama `buildFitSummary`), API test, dan Postman.

### 13.2 Frontend

**Component test**
- [ ] Review count tampil sesuai response
- [ ] "Be the first to review" saat count nol
- [ ] Loading skeleton saat request berlangsung
- [ ] Error state dan retry berfungsi
- [ ] Label overall fit sesuai response
- [ ] Tiga kategori distribusi tampil dengan persentase sesuai response
- [ ] CTA customer support tampil saat data kosong dan membuka tujuan yang benar
- [ ] "Mixed fit reviews" tampil saat `MIXED`
- [ ] Tidak menampilkan kesimpulan palsu saat error

**Integration test**
- [ ] Product ID dikirim ke endpoint yang benar
- [ ] Perubahan produk tidak menampilkan data produk sebelumnya
- [ ] Polling memperbarui data sesuai interval
- [ ] Response yang sama berulang tidak menyebabkan double-count
- [ ] Invalid response ditangani sebagai error

**End-to-end (Playwright)**
- [ ] Product Detail Page terbuka; count dan fitting terlihat
- [ ] Review baru mengubah count tanpa manual refresh
- [ ] Produk tanpa review menampilkan empty state
- [ ] Produk tanpa fit data menampilkan CTA
- [ ] Halaman tidak crash saat Backend tidak tersedia
- [ ] Berfungsi pada mobile viewport

**Non-functional**
- [ ] Tidak ada error kritis di console, tidak ada horizontal overflow, teks tidak terpotong
- [ ] Kontras memadai, keyboard focus terlihat, label screen reader bermakna
- [ ] Production build berhasil dan halaman dapat diakses lewat URL deployment

### 13.3 Data Mock untuk Frontend

Siapkan lima kondisi (sama dengan contoh di Bagian 10.3 plus satu error) agar Frontend dapat bekerja sebelum Backend selesai: data tersedia, review kosong, review ada tanpa fit, seri, dan error `500`.

---

## 14. Git, Environment, dan Dokumentasi

### 14.1 Git

- `main` berisi kode stabil; tidak ada perubahan langsung ke `main`.
- Satu task satu branch dari `main`.
- Alur: ambil task → buat branch → commit → push → Pull Request → review → merge setelah disetujui dan tanpa konflik.
- Minimal **satu approval** dari anggota lain; perubahan schema dan API contract ditinjau lebih teliti.

Contoh branch:

```text
feat/fit-feedback-model
feat/review-count
feat/fit-aggregation
feat/review-summary-api
feat/review-summary-ui
fix/fit-summary-empty-state
test/fit-aggregation
docs/readme
```

Conventional Commits:

```text
feat: add fit feedback enum
feat: implement fit distribution aggregation
fix: handle tied fit categories
test: cover empty fit feedback cases
docs: document review summary API
```

### 14.2 Environment dan Keamanan

**Backend** — `.env.example`:

```env
DATABASE_URL="your_database_connection_string"
PORT=3000
```

**Frontend** — `.env.example`:

```env
NEXT_PUBLIC_API_BASE_URL="http://localhost:3000"
NEXT_PUBLIC_CUSTOMER_SUPPORT_URL="https://example.com/support"
NEXT_PUBLIC_REALTIME_MODE="polling"
NEXT_PUBLIC_POLLING_INTERVAL_MS="10000"
```

Aturan:
- `.env` dan `.env.local` tidak boleh di-commit dan harus masuk `.gitignore`.
- Credential database hanya dikelola Backend atau platform deployment; jangan dikirim melalui repository.
- Frontend tidak menyimpan connection string atau private API key. Variabel `NEXT_PUBLIC_` terlihat oleh browser, jadi hanya konfigurasi publik yang memakainya.
- Jika memakai Supabase, akses dashboard dan credential dibagikan dengan cara yang aman, bukan lewat repository.

### 14.3 Dokumentasi

README tiap repository minimal memuat: penjelasan project, scope Team 1, tech stack, prasyarat, instalasi dependency, environment variable, cara menjalankan (dan lint/test/build untuk FE), struktur folder, endpoint dan API contract, mekanisme real-time, workflow Git dan PR, URL deployment, serta known limitations. Backend dapat memakai Swagger untuk dokumentasi API.

---

## 15. Task dan Gantt

| Task | Deskripsi | PIC |
|---|---|---|
| T1-01 | Analyze PRD and finalize acceptance criteria | Kevin + Anton |
| T1-02 | Define tech stack and architecture | Kevin + Anton |
| T1-03 | Set up repository and development environment | Kevin + Indira |
| T1-05 | Design review and fit-feedback data model | Rio + Fajri |
| T1-06 | Review count aggregation | Kevin + Rio |
| T1-07 | Fitting aggregation algorithm | Fajri + Fakhridho |
| T1-08 | Build review summary API | Zaid + Kevin |
| T1-12 | Implement real-time review updates | Zaid + Anton |
| T1-13 | Unit tests for aggregation | Rio + Fakhridho |
| T1-16 | Deploy frontend and backend | Zaid + Anton |
| T1-17 | Project documentation | Hennie + Rio |
| T1-19 | Final bug fixing and production validation | Semua anggota |

PIC dan jadwal mengikuti Gantt. Jika pembagian kerja berubah, dokumen ini diperbarui.

**Pengaruh keputusan polling:** T1-12 menjadi lebih ringan karena hanya berupa konfigurasi `refetchInterval` di Frontend, tanpa event publishing di Backend.

---

## 16. Definition of Done

### 16.1 Sprint 0 — Backend

- [ ] Repository backend tersedia dan dapat diakses anggota terkait
- [ ] Tech stack dan arsitektur disepakati
- [ ] Project berjalan lokal; dependency utama terpasang
- [ ] Environment variable dan koneksi database dikonfigurasi
- [ ] Struktur folder dan module disepakati
- [ ] Git workflow, branch strategy, PR, dan aturan code review ditentukan
- [ ] README berisi panduan menjalankan project
- [ ] Acceptance Criteria jelas; backlog Sprint 1 siap
- [ ] API contract dibahas bersama Frontend (Bagian 10 menjadi acuan)

### 16.2 Sprint 0 — Frontend

- [ ] Repository Frontend tersedia dan seluruh anggota punya akses
- [ ] Keputusan polyrepo dan stack disetujui
- [ ] Project berjalan lokal; dependency utama terpasang
- [ ] Environment variable dan Backend base URL dapat dikonfigurasi
- [ ] Struktur folder dan mobile breakpoint disepakati
- [ ] API contract disepakati; mekanisme polling ditetapkan
- [ ] URL customer support ditentukan
- [ ] Acceptance Criteria Frontend disetujui
- [ ] ESLint, test, dan build dapat dijalankan
- [ ] README berisi panduan menjalankan Frontend
- [ ] Backlog Sprint 1 tersedia; Story Points diberikan

### 16.3 T1-05 — Data Model

- [ ] Scope Team 1 dan batasan terhadap Team 2 terdokumentasi
- [ ] ERD Product–Review disepakati dan field diperiksa terhadap schema existing
- [ ] Tiga nilai `FitFeedback` didefinisikan
- [ ] Optionality fit feedback diputuskan atau dicatat menunggu persetujuan
- [ ] Aturan review count, distribusi, persentase, empty state, partial data, dan seri terdokumentasi
- [ ] API contract disiapkan dan ditinjau pihak terkait

### 16.4 Sprint 1 — Implementasi

- [ ] Review count dihitung berdasarkan Product ID
- [ ] Fit feedback dikelompokkan ke tiga kategori; persentase memakai penyebut yang benar
- [ ] Overall fit, data kosong, dan `MIXED` ditangani sesuai Bagian 9
- [ ] API summary sesuai kontrak
- [ ] Frontend menampilkan semua state (sukses, kosong, seri, loading, error)
- [ ] Count dan fitting diperbarui otomatis lewat polling
- [ ] Unit test, API test, component test, dan E2E utama dijalankan
- [ ] Perubahan melalui Pull Request dan code review

---

## 17. Hal yang Masih Terbuka

Tidak satu pun memblokir pekerjaan; setiap poin punya default.

| # | Topik | Default sementara | Perlu dikonfirmasi ke |
|---|---|---|---|
| 1 | Persetujuan SDC untuk stack | Mulai dengan stack di Bagian 5 | SDC |
| 2 | Siapa yang membangun fitur pembuatan review | Gunakan data seed untuk demo | Lead |
| 3 | Model `Review` dipakai bersama Team 2 | Periksa repository; jangan buat tabel kedua | Team 2 |
| 4 | Fit feedback wajib atau opsional | Opsional (nullable) | Product / PM |
| 5 | Status review yang dihitung | Review yang tampil ke pengguna | Pemilik model Review |
| 6 | URL atau channel customer support | Placeholder di env var | Lead / support |
| 7 | Platform deployment Backend | Belum ada | Tim / lead |
| 8 | Provider database | Supabase | Tim backend |
| 9 | Kebijakan tie (`MIXED` dan teks "Mixed fit reviews") | Dipakai sesuai FE | Product / PM, SDC |
| 10 | Desain final dan breakpoint mobile | Mobile-first, breakpoint default Tailwind | UI/UX |

---

## 18. Riwayat Penggabungan

| Sumber | Dipakai untuk |
|---|---|
| `BackendFile.md` | Workflow Git, environment, struktur backend, dan daftar keputusan awal. Endpoint rating dan pagination **dihapus** karena di luar scope Team 1. |
| `WeRent_T1-05_Data_Model.md` | Data model, aturan agregasi, rekomendasi Repository Layer, catatan koordinasi dengan Team 2 |
| `Final.md` | Kerangka utama sisi Backend (isinya sama dengan Bagian I di dokumen gabungan Combined) |
| Bagian II dokumen Combined (Frontend) | Acceptance criteria FE, stack FE, struktur FE, contract, polling, testing |
| Bagian III dokumen Combined | Daftar konflik, yang di sini diselesaikan dengan aturan FE menang |

**Perubahan terhadap dokumen Backend akibat aturan FE-first:**
1. `totalReviews` → `reviewCount`
2. `responseCount` → `totalResponses`
3. `status` (`AVAILABLE`/`NO_DATA`/`TIED`) dihapus; tie menjadi `overallFit: "MIXED"`
4. Persentase satu desimal → bilangan bulat
5. SSE → polling
