# Keputusan Team 1

Terakhir diperbarui: 18 Desember 2026

Dokumen ini memisahkan tiga hal yang mudah tercampur:

1. **Keputusan tim**: keputusan yang punya bukti, terutama yang dipresentasikan Team 1.
2. **Log keputusan historis**: daftar keputusan dan asumsi dari dokumen kerja, dengan status aslinya.
3. **Deviasi implementasi**: bagian kode yang berbeda dari keputusan atau rencana.

Implementasi tidak berarti disetujui. Deviasi tetap dicatat sebagai deviasi sampai ada bukti persetujuan.

## 1. Keputusan tim

Sumber utama: [presentasi Team 1](reference/Team1-Project-Presentation.pdf) halaman 9 ("Sudah diputuskan") dan dokumen keputusan teknis Team 1.

| ID | Keputusan | Isi | Alasan | Sumber |
|---|---|---|---|---|
| D-01 | Polyrepo | Frontend, Backend, dan dokumentasi berada di repository terpisah | Dependency, workflow, testing, dan deployment FE dan BE berbeda; FE dan BE dapat deploy secara independen | Presentasi hlm. 9; dokumen kerja Frontend |
| D-02 | Polling setiap 10 detik | Frontend meminta review summary secara berkala dari endpoint yang sama. Interval dapat diatur lewat env. Pembaruan dapat tertunda sekitar 10 detik | Cukup satu endpoint GET; tidak bergantung pada fitur pembuatan review; aman dari koneksi panjang yang diputus hosting | Presentasi hlm. 7 dan 9 |
| D-03 | Kontrak API versi Frontend | `GET /products/:productId/review-summary` mengembalikan `reviewCount`, `fitSummary.totalResponses`, `fitSummary.overallFit`, dan `fitSummary.distribution` berisi `runsSmall`, `trueToSize`, `runsLarge`. Setiap kategori punya `count` dan `percentage`. Contoh presentasi memakai persentase bulat (15/70/15) | Kontrak disepakati mengikuti kebutuhan tampilan Frontend | Presentasi hlm. 5 dan 9 |
| D-04 | Seri → `MIXED` | Jika dua kategori atau lebih sama-sama tertinggi, `overallFit = "MIXED"` dan UI menampilkan "Mixed fit reviews". Distribusi tetap ditampilkan. Tidak ada field `status` | Kondisi cukup dibaca dari `overallFit` dan `totalResponses` | Presentasi hlm. 8 dan 9 |
| D-05 | Fit feedback opsional | `fitFeedback` boleh kosong (nullable). Review tanpa fit feedback tetap dihitung di `reviewCount`, tetapi tidak masuk distribusi | Tidak semua reviewer mengisi fitting | Presentasi hlm. 6 dan 9 |
| D-06 | Pembagian tanggung jawab | Backend menghitung review count, mengagregasi fit feedback, menghitung count dan persentase, serta selalu mengirim agregat terbaru. Frontend menampilkan count, label fit, distribusi, state loading/error/kosong, dan melakukan polling | "Backend = sumber perhitungan, Frontend = sumber tampilan" | Presentasi hlm. 3 |

