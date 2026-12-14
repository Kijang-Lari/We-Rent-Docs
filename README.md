# WeRent — Dokumentasi Team 1

Repository ini adalah **pusat dokumentasi** proyek WeRent Team 1 dalam program RevoU Full-Stack Software Engineering. Gunakan README ini sebagai titik masuk untuk anggota tim baru, reviewer, dan evaluator.

Terakhir diperbarui: 14 Desember 2026

---

## 1. Tentang WeRent

WeRent adalah platform penyewaan pakaian. Proyek ini mengimplementasikan user story terpilih dari [PRD WeRent](docs/01-project-overview/WeRent-PRD.pdf) sebagai aplikasi web mobile-first.

Team 1 mengerjakan dua fitur pada **Product Detail Page**:

| Fitur | Requirement utama (dari [implementation brief](docs/01-project-overview/PRD-Implementation.docx)) |
|---|---|
| **Number of Reviews** | Menampilkan total review di review section; diperbarui secara real-time saat review baru ditambahkan; menampilkan "Be the first to review" jika belum ada review. |
| **Overall Fitting** | Menampilkan penilaian fit (Runs small, True to size, Runs large) berdasarkan feedback reviewer; menampilkan visual distribusi fit; menampilkan CTA ke customer support jika belum ada data fit. |

Di luar scope Team 1: overall star rating, review section lengkap dan pagination, filter dan sorting review, tombol helpful, serta media review (scope Team 2).

## 2. Repository Proyek

Proyek memakai pendekatan **polyrepo**.

| Repository | Tanggung jawab | Sumber kebenaran untuk |
|---|---|---|
| [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs) | Dokumentasi pusat (repository ini) | Requirement, rencana, keputusan, status, bukti |
| [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) | Aplikasi Frontend (Next.js) | Implementasi Frontend |
| [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) | Aplikasi Backend dan API (NestJS) | Implementasi Backend, API, dan skema database |

Repository ini tidak menyimpan source code aplikasi. Detail implementasi diringkas di sini dan ditautkan ke repository aplikasi.

## 3. Navigasi Dokumentasi

```text
We-Rent-Docs/
├── README.md
└── docs/
    ├── 01-project-overview/          PRD dan implementation brief
    ├── 02-project-planning/          Gantt schedule dan presentasi
    ├── 03-requirements/              Analisis PRD dan acceptance criteria
    ├── 04-technical-design/          Spesifikasi teknis yang disepakati dan integrasi FE–BE
    ├── 05-decisions/                 Keputusan teknis
    ├── 06-team-workflow/             Alur kerja Git dan panduan dokumentasi
    ├── 07-frontend/                  Panduan aplikasi Frontend
    ├── 08-backend/                   Ringkasan Backend
    ├── 09-testing/                   Pengujian Frontend dan Backend
    ├── 10-deployment-dan-submission/ Deployment, verifikasi produksi, dan checklist submission
    └── archive/                      Dokumen historis yang sudah digantikan
```

Dokumen disusun menurut hierarki berikut. Jangan mencampur jenis informasi yang berbeda:

| # | Jenis informasi | Dokumen |
|---|---|---|
| 1 | Requirement asli | [WeRent PRD](docs/01-project-overview/WeRent-PRD.pdf), [PRD Implementation](docs/01-project-overview/PRD-Implementation.docx), [Analisis PRD dan Acceptance Criteria Frontend](docs/03-requirements/Frontend-PRD-Acceptance-Criteria.md) |
| 2 | Spesifikasi teknis yang disepakati | [Team 1 Merged Implementation Specification](docs/04-technical-design/Team1-Merged-Implementation-Specification.md) |
| 3 | Keputusan arsitektur dan teknologi | [Keputusan Teknis Team 1](docs/05-decisions/Team1-Technical-Decisions.md) |
| 4 | Implementasi aktual | [Panduan Frontend](docs/07-frontend/panduan-frontend.md), [Ringkasan Backend](docs/08-backend/ringkasan-backend.md) |
| 5 | Kontrak integrasi Frontend–Backend | [Integrasi Frontend dan Backend](docs/04-technical-design/integrasi-frontend-backend.md) |
| 6 | Bukti pengujian | [Pengujian Frontend](docs/09-testing/pengujian-frontend.md), [Pengujian Backend](docs/09-testing/pengujian-backend.md) |
| 7 | Status deployment produksi | [Deployment dan Verifikasi Produksi](docs/10-deployment-dan-submission/deployment-dan-verifikasi-produksi.md) |

