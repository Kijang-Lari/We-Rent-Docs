# Arsip Dokumen Historis

Terakhir diperbarui: 15 Desember 2026

Folder ini menyimpan dokumen kerja lama Team 1: usulan, draf, dan spesifikasi yang sudah digantikan. Isinya dipertahankan **tanpa perubahan** sebagai catatan sejarah.

Penting:

- Isi dokumen arsip adalah usulan atau rencana pada saat ditulis. **Bukan keputusan yang disetujui dan bukan deskripsi implementasi saat ini.** Keputusan ada di [decisions.md](../decisions.md); implementasi ada di [architecture.md](../architecture.md).
- Nama anggota dan pembagian tugas di dokumen arsip ditulis sesuai keadaan saat itu dan tidak diperbarui.
- Beberapa tautan di dalam dokumen arsip mengarah ke path lama yang sudah dipindahkan atau dihapus. Tautan tersebut sengaja tidak diperbaiki agar dokumen tetap utuh. Gunakan tabel di bawah untuk menemukan dokumen penggantinya.

| Dokumen | Isi asli | Alasan diarsipkan | Isi yang dipakai di dokumen sekarang |
|---|---|---|---|
| [Team1-Merged-Implementation-Specification.md](Team1-Merged-Implementation-Specification.md) | Spesifikasi gabungan Backend dan Frontend (6 Desember 2026): scope, log keputusan #1–22, konflik BE vs FE, acceptance criteria, stack, arsitektur, data model, aturan agregasi, kontrak API, polling, testing, Git, task, Definition of Done | Rencana sebelum implementasi; beberapa bagian berbeda dari kode | Scope dan acceptance criteria NR, OF, AC-FE → [requirements.md](../requirements.md). Log keputusan dengan status asli → [decisions.md §3](../decisions.md#3-log-keputusan-historis). Rencana arsitektur, kontrak, dan aturan agregasi → [architecture.md](../architecture.md). Rencana testing → [testing.md](../testing.md). Aturan Git → [local-development.md](../local-development.md). Definition of Done Sprint 0–1 dan riwayat penggabungan hanya ada di dokumen ini |
| [Frontend-PRD-Acceptance-Criteria.md](Frontend-PRD-Acceptance-Criteria.md) | Analisis PRD tim Frontend pada Sprint 0 (T1-01, T1-02, T1-03): AC-FE-01–18 dalam format Given/When/Then, batas scope, alasan polyrepo, perbandingan SSE dan polling, usulan stack, struktur folder, kontrak API, rencana testing | Dokumen kerja Sprint 0; usulannya sudah diputuskan atau diimplementasikan | AC-FE dan scope → [requirements.md](../requirements.md). Alasan polyrepo dan polling → [decisions.md §1](../decisions.md#1-keputusan-tim). Aturan environment dan Git → [local-development.md](../local-development.md). Usulan struktur folder, daftar keputusan Sprint 0, dan Definition of Done Sprint 0 Frontend hanya ada di dokumen ini |
| [Backend-Technical-Proposal.md](Backend-Technical-Proposal.md) | Draf awal proposal Backend untuk Sprint 0. Contoh endpoint rating dan pagination review di dalamnya adalah scope Team 2 | Diarsipkan pada 14 Desember 2026; tidak lagi menjadi acuan kerja | Keputusan yang disepakati kemudian → [decisions.md](../decisions.md) |
| [T1-05-Review-and-Fit-Feedback-Data-Model.md](T1-05-Review-and-Fit-Feedback-Data-Model.md) | Dokumen desain T1-05 (draf versi 0.1): data model review dan fit feedback, aturan agregasi, usulan kontrak API dan real-time | Diarsipkan pada 14 Desember 2026. Kontraknya (`totalReviews`, `responseCount`, field `status`, persentase satu desimal) digantikan kontrak versi Frontend; usulan real-time digantikan keputusan polling | Data model dan aturan agregasinya menjadi dasar Merged Specification §8–§9. Skema yang benar-benar dipakai → [architecture.md §7](../architecture.md#7-database-team-1) |
| [WeRent-Panduan-Pengujian-SSE-Team-1.pdf](WeRent-Panduan-Pengujian-SSE-Team-1.pdf) | Panduan 6 halaman untuk menguji pembaruan real-time melalui SSE tanpa form review | SSE tidak diimplementasikan end-to-end, sehingga panduan belum dapat dijalankan | Status SSE → [architecture.md §6](../architecture.md#6-pembaruan-otomatis-polling-dan-sse). Skenario M-07 → [testing.md](../testing.md#5-pengujian-manual) |

Dokumen kerja lain yang isinya sudah dipindahkan sepenuhnya ke dokumen sekarang tidak diarsipkan terpisah. Versi lamanya tetap tersedia di riwayat Git.