Deviasi terhadap D-02 dan D-03 tercatat di [bagian 4](#4-deviasi-implementasi).

## 2. Persetujuan SDC untuk technology stack

**Status: APPROVED.**

Sumber: Konfirmasi Team 1, 15 Desember 2026, bahwa SDC menyetujui technology stack yang dipresentasikan dalam [Team1-Project-Presentation.pdf](reference/Team1-Project-Presentation.pdf).

15 Desember 2026 adalah tanggal konfirmasi tersebut, **bukan** tanggal persetujuan SDC. Tanggal persetujuan dan nama approver tidak terdokumentasi.

Stack yang dipresentasikan (hlm. 4):

| Bagian | Teknologi |
|---|---|
| Frontend | Next.js, React, Tailwind |
| Backend | NestJS, Prisma, PostgreSQL |

Stack yang dipakai dalam kode, termasuk library tambahan, dijelaskan di [architecture.md](architecture.md#2-technology-stack). Persetujuan di atas berlaku untuk stack yang dipresentasikan; dokumen ini tidak mengklaim persetujuan terpisah untuk setiap library tambahan.

## 3. Log keputusan historis

Log ini berasal dari [Merged Implementation Specification](archive/Team1-Merged-Implementation-Specification.md) §2 (6 Desember 2026). Kolom **Status asli** tidak diubah. Kolom **Keadaan sekarang** hanya mencatat apa yang terlihat di kode atau dokumen lain, bukan persetujuan baru.

| No | Topik | Keputusan (asli) | Status asli | Keadaan sekarang |
|---|---|---|---|---|
| 1 | Struktur repository | Polyrepo (FE dan BE terpisah) | FINAL | Diterapkan; lihat D-01 |
| 2 | Real-time | Polling; `refetchInterval` default 10 detik, bisa diatur lewat env | FINAL | Diterapkan; SSE juga aktif di produksi, berjalan bersamaan dengan polling (D-V3) |
| 3 | Endpoint | `GET /products/:productId/review-summary` | FINAL | Diterapkan (E2) |
| 4 | Nama field response | `reviewCount`, `fitSummary.totalResponses`, `fitSummary.distribution` | FINAL | Diterapkan; key di dalam `distribution` berbeda (D-V1) |
| 5 | Tie | `overallFit: "MIXED"`, UI menampilkan "Mixed fit reviews". Tidak ada field `status`. | FINAL | Diterapkan (E2) |
| 6 | Data fitting kosong | `totalResponses = 0` dan `overallFit = null` → UI menampilkan CTA customer support | FINAL | Diterapkan (E2) |
| 7 | Review kosong | `reviewCount = 0` → UI menampilkan "Be the first to review" | FINAL | Diterapkan (E2) |
| 8 | Format persentase | Bilangan bulat (`15`, `70`) | FINAL | Berbeda: dua desimal (D-V2) |
| 9 | Update count | Backend selalu mengirim agregat terbaru, bukan `+1` | FINAL | Diterapkan (E2) |
| 10 | Arsitektur Backend | Controller → Service → Repository → PrismaService → PostgreSQL (satu repository saja) | FINAL | Diterapkan (E2) |
| 11 | Database engine | PostgreSQL | FINAL | Diterapkan (E2) |
| 12 | Fit feedback | Nullable (opsional) | ASUMSI | Diterapkan (E2) dan dipresentasikan sebagai keputusan D-05 |
| 13 | Review yang dihitung | Hanya review yang tampil ke pengguna; cek schema untuk status moderasi atau `deletedAt` | ASUMSI | Skema Team 1 tidak punya status moderasi atau `deletedAt`; semua baris `Review` dihitung (E2) |
| 14 | Minimum jumlah respons | Tidak ada threshold | FINAL | Diterapkan (E2) |
| 15 | Git | `main` stabil, branch per task, PR wajib, Conventional Commits, minimal 1 approval | FINAL | Aturan kerja; kepatuhan riwayat commit belum diaudit (`NOT VERIFIED`) |
| 16 | Stack Frontend | Next.js, React, TypeScript, Tailwind, `fetch`, TanStack Query, Jest + RTL, Playwright | FINAL (perlu persetujuan SDC) | Stack yang dipresentasikan: APPROVED (bagian 2). Pengujian memakai Vitest, tanpa Playwright (D-V5) |
| 17 | Provider database | Supabase dapat dipakai | ASUMSI | Supabase dipakai menurut dokumentasi Backend (E1) |
| 18 | URL customer support | Env var `NEXT_PUBLIC_CUSTOMER_SUPPORT_URL`, isi placeholder dulu | TERBUKA | Diimplementasikan sebagai formulir Formspree (D-V6) |
| 19 | PIC fitur pembuatan review | Belum ditetapkan; gunakan data seed untuk demo | TERBUKA | Pembuatan review di luar scope Team 1 ([requirements.md §3.2](requirements.md#32-di-luar-scope)). Data review berasal dari seed (E2) |
| 20 | Model `Review` dipakai bersama Team 2 | Periksa repository; jangan membuat tabel `Review` kedua | TERBUKA | Team 1 merancang dan menjalankan database sendiri (konfirmasi tim, 15 Desember 2026). Skema berisi tabel Team 1 saja (E2) |
| 21 | Platform deployment Backend | Belum ditentukan | TERBUKA | Render (E1, dokumentasi Backend) |
| 22 | Persetujuan SDC untuk stack | Belum ada | TERBUKA | APPROVED (bagian 2) |

## 4. Deviasi implementasi

Perbedaan berikut ada di kode tetapi tidak memiliki catatan persetujuan. Ditulis apa adanya, tanpa menganggapnya disetujui.

| ID | Keputusan atau rencana | Implementasi | Dampak |
|---|---|---|---|
| D-V1 | Key distribusi `runsSmall`, `trueToSize`, `runsLarge` (D-03) | Backend mengirim `RUNS_SMALL`, `TRUE_TO_SIZE`, `RUNS_LARGE`. Frontend mengubahnya ke camelCase melalui `normalizeReviewSummary` | Berfungsi melalui adapter Frontend; kontrak tertulis tidak sama dengan respons Backend |
| D-V2 | Persentase bulat (log #8, OF-03, contoh D-03) | Dua desimal dengan metode *largest remainder*; total selalu tepat 100.00 jika ada respons | UI menampilkan nilai apa adanya, misalnya "16.67%" |
| D-V3 | Polling; SSE tidak dipakai (D-02) | Polling dan SSE berjalan bersamaan. Backend mengirim event setelah review dibuat atau diubah (E2, Backend `main` `e496605`); event memicu Frontend mengambil ulang review summary. Produksi memakai `NEXT_PUBLIC_REALTIME_MODE=sse` (laporan tim, 18 Desember 2026) | Pembaruan tanpa reload terverifikasi di produksi saat kedua mekanisme aktif (P-06, P-09 di [deployment.md](deployment.md#5-checklist-verifikasi-produksi)). Belum ada catatan persetujuan untuk mengubah D-02. Rencana menjadikan SSE mekanisme utama dengan polling hanya saat SSE terputus belum diimplementasikan |
| D-V4 | Rancangan upgrade SSE di `GET /products/:productId/review-events` (Merged Spec §11.4) | Backend dan Frontend sama-sama memakai `GET /products/:productId/review-summary/events` | Endpoint ini yang dipakai di produksi |
| D-V5 | Jest + React Testing Library + Playwright (log #16) | Frontend memakai Vitest + Testing Library. Tidak ada Playwright atau tes E2E otomatis | Pengujian integrasi FE + BE hanya manual |
| D-V6 | `NEXT_PUBLIC_CUSTOMER_SUPPORT_URL` berisi URL (log #18) | Formulir yang dikirim ke Formspree melalui `NEXT_PUBLIC_FORMSPREE_ENDPOINT` | CTA berupa formulir, bukan tautan |

Bukti kode untuk setiap baris ada di [architecture.md](architecture.md).

## 5. Bukan keputusan tim

Beberapa perilaku database berasal dari nilai default Prisma, bukan dari pilihan tim yang tertulis. Perilaku ini dicatat sebagai **implementasi saat ini** di [architecture.md §7](architecture.md#7-database-team-1): format `id` (UUID dibuat Prisma, kolom `TEXT`), `ON DELETE RESTRICT` pada relasi `Review` → `Product`, dan tipe `TIMESTAMP(3)` tanpa zona waktu untuk `createdAt`.

## 6. Keputusan tertunda

Tidak ada keputusan tertunda yang berpengaruh besar pada proyek. Jika muncul, catat di tabel status [README](../README.md) dengan label `PENDING DECISION`, beserta pemilik keputusannya.
