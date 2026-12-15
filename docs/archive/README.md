# Arsip Dokumentasi

Terakhir diperbarui: 15 Desember 2026

Folder ini menyimpan dokumen kerja lama dan bahan asli yang dipakai selama proyek WeRent Team 1. Isinya bukan lagi acuan terkini, tetapi tetap disimpan agar perjalanan proyek dan sumber di balik dokumentasi dapat ditelusuri.

## Acuan terkini

Untuk informasi terbaru, gunakan dokumentasi aktif:

| Topik | Dokumen aktif |
|---|---|
| Ringkasan proyek, tim, dan status | [README](../../README.md) |
| Requirement dan acceptance criteria | [requirements.md](../requirements.md) |
| Keputusan dan deviasi implementasi | [decisions.md](../decisions.md) |
| Arsitektur, kontrak API, dan database | [architecture.md](../architecture.md) |
| Menjalankan aplikasi secara lokal | [local-development.md](../local-development.md) |
| Pengujian dan bukti | [testing.md](../testing.md) |
| Deployment dan verifikasi produksi | [deployment.md](../deployment.md) |
| Deliverable dan penilaian | [submission.md](../submission.md) |

## Cara membaca arsip

- Isi dokumen dan bahan di sini disimpan apa adanya, tanpa ditulis ulang. Karena itu, isinya dapat memuat requirement, pendekatan teknis, keputusan, angka, atau label status yang sudah tidak berlaku.
- Nama anggota dan pembagian tugas ditulis sesuai keadaan saat dokumen dibuat.
- Beberapa tautan di dalam dokumen arsip mengarah ke lokasi lama. Tautan tersebut sengaja tidak diperbaiki agar dokumen tetap utuh.
- Untuk menelusuri asal sebuah informasi, mulailah dari dokumen aktif, lalu gunakan tabel di bawah untuk menemukan dokumen kerja atau bahan asli yang terkait.

## 1. Dokumen kerja Team 1

Dokumen kerja yang pernah menjadi acuan Team 1. Sebagian diberi catatan status di bagian atas saat diarsipkan; isi di bawah catatan tersebut tidak diubah.

| Dokumen | Isi | Alasan diarsipkan | Dokumen aktif terkait |
|---|---|---|---|
| [Team1-Merged-Implementation-Specification.md](Team1-Merged-Implementation-Specification.md) | Spesifikasi gabungan Backend dan Frontend (6 Desember 2026): scope, log keputusan #1–22, acceptance criteria, rencana arsitektur, kontrak API, polling, testing, dan task | Rencana sebelum implementasi; sebagian berbeda dari kode | requirements, decisions §3, architecture, testing |
| [Frontend-PRD-Acceptance-Criteria.md](Frontend-PRD-Acceptance-Criteria.md) | Analisis PRD tim Frontend pada Sprint 0: AC-FE dalam format Given/When/Then, scope, usulan stack, SSE dan polling | Dokumen kerja Sprint 0 | requirements, decisions §1 |
| [Backend-Technical-Proposal.md](Backend-Technical-Proposal.md) | Draf awal proposal Backend Sprint 0 | Digantikan Merged Specification | decisions |
| [T1-05-Review-and-Fit-Feedback-Data-Model.md](T1-05-Review-and-Fit-Feedback-Data-Model.md) | Rancangan data model dan aturan agregasi (T1-05, draf 0.1) | Rancangan sebelum implementasi | architecture §7 |
| [WeRent-Panduan-Pengujian-SSE-Team-1.pdf](WeRent-Panduan-Pengujian-SSE-Team-1.pdf) | Panduan pengujian SSE (6 halaman) | SSE tidak diimplementasikan end-to-end | architecture §6, testing §5 |
| [Team1-Technical-Decisions.md](Team1-Technical-Decisions.md) | Catatan keputusan teknis yang dipresentasikan Team 1 dan daftar hal yang saat itu perlu dikonfirmasi | Digantikan decisions.md | decisions |
| [kan-19-polling-verification.md](kan-19-polling-verification.md) | Prosedur dan template verifikasi polling untuk tiket KAN-19 | Catatan verifikasi historis | testing §6 |
| [deployment-and-production-verification.md](deployment-and-production-verification.md) | Status deployment per 15 Desember 2026, konfigurasi yang didokumentasikan, log observasi produksi 14–15 Desember, checklist P-01–P-08 | Digantikan deployment.md; log observasi disimpan sebagai catatan sejarah | deployment |

