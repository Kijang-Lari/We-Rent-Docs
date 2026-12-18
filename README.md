# WeRent — Dokumentasi Team 1

Terakhir diperbarui: 18 Desember 2026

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
| [Pitch deck final](#presentasi) | Presentasi produk WeRent untuk demo akhir, beserta catatan pendampingnya |

## Status proyek

Tabel ini adalah ringkasan status proyek. Catatan bukti yang rinci ada di [testing.md](docs/testing.md#4-bukti-yang-tercatat) (hasil tes) dan [deployment.md](docs/deployment.md#5-checklist-verifikasi-produksi) (checklist produksi).

Level bukti: **E1** didokumentasikan, **E2** diperiksa di kode, **E3** diuji, **E4** terverifikasi di produksi. Penjelasan di [CONTRIBUTING.md](CONTRIBUTING.md#5-level-bukti). Commit acuan E2 ada di [architecture.md §1](docs/architecture.md#1-basis-bukti). Hasil tes (E3) dicatat di [testing.md §4](docs/testing.md#4-bukti-yang-tercatat), hasil pemeriksaan produksi (E4) di [deployment.md §5](docs/deployment.md#5-checklist-verifikasi-produksi). Commit yang ter-deploy belum tercatat (P-03, P-07), jadi hasil E4 belum dapat dikaitkan ke commit tertentu.

| Area | Requirement | Implementasi (E2) | Tes (E3) | Produksi (E4) |
|---|---|---|---|---|
| Review count di Backend | NR-01–06 | Ada | E3 (unit test Backend) | E4 (P-02) |
| Agregasi fitting di Backend | OF-01–08 | Ada; persentase dua desimal (deviasi D-V2) | E3 (unit test Backend) | E4 (P-02) |
| Tampilan count dan empty state | AC-FE-01–03, AC-FE-06–07 | Ada | E3 (unit test Frontend) | Count: E4 (P-05). Empty state "Be the first to review": `NOT VERIFIED` (semua produk di produksi sudah punya review) |
| Tampilan fitting dan distribusi | AC-FE-10–12, AC-FE-15–17 | Ada | E3 (unit test Frontend) | E4 (P-05, P-06) |
| Web mobile dan aksesibilitas | AC-FE-08, AC-FE-09, AC-FE-18 | Pendekatan mobile-first (E1, README Frontend; CSS belum diperiksa) | `NOT VERIFIED` (M-12, M-13) | `NOT VERIFIED` (P-08; dilaporkan sudah dicek tim, E1) |
| CTA customer support | AC-FE-13–14 | Ada, formulir Formspree (deviasi D-V6) | E3 (unit test Frontend); penerimaan email dilaporkan tim (E1) | `NOT VERIFIED` (per 18 Desember 2026 tidak ada produk tanpa data fitting) |
| Pembaruan otomatis tanpa reload | AC-FE-04–05, D-02 | Ada: polling 10 detik dan SSE berjalan bersamaan (deviasi D-V3) | E3 (unit test Frontend) | E4 (P-06: produk `…004` 11 → 12 review tanpa reload) |
| SSE | Bukan bagian keputusan D-02 (deviasi D-V3) | Ada: Backend mengirim event setelah review dibuat atau diubah; event memicu Frontend mengambil ulang review summary | E3 (unit test Backend dan Frontend) | E4 (P-09: request `events`, tipe `eventsource`, status 200) |
| Detail produk (pendukung) | US-01 | Ada | E3 (unit test Frontend) | E4 (P-04) |
| Daftar dan filter review | US-05, di luar scope Team 1 | Hanya demo mock | — | — |
| Pembuatan review | Di luar scope Team 1 | API tulis `POST`/`PATCH` ada di Backend, tanpa UI dan tanpa autentikasi (E2) | — | — |
| Deployment Backend (Render) | Brief | Ter-deploy | — | E4 (P-01, P-02); commit ter-deploy `NOT VERIFIED` (P-03) |
| Deployment Frontend (Vercel) | Brief | Ter-deploy, memakai data Backend | — | E4 (P-04); commit ter-deploy `NOT VERIFIED` (P-07) |
| Integrasi produksi Frontend → Backend | Brief | Proxy `/api/backend` | — | E4 (P-04 sampai P-06, P-09) |

Rencana optimasi berikutnya (belum diimplementasikan): SSE menjadi mekanisme pembaruan utama, polling hanya berjalan saat koneksi SSE terputus dan berhenti otomatis setelah SSE tersambung kembali, sehingga request API dan beban server berkurang. Lihat [architecture.md §6](docs/architecture.md#6-pembaruan-otomatis-polling-dan-sse).

**Persetujuan SDC untuk technology stack:** APPROVED. Sumber: Konfirmasi Team 1, 15 Desember 2026, bahwa SDC menyetujui technology stack yang dipresentasikan dalam Team1-Project-Presentation.pdf. Tanggal itu adalah tanggal konfirmasi, bukan tanggal persetujuan SDC. Rincian di [decisions.md §2](docs/decisions.md#2-persetujuan-sdc-untuk-technology-stack).

**Keputusan tertunda:** tidak ada.

## Presentasi

Pitch deck final Team 1 ada di folder [`presentations/`](presentations/).

| File | Isi |
|---|---|
| [WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx](presentations/WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx) | **Pitch deck final (disetujui).** Product pitch WeRent dalam Bahasa Indonesia, 14 slide: masalah, solusi, demo produk, teknologi, progres, roadmap, tim, dan penutup. Status teknis per verifikasi produksi 18 Desember 2026 |
| [WeRent-Product-Pitch-Deck-ID-Revisi-18Des-Notes.md](presentations/WeRent-Product-Pitch-Deck-ID-Revisi-18Des-Notes.md) | Catatan pendamping: panduan per slide, penjelasan teknis, sumber, change log, temuan QA, dan keterbatasan |
| [WeRent-Product-Pitch-Deck-ID.pptx](presentations/WeRent-Product-Pitch-Deck-ID.pptx) | Versi sebelumnya (17 Desember 2026), digantikan deck final. Status real-time di dalamnya sudah tidak berlaku |
| [WeRent-BE-FE.pptx](presentations/WeRent-BE-FE.pptx) | Presentasi tim Frontend dan Backend (23 slide): scope, mode API dan demo, serta implementasi |

Gunakan deck final untuk presentasi dan demo. Speaker notes di setiap slide memuat sumber dan batas klaim. Jika status proyek berubah, perbarui deck dan catatannya bersama tabel status di atas.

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
presentations/       Pitch deck final, catatan pendamping, dan deck sebelumnya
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
