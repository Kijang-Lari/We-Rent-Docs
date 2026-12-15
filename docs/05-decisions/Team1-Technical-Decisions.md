# Team 1 — Keputusan Teknis

Terakhir diperbarui: 15 Desember 2026

Dokumen ini mencatat keputusan teknis yang dipresentasikan oleh WeRent Team 1. Status implementasi dan perbedaan antara keputusan dan kode dicatat terpisah di [Integrasi Frontend dan Backend](../04-technical-design/frontend-backend-integration.md).

## 1. Strategi Repository

**Keputusan:** Polyrepo.

Frontend, Backend, dan dokumentasi dikelola di repository terpisah.

## 2. Mekanisme Pembaruan Real-time

**Keputusan:** Polling.

- Frontend meminta review summary terbaru secara berkala.
- Interval polling: 10 detik.
- Endpoint review summary yang sama dipakai untuk mengambil data terbaru.
- Pembaruan dapat tertunda hingga sekitar 10 detik.

## 3. Fit Feedback

**Keputusan:** Fit feedback bersifat opsional (nullable).

Review tanpa fit feedback tetap dihitung dalam total review, tetapi tidak dihitung dalam distribusi fitting.

## 4. Kondisi Seri pada Overall Fitting

**Keputusan:** Gunakan `MIXED`.

Jika dua kategori fitting atau lebih memiliki jumlah tertinggi yang sama, hasil overall fitting adalah `MIXED`.

Distribusi fitting tetap ditampilkan.

## 5. Kontrak Respons API

**Keputusan:** Gunakan kontrak API versi Frontend yang dipresentasikan Team 1.

Respons review summary berisi:

- `reviewCount`
- `fitSummary.totalResponses`
- `fitSummary.overallFit`
- `fitSummary.distribution`

Distribusi berisi:

- `runsSmall`
- `trueToSize`
- `runsLarge`

Setiap kategori memiliki nilai count dan persentase.

## 6. Tanggung Jawab Frontend dan Backend

**Frontend**

- Menampilkan jumlah review.
- Menampilkan overall fitting.
- Menampilkan distribusi fitting.
- Menangani state loading, kosong, dan error.
- Melakukan polling ke API review summary.

**Backend**

- Menghitung total review.
- Mengagregasi fit feedback.
- Menghitung count dan persentase distribusi.
- Mengembalikan review summary terbaru.

## 7. Arah Teknologi

Presentasi proyek menyebutkan stack berikut:

**Frontend**

- Next.js
- React
- Tailwind CSS

**Backend**

- NestJS
- Prisma ORM
- PostgreSQL

Implementation brief mewajibkan pilihan framework dan teknologi mendapat persetujuan SDC. Dokumen ini mencatat arah yang dipresentasikan tim dan **tidak** membuktikan bahwa persetujuan tersebut sudah diberikan. Bukti persetujuan SDC: **PERLU DIISI**.

## 8. Perlu Konfirmasi Tim

Bagian ini **bukan** keputusan. Daftar ini mencatat perbedaan antara keputusan di atas (atau Merged Specification) dan implementasi aktual yang ditemukan pada 14 Desember 2026. Tim perlu memutuskan apakah dokumen keputusan atau kodenya yang diperbarui.

| Topik | Keputusan / rencana | Implementasi aktual | Status |
|---|---|---|---|
| Polling vs SSE | Polling (§2) | Polling aktif; endpoint dan klien SSE juga tersedia, tetapi Backend belum mengirim event | PERLU KONFIRMASI |
| Nama key distribusi | `runsSmall`, `trueToSize`, `runsLarge` (§5) | Backend mengirim `RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`; Frontend mengadaptasinya | PERLU KONFIRMASI |
| Presisi persentase | Bilangan bulat (Merged Spec §2 no. 8) | Hingga dua desimal, total tepat 100.00 | PERLU KONFIRMASI |
| Framework pengujian Frontend | Jest + RTL + Playwright (Merged Spec §2 no. 16) | Vitest + Testing Library | PERLU KONFIRMASI |
| Env CTA support | `NEXT_PUBLIC_CUSTOMER_SUPPORT_URL` (Merged Spec §2 no. 18) | `NEXT_PUBLIC_FORMSPREE_ENDPOINT` | PERLU KONFIRMASI |
| Port Backend lokal | Tidak ditetapkan | Dokumentasi Backend `3001`, default Frontend `3002` | PERLU KONFIRMASI |
| Sumber data Frontend produksi | Frontend mengambil data dari Backend | README Frontend menyatakan versi live di Vercel memakai data mock; konfigurasi Vercel saat ini belum diverifikasi | PERLU KONFIRMASI |

Rincian dan sumber setiap baris: [Integrasi Frontend dan Backend](../04-technical-design/frontend-backend-integration.md) §4.

## Referensi

- [Team 1 Project Presentation](../02-project-planning/Team1-Project-Presentation.pdf)
- [PRD Implementation](../01-project-overview/PRD-Implementation.docx)
- [Team 1 Merged Implementation Specification](../04-technical-design/Team1-Merged-Implementation-Specification.md)