Dokumen pendukung:

- Desain teknis: [Backend Data Model (ERD)](docs/04-technical-design/data-model-backend.md): struktur database aktual, relasi Product dan Review, enum, constraints, dan referensi migrasi Prisma.
- Perencanaan: [Gantt Schedule](docs/02-project-planning/Team1-Gantt-Schedule.xlsx), [Project Presentation](docs/02-project-planning/Team1-Project-Presentation.pdf)
- Deliverables dan submission: [Deliverables dan Submission](docs/10-deployment-dan-submission/deliverables-dan-submission.md)
- Alur kerja: [Alur Kerja Pengembangan](docs/06-team-workflow/Team1-Development-Workflow.md), [Panduan Dokumentasi](docs/06-team-workflow/panduan-dokumentasi.md)
- Arsip: [Backend Technical Proposal](docs/archive/Backend-Technical-Proposal.md), [T1-05 Review and Fit Feedback Data Model](docs/archive/T1-05-Review-and-Fit-Feedback-Data-Model.md)

### Frontend Implementation
- [Frontend documentation index and setup](docs/07-frontend/README.md)
- [Frontend application guide](docs/07-frontend/frontend-guide.md)
- [Frontend testing guide](docs/07-frontend/frontend-testing.md)
- [Frontend planning and submission draft](docs/07-frontend/project-deliverables.md)
- [Review summary integration contract](docs/07-frontend/review-count-backend-contract.md)
- [Polling verification for KAN-19](docs/07-frontend/review-summary-polling-verification.md)
- [Frontend feature presentation](docs/07-frontend/WeRent-Frontend-Fitur-dan-Demo.pptx)
- [Optional SSE testing guide](docs/07-frontend/WeRent-Panduan-Pengujian-SSE-Team-1.pdf)

These implementation snapshots supplement the agreed Team 1 scope and polling direction. Draft task assignments and unverified submission fields must be reconciled with the existing team planning references.

## 4. Status Proyek Saat Ini

Status dicek terhadap source code pada 14 Desember 2026. Arti setiap kolom:

- **Implemented**: ada di source code branch `main`.
- **Tested**: ada hasil tes yang tercatat dan dapat ditelusuri.
- **Deployed**: berjalan di URL publik.
- **Verified**: perilaku end-to-end di produksi sudah dicek dengan bukti.

| Kemampuan | Implemented | Tested | Deployed | Verified |
|---|---|---|---|---|
| Endpoint review summary (BE) | Ya | Unit test tersedia; hasil NOT VERIFIED | Dilaporkan sudah dicek tim; bukti PERLU DIISI | NOT VERIFIED |
| Number of Reviews dan empty state (FE) | Ya | Unit test tersedia; hasil 61 tes hanya dari working tree lokal, NOT VERIFIED terhadap `main` | URL Vercel didokumentasikan; README FE menyebut mode mock | NOT VERIFIED |
| Overall Fitting, distribusi, dan seri `MIXED` (FE + BE) | Ya | Unit test tersedia di FE dan BE; hasil NOT VERIFIED | Sama dengan di atas | NOT VERIFIED |
| CTA customer support (formulir Formspree) | Ya (FE) | Unit test tersedia; delivery email NOT VERIFIED | Sama dengan di atas | NOT VERIFIED |
| Pembaruan otomatis melalui polling | Ya (FE) | Unit test tersedia; hasil NOT VERIFIED | Sama dengan di atas | NOT VERIFIED |
| Pembaruan melalui SSE | Sebagian: endpoint dan klien ada, BE tidak mengirim event | Tes BE memanggil `publish()` secara langsung | — | NOT VERIFIED |
| Integrasi produksi FE → BE | — | NOT VERIFIED | — | **PENDING** |
| Daftar dan filter review | Mode mock saja (FE) | — | — | — |

