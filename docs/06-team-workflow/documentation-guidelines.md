# Panduan Dokumentasi

Terakhir diperbarui: 15 Desember 2026

> Nama file sebelumnya: `panduan-dokumentasi.md` (diganti nama pada 15 Desember 2026 sesuai konvensi nama file).
Terakhir diperbarui: 15 Desember 2026

> Nama file sebelumnya: `panduan-dokumentasi.md` (diganti nama pada 15 Desember 2026 sesuai konvensi nama file).

Aturan sederhana agar repository dokumentasi tetap rapi, akurat, dan dapat ditelusuri.

## 1. Pembagian repository

| Repository | Isi |
|---|---|
| [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs) | Dokumentasi pusat: requirement, rencana, keputusan, arsitektur, ringkasan implementasi, integrasi, pengujian, deployment, submission |
| [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) | Source code Frontend dan dokumentasi teknis yang melekat pada kode |
| [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) | Source code Backend dan dokumentasi teknis yang melekat pada kode (API, database) |

- Jangan menyalin source code, `node_modules`, `.next`, `dist`, atau file hasil build ke repository dokumentasi.
- Ringkas detail implementasi, lalu tautkan ke file di repository aplikasi.
- Saat menautkan file yang belum di-merge, sebutkan branch-nya secara eksplisit. Jangan menautkan ke `main` jika file belum ada di `main`.

## 2. Hierarki dokumen

Bedakan jenis informasi berikut dan jangan mencampurnya dalam satu klaim:

1. **Requirement asli**: PRD dan implementation brief (`docs/01-project-overview/`).
2. **Spesifikasi teknis yang disepakati**: Merged Implementation Specification (`docs/04-technical-design/`).
3. **Keputusan arsitektur dan teknologi**: `docs/05-decisions/`.
4. **Implementasi aktual**: `docs/07-frontend/`, `docs/08-backend/`.
5. **Kontrak integrasi**: `docs/04-technical-design/frontend-backend-integration.md`.
5. **Kontrak integrasi**: `docs/04-technical-design/frontend-backend-integration.md`.
6. **Bukti pengujian**: `docs/09-testing/`.
7. **Status deployment produksi**: `docs/10-deployment-and-submission/deployment-and-production-verification.md`.
8. **Bukti submission final**: `docs/10-deployment-and-submission/deliverables-and-submission.md`.
7. **Status deployment produksi**: `docs/10-deployment-and-submission/deployment-and-production-verification.md`.
8. **Bukti submission final**: `docs/10-deployment-and-submission/deliverables-and-submission.md`.

Dokumen lama yang sudah digantikan dipindahkan ke `docs/archive/` dengan catatan historis. Isinya tidak diubah dan tidak dihapus.

## 3. Label status

| Label | Kapan dipakai |
|---|---|
| `IMPLEMENTED` | Ada di source code pada branch yang disebutkan |
| `TESTED` | Ada hasil tes yang tercatat (tanggal, commit, output) |
| `DEPLOYED` | Berjalan di URL yang dapat diakses |
| `VERIFIED` | Dicek dengan bukti yang dapat ditelusuri (commit, PR, output tes, screenshot, atau rekaman) |
| `PERLU KONFIRMASI` | Rencana dan implementasi berbeda, atau ada dua sumber yang bertentangan |
| `PERLU DIISI` | Informasi atau bukti belum tersedia |
| `PENDING` | Pemeriksaan sudah direncanakan tetapi belum dilakukan |
| `NOT VERIFIED` | Klaim ada, tetapi belum ada bukti |

Aturan:

- Unit test atau pengecekan endpoint tidak membuktikan pengujian integrasi penuh.
- Fitur mock tidak boleh ditulis sebagai fitur yang terhubung ke Backend.
- Jangan menulis persetujuan SDC, hasil meeting, atau pembagian tugas tanpa bukti.
- Jangan menghapus label `PERLU DIISI`, `PENDING`, `NOT VERIFIED`, atau `PERLU KONFIRMASI` sebelum buktinya ditambahkan.

