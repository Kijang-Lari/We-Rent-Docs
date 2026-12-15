# Team 1 — Alur Kerja Pengembangan

Terakhir diperbarui: 14 Desember 2026

Dokumen ini menjelaskan usulan alur kolaborasi Git untuk WeRent Team 1. Aturan khusus dokumentasi ada di [Panduan Dokumentasi](documentation-guidelines.md).

## 1. Struktur Repository

Team 1 menggunakan tiga repository terpisah:

- [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs): dokumentasi proyek.
- [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend): aplikasi Frontend.
- [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend): aplikasi Backend.

## 2. Strategi Branch

- `main` adalah branch utama yang stabil.
- Setiap task dikerjakan di branch terpisah.
- Developer tidak melakukan commit perubahan implementasi langsung ke `main`.

Contoh nama branch:

```text
feature/review-count
feature/review-summary
feature/fit-aggregation
feature/fit-distribution
feature/review-polling
test/review-summary
fix/review-empty-state
```

## 3. Alur Pengembangan

1. Pilih task yang sudah di-assign di Jira.
2. Periksa deskripsi, prasyarat, dan acceptance criteria task tersebut.
3. Perbarui branch `main` lokal.
4. Buat branch khusus untuk task tersebut.
5. Kerjakan task.
6. Buat commit kecil dan fokus.
7. Push branch ke GitHub.
8. Buat Pull Request ke `main`.
9. Minta code review dari anggota tim lain.
10. Tindak lanjuti komentar review, lalu merge setelah disetujui.

## 4. Konvensi Commit

Team 1 menggunakan Conventional Commits.

Contoh:

```text
feat: implement review count
feat: add fitting distribution
feat: implement review summary polling
fix: handle empty fitting data
test: add aggregation unit tests
docs: update project documentation
```

## 5. Konfigurasi Environment

Setiap repository aplikasi perlu menyediakan file `.env.example`.

Aturan:

- Simpan credential asli di file environment lokal.
- Jangan commit file `.env` atau `.env.local` yang berisi secret.
- Jangan mengekspos credential database atau API key privat.
- Bagikan akses yang diperlukan melalui metode aman yang disetujui tim.

## 6. Panduan Pull Request

Setiap Pull Request sebaiknya:

- Memiliki judul yang deskriptif.
- Merujuk task Jira terkait.
- Menjelaskan perubahan yang dibuat.
- Menyertakan hasil tes yang relevan.
- Menyertakan screenshot atau rekaman singkat jika mengubah UI.
- Direview oleh anggota tim lain.
- Menyelesaikan komentar review yang wajib sebelum merge.

## 7. Pelacakan Task

Jira dipakai untuk melacak pembagian task dan progres implementasi.

Developer perlu memperbarui issue Jira masing-masing seiring progres pekerjaan.

Gantt schedule tetap menjadi acuan untuk tanggal rencana, PIC, story point, dan milestone proyek.

**Jira Board:** [Team 1 Backlog](https://setiawanhennie.atlassian.net/jira/software/projects/KAN/boards/2/backlog)

## 8. Pembaruan Dokumentasi

Jika perubahan implementasi memengaruhi kontrak API, arsitektur, konfigurasi environment, atau keputusan teknis yang sudah disepakati, perbarui dokumentasi proyek terkait dan informasikan anggota tim yang terdampak. Lihat [Panduan Dokumentasi](documentation-guidelines.md).

---

**WeRent Team 1 — Alur Kerja Pengembangan**