Dokumen kerja lain yang isinya sudah dipindahkan sepenuhnya ke dokumentasi aktif tidak diarsipkan terpisah. Versi lamanya tetap tersedia di riwayat Git.

## 2. Bahan asli (`original-materials/`)

Bahan yang diterima atau dikumpulkan selama proyek, dari anggota Team 1, tim atau kontributor lain, dan SDC. Nama file dan isinya dipertahankan seperti aslinya. Asal setiap berkas tidak dicatat satu per satu; kolom keterangan hanya menyebut hal yang terlihat dari isi berkas.

| Berkas | Isi | Hubungan dengan dokumen lain |
|---|---|---|
| [BackendFile.md](<original-materials/BackendFile.md>) | Draf proposal Backend Sprint 0 | Versi asli Backend-Technical-Proposal.md; disebut sebagai sumber di Merged Specification §18 |
| [WeRent_T1-05_Data_Model.md](<original-materials/WeRent_T1-05_Data_Model.md>) | Rancangan data model T1-05 | Versi asli T1-05-Review-and-Fit-Feedback-Data-Model.md; disebut di Merged Specification §18 |
| [WeRent_Frontend_PRD_Acceptance_Criteria.md](<original-materials/WeRent_Frontend_PRD_Acceptance_Criteria.md>) | Analisis PRD dan AC Frontend | Versi asli Frontend-PRD-Acceptance-Criteria.md |
| [WeRent_Team1_Merged_FE-First.md](<original-materials/WeRent_Team1_Merged_FE-First.md>) | Dokumen gabungan BE + FE versi FE-first | Versi asli Team1-Merged-Implementation-Specification.md |
| [frontend-guide.md](<original-materials/frontend-guide.md>) | Panduan aplikasi Frontend versi awal | Isi terkini di architecture dan local-development |
| [frontend-testing.md](<original-materials/frontend-testing.md>) | Panduan pengujian Frontend versi awal, termasuk catatan hasil tes lokal | Hasil tersebut belum terverifikasi terhadap `main`; status terkini di testing §4 |
| [project-deliverables.md](<original-materials/project-deliverables.md>) | Perencanaan dan deliverable Frontend versi awal | Isi terkini di submission |
| [all-products-reviews.seed.json](<original-materials/all-products-reviews.seed.json>), [all-products-summary.expected.json](<original-materials/all-products-summary.expected.json>) | Fixture review demo dan hasil summary yang diharapkan | Data sama dengan `docs/seed/` di repository Frontend; dipakai seed Backend |
| [PR description.md](<original-materials/PR description.md>) | Deskripsi PR Backend untuk detail produk, seed demo, dan API produk | Endpoint terkini di architecture §3 |
| [Product Catalog local commands v2.md](<original-materials/Product Catalog local commands v2.md>) | Catatan perintah lokal Backend untuk branch `feat/database-readiness-demo-seeding` | Panduan terkini di local-development. Connection string di berkas ini adalah contoh default pengembangan lokal (`localhost`), bukan koneksi database produksi |

Salinan identik dari berkas referensi tidak disimpan di folder ini. Versi kanoniknya ada di [`docs/reference/`](../reference/):

| Nama berkas asli | Salinan kanonik |
|---|---|
| `WeRent.pdf` | [WeRent-PRD.pdf](../reference/WeRent-PRD.pdf) |
| `Revou Project_ PRD Implementation.docx` | [PRD-Implementation.docx](../reference/PRD-Implementation.docx) |
| `WeRent_Team1_Gantt_Schedule.xlsx` | [Team1-Gantt-Schedule.xlsx](../reference/Team1-Gantt-Schedule.xlsx) |
| `WeRent_Team1_Deck_v2.pptx.pdf` | [Team1-Project-Presentation.pdf](../reference/Team1-Project-Presentation.pdf) |