## 4. Penulisan

### 4.1 Konvensi bahasa

| Aspek | Aturan |
|---|---|
| Nama file dan folder | Bahasa Inggris, huruf kecil, kebab-case. Contoh: `frontend-guide.md`, `backend-testing.md`, `deployment-and-production-verification.md`. Hindari kata bahasa Indonesia pada nama file atau folder yang baru dibuat atau diganti namanya. |
| Isi dokumen | Bahasa Indonesia sebagai bahasa utama untuk penjelasan, instruksi, keputusan, dan status proyek. |
| Istilah teknis | Pertahankan istilah teknis bahasa Inggris yang lazim, misalnya API, endpoint, database, migration, deployment, polling, SSE, frontend, backend, repository, branch, commit, pull request. Jangan membuat padanan bahasa Indonesia yang janggal. |
| Identifier | Kode, route API, environment variable, nama class, nama function, perintah, dan identifier lain tidak diubah atau diterjemahkan. |
| Satu bahasa per dokumen | Setiap dokumen ditulis terutama dalam satu bahasa. Jangan menyimpan versi bahasa Indonesia dan bahasa Inggris dari informasi yang sama. |
| Konten bahasa Inggris yang ada | Boleh tetap dalam bahasa Inggris jika berupa referensi teknis atau snapshot historis. Jangan menerjemahkannya secara otomatis. |

Nama yang belum mengikuti konvensi (misalnya file `Team1-*.md`, dan file presentasi atau PDF dengan judul bahasa Indonesia) tidak diganti secara massal. Folder `10-deployment-dan-submission/` sudah diganti nama menjadi `10-deployment-and-submission/` pada 15 Desember 2026. Ganti namanya hanya dalam perubahan yang memang mencakup file tersebut, dan perbarui semua tautan yang merujuknya.

### 4.2 Snapshot dan sumber kebenaran

- Untuk setiap topik, harus jelas dokumen mana yang kanonis (sumber kebenaran). Daftar dokumen kanonis ada di [README](../../README.md) bagian 3.
- Salinan dokumen dari repository aplikasi (snapshot) wajib diberi header yang menyebut repository sumber, path file sumber, branch atau commit sumber jika dapat diverifikasi, dan tanggal snapshot. Header juga menyatakan bahwa file sumber yang berlaku jika terjadi perbedaan.
- Jika dokumen diganti nama atau dipindahkan, tambahkan catatan singkat tentang path lamanya dan hapus salinan lama agar tidak ada duplikat.

### 4.3 Format
- Mulai dokumen dengan satu judul `#`, lalu gunakan `##` dan `###` secara berurutan.
- Tambahkan baris `Terakhir diperbarui: <tanggal>` pada dokumen yang berisi status.
- Tautkan dokumen terkait. Jangan menyalin isi yang sama ke beberapa tempat.
- Gunakan tautan relatif untuk file di repository ini dan URL GitHub lengkap untuk file di repository aplikasi.

## 5. Keamanan

- Jangan commit `.env`, connection string, password, API key, token, atau host database.
- Untuk environment variable, cukup tulis nama variabelnya. Ambil nama dari `.env.example`.
- Jangan sertakan data pribadi pengguna atau anggota tim di bukti pengujian.
- Bagikan credential melalui kanal aman yang disepakati tim, bukan melalui repository atau chat grup.

## 6. Alur perubahan

1. Buat branch, misalnya `docs/update-deployment-status`.
2. Ubah dokumen terkait dan periksa tautan relatif.
3. Commit dengan Conventional Commits, misalnya `docs: update deployment verification status`.
4. Buka Pull Request ke `main` dan minta review dari anggota tim lain.
5. Cantumkan bukti (commit, PR aplikasi, output tes, URL deployment) di dokumen atau deskripsi PR.

Jika perubahan kode di repository aplikasi memengaruhi API, environment, arsitektur, atau status fitur, perbarui dokumentasi terkait di repository ini.
