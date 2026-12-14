> **Catatan konsistensi (ditambahkan 14 Desember 2026)**
>
> Dokumen ini adalah analisis requirement Frontend pada Sprint 0. Di beberapa bagian (AC-FE-13 dan "Catatan Penyelarasan dengan Backend") dokumen ini memakai nama `totalFitResponses` dan `fitDistribution`, sedangkan kontraknya sendiri memakai `totalResponses` dan `distribution`. Nama yang disepakati ada di [Team 1 Merged Implementation Specification](../04-technical-design/Team1-Merged-Implementation-Specification.md) §3 dan §10. Isi di bawah tidak diubah.

---

# WeRent Frontend - Analisis PRD dan Finalisasi Acceptance Criteria

## Tim Frontend

1. Anton
2. Indira
3. Hennie
4. Frans

## Catatan Scope

Berdasarkan PRD WeRent, user story utama Team 1 adalah:

1. **Product Detail Page - Number of Review**
2. **Product Detail Page - Overall Fitting**

Overall Rating dan pagination juga terdapat dalam PRD, tetapi bukan scope utama Team 1. Keduanya dapat dicatat sebagai dependensi atau pengembangan lanjutan.

---

# Pemilihan Monorepo atau Polyrepo

## Alasan Memilih Polyrepo

Untuk project ini, tim Frontend merekomendasikan polyrepo karena aplikasi Frontend dan Backend memiliki dependency, development workflow, testing, dan deployment yang berbeda.

Keuntungan pendekatan ini:

- Dependency Frontend tidak bercampur dengan dependency Backend.
- Branch dan Pull Request lebih mudah dikelola.
- Frontend dan Backend dapat melakukan deployment secara independen.
- Perubahan Frontend tidak langsung memengaruhi pipeline Backend.
- Hak akses dan tanggung jawab repository lebih jelas.
- Workflow sesuai dengan praktik Git yang telah dipelajari selama Faculty.

Konsekuensinya, Frontend dan Backend harus menyepakati API contract, environment URL, error response, dan mekanisme real-time sebelum integrasi dimulai.

---

# Analyze PRD and Finalize Acceptance Criteria (T1-01)

Hal-hal yang akan dikerjakan tim Frontend:

- Memahami tujuan dan masalah pengguna berdasarkan PRD.
- Memastikan kebutuhan tampilan Number of Review.
- Memastikan kebutuhan tampilan Overall Fitting.
- Memahami data yang dibutuhkan dari Backend.
- Mengidentifikasi state loading, success, empty, dan error.
- Memastikan tampilan sesuai untuk mobile web.
- Menentukan perilaku real-time untuk jumlah review.
- Mengidentifikasi dependensi dengan fitur pembuatan review.
- Mengidentifikasi dependensi dengan customer support.
- Memastikan acceptance criteria dapat diuji dari sisi pengguna.
- Menyamakan kontrak data dengan tim Backend.

## Temuan dari PRD

PRD menjelaskan bahwa pengguna mengalami kesulitan menilai kualitas, kondisi, dan kecocokan pakaian sebelum menyewa. Review page dirancang untuk meningkatkan transparansi dan membantu pengguna mengambil keputusan.

### Number of Review

Jumlah review membantu pengguna menilai:

- Popularitas produk.
- Banyaknya pengalaman pengguna sebelumnya.
- Tingkat reliabilitas informasi produk.
- Apakah produk cukup banyak digunakan untuk dibandingkan.

### Overall Fitting

Informasi fitting membantu pengguna menilai:

- Apakah produk cenderung lebih kecil.
- Apakah ukuran produk sesuai ukuran normal.
- Apakah produk cenderung lebih besar.
- Distribusi pengalaman fitting dari reviewer.

## Acceptance Criteria Frontend - Number of Review

### AC-FE-01 - Review count ditampilkan

**Given** pengguna membuka Product Detail Page  
**When** data review berhasil diterima dari Backend  
**Then** Frontend menampilkan jumlah total review secara jelas pada review section.

