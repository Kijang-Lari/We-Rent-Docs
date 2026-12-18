# Submission

Terakhir diperbarui: 18 Desember 2026

Dokumen ini memetakan ketentuan implementation brief ke bukti yang dimiliki Team 1, lalu merangkum rencana kerja, bahan demo, dan checklist pengumpulan. Sumber ketentuan: [PRD-Implementation.docx](reference/PRD-Implementation.docx).

## 1. Deliverable menurut brief

| Ketentuan brief | Bukti atau lokasi |
|---|---|
| Review PRD dan diskusikan user story | [requirements.md](requirements.md); [WeRent-PRD.pdf](reference/WeRent-PRD.pdf) |
| Rapat tim untuk membahas PRD dan membagi tugas | Notulen belum terlampir (template di [bagian 7](#7-template-notulen)) |
| Pilih framework dan teknologi, dapatkan persetujuan SDC | **APPROVED**; lihat [bagian 2](#2-kriteria-penilaian) |
| Task card di Jira/Trello | [Board Jira Team 1](https://setiawanhennie.atlassian.net/jira/software/projects/KAN/boards/2/backlog); persyaratan di [bagian 3](#3-persyaratan-task-card) |
| Setup repository dan development environment | [local-development.md](local-development.md) |
| Implementasi user story dengan best practice | [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend), [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend), [architecture.md](architecture.md) |
| Versi web mobile | AC-FE-08 dan AC-FE-18; uji manual M-12 di [testing.md](testing.md#5-pengujian-manual) |
| Commit rutin, micro-commit, Conventional Commits | Aturan di [local-development.md §5](local-development.md#5-alur-kerja-git); kepatuhan riwayat commit `NOT VERIFIED` |
| Dokumentasi yang komprehensif | Repository ini |
| Presentasi demo | [Bagian 6](#6-presentasi-dan-demo) |
| Link repository dan link deployment FE dan BE | [Bagian 8](#8-checklist-pengumpulan) |

## 2. Kriteria penilaian

Daftar kriteria dari brief, dengan bukti Team 1. Status ringkas proyek ada di [README](../README.md).

| Komponen | Kriteria | Bukti Team 1 |
|---|---|---|
| Functional User Story Realization | Fitur sesuai requirement dan acceptance criteria user story yang dipilih | [requirements.md](requirements.md), [architecture.md](architecture.md); deviasi di [decisions.md §4](decisions.md#4-deviasi-implementasi) |
| | Frontend dan Backend ter-deploy dan dapat diakses melalui link valid | E4: kedua URL merespons dan Frontend memakai data Backend (P-01, P-02, P-04 di [deployment.md](deployment.md#5-checklist-verifikasi-produksi)); commit ter-deploy `NOT VERIFIED` |
| | Fungsi yang ter-deploy berjalan tanpa bug kritis | `NOT VERIFIED` |
| Comprehensive Documentation | Repository memiliki README.md yang informatif | README repository ini dan README tiap aplikasi |
| | Commit message mengikuti Conventional Commits | `NOT VERIFIED` (riwayat belum diaudit) |
| | Commit rutin dan berupa micro-commit | `NOT VERIFIED` (riwayat belum diaudit) |
| Team Collaboration | Partisipasi dan update rutin dalam tim | Board Jira Team 1 |
| | Task card memenuhi enam kriteria wajib | Board Jira Team 1; persyaratan di [bagian 3](#3-persyaratan-task-card) |
| | Story point menunjukkan pembagian beban kerja yang seimbang | [Rekap beban kerja](#rekap-beban-kerja-team-1) (belum diisi), board Jira Team 1, dan [Gantt](reference/Team1-Gantt-Schedule.xlsx) (rencana) |
| Solution Engineering | **Framework dan teknologi yang dipilih disetujui SDC** | **APPROVED.** Sumber: Konfirmasi Team 1, 15 Desember 2026, bahwa SDC menyetujui technology stack yang dipresentasikan dalam [Team1-Project-Presentation.pdf](reference/Team1-Project-Presentation.pdf). Tanggal itu adalah tanggal konfirmasi, bukan tanggal persetujuan SDC; tanggal persetujuan dan nama approver tidak terdokumentasi. Rincian di [decisions.md §2](decisions.md#2-persetujuan-sdc-untuk-technology-stack) |
| | Implementasi kode mengikuti best practice | Repository aplikasi; struktur dijelaskan di [architecture.md](architecture.md) |
| Analytical Acumen | Presentasi demo menonjolkan fitur dan user story utama | [Pitch deck final](../presentations/WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx) dan [bagian 6](#6-presentasi-dan-demo) |
| | Task card memecah user story menjadi tugas teknis yang dapat dikerjakan | Board Jira Team 1; rencana di [bagian 4](#4-rencana-task-gantt) |

## 3. Persyaratan task card

Menurut brief, setiap task card harus memuat:

1. Assigned member.
2. Judul yang deskriptif.
3. Deskripsi tugas.
4. Requirement (prasyarat); boleh "tidak ada" untuk tugas inisialisasi atau yang tidak terkait.
5. Definition of Done atau acceptance criteria.
6. Story point.

Bobot story point sesuai brief: bug fix **1**, fitur sederhana **2**, fitur kompleks **3**. Tujuannya pembagian beban kerja yang seimbang.

Kartu dianggap selesai jika acceptance criteria terpenuhi, pemeriksaan relevan lulus, reviewer menyetujui PR, dokumentasi diperbarui, dan bukti integrasi atau deployment dilampirkan jika disyaratkan kartu. Kartu tidak ditutup hanya karena kode atau draf PR tersedia.

### Rekap beban kerja Team 1

Rekap ini mendukung kriteria Team Collaboration (pembagian beban kerja yang seimbang). Isinya diambil dari kartu aktual di board Jira, bukan dari Gantt, dan diisi oleh tim. Kolom yang masih kosong berarti datanya belum dicatat.

| Anggota | Peran | Task aktual (ID kartu) | Total poin | Kapasitas atau kendala | Kesepakatan penyeimbangan |
|---|---|---|---:|---|---|
| Anton | Lead Frontend | — | — | — | — |
| Indira Qatrunnada | Frontend Developer | — | — | — | — |
| Hennie | Frontend Developer | — | — | — | — |
| Frans | Frontend Developer | — | — | — | — |
| Kevin Langga | Lead Backend | — | — | — | — |
| Fajri Pangestu | Backend Developer | — | — | — | — |
| Fakhridho | Backend Developer | — | — | — | — |
| Leonardus Rio | Backend Developer | — | — | — | — |

Cara mengisi: jumlahkan poin kartu setiap anggota, bandingkan dengan kapasitasnya, lalu catat jika ada task yang dipindahkan atau dipecah agar beban lebih seimbang. Jumlah kartu yang sama belum tentu berarti beban yang sama. Catat juga keputusan rapat yang terkait.

## 4. Rencana task (Gantt)

Ringkasan dari [Team1-Gantt-Schedule.xlsx](reference/Team1-Gantt-Schedule.xlsx). Ini **rencana** periode 30 November sampai 18 Desember 2026, bukan catatan penyelesaian. PIC dan Definition of Done setiap task ada di file Gantt asli, yang dipertahankan tanpa perubahan sebagai catatan sejarah.

| ID | Sprint | Task | Rencana tanggal | SP |
|---|---|---|---|---:|
| T1-01 | 0 | Analyze PRD and finalize acceptance criteria | 30 Nov | 1 |
| T1-02 | 0 | Define technology stack and architecture | 1–2 Des | 2 |
| T1-03 | 0 | Set up repository and development environment | 2–3 Des | 2 |
| T1-04 | 0 | Create Jira or Trello backlog | 3 Des | 1 |
| T1-05 | 0 | Design review and fit-feedback data model | 3–4 Des | 2 |
| M0 | 0 | Sprint 0 review and backlog approval | 4 Des | 0 |
| T1-06 | 1 | Implement review count aggregation | 5–7 Des | 2 |
| T1-07 | 1 | Implement fitting aggregation algorithm | 5–8 Des | 3 |
| T1-08 | 1 | Build review summary API | 7–9 Des | 3 |
| T1-09 | 1 | Build Number of Review UI | 7–9 Des | 2 |
| T1-10 | 1 | Build fitting distribution visualization | 8–10 Des | 3 |
| T1-11 | 1 | Implement empty states and support CTA | 9–10 Des | 2 |
| T1-12 | 1 | Implement real-time review updates | 9–11 Des | 3 |
| T1-13 | 1 | Add unit tests for aggregation logic | 9–11 Des | 2 |
| M1 | 1 | Sprint 1 review and internal retrospective | 11 Des | 0 |
| T1-14 | 2 | Add component and integration tests | 12–14 Des | 3 |
| T1-15 | 2 | Perform mobile and accessibility testing | 13–15 Des | 2 |
| T1-16 | 2 | Deploy front end and back end | 14–15 Des | 2 |
| T1-17 | 2 | Complete project documentation | 12–17 Des | 2 |
| T1-18 | 2 | Prepare presentation and demo | 15–17 Des | 2 |
| T1-19 | 2 | Final bug fixing and production validation | 16–18 Des | 2 |
| M2 | 2 | Final demo and sprint retrospective | 18 Des | 0 |

Total story point rencana: 41 (Sprint 0: 8, Sprint 1: 20, Sprint 2: 13).

## 5. Draf task card Frontend

Draf dari dokumentasi Frontend untuk membantu menyusun kartu di board. **Draf ini bukan bukti bahwa tiket sudah dibuat**, dan assigned member belum diisi. Cocokkan dengan board asli (misalnya KAN-19 untuk polling) agar tidak menduplikasi pekerjaan.

| ID draf | Judul dan deskripsi | Prasyarat | Acceptance criteria khusus | Poin |
|---|---|---|---|---:|
| FE-01 | Siapkan environment: instalasi, konfigurasi contoh, route dasar | Tidak ada | Anggota lain dapat menjalankan aplikasi dari README tanpa rahasia repo | 2 |
| FE-02 | Integrasikan detail produk sesuai US-01 | FE-01; kontrak GET product | Data produk sesuai ID; loading/error/retry dan fallback gambar bekerja | 2 |
| FE-03 | Integrasikan count dan fitting sesuai US-02/03 | FE-01; kontrak summary BE | Count valid tampil konsisten; nol/error/fit kosong/invalid ditangani | 3 |
| FE-04 | Verifikasi polling sesuai US-04 | FE-03; data BE testing di lingkungan yang sudah dikonfirmasi tim (penulisan data memerlukan persetujuan Backend Lead) | Pembaruan tanpa reload; pindah produk, cleanup dan recovery lolos; bukti Network tersedia | 3 |
| FE-05 | Integrasikan SSE opsional sesuai US-04 | FE-03; endpoint SSE BE | Event sesuai memicu fetch; duplikat aman; reconnect dan fallback polling diverifikasi | 3 |
| FE-06 | Sediakan interaksi daftar mock sesuai US-05 | FE-01; aset/data contoh | Filter dan pembesaran berfungsi; mode API tidak menampilkan review palsu | 2 |
| FE-07 | Integrasikan bantuan ukuran sesuai US-06 | FE-03; form tim aktif | Validasi/status/retry bekerja; penerimaan dan balasan support diverifikasi tim | 3 |
| FE-08 | Lengkapi dokumentasi dan demo | Hasil FE-02 sampai FE-07; keputusan scope | Instruksi dapat diikuti; status fitur jujur; link dan bukti final tersedia | 2 |

Total draf: 20 poin. FE-05 opsional, tergantung scope.

## 6. Presentasi dan demo

Bahan presentasi:

| Bahan | Keterangan |
|---|---|
| [WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx](../presentations/WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx) | **Pitch deck final** (14 slide, Bahasa Indonesia), dengan status teknis per 18 Desember 2026. Panduan per slide dan sumber ada di [catatan pendamping](../presentations/WeRent-Product-Pitch-Deck-ID-Revisi-18Des-Notes.md) |
| [Team1-Project-Presentation.pdf](reference/Team1-Project-Presentation.pdf) | Presentasi rencana implementasi Team 1 (9 halaman): fitur, pembagian tugas, alur data, kontrak API, aturan perhitungan, polling, tampilan tiap kondisi, dan keputusan |
| [WeRent-Frontend-Fitur-dan-Demo.pptx](reference/WeRent-Frontend-Fitur-dan-Demo.pptx) | Presentasi fitur dan demo Frontend (12 slide). Slide 10 menyebut 61 tes Frontend lulus; angka itu berasal dari working tree lokal, sedangkan run pada `main` tercatat di [testing.md §4](testing.md#4-bukti-yang-tercatat) |
| [`docs/presentations/WeRent-Frontend-Anton.pptx`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/docs/presentations/WeRent-Frontend-Anton.pptx) | Presentasi lain di repository Frontend |

Usulan alur demo (7–10 menit):

| Bagian | Isi | Yang ditampilkan |
|---|---|---|
| Konteks (1 menit) | Masalah pengguna, scope web mobile, dan user story | Ringkasan scope dari [requirements.md](requirements.md) |
| Arsitektur (1 menit) | Frontend → proxy → Backend; polling dan SSE berjalan bersamaan | Diagram di [architecture.md](architecture.md#3-gambaran-umum) |
| Demo API (3 menit) | Detail produk, count, fitting; tambahkan data uji di lingkungan yang sudah dikonfirmasi dan tunggu pembaruan | UI dan tab Network, tanpa reload |
| Kondisi khusus (1 menit) | Tanpa fit feedback (`…006` pada data seed), seri (`…005`), error dan retry. Kondisi nol review memerlukan produk tanpa review; seed tidak menyediakannya. Per 18 Desember 2026, `…006` di produksi sudah punya data fitting (Mixed fit), jadi kondisi tanpa fit feedback hanya dapat ditunjukkan di lingkungan testing atau lewat screenshot | Respons testing yang disiapkan |
| Demo mock dan support (1–2 menit) | Sebutkan bahwa mode mock sedang dipakai saat menampilkan daftar review; tunjukkan formulir support | Jelaskan batasan daftar mock dan status pengiriman email |
| Penutup (1–2 menit) | Hasil tes, keterbatasan, pembagian kerja, URL FE dan BE | Bukti tes dan checklist di bawah |

Sebelum demo: konfirmasi lingkungan yang akan dipakai untuk data uji, karena lingkungan testing terpisah belum didokumentasikan atau dikonfirmasi. Setiap penulisan ke database memerlukan persetujuan eksplisit dari Backend Lead, dan data uji dihapus setelah demo. Pastikan Frontend dan Backend aktif, dan tentukan mode yang dipakai. Jangan berpindah dari mode API ke mock diam-diam jika integrasi gagal. Siapkan rekaman cadangan yang diberi label lingkungan dan tanggal.

Jangan menampilkan fungsi berikut sebagai fitur selesai: checkout, autentikasi pengguna, UI pembuatan review, penyimpanan "suka", dan daftar review dari Backend. SSE aktif di produksi bersama polling; jangan menyebut SSE sebagai satu-satunya penyebab pembaruan, dan jangan menyebut optimasi "polling hanya saat SSE terputus" sudah diimplementasikan.

## 7. Template notulen

```text
Tanggal dan kanal rapat:
Peserta dan peran FE/BE:
Requirement PRD yang dibahas:
Scope yang disetujui, ditunda, dan alasannya:
Pembagian PIC dan target selesai:
Keputusan kontrak produk, summary, polling/SSE:
Tautan notulen atau bukti rapat:
```

Salinan asal PRD tersedia di [Google Drive](https://drive.google.com/open?id=1eTDLQRAlhTpghCNxc11-xRf3nkG9HS6m&usp=drive_copy).

## 8. Checklist pengumpulan

| Item | Nilai atau bukti | Status |
|---|---|---|
| Repository Frontend | https://github.com/Kijang-Lari/We-Rent-Frontend | Akses reviewer perlu dicek |
| Repository Backend | https://github.com/Kijang-Lari/We-Rent-Backend | Akses reviewer perlu dicek |
| Repository dokumentasi | https://github.com/Kijang-Lari/We-Rent-Docs | Akses reviewer perlu dicek |
| Deployment Frontend | https://we-rent-frontend-pi.vercel.app | E4: memakai data Backend (P-04). Commit ter-deploy `NOT VERIFIED` (P-07) |
| Deployment Backend | https://we-rent-backend.onrender.com | E4: P-01 dan P-02. Commit ter-deploy `NOT VERIFIED` (P-03) |
| Commit atau tag FE dan BE yang dikumpulkan | Belum ditentukan | Diperlukan untuk reproduksi |
| Board Jira Team 1 | [Backlog KAN](https://setiawanhennie.atlassian.net/jira/software/projects/KAN/boards/2/backlog) | Kartu harus memuat enam kriteria wajib |
| Notulen dan pembagian tugas | Belum terlampir | Gunakan template di bagian 7 |
| Rekap beban kerja per anggota | [Bagian 3](#rekap-beban-kerja-team-1) | Belum diisi |
| Persetujuan SDC untuk technology stack | [decisions.md §2](decisions.md#2-persetujuan-sdc-untuk-technology-stack) | **APPROVED** |
| Pemetaan requirement PRD | [requirements.md](requirements.md) | Tersedia |
| Hasil tes Frontend dan Backend | [testing.md §4](testing.md#4-bukti-yang-tercatat) | Unit test E3 (Frontend 61/61, Backend 54/54). Lint, typecheck, build, dan `test:e2e` `NOT VERIFIED` |
| Uji FE + BE dan viewport mobile | [testing.md §5](testing.md#5-pengujian-manual) | `NOT VERIFIED` |
| Verifikasi polling KAN-19 | [testing.md §6](testing.md#6-verifikasi-polling-kan-19) | `NOT VERIFIED` |
| Verifikasi produksi | [deployment.md §5](deployment.md#5-checklist-verifikasi-produksi) | E4: P-01, P-02, P-04, P-05, P-06, P-09. `NOT VERIFIED`: P-03, P-07, P-08 |
| Data model Backend (ERD) | [architecture.md §7](architecture.md#7-database-team-1) | Tersedia; status migrasi produksi `NOT VERIFIED` |
| Deck final dan rekaman demo | [Pitch deck final](../presentations/WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx); [bagian 6](#6-presentasi-dan-demo) | Deck tersedia. Rekaman demo belum terlampir |
| Commit final dokumentasi | Belum ditentukan | Isi setelah PR dokumentasi di-merge |

Dokumentasi dikumpulkan sebagai Markdown di repository ini. Jika reviewer meminta satu dokumen, ekspor ke PDF setelah informasi penting dilengkapi, dan pastikan tautan tetap dapat diklik.
