# Panduan Kontribusi Dokumentasi

Terakhir diperbarui: 15 Desember 2026

Panduan ini menjelaskan cara menulis dan merawat dokumentasi WeRent Team 1 di repository ini. Silakan membacanya sebelum membuka Pull Request dokumentasi.

## 1. Tujuan dokumentasi

We-Rent-Docs adalah deliverable proyek untuk ditinjau SDC. Dokumentasi ini harus menjawab enam hal dengan jujur:

1. Apa yang diminta dari Team 1.
2. Apa yang diputuskan tim.
3. Apa yang benar-benar diimplementasikan.
4. Bagaimana pengujiannya dan apa buktinya.
5. Bagaimana aplikasi di-deploy.
6. Apa yang belum selesai atau belum terverifikasi.

## 2. Kepemilikan dokumen

| Repository | Pemilik isi |
|---|---|
| [We-Rent-Docs](https://github.com/Kijang-Lari/We-Rent-Docs) | Requirement, keputusan, arsitektur lintas repository, status proyek, bukti, dan navigasi |
| [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) | Dokumentasi API, database, ERD, dan setup Backend |
| [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) | README Frontend, konfigurasi environment, dan dokumentasi khusus Frontend |

Prinsipnya: **ringkas, lalu tautkan ke sumber.** Jika detail implementasi sudah ada di repository aplikasi, cukup tulis ringkasannya di sini dan tautkan ke dokumen aslinya, agar tidak ada dua salinan yang perlu dirawat. Saat menautkan file yang belum ada di `main`, sebutkan nama branch-nya.

Konvensi tautan dan isi repository:

- Gunakan tautan Markdown relatif untuk dokumen di dalam repository ini, misalnya `[Arsitektur](docs/architecture.md)`.
- Gunakan URL GitHub lengkap saat menautkan file di repository Frontend atau Backend, misalnya `https://github.com/Kijang-Lari/We-Rent-Backend/blob/main/docs/api.md`.
- Repository ini hanya berisi dokumentasi. Source code aplikasi, `node_modules`, `.next`, `dist`, dan hasil build lainnya tidak disalin ke sini.

## 3. Peran

| Peran | Orang | Tanggung jawab |
|---|---|---|
| Koordinator dokumentasi | Rio dan Hennie | Struktur, kejelasan tulisan, konsistensi, pemeliharaan, pelacakan, dan review PR dokumentasi |
| Reviewer teknis Backend | Kevin Langga (Lead Backend) | Akurasi isi Backend |
| Reviewer teknis Frontend | Anton (Lead Frontend) | Akurasi isi Frontend |

Koordinator dokumentasi tidak otomatis menjadi pemilik keputusan produk atau teknis. Jika pengambil keputusan belum diketahui, tuliskan perannya dan tandai *belum dikonfirmasi*. Nama, persetujuan, dan tanggung jawab hanya dicatat jika sudah dikonfirmasi.

Daftar lengkap anggota Team 1 ada di [README](README.md#tim).

## 4. Sumber kebenaran

| Jenis informasi | Sumber kebenaran |
|---|---|
| Requirement tugas | PRD dan implementation brief di `docs/reference/` |
| Keputusan tim | Bukti keputusan (presentasi, catatan rapat, komentar PR) yang ditautkan di [decisions.md](docs/decisions.md) |
| Implementasi Backend | Kode di repository Backend |
| Implementasi Frontend | Kode di repository Frontend |
| Hasil tes | Catatan run tes dengan commit, tanggal, dan penguji |
| Status produksi | Pemeriksaan pada URL produksi dengan commit yang ter-deploy |

Jika implementasi berbeda dari rencana, tulis perbedaannya dengan jelas. **Implementasi tidak berarti disetujui.** Jangan mengubah deviasi menjadi keputusan tanpa bukti persetujuan. Usulan dalam dokumen lama tetap usulan.

## 5. Level bukti

Setiap level membutuhkan buktinya sendiri. Level yang lebih tinggi tidak otomatis berlaku karena level yang lebih rendah terpenuhi.

| Level | Arti | Wajib dicantumkan |
|---|---|---|
| **E1** Didokumentasikan | Tertulis di dokumen atau dilaporkan anggota tim | Sumber dokumen atau siapa yang melaporkan |
| **E2** Diperiksa di kode | Dibaca langsung di source code | Repository, branch, commit, dan path file |
| **E3** Diuji | Ada hasil run tes | Perintah, commit, tanggal, penguji, dan hasil |
| **E4** Terverifikasi di produksi | Dicek pada sistem live | Commit yang ter-deploy, tanggal, penguji, dan bukti (screenshot atau output) |

Aturan penting:

- Klaim yang diperiksa di feature branch tidak boleh ditulis sebagai terverifikasi di `main` atau di produksi.
- Unit test tidak membuktikan integrasi Frontend dan Backend.
- Deployment yang berhasil tidak membuktikan Frontend terhubung ke Backend.
- Jangan pernah mengarang commit ID, tanggal, hasil tes, status deployment, atau persetujuan.

## 6. Label status

| Label | Kapan dipakai |
|---|---|
| `NOT VERIFIED` | Klaim ada, tetapi bukti untuk level yang dimaksud belum ada |
| `NOT IMPLEMENTED` | Tidak ada di kode |
| `PENDING DECISION` | Menunggu keputusan dari orang yang berwenang dan keputusannya berpengaruh nyata pada proyek |
| `E1`–`E4` | Level bukti yang sudah terpenuhi, beserta buktinya |

**Label di dokumen arsip.** Dokumen di `docs/archive/` masih memakai label lama, seperti `PERLU KONFIRMASI`, `PERLU DIISI`, `PENDING`, dan `TERBUKA`. Dokumen arsip disimpan tanpa perubahan sebagai catatan sejarah, jadi labelnya tidak diganti dan tidak mencerminkan status saat ini. Dokumen kerja lama yang isinya sudah dipindahkan ke dokumentasi sekarang tidak dipertahankan; versi sebelumnya tetap tersedia di riwayat Git. Dokumentasi aktif hanya memakai label di tabel di atas.

## 7. Bahasa

- Bahasa utama: **Bahasa Indonesia**.
- Istilah teknis yang lazim tetap dalam bahasa Inggris. Jangan membuat padanan yang janggal.
- Kode, route API, environment variable, nama file, perintah, dan identifier lain ditulis dalam backtick dan tidak diterjemahkan.
- Dokumentasi di repository Frontend dan Backend tetap memakai bahasanya masing-masing.
- Nama file baru: bahasa Inggris, huruf kecil, kebab-case.

Glosarium istilah yang tetap dalam bahasa Inggris:

| Istilah | Arti dalam proyek ini |
|---|---|
| review summary | Respons agregat berisi jumlah review dan ringkasan fitting |
| fit feedback | Jawaban kecocokan ukuran pada satu review: `RUNS_SMALL`, `TRUE_TO_SIZE`, atau `RUNS_LARGE` |
| overall fit | Kesimpulan fitting dari kategori terbanyak, `MIXED` jika seri |
| endpoint, request, response | Istilah API standar |
| polling | Frontend meminta review summary secara berkala |
| SSE (Server-Sent Events) | Backend mengirim notifikasi melalui koneksi terbuka |
| proxy | Rewrite Next.js dari `/api/backend` ke Backend |
| mock mode | Frontend memakai data contoh tanpa Backend |
| seed | Data demo yang dimasukkan ke database |
| branch, commit, Pull Request (PR) | Istilah Git standar |
| env var | Environment variable |

## 8. Gaya penulisan

- Gunakan bahasa yang jelas, natural, dan mudah dipahami oleh anggota tim maupun pembaca baru.
- Sesuaikan tingkat detail dengan kebutuhan setiap topik. Informasi teknis, konteks, dan penjelasan penting tetap disertakan agar dokumentasi akurat dan mudah digunakan.
- Jaga konsistensi istilah, nama fitur, endpoint, dan komponen teknis di seluruh dokumentasi.
- Utamakan penyampaian yang profesional, kolaboratif, dan mudah diikuti.

## 9. Menjaga dokumentasi tetap rapi

- Sebuah informasi sebaiknya ditulis di satu tempat, lalu dokumen lain menautkannya. Dengan begitu, pembaruan cukup dilakukan sekali.
- [README](README.md) memuat ringkasan status proyek. Catatan bukti yang rinci, seperti hasil tes dan checklist produksi, berada di [testing.md](docs/testing.md) dan [deployment.md](docs/deployment.md). Saat status berubah, perbarui keduanya.
- Catatan proses pemeriksaan (misalnya "dicek pada clone lokal tanggal…") lebih cocok ditulis di deskripsi PR daripada di dokumen.
- Bedakan rencana, pekerjaan yang selesai, dan pekerjaan yang terbukti. Gantt adalah rencana, bukan bukti penyelesaian.
- Catatan sejarah, seperti dokumen arsip dan Gantt asli, dibiarkan sesuai aslinya dan tidak disesuaikan dengan keadaan sekarang.

## 10. Keamanan

- Jangan commit `.env`, connection string, password, API key, token, atau host database.
- Untuk environment variable, cukup tulis namanya. Ambil nama dari `.env.example` di repository aplikasi.
- Jangan menyertakan data pribadi di bukti pengujian.
- Output `prisma migrate status` mencetak host database. Hapus baris itu sebelum dibagikan.

## 11. Checklist Pull Request dokumentasi

- [ ] Judul memakai Conventional Commits, misalnya `docs: update deployment checklist`.
- [ ] Deskripsi PR menjelaskan apa yang berubah dan alasannya.
- [ ] Jika file dipindahkan, digabung, atau dihapus: sertakan tabel pemetaan bagian lama ke bagian baru.
- [ ] Tautan relatif dan anchor sudah dicek.
- [ ] Setiap klaim teknis penting punya sumber dan level bukti.
- [ ] Tidak ada secret atau data pribadi.
- [ ] Isi Backend direview Kevin Langga; isi Frontend direview Anton.
- [ ] Ringkasan status di README dan catatan bukti terkait diperbarui jika status berubah.
