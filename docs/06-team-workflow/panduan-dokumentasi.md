# Panduan Dokumentasi

Terakhir diperbarui: 14 Desember 2026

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
5. **Kontrak integrasi**: `docs/04-technical-design/integrasi-frontend-backend.md`.
6. **Bukti pengujian**: `docs/09-testing/`.
7. **Status deployment produksi**: `docs/10-deployment-dan-submission/`.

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

- Gunakan Bahasa Indonesia sebagai bahasa utama. Istilah teknis, nama framework, nama API, perintah, kode, nama file, dan environment variable tetap dalam bahasa Inggris.
- Nama file deskriptif dengan huruf kecil dan tanda hubung, misalnya `pengujian-backend.md`. Nama file lama tidak perlu diganti hanya untuk mengikuti aturan ini.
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
