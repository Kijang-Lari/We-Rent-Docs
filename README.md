# WeRent — Dokumentasi Team 1

Terakhir diperbarui: 15 Desember 2026

Dokumentasi proyek **Team 1** untuk WeRent, platform penyewaan pakaian. Team 1 membangun dua fitur di Product Detail Page:

1. **Number of Reviews**: jumlah review produk, diperbarui otomatis tanpa reload, dan "Be the first to review" jika belum ada review.
2. **Overall Fitting**: ringkasan kecocokan ukuran (Runs small, True to size, Runs large, atau Mixed), visual distribusi, dan CTA customer support jika belum ada data fitting.

Aplikasi dibuat sebagai web mobile, sesuai arahan implementation brief.

## Repository

| Repository | Isi |
|---|---|
| [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) | Aplikasi Next.js |
| [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) | API NestJS dan database Team 1 |
| [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs) | Dokumentasi ini |

## Tim

| Bagian | Nama | Peran |
|---|---|---|
| Frontend | Anton | Lead Frontend |
| Frontend | Indira Qatrunnada | Frontend Developer |
| Frontend | Hennie | Frontend Developer |
| Frontend | Frans | Frontend Developer |
| Backend | Kevin Langga | Lead Backend |
| Backend | Fajri Pangestu | Backend Developer |
| Backend | Fakhridho | Backend Developer |
| Backend | Leonardus Rio | Backend Developer |

Rio dan Hennie mengoordinasikan dokumentasi. Kevin meninjau akurasi isi Backend, Anton meninjau akurasi isi Frontend. Pembagian task yang direncanakan ada di [Gantt asli](docs/reference/Team1-Gantt-Schedule.xlsx).

## Urutan membaca

| Dokumen | Untuk apa |
|---|---|
| [Requirement](docs/requirements.md) | Apa yang diminta: user story, scope, acceptance criteria |
| [Keputusan](docs/decisions.md) | Apa yang diputuskan tim, dan di mana implementasi berbeda |
| [Arsitektur](docs/architecture.md) | Bagaimana Frontend, Backend, dan database bekerja bersama |
| [Pengembangan lokal](docs/local-development.md) | Cara menjalankan aplikasi dan alur kerja Git |
| [Pengujian](docs/testing.md) | Cara menguji dan bukti yang tercatat |
| [Deployment](docs/deployment.md) | Render, Vercel, dan checklist produksi |
| [Submission](docs/submission.md) | Deliverable, kriteria penilaian, rencana task, demo |
| [Panduan kontribusi](CONTRIBUTING.md) | Aturan menulis, kepemilikan dokumen, level bukti, dan label status |

## Status proyek

