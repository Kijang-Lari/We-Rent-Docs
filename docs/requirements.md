# Requirement Team 1

Terakhir diperbarui: 15 Desember 2026

Dokumen ini mengumpulkan semua requirement Team 1 di satu tempat: user story dari implementation brief, scope, dan acceptance criteria yang disusun tim. Status implementasi tidak ditulis di sini; lihat tabel status di [README](../README.md). Perbedaan antara rencana dan implementasi dicatat di [decisions.md](decisions.md#4-deviasi-implementasi).

## 1. Sumber

| Sumber | Jenis | Isi yang dipakai |
|---|---|---|
| [WeRent-PRD.pdf](reference/WeRent-PRD.pdf) | Dokumen RevoU | PRD WeRent (26 halaman): masalah pengguna dan rancangan review page |
| [PRD-Implementation.docx](reference/PRD-Implementation.docx) | Dokumen RevoU | Implementation brief: user story per tim, deliverable, dan kriteria penilaian |
| [Team1-Project-Presentation.pdf](reference/Team1-Project-Presentation.pdf) | Dokumen Team 1 | Scope, pembagian tugas FE/BE, kontrak API, dan keputusan yang dipresentasikan |
| [Team1 Merged Implementation Specification](archive/Team1-Merged-Implementation-Specification.md) | Dokumen kerja Team 1 (historis) | Acceptance criteria NR, OF, dan AC-FE (§4) |
| [Frontend PRD dan Acceptance Criteria](archive/Frontend-PRD-Acceptance-Criteria.md) | Dokumen kerja Team 1 (historis) | Versi lengkap AC-FE dalam format Given/When/Then |

## 2. User story Team 1

Implementation brief membagi user story Product Detail Page ke dua tim. Team 1 mengerjakan dua user story berikut (teks asli brief):

### 2.1 Product Detail Page — Number of Review

> As a user comparing clothing options, I want to see the total number of reviews, so that I can gauge the product's popularity and reliability.

- The review count should be displayed prominently in the product detail page's review section.
- The count should update in real-time when new reviews are added.
- If there are 0 reviews, display "Be the first to review".

Technical considerations: implement a counter that aggregates reviews from database; add real-time update listener for review count changes.

### 2.2 Product Detail Page — Overall Fitting

> As a user with specific body type concerns, I want to see aggregated fitting information, so that I can anticipate how the product might fit me.

- Display overall fit assessment at the top of review section (e.g., "Runs small", "True to size", "Runs large").
- Calculate based on reviewer feedback on fit.
- Include a visual representation of fit distribution.
- When no fit data is available, display a CTA to discuss with customer support.

Technical considerations: create algorithm to determine overall fit based on individual reviews; implement visualization component for fit distribution; integrate with customer support system for CTA.

### 2.3 User story tim lain

Overall Rating dan Review Section (termasuk "View more", pagination, dan infinite scroll) adalah user story **Team 2** di brief yang sama. Keduanya bukan scope Team 1.

## 3. Scope

### 3.1 Dalam scope

**Backend**

- Menghitung jumlah review per produk.
- Mengelompokkan fit feedback ke tiga kategori dan menghitung count serta persentase.
- Menentukan overall fit, termasuk kondisi kosong dan seri.
- Menyediakan satu endpoint review summary.

**Frontend**

- Menampilkan review count dan empty state "Be the first to review".
- Memperbarui review count tanpa refresh manual.
- Menampilkan overall fitting dan visual distribusi.
- Menampilkan CTA customer support saat data fitting kosong.
- Loading, error, dan tampilan responsif untuk web mobile.
- Integrasi dengan review summary API.

Sumber: Merged Specification §1.2, presentasi Team 1 halaman 2–3.

### 3.2 Di luar scope

Presentasi Team 1 (halaman 2) mencantumkan: star rating, pagination, filter dan sorting, helpful button, media review, dan read more. Dokumen kerja Frontend juga mencantumkan: form pembuatan review, filter rating, sorting review terbaru, serta pengukuran waist, hips, dan bust pada kartu review.

Pembuatan review tidak termasuk scope Team 1. Brief hanya memberi Team 1 dua user story di atas, dan presentasi Team 1 menyebut polling dipilih karena tidak bergantung pada fitur pembuatan review.

### 3.3 Arah web mobile

Brief menyarankan versi web mobile untuk mensimulasikan pengalaman aplikasi mobile pada PRD. Team 1 mengikuti arahan ini (AC-FE-08, AC-FE-18).

## 4. Acceptance criteria Backend

Disalin tanpa perubahan dari Merged Specification §4.1.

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

Catatan:

- NR-02 berangkat dari asumsi "hanya review yang tampil ke pengguna" (log keputusan #13). Skema Team 1 tidak memiliki status moderasi atau penghapusan, jadi semua baris `Review` dihitung. Lihat [architecture.md](architecture.md#7-database-team-1).
- OF-03 meminta persentase bulat. Implementasi mengirim dua desimal. Lihat [deviasi D-V2](decisions.md#4-deviasi-implementasi).

## 5. Acceptance criteria Frontend

Disalin tanpa perubahan dari Merged Specification §4.2. Versi Given/When/Then yang lebih lengkap ada di [Frontend PRD dan Acceptance Criteria](archive/Frontend-PRD-Acceptance-Criteria.md).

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

Catatan:

- AC-FE-14: channel yang diimplementasikan adalah formulir Formspree, bukan URL. Lihat [architecture.md](architecture.md#8-cta-customer-support).
- AC-FE-15: dokumen kerja Frontend mencatat bahwa aturan seri adalah klarifikasi teknis tim yang tidak tertulis eksplisit di PRD.

## 6. User story dokumentasi (US-01 sampai US-06)

ID berikut dibuat dalam dokumentasi Frontend untuk memetakan fitur. **Bukan ID resmi PRD atau Jira.** Isinya dipertahankan dari dokumen deliverables Frontend.

| ID | User story | Acceptance criteria | Kaitan dengan scope |
|---|---|---|---|
| US-01 | Sebagai calon penyewa, saya ingin melihat detail dan biaya produk agar dapat menilai pilihan sewa | Nama, gambar/fallback, harga dan durasi dari produk yang diminta; loading dan retry tersedia | Pendukung Product Detail Page |
| US-02 | Sebagai calon penyewa, saya ingin melihat jumlah review agar mengetahui banyaknya ulasan | Semua lokasi memakai count agregat sama; nol menampilkan Be the first to review; error tidak menjadi nol | Number of Review |
| US-03 | Sebagai calon penyewa, saya ingin melihat fitting agar memilih ukuran dengan lebih tepat | Label dan distribusi sesuai agregat; seri menjadi Mixed fit; kosong/invalid tidak menampilkan grafik palsu | Overall Fitting |
| US-04 | Sebagai pengguna, saya ingin summary diperbarui tanpa reload | Polling mengganti agregat; event SSE produk sesuai memicu REST ulang; event duplikat tidak menambah count; cleanup saat pindah produk | Number of Review (real-time) |
| US-05 | Sebagai pengguna, saya ingin menyaring dan membaca review | Filter rating/foto, urutan terbaru, perluasan teks/foto bekerja pada contoh | **Di luar scope PRD Team 1.** Hanya demo UI dengan data mock |
| US-06 | Sebagai calon penyewa, saya ingin meminta bantuan ukuran | Email dan pertanyaan wajib; konteks produk ikut terkirim; status sending/success/error; input tersimpan saat gagal | CTA customer support (Overall Fitting) |

## 7. Ketertelusuran

| Requirement brief | Acceptance criteria | Penjelasan implementasi |
|---|---|---|
| Review count tampil di review section | NR-01, NR-04, AC-FE-01, AC-FE-02, AC-FE-06, AC-FE-07 | [architecture.md §4–5](architecture.md#4-kontrak-review-summary) |
| Count update real-time | NR-05, AC-FE-04, AC-FE-05 | [architecture.md §6](architecture.md#6-pembaruan-otomatis-polling-dan-sse) |
| 0 review → "Be the first to review" | NR-04, AC-FE-03 | [architecture.md §4](architecture.md#4-kontrak-review-summary) |
| Overall fit di atas review section | OF-01, OF-02, OF-04, OF-06, AC-FE-10, AC-FE-15 | [architecture.md §5](architecture.md#5-aturan-agregasi) |
| Visual distribusi fitting | OF-03, OF-08, AC-FE-11, AC-FE-12, AC-FE-18 | [architecture.md §5](architecture.md#5-aturan-agregasi) |
| Tanpa data fit → CTA customer support | OF-05, OF-07, AC-FE-13, AC-FE-14 | [architecture.md §8](architecture.md#8-cta-customer-support) |
| Web mobile | AC-FE-08, AC-FE-09, AC-FE-18 | Diuji manual melalui M-12 dan M-13 di [testing.md](testing.md#5-pengujian-manual) |