Perbedaan antara rencana dan implementasi yang masih **PERLU KONFIRMASI** (polling vs SSE, nama key distribusi, presisi persentase, framework pengujian, env CTA support, port Backend lokal): lihat [Integrasi Frontend dan Backend](docs/04-technical-design/integrasi-frontend-backend.md) §4.

Bukti yang masih **PERLU DIISI**:

- Persetujuan SDC untuk stack teknologi.
- Notulen meeting dan pembagian tugas aktual.
- Task card Jira lengkap (PIC, prasyarat, AC/DoD, story point) dan rekap beban kerja.
- Hasil tes FE dan BE terhadap commit yang dikumpulkan.
- Bukti verifikasi deployment dan integrasi produksi.
- Link submission final dan commit yang dikumpulkan.

Rincian: [Deliverables dan Submission](docs/10-deployment-dan-submission/deliverables-dan-submission.md) dan [Deployment dan Verifikasi Produksi](docs/10-deployment-dan-submission/deployment-dan-verifikasi-produksi.md).

## 5. Ringkasan Teknologi

| Bagian | Teknologi yang digunakan di kode |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, TanStack Query, Vitest + Testing Library |
| Backend | NestJS, TypeScript, Prisma ORM, PostgreSQL (Supabase menurut dokumentasi BE), Jest, Swagger |
| Deployment (didokumentasikan) | Frontend di Vercel, Backend di Render |

Pemilihan teknologi wajib mendapat persetujuan SDC. Bukti persetujuan: **PERLU DIISI**.

## 6. Tanggung Jawab Data dan API

- Backend menghitung jumlah review dan agregasi fitting, lalu selalu mengirim **agregat terbaru**, bukan increment.
- Frontend menampilkan data dari Backend dan menangani state loading, kosong, dan error.
- `reviewCount` dan `fitSummary.totalResponses` adalah dua angka berbeda: review tanpa fit feedback ikut dihitung di `reviewCount`, tetapi tidak masuk distribusi fitting.

Endpoint utama: `GET /products/:productId/review-summary`. Kontrak lengkap dan perbedaannya dari implementasi: [Integrasi Frontend dan Backend](docs/04-technical-design/integrasi-frontend-backend.md).

## 7. Perencanaan dan Manajemen Task

- **Gantt Schedule:** tanggal rencana, PIC, story point, milestone, dan dependensi. Status task di file Gantt belum diperbarui.
- **Jira:** pembagian task dan progres. [Team 1 Backlog](https://setiawanhennie.atlassian.net/jira/software/projects/KAN/boards/2/backlog)
- **GitHub:** source code, dokumentasi, dan Pull Request.

## 8. Cara Memelihara Dokumentasi

1. Ikuti [Panduan Dokumentasi](docs/06-team-workflow/panduan-dokumentasi.md): label status, hierarki dokumen, penulisan, dan keamanan.
2. Lakukan perubahan melalui branch dan Pull Request, dengan pesan commit Conventional Commits (misalnya `docs: update deployment status`).
3. Tautkan dokumen terkait, jangan menyalin isinya.
4. Jangan menghapus label `PERLU DIISI`, `PENDING`, `NOT VERIFIED`, atau `PERLU KONFIRMASI` sebelum buktinya tersedia. Kaitkan bukti dengan commit, PR, hasil tes, atau deployment.
5. Jangan commit secret, connection string, atau data pribadi.
6. Dokumen yang digantikan dipindahkan ke `docs/archive/` dengan catatan historis, bukan dihapus.

Alur Git untuk kode dijelaskan di [Alur Kerja Pengembangan](docs/06-team-workflow/Team1-Development-Workflow.md).

---

**WeRent Team 1 — RevoU Full-Stack Software Engineering Project**