Contoh:

```text
24 Reviews
```

### AC-FE-02 - Posisi review count

Jumlah review harus tampil pada bagian review di Product Detail Page dan terlihat tanpa pengguna membuka halaman review lengkap.

### AC-FE-03 - Empty state

**Given** produk belum memiliki review  
**When** Backend mengembalikan `reviewCount = 0`  
**Then** Frontend menampilkan:

```text
Be the first to review
```

Frontend tidak menampilkan `0 Reviews` sebagai pesan utama apabila copy final mengikuti PRD.

### AC-FE-04 - Real-time update

**Given** pengguna sedang membuka Product Detail Page  
**When** review baru untuk produk tersebut berhasil dipublikasikan  
**Then** jumlah review diperbarui tanpa manual refresh.

### AC-FE-05 - Tidak terjadi double-count

**Given** event atau polling untuk review yang sama diterima lebih dari satu kali  
**When** Frontend memperbarui state  
**Then** review count tidak bertambah lebih dari satu kali untuk review yang sama.

Implementasi bergantung pada event ID, review ID, atau nilai agregat terbaru dari Backend.

### AC-FE-06 - Loading state

Saat response belum diterima, Frontend menampilkan loading indicator atau skeleton pada area review summary.

### AC-FE-07 - Error state

Jika request gagal, Frontend menampilkan error state dan opsi retry. Kegagalan request tidak boleh diubah menjadi `0 review` karena dapat memberikan informasi yang salah.

### AC-FE-08 - Responsive layout

Review count harus dapat dibaca dan tidak terpotong pada ukuran mobile web yang disepakati.

### AC-FE-09 - Accessibility

Jumlah review harus dapat dipahami oleh screen reader dan tidak disampaikan hanya melalui warna atau ikon.

## Acceptance Criteria Frontend - Overall Fitting

### AC-FE-10 - Overall fit ditampilkan

**Given** produk memiliki fitting feedback  
**When** Frontend menerima fitting summary  
**Then** Frontend menampilkan overall fit assessment di bagian atas review section.

Nilai yang dapat ditampilkan:

```text
Runs small
True to size
Runs large
```

### AC-FE-11 - Visual fit distribution

Frontend menampilkan visual distribution untuk:

- Runs small
- True to size
- Runs large

Visual dapat berupa bar distribution, progress bar, atau bentuk lain yang disetujui tim UI/UX.

### AC-FE-12 - Nilai distribusi konsisten

Persentase atau jumlah pada visual harus sesuai dengan response Backend. Frontend tidak menghitung ulang dari seluruh review apabila Backend sudah menyediakan agregasi fitting.

### AC-FE-13 - Empty fitting state

**Given** produk belum memiliki fitting feedback  
**When** Backend mengembalikan `totalFitResponses = 0` atau `overallFit = null`  
**Then** Frontend tidak menampilkan kesimpulan fitting dan menampilkan CTA customer support.

Contoh:

```text
Need help with fitting?
Discuss with Customer Support
```

### AC-FE-14 - Customer support CTA

Saat CTA dipilih, Frontend membuka channel, halaman, atau URL customer support yang telah disepakati.

### AC-FE-15 - Tie condition

Jika dua atau lebih kategori memperoleh jumlah tertinggi yang sama, Frontend menampilkan:

```text
Mixed fit reviews
```

Aturan ini merupakan klarifikasi teknis tim dan tidak tertulis secara eksplisit dalam PRD. Aturan harus disetujui Frontend, Backend, dan SDC.

### AC-FE-16 - Loading fitting state

Saat fitting summary dimuat, Frontend menampilkan skeleton tanpa menampilkan data produk sebelumnya.

### AC-FE-17 - Error fitting state

Jika request gagal, Frontend menampilkan error state atau fallback netral. Frontend tidak boleh menyimpulkan `True to size` saat data gagal dimuat.

### AC-FE-18 - Responsive dan accessible