Tabel ini adalah ringkasan status proyek. Catatan bukti yang rinci ada di [testing.md](docs/testing.md#4-bukti-yang-tercatat) (hasil tes) dan [deployment.md](docs/deployment.md#5-checklist-verifikasi-produksi) (checklist produksi).

Level bukti: **E1** didokumentasikan, **E2** diperiksa di kode, **E3** diuji, **E4** terverifikasi di produksi. Penjelasan di [CONTRIBUTING.md](CONTRIBUTING.md#5-level-bukti). Commit acuan E2 ada di [architecture.md §1](docs/architecture.md#1-basis-bukti); bukti Backend masih dari branch `docs/add-backend-erd`, bukan `main`.

| Area | Requirement | Implementasi (E2) | Tes (E3) | Produksi (E4) |
|---|---|---|---|---|
| Review count di Backend | NR-01–06 | Ada | `NOT VERIFIED` | `NOT VERIFIED` |
| Agregasi fitting di Backend | OF-01–08 | Ada; persentase dua desimal (deviasi D-V2) | `NOT VERIFIED` | `NOT VERIFIED` |
| Tampilan count dan empty state | AC-FE-01–03, AC-FE-06–07 | Ada | `NOT VERIFIED` | `NOT VERIFIED` |
| Tampilan fitting dan distribusi | AC-FE-10–12, AC-FE-15–17 | Ada | `NOT VERIFIED` | `NOT VERIFIED` |
| Web mobile dan aksesibilitas | AC-FE-08, AC-FE-09, AC-FE-18 | Pendekatan mobile-first (E1, README Frontend; CSS belum diperiksa) | `NOT VERIFIED` (M-12, M-13) | `NOT VERIFIED` (P-08) |
| CTA customer support | AC-FE-13–14 | Ada, formulir Formspree (deviasi D-V6) | `NOT VERIFIED`; penerimaan email `NOT VERIFIED` | `NOT VERIFIED` |
| Pembaruan otomatis (polling 10 detik) | AC-FE-04–05, D-02 | Ada | `NOT VERIFIED` (KAN-19) | `NOT VERIFIED` |
| SSE | Bukan bagian keputusan (D-02) | `NOT IMPLEMENTED` end-to-end; Backend tidak mengirim event (D-V3) | — | — |
| Detail produk (pendukung) | US-01 | Ada | `NOT VERIFIED` | `NOT VERIFIED` |
| Daftar dan filter review | US-05, di luar scope Team 1 | Hanya demo mock | — | — |
| Pembuatan review | Di luar scope Team 1 | `NOT IMPLEMENTED` | — | — |
| Deployment Backend (Render) | Brief | Dilaporkan ter-deploy (E1) | — | `NOT VERIFIED` |
| Deployment Frontend (Vercel) | Brief | Dilaporkan ter-deploy (E1); sumber data mock atau Backend `NOT VERIFIED` | — | `NOT VERIFIED` |
| Integrasi produksi Frontend → Backend | Brief | — | — | `NOT VERIFIED` |

**Persetujuan SDC untuk technology stack:** APPROVED. Sumber: Konfirmasi Team 1, 15 Desember 2026, bahwa SDC menyetujui technology stack yang dipresentasikan dalam Team1-Project-Presentation.pdf. Tanggal itu adalah tanggal konfirmasi, bukan tanggal persetujuan SDC. Rincian di [decisions.md §2](docs/decisions.md#2-persetujuan-sdc-untuk-technology-stack).

**Keputusan tertunda:** tidak ada.

## Bahan referensi

File asli disimpan tanpa perubahan di [`docs/reference/`](docs/reference/).

| File | Asal | Isi |
|---|---|---|
| [WeRent-PRD.pdf](docs/reference/WeRent-PRD.pdf) | RevoU | Product Requirements Document WeRent |
| [PRD-Implementation.docx](docs/reference/PRD-Implementation.docx) | RevoU | Implementation brief: user story, deliverable, kriteria penilaian |
| [Team1-Gantt-Schedule.xlsx](docs/reference/Team1-Gantt-Schedule.xlsx) | Team 1 | Rencana sprint, PIC, story point, dan jalur kritis (catatan rencana asli) |
| [Team1-Project-Presentation.pdf](docs/reference/Team1-Project-Presentation.pdf) | Team 1 | Presentasi rencana implementasi (9 halaman), termasuk technology stack yang dipresentasikan kepada SDC |
| [WeRent-Frontend-Fitur-dan-Demo.pptx](docs/reference/WeRent-Frontend-Fitur-dan-Demo.pptx) | Team 1 | Presentasi fitur dan demo Frontend (12 slide) |

Gambar ERD ada di [`docs/assets/`](docs/assets/). Dokumen kerja lama dan bahan asli proyek, dari Team 1, tim atau kontributor lain, dan SDC, disimpan sebagai catatan sejarah di [`docs/archive/`](docs/archive/README.md). Isinya bukan acuan terkini.

## Struktur repository

```text
README.md            Ringkasan, tim, navigasi, dan status proyek
CONTRIBUTING.md      Aturan menulis dan merawat dokumentasi
docs/
├── requirements.md
├── decisions.md
├── architecture.md
├── local-development.md
├── testing.md
├── deployment.md
├── submission.md
├── assets/          Gambar ERD
├── reference/       File asli dari RevoU dan Team 1
└── archive/         Dokumen kerja lama dan bahan asli (catatan sejarah)
```