Visual distribution harus:

- Terbaca pada mobile web.
- Memiliki label teks untuk setiap kategori.
- Tidak bergantung pada warna saja.
- Memiliki contrast yang memadai.
- Dapat dipahami oleh screen reader.

## Batas Scope Team 1

### In Scope

- Menampilkan review count.
- Menampilkan empty state review count.
- Memperbarui review count secara real-time.
- Menampilkan overall fitting.
- Menampilkan visual fit distribution.
- Menampilkan CTA customer support saat data fitting kosong.
- Loading dan error state.
- Responsive mobile web.
- Integrasi review summary API.

### Dependensi atau Shared Scope

- Endpoint review summary.
- Database review.
- Fitur pembuatan review.
- Data individual fit feedback.
- Customer support URL.
- Mekanisme SSE atau polling.

### Out of Scope Utama Team 1

Kecuali dimasukkan ke backlog tambahan:

- Overall rating bintang.
- Form pembuatan review.
- Pagination halaman review.
- Review photo atau video.
- Helpful review.
- Filter rating.
- Sorting newest review.
- Read More.
- Pengukuran waist, hips, dan bust pada review card.

---

# Define Technology Stack and Architecture (T1-02)

## Usulan Tech Stack Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- Fetch API atau Axios
- TanStack Query jika disetujui
- Jest dan React Testing Library
- Playwright atau Cypress
- ESLint
- Prettier
- Vercel untuk deployment jika disetujui

Next.js tidak wajib, tetapi cocok jika tim membutuhkan routing terstruktur, deployment sederhana, struktur React yang terarah, dan dukungan environment variable.

Jika scope hanya mobile web sederhana dan tim belum menguasai Next.js, React dengan Vite dapat dipertimbangkan. Keputusan akhir harus mendapat persetujuan SDC.

## Real-time dari Sisi Frontend

### Pilihan 1 - Server-Sent Events

Frontend membuka koneksi menggunakan `EventSource`. Backend mengirim perubahan review summary saat review baru dipublikasikan.

Kelebihan:

- Update diterima lebih cepat.
- Tidak perlu request berulang jika tidak ada perubahan.
- Cocok untuk komunikasi satu arah dari server ke browser.

Kekurangan:

- Membutuhkan endpoint dan konfigurasi SSE.
- Reconnect perlu diuji.
- Deployment harus mendukung koneksi yang cukup lama.
- Implementasinya lebih kompleks dibanding polling.

```ts
const eventSource = new EventSource(
  `${API_URL}/products/${productId}/review-events`,
);

eventSource.addEventListener("review-summary.updated", (event) => {
  const summary = JSON.parse(event.data);
  updateReviewSummary(summary);
});
```

### Pilihan 2 - Polling

Frontend melakukan request berkala ke review summary endpoint.

Kelebihan:

- Menggunakan endpoint REST biasa.
- Implementasi lebih sederhana.
- Lebih mudah diuji.

Kekurangan:

- Terdapat jeda sampai data terbaru muncul.
- Backend menerima request walaupun data tidak berubah.
- Interval terlalu cepat dapat menambah beban server.

```ts
useQuery({
  queryKey: ["review-summary", productId],
  queryFn: () => getReviewSummary(productId),
  refetchInterval: 10_000,
});
```

### Rekomendasi Awal

Polling setiap 10 sampai 30 detik lebih realistis untuk versi awal. Jika requirement real-time ditafsirkan sebagai perubahan instan, gunakan SSE setelah memastikan deployment mendukungnya.

## Frontend Architecture

```text
Product Detail Page
        ↓
Review Summary Section
        ↓
Review Count Component + Overall Fitting Component
        ↓
Custom Hook / Query Layer
        ↓
Frontend API Service
        ↓
Backend REST API
```

Alur real-time:

```text
Backend SSE Event atau Polling Response
        ↓
Query / State Update
        ↓
Review Count dan Fitting Component re-render
```

Backend bertanggung jawab menghitung agregasi. Frontend bertanggung jawab menampilkan hasil secara konsisten.

---

# Set Up Repository and Development Environment (T1-03)

## Kriteria Selesai

- [ ] Repository Frontend tersedia.
- [ ] Seluruh anggota Frontend memiliki akses.
- [ ] Project dapat dijalankan secara lokal.
- [ ] Dependency telah terpasang.
- [ ] Environment variable telah disiapkan.
- [ ] Backend base URL telah dikonfigurasi.
- [ ] Struktur folder telah disepakati.
- [ ] Mobile web breakpoint telah disepakati.
- [ ] Git workflow telah disepakati.
- [ ] Semua perubahan wajib melalui Pull Request.
- [ ] ESLint dan formatter dapat dijalankan.
- [ ] Build production berhasil.
- [ ] Test dasar dapat dijalankan.

Dependency awal jika menggunakan Next.js:

```text
next
react
react-dom
typescript
tailwindcss
eslint
prettier
```

Dependency tambahan jika diperlukan:

```text
@tanstack/react-query
axios
clsx
jest
@testing-library/react
@testing-library/jest-dom
playwright
```

---

# Tambahan: Git Workflow dan Collaboration

## 1. Branch Strategy

- `main` digunakan sebagai branch stabil.
- Setiap task dikerjakan di branch terpisah.
- Developer tidak melakukan perubahan langsung ke `main`.
- Branch dibuat dari `main` terbaru.

Contoh:

```text
feature/review-count
feature/overall-fitting
feature/fit-distribution
feature/review-empty-state
feature/review-realtime
test/review-summary
fix/review-loading-state
```

## 2. Pull Request

1. Developer mengambil task dari backlog.
2. Developer memperbarui local `main`.
3. Developer membuat feature branch.
4. Developer mengerjakan satu task yang fokus.
5. Developer melakukan micro-commits.
6. Developer melakukan push.
7. Developer membuat Pull Request ke `main`.
8. Anggota Frontend lain melakukan code review.
9. Developer memperbaiki review comments.
10. PR di-merge setelah approval dan checks lulus.

## 3. Commit Convention

```text
feat(review): add review count component
feat(fitting): add overall fit summary
feat(fitting): add fit distribution bars
feat(review): add polling for review summary
fix(review): prevent duplicated count update
test(fitting): cover empty fit state
docs(readme): add frontend setup guide
refactor(review): extract summary API service
```

---

# Tambahan: Environment Configuration dan Keamanan

File yang digunakan:

- `.env.local` untuk konfigurasi lokal.
- `.env.example` untuk contoh variable.
- `.gitignore` untuk mencegah credential masuk repository.

Contoh `.env.example`:

```env
NEXT_PUBLIC_API_BASE_URL="http://localhost:3000"
NEXT_PUBLIC_CUSTOMER_SUPPORT_URL="https://example.com/support"
NEXT_PUBLIC_REALTIME_MODE="polling"
NEXT_PUBLIC_POLLING_INTERVAL_MS="10000"
```

Ketentuan keamanan:

- `.env.local` tidak boleh di-commit.
- Frontend tidak boleh menyimpan database connection string.
- Frontend tidak boleh menyimpan private API key.
- Variable `NEXT_PUBLIC_` dapat dilihat browser.
- Hanya konfigurasi publik yang boleh menggunakan `NEXT_PUBLIC_`.
- Credential administratif Supabase tidak boleh disimpan di Frontend.
- Secret dikelola Backend atau deployment platform.

---

# Tambahan: Frontend Project Structure

```text
frontend/
├── src/
│   ├── app/
│   │   ├── products/
│   │   │   └── [productId]/
│   │   │       ├── page.tsx
│   │   │       ├── loading.tsx
│   │   │       └── error.tsx
│   │   ├── layout.tsx
│   │   └── globals.css
│   ├── features/
│   │   └── reviews/
│   │       ├── components/
│   │       │   ├── ReviewSummarySection.tsx
│   │       │   ├── ReviewCount.tsx
│   │       │   ├── OverallFitting.tsx
│   │       │   ├── FitDistribution.tsx
│   │       │   ├── ReviewSummarySkeleton.tsx
│   │       │   └── ReviewSummaryError.tsx
│   │       ├── hooks/
│   │       │   ├── useReviewSummary.ts
│   │       │   └── useReviewSummaryEvents.ts
│   │       ├── services/
│   │       │   └── review-summary.service.ts
│   │       ├── types/
│   │       │   └── review-summary.types.ts
│   │       └── utils/
│   │           └── fit-label.ts
│   ├── components/
│   │   └── ui/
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

---

# Tambahan: API Contract dan Koordinasi dengan Backend

Endpoint overall rating pada laporan Backend belum mencukupi kebutuhan dua user story Team 1. Frontend juga memerlukan review count dan fit summary.

## Usulan Endpoint

```http
GET /products/:productId/review-summary
```

Contoh response:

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

Response tanpa review:

```json
{
  "productId": "product-123",
  "reviewCount": 0,
  "fitSummary": {
    "totalResponses": 0,
    "overallFit": null,
    "distribution": {
      "runsSmall": { "count": 0, "percentage": 0 },
      "trueToSize": { "count": 0, "percentage": 0 },
      "runsLarge": { "count": 0, "percentage": 0 }
    }
  }
}
```

## TypeScript Contract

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

## Hal yang Harus Disepakati

- Nama field dan nilai enum.
- Aturan pembulatan persentase.
- HTTP status dan error response.
- Response berupa agregat terbaru atau event increment.
- Interval polling atau format SSE.
- URL customer support.
- Status review yang masuk dalam count.

Rekomendasi: Backend mengirim nilai agregat terbaru, bukan sekadar `count + 1`, untuk mengurangi risiko double-count pada Frontend.

---

# Tambahan: Testing dan Quality Assurance

## Component Testing

- [ ] Review count tampil sesuai response.
- [ ] `Be the first to review` tampil saat count nol.
- [ ] Loading skeleton tampil saat request berlangsung.
- [ ] Error state dan retry berfungsi.
- [ ] Overall fit label sesuai response.
- [ ] Tiga kategori fit distribution tampil.
- [ ] Persentase sesuai response.
- [ ] CTA customer support tampil saat data kosong.
- [ ] CTA membuka tujuan yang benar.
- [ ] `Mixed fit reviews` tampil jika aturan disetujui.
- [ ] Komponen tidak menampilkan kesimpulan palsu saat error.

## Integration Testing

- [ ] Product ID dikirim ke endpoint yang benar.
- [ ] Data API tampil pada komponen.
- [ ] Perubahan produk tidak menampilkan data produk sebelumnya.
- [ ] Polling memperbarui data sesuai interval.
- [ ] SSE hanya memperbarui produk yang sesuai.
- [ ] Event berulang tidak menyebabkan double-count.
- [ ] Koneksi SSE ditutup saat komponen unmount.
- [ ] Invalid response ditangani sebagai error.

## End-to-End Testing

- [ ] Pengguna dapat membuka Product Detail Page.
- [ ] Review count terlihat.
- [ ] Overall fitting terlihat.
- [ ] Review baru mengubah count tanpa manual refresh.
- [ ] Produk tanpa review menampilkan empty state.
- [ ] Produk tanpa fit data menampilkan CTA.
- [ ] Halaman tidak crash ketika Backend tidak tersedia.
- [ ] Tampilan berfungsi pada mobile viewport.

## Non-functional Testing

- [ ] Tidak ada error kritis pada browser console.
- [ ] Tidak ada horizontal overflow.
- [ ] Text tidak terpotong.
- [ ] Contrast memenuhi standar.
- [ ] Keyboard focus terlihat.
- [ ] Screen reader memperoleh label bermakna.
- [ ] Production build berhasil.
- [ ] Halaman dapat diakses melalui deployment URL.

---

# Tambahan: Dokumentasi Frontend

Repository Frontend minimal mendokumentasikan:

- [ ] Penjelasan project WeRent.
- [ ] Scope user story Team 1.
- [ ] Tech stack.
- [ ] Prasyarat instalasi.
- [ ] Cara memasang dependency.
- [ ] Environment variable.
- [ ] Cara menjalankan aplikasi.
- [ ] Cara menjalankan lint, test, dan build.
- [ ] Struktur folder.
- [ ] API contract.
- [ ] Mekanisme real-time.
- [ ] Git workflow dan Pull Request.
- [ ] Deployment URL dan Backend API URL.
- [ ] Anggota dan pembagian kontribusi.
- [ ] Known limitations.

---

# Tambahan: Hal yang Perlu Diputuskan Bersama Tim Frontend

| Topik | Hal yang Perlu Diputuskan |
|---|---|
| Repository | Siapa yang membuat dan mengelola repository Frontend? |
| Framework | Next.js atau React dengan Vite? |
| Styling | Tailwind CSS, CSS Modules, atau lainnya? |
| Design | Apakah desain final dan mobile breakpoint sudah tersedia? |
| State management | Apakah TanStack Query diperlukan? |
| API client | Fetch API atau Axios? |
| Real-time | SSE atau polling? |
| Polling interval | 10, 15, atau 30 detik? |
| API contract | Apakah review summary sudah disetujui Backend? |
| Empty state | Copy final bahasa Inggris atau Indonesia? |
| Tie condition | Apakah memakai `Mixed fit reviews`? |
| Customer support | URL atau channel apa yang digunakan? |
| Testing | Playwright atau Cypress? |
| Deployment | Vercel atau platform lain? |
| Git workflow | Apakah semua perubahan wajib melalui PR? |
| Code review | Berapa minimal approval sebelum merge? |
| Definition of Done | Bukti apa yang dilampirkan pada setiap ticket? |

---

# Definition of Done - Frontend Sprint 0

Sprint 0 Frontend selesai apabila:

- [ ] Repository Frontend tersedia.
- [ ] Anton, Indira, Hennie, dan Frans memiliki akses.
- [ ] Keputusan polyrepo disetujui.
- [ ] Framework dan tech stack mendapat persetujuan SDC.
- [ ] Project dapat dijalankan secara lokal.
- [ ] Dependency utama terpasang.
- [ ] Environment variable disiapkan.
- [ ] Backend base URL dapat dikonfigurasi.
- [ ] Struktur folder disepakati.
- [ ] Mobile web breakpoint disepakati.
- [ ] API contract review summary disepakati.
- [ ] Mekanisme SSE atau polling dipilih.
- [ ] URL customer support ditentukan.
- [ ] Acceptance Criteria Frontend disetujui.
- [ ] Git workflow dan branch strategy ditentukan.
- [ ] Pull Request dan code review diwajibkan.
- [ ] ESLint, test, dan build dapat dijalankan.
- [ ] README berisi panduan menjalankan Frontend.
- [ ] Task cards memenuhi enam informasi wajib.
- [ ] Backlog Sprint 1 tersedia.
- [ ] Story Points diberikan dan beban kerja diperiksa.

---

# Catatan Penyelarasan dengan Backend

Laporan Backend saat ini lebih banyak membahas Overall Rating dan pagination. Keduanya terdapat dalam PRD, tetapi tidak sama dengan dua user story utama Team 1.

Sebelum Sprint 1, Frontend dan Backend perlu menyepakati bahwa endpoint utama Team 1 menyediakan:

- `reviewCount`
- `totalFitResponses`
- `overallFit`
- `fitDistribution`

Tanpa data tersebut, Frontend tidak dapat merealisasikan Overall Fitting sesuai PRD.

---

# Referensi

- WeRent Product Requirement Document: `WeRent.pdf`
- Laporan analisis Backend Team 1 yang diberikan oleh anggota tim.
