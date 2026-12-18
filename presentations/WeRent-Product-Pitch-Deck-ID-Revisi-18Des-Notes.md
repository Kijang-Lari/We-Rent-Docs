# Catatan Pitch Deck Final WeRent

Terakhir diperbarui: 18 Desember 2026

Catatan ini mendampingi [`WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx`](WeRent-Product-Pitch-Deck-ID-Revisi-18Des.pptx), pitch deck final Team 1 yang sudah disetujui. File PPTX adalah sumber kebenaran untuk isi presentasi; catatan ini menjelaskan isi, cara menyampaikan, sumber, dan batas setiap klaim.

| | |
|---|---|
| Judul | WeRent: Product Pitch, Desember 2026 |
| Bahasa | Bahasa Indonesia; istilah teknis tetap dalam bahasa Inggris |
| Jumlah slide | 14, semuanya memiliki speaker notes |
| Status teknis | Per verifikasi produksi Team 1, 18 Desember 2026 |
| Versi sebelumnya | [`WeRent-Product-Pitch-Deck-ID.pptx`](WeRent-Product-Pitch-Deck-ID.pptx) (17 Desember 2026). Status real-time di dalamnya sudah tidak berlaku |
| Versi bahasa Inggris | Tidak disertakan di repository ini dan tidak diperbarui dengan status 18 Desember 2026 |

Speaker notes di dalam PPTX adalah naskah utama untuk presenter. Catatan ini merangkumnya dan menambahkan konteks untuk tim.

## 1. Prinsip bahasa

- Bahasa Indonesia sebagai bahasa utama, dengan gaya profesional yang tetap natural saat diucapkan.
- Istilah teknis tetap dalam bahasa Inggris, misalnya Frontend, Backend, Product Detail Page, Overall Fitting, Review Count, API, REST, SSE, polling, endpoint, seed, mock, production.
- Label UI asli tidak diterjemahkan: "Be the first to review", "Runs small", "True to size", "Runs large", "Mixed fit", "ADD".
- Endpoint, nama repository, nama file, hash commit, dan URL tidak diubah.
- Kutipan user story di slide 4 adalah terjemahan; teks aslinya berbahasa Inggris di PRD.
- Pengecualian yang disengaja tim: subjudul slide 1 dan teks penutup slide 13 (lihat [bagian 9](#9-change-log)).

## 2. Panduan per slide

### Slide 1 — Pembuka

- **Di slide:** "PRODUCT PITCH · DESEMBER 2026", judul "WeRent", subjudul "Team 1 – Kijang Lari.", value proposition "Review Count dan informasi ukuran tampil tepat di tempat keputusan sewa dibuat: Product Detail Page.", baris "Team 1 · Number of Reviews & Overall Fitting · RevoU". Latar foto produk demo bertone hijau dan screenshot Product Detail Page di production.
- **Sampaikan:** WeRent membantu calon penyewa memutuskan dengan yakin karena mereka bisa melihat berapa orang yang sudah memberi review dan bagaimana ukuran outfit-nya.
- **Batas klaim:** produk di screenshot adalah data seed demo dari Backend (deskripsinya diawali "Demo product"), bukan inventaris nyata.

### Slide 2 — Masalah

- **Di slide:** "Calon penyewa sulit menilai kualitas dan ukuran". Callout 48 partisipan survei dan wawancara PRD, dan empat kartu masalah: kualitas tidak pasti, deskripsi kurang akurat, sulit dinilai online, alur sewa rumit.
- **Sampaikan:** hambatan utamanya adalah kepastian. Slide menampilkan empat dari tujuh masalah di PRD.
- **Batas klaim:** tidak ada data penggunaan atau data pasar WeRent. Jangan menambahkan angka tanpa sumber dari tim.

### Slide 3 — Solusi

- **Di slide:** "Social proof dan panduan ukuran di halaman produk". Tiga pilar: Review Count, Overall Fitting, bantuan ukuran. Prinsip "Backend menghitung, Frontend menampilkan".
- **Sampaikan:** Team 1 mengerjakan dua user story di Product Detail Page, ditambah formulir bantuan ukuran sebagai CTA saat data fitting belum ada.
- **Batas klaim:** "Be the first to review" sudah diimplementasikan dan diuji di unit test, tetapi tidak bisa didemokan live karena semua produk di production sudah punya review.

### Slide 4 — Target pengguna

- **Di slide:** tiga persona: Si pembanding (Review Count), Si peduli ukuran (Overall Fitting), Tim support WeRent (formulir bantuan ukuran). Callout bahwa segmen, demografi, dan ukuran pasar perlu input tim.
- **Sampaikan:** persona diambil dari user story PRD dan implementation brief. Aplikasi dibuat sebagai web mobile sesuai brief.

### Slide 5 — Cara kerja

- **Di slide:** "Dari halaman produk sampai keputusan sewa yang yakin". Lima langkah: buka produk, lihat Review Count, cek Overall Fitting, tanya support, sewa outfit (digambar putus-putus). Bagian "Di balik layar": review tersimpan, Backend mengagregasi, halaman update sendiri lewat "SSE + polling ~10 detik, tanpa reload manual".
- **Sampaikan:** tombol ADD dinonaktifkan dan checkout belum dibuat. Di screenshot tombol ADD tetap berwarna emas karena CSS hanya mengubah kursor, jadi tegaskan secara lisan bahwa tombol itu tidak bisa diklik.
- **Batas klaim:** SSE dan polling aktif bersamaan; polling bukan hanya cadangan.

### Slide 6 — Pengalaman produk

- **Di slide:** "Mobile-first, fokus pada keputusan sewa". Dua screenshot PRODUCTION (halaman produk; preview review dan fit) dan satu screenshot DEMO MODE (halaman review).
- **Sampaikan:** di Demo Mode judulnya "Reviews (24)" karena 24 adalah total demo yang di-hardcode, sedangkan hanya ada 7 kartu contoh. Rating 3.8, kartu, filter, dan like adalah data contoh; like hanya tersimpan di browser.
- **Batas klaim:** di production halaman review menampilkan ringkasan fit dan "Review details are currently unavailable". Teks review dan rating adalah scope Team 2.

### Slide 7 — Fitur utama: Overall Fitting

- **Di slide:** tiga kondisi: mayoritas jelas, seri menjadi Mixed fit, tanpa data fit menampilkan CTA support. Tiga aturan: total persentase selalu 100.00%, semua review tetap dihitung meski tanpa fit feedback, tanpa double count.
- **Sampaikan:** `overallFit` adalah kategori dengan count tertinggi; seri menjadi `MIXED`; tanpa respons menjadi `null` dan CTA support tampil. Persentase dihitung Backend dengan metode *largest remainder* dalam satuan 0,01%.
- **Batas klaim:** screenshot berasal dari salinan lokal Backend dengan data seed. Per 18 Desember 2026 produk `…006` di production sudah memiliki 2 respons fit (Mixed fit), jadi CTA support ditunjukkan lewat screenshot ini.

### Slide 8 — Demo produk

- **Di slide:** "Live demo: review baru muncul tanpa reload". Empat langkah dan angka **11 → 12** review di production (18 Desember 2026):
  1. Buka produk `…004`: 11 review, Overall fit "True to size".
  2. Kirim satu review baru dengan feedback fit "True to size".
  3. Lihat update otomatis: tanpa reload, 12 review dan distribusi ter-update.
  4. Cek Chrome DevTools Network: `events` (eventsource, 200) dan `review-summary` sekitar setiap 10 detik.
- **Chart:** distribusi fit produk `…004` di production. Sebelum (11 review, 10 respons fit): 10 / 50 / 40%. Sesudah (12 review, 11 respons fit): 9.09 / 54.55 / 36.36%.
- **Footnote:** SSE dan polling aktif bersamaan; update tidak dikaitkan ke salah satu mekanisme saja.
- **Batas klaim:** jangan menyebut SSE saja yang memicu perubahan 11 → 12. Belum ada UI untuk menulis review; review ditambahkan lewat API (Swagger di `/docs`). Menulis review di production berarti menulis ke database produksi, jadi minta persetujuan Backend Lead dulu ([deployment.md §5](../docs/deployment.md#5-checklist-verifikasi-produksi)).

### Slide 9 — Teknologi

- **Di slide:** "Stack modern, sederhana, dengan peran yang jelas". Diagram Browser mobile → Next.js frontend (Vercel) → NestJS API (Render) → PostgreSQL (Supabase), dengan label "/api/backend proxy" dan "REST + SSE". Tiga kartu: Satu sumber data, Real-time di production, Kualitas sejak awal.
- **Sampaikan:** event SSE hanya sinyal. Frontend lalu meng-invalidate query TanStack dan mengambil ulang review summary lewat REST, jadi angka tetap berasal dari satu endpoint. Polling 10 detik tetap berjalan. Rincian di [bagian 3](#3-penjelasan-teknis).

### Slide 10 — Progres pengembangan

- **Di slide:** "Fitur inti review sudah jadi; berikutnya alur transaksi". Tiga kolom:
  - **Sudah jadi & teruji:** Review Count dan "Be the first to review"; Overall fit, distribusi, Mixed fit; formulir bantuan ukuran; API daftar dan detail produk; API tulis fit review (POST/PATCH); update otomatis SSE + polling ~10 detik; live di production dengan SSE terverifikasi 18 Desember; email Formspree, cek mobile dan aksesibilitas.
  - **Optimasi berikutnya:** SSE sebagai jalur update utama; polling hanya saat SSE terputus; polling berhenti saat SSE tersambung lagi; lebih sedikit request API dan beban server.
  - **Belum dibuat:** checkout dan pembayaran; UI kirim review dan akun pengguna; daftar review dari Backend; rating bintang dan ukuran tubuh reviewer; penyimpanan like "helpful".
  - Callout: 61/61 unit test Frontend (Vitest) dan 54/54 unit test Backend (Jest).
- **Batas klaim:** kolom tengah berisi rencana, bukan fitur yang sudah ada. Unit test memakai mock dan tidak membuktikan integrasi. Email Formspree serta cek mobile dan aksesibilitas adalah laporan tim; buktinya belum terlampir di repository ini.

### Slide 11 — Roadmap produk

- **Di slide:** "Dari insight review menuju sewa end-to-end". Strip "Sudah live": Review Count, Overall Fitting, Bantuan ukuran, Update otomatis: SSE + polling. Tiga kolom:
  - **Sekarang — Lebih efisien & aman:** SSE jadi jalur utama; polling hanya saat SSE terputus lalu berhenti otomatis saat tersambung lagi; penulisan review dilindungi akun pengguna.
  - **Berikutnya — Review lebih lengkap:** form kirim review (rating, fit, ukuran tubuh); daftar review dengan filter dan urutan terbaru; vote "helpful" yang tersimpan.
  - **Nanti — Sewa end-to-end:** checkout dan pembayaran; status sewa; syarat, biaya, dan kebijakan sewa; transparansi kebersihan dan laundry.
- **Batas klaim:** semua item di tiga kolom adalah rencana. Urutan dapat berubah dan belum ada jadwal.

### Slide 12 — Tim

- **Di slide:** "Tim di Balik WeRent". Backend Team (NestJS · Prisma · PostgreSQL): Kevin Langga (Lead Backend), Fajri Pangestu, Fakhridho, Leonardus Rio. Frontend Team (Next.js · React · TanStack Query): Anton (Lead Frontend), Indira Qatrunnada, Hennie, Frans. Tanpa foto.
- **Sumber:** daftar tim di [README](../README.md#tim), dikonfirmasi tim 17 Desember 2026.

### Slide 13 — Penutup

- **Di slide:** "WERENT · TEAM 1", judul "Thank You..", tagline "WeRent – We Rent, We Return, We Repeat", tautan yang bisa diklik ke live demo (`we-rent-frontend-pi.vercel.app`), repo Frontend, dan repo Backend, serta sign-off "WeRent  Sewa outfit tanpa ragu.". Latar foto produk demo bertone hijau-emas.
- **Sampaikan:** tutup dengan terima kasih, arahkan audiens ke demo dan repository, lalu buka tanya jawab.
- **Persiapan:** Backend memakai paket gratis Render, jadi request pertama bisa lambat. Buka demo beberapa menit sebelum presentasi.

### Slide 14 — Lampiran: Sumber

- **Di slide:** PRD WeRent, dokumentasi Team 1, kode Frontend dan Backend (dengan commit), screenshot, production, test run, deck sebelumnya.
- **Catatan:** baris "Dokumentasi Team 1" merujuk We-Rent-Docs `main` `64e1a4b`, yaitu commit yang dipakai saat deck pertama disusun.

## 3. Penjelasan teknis

### Alur data

```text
Browser ── /api/backend/products/... ──▶ Next.js (Vercel) ── rewrite ──▶ NestJS (Render) ──▶ PostgreSQL (Supabase)
```

Satu endpoint, `GET /products/:productId/review-summary`, mengembalikan `reviewCount` dan ringkasan fitting. Backend menghitung; Frontend memvalidasi dan menampilkan nilai apa adanya. Rincian kontrak dan aturan agregasi ada di [architecture.md §4–5](../docs/architecture.md#4-kontrak-review-summary).

### Pembaruan otomatis: SSE dan polling

Perilaku di production per 18 Desember 2026 (kode Frontend `main` `5c4b7a5`, Backend `main` `e496605`):

1. Frontend membuka koneksi SSE ke `GET /products/:productId/review-summary/events` (melalui proxy `/api/backend`).
2. Backend memanggil `publish()` setelah review dibuat (`POST`) atau diubah (`PATCH`).
3. Event SSE membuat Frontend meng-invalidate query TanStack `['review-summary', productId]` dan mengambil ulang review summary lewat REST.
4. Polling `refetchInterval` 10 detik **tetap berjalan tanpa syarat**, juga saat SSE tersambung.
5. Reconnect memakai mekanisme bawaan `EventSource` di browser.

Karena itu SSE dan polling aktif bersamaan. Ini perilaku kode saat ini, bukan fallback. Rincian dan hal yang belum diverifikasi ada di [architecture.md §6](../docs/architecture.md#6-pembaruan-otomatis-polling-dan-sse).

Environment Frontend di Vercel (laporan tim, 18 Desember 2026):

| Variabel | Nilai |
|---|---|
| `API_BASE_URL` | `https://we-rent-backend.onrender.com` |
| `NEXT_PUBLIC_USE_MOCK_API` | `false` |
| `NEXT_PUBLIC_REALTIME_MODE` | `sse` |
| `NEXT_PUBLIC_API_BASE_URL` | `/api/backend` |
| `NEXT_PUBLIC_POLLING_INTERVAL_MS` | `10000` |

## 4. Verifikasi produksi 18 Desember 2026

Uji produksi Team 1 pada produk `…004`:

| Pemeriksaan | Hasil |
|---|---|
| Review Count | 11 → 12 setelah satu review baru, tanpa reload manual |
| Fit feedback review baru | `TRUE_TO_SIZE` |
| Overall Fit dan distribusi | Tampil benar: 10/50/40% → 9.09/54.55/36.36%, tetap True to size |
| SSE | Chrome DevTools: request `events`, tipe `eventsource`, status 200 |
| Polling | Request `review-summary` terus muncul sekitar setiap 10 detik |

Nilai sebelum dan sesudah juga terbaca langsung dari `GET /products/…004/review-summary` pada 17 Desember 2026 (11 review, 10 respons fit) dan 18 Desember 2026 (12 review, 11 respons fit).

Status lengkap checklist produksi, termasuk yang masih `NOT VERIFIED` (commit ter-deploy dan tampilan mobile), ada di [deployment.md §5](../docs/deployment.md#5-checklist-verifikasi-produksi).

## 5. Status fitur

| Status | Fitur |
|---|---|
| Diimplementasikan dan terverifikasi di produksi | Review Count; Overall Fitting dan distribusi; pembaruan review summary otomatis tanpa reload; koneksi SSE; polling 10 detik yang berjalan bersamaan dengan SSE; Frontend memakai data Backend |
| Diimplementasikan, belum dapat didemokan live | "Be the first to review" dan CTA support tanpa data fit (per 18 Desember 2026 semua produk di production punya review dan data fitting) |
| Diimplementasikan, tanpa UI | API tulis review `POST`/`PATCH`, tanpa autentikasi |
| Prototipe dengan data contoh | Halaman review dengan kartu, filter, dan like (Demo Mode) |
| Rencana optimasi, belum diimplementasikan | SSE sebagai mekanisme utama; polling hanya saat SSE terputus; polling berhenti setelah SSE tersambung kembali; lebih sedikit request API dan beban server |
| Belum dibuat | Checkout dan pembayaran, akun pengguna, UI kirim review, daftar review dari Backend, rating bintang, penyimpanan like "helpful" |

## 6. Keterbatasan yang diketahui

- SSE dan polling berjalan bersamaan, sehingga setiap halaman produk tetap mengirim request setiap 10 detik meski SSE tersambung.
- Heartbeat SSE, buffering proxy, serta skenario event duplikat dan putus-sambung belum diverifikasi di production.
- Endpoint tulis review publik tanpa autentikasi.
- Review uji 18 Desember 2026 ditulis ke database produksi dan per tanggal itu masih ada. Persetujuan dan pembersihannya belum tercatat.
- Data production sudah berbeda dari data seed. Screenshot di slide 1, 3, 6, dan 13 diambil 17 Desember 2026, jadi angka di screenshot bisa berbeda dengan live demo.
- Commit yang ter-deploy di Vercel dan Render belum tercatat di dokumentasi.

## 7. Roadmap

Ringkasan slide 11. Semua item adalah rencana tanpa jadwal.

1. **Sekarang:** SSE sebagai jalur utama dengan polling kondisional; penulisan review dilindungi akun pengguna.
2. **Berikutnya:** form kirim review (rating, fit, ukuran tubuh); daftar review dengan filter dan urutan terbaru; vote "helpful" yang tersimpan.
3. **Nanti:** checkout dan pembayaran; status sewa; syarat, biaya, dan kebijakan sewa; transparansi kebersihan dan laundry.

## 8. Sumber dan referensi

| Klaim | Sumber |
|---|---|
| Masalah, 48 partisipan riset, user story | [PRD WeRent](../docs/reference/WeRent-PRD.pdf); [requirements.md](../docs/requirements.md) |
| Aturan fit: kategori tertinggi, seri `MIXED`, tanpa data `null`, total 100.00 | [architecture.md §5](../docs/architecture.md#5-aturan-agregasi); [decisions.md](../docs/decisions.md) D-04, D-05, D-V2 |
| SSE dan polling berjalan bersamaan | [architecture.md §6](../docs/architecture.md#6-pembaruan-otomatis-polling-dan-sse); [decisions.md](../docs/decisions.md#4-deviasi-implementasi) D-V3; kode Frontend `use-review-summary.ts` dan `review-summary.events.ts`; kode Backend `reviews.service.ts` |
| Verifikasi produksi 18 Desember 2026 | [deployment.md §5](../docs/deployment.md#5-checklist-verifikasi-produksi) (P-06, P-09) |
| 61/61 dan 54/54 unit test | [testing.md §4](../docs/testing.md#4-bukti-yang-tercatat) |
| Checkout nonaktif, belum ada form review dan autentikasi | README Frontend; [architecture.md §3](../docs/architecture.md#3-gambaran-umum) |
| Stack dan hosting | [architecture.md §2](../docs/architecture.md#2-technology-stack); [decisions.md §2](../docs/decisions.md#2-persetujuan-sdc-untuk-technology-stack) |
| Nama dan peran tim | [README](../README.md#tim) |
| Tautan demo dan repository | [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend), [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend), [live demo](https://we-rent-frontend-pi.vercel.app) |
| Foto latar slide 1 dan 13 | Foto produk dari data seed demo WeRent (Unsplash, lisensi Unsplash) |

## 9. Change log

| Versi | Tanggal | Perubahan |
|---|---|---|
| 1 | 17 Desember 2026 | Deck Bahasa Indonesia pertama, diterjemahkan dari versi bahasa Inggris |
| 2 | 17 Desember 2026 | Screenshot production; status polling dan SSE diperjelas; item verifikasi diperbarui |
| 3 | 17 Desember 2026 | Slide "Tim di Balik WeRent" menggantikan slide checklist verifikasi; status yang dikonfirmasi tim dipindah ke "Sudah jadi & teruji" |
| 3a | 17 Desember 2026 | Slide 11 menjadi roadmap produk "Dari insight review menuju sewa end-to-end" |
| 3b | 18 Desember 2026 | Slide 1 dan 13 diberi foto latar; slide 13 menjadi slide penutup dengan tautan live demo dan repository yang bisa diklik |
| 4 | 18 Desember 2026 | Status real-time per verifikasi produksi: slide 5 (SSE + polling), slide 7 (notes), slide 8 (demo production 11 → 12 dan bukti DevTools), slide 9 (REST + SSE, refetch TanStack Query), slide 10 (SSE terverifikasi; kolom "Optimasi berikutnya"), slide 11 (roadmap SSE-primary), slide 14 (sumber) |
| Final | 18 Desember 2026 | Diedit tim di PowerPoint sebelum disalin ke repository: subjudul slide 1 "Sewa outfit tanpa ragu." menjadi "Team 1 – Kijang Lari."; judul slide 13 "Terima kasih." menjadi "Thank You.."; teks slide 13 "Terima kasih atas waktu Anda. Silakan coba demonya; kami senang menerima pertanyaan dan masukan." menjadi "WeRent – We Rent, We Return, We Repeat". Speaker notes tidak berubah |

## 10. Temuan QA

Pemeriksaan terhadap file di repository (18 Desember 2026):

- File terbuka normal: 14 slide, semuanya memiliki speaker notes; lolos validasi struktur file PowerPoint.
- Ke-14 slide di-render dan dicek: tidak ada teks terpotong atau keluar dari kotak.
- Data chart slide 8 tersimpan sebagai Sebelum 10/50/40 dan Sesudah 9.09/54.55/36.36, dengan label "Sebelum (11 review)" dan "Sesudah (12 review)".
- Tiga tautan di slide 13 mengarah ke URL yang benar dan dapat diklik.
- Slide dan speaker notes tidak menyebut SSE sebagai satu-satunya penyebab pembaruan 11 → 12, dan tidak menyebut optimasi polling kondisional sudah diimplementasikan.

Hal yang perlu diputuskan tim (tidak diubah di deck):

- Judul slide 13 "Thank You.." memakai dua titik.
- Judul dan tagline slide 13 berbahasa Inggris, sedangkan isi deck lainnya berbahasa Indonesia.
- Setelah subjudul slide 1 diubah, tagline "Sewa outfit tanpa ragu." hanya muncul di sign-off slide 13.

## 11. Informasi yang masih perlu input tim

**Bisnis** (tidak ditampilkan di deck):

- Model bisnis, harga, dan take rate.
- Traction, pengguna, revenue, dan partnership.
- Ukuran pasar dan segmen target.
- Ask pitch: apa yang diminta dari audiens.

**Produk dan bukti:**

- PIC dan timeline checkout serta pembayaran.
- PIC fitur kirim review (Team 2, atau dikerjakan bersama).
- Prioritas dan jadwal roadmap.
- Apakah target PRD (+30% sewa, +20% konversi, +20% retensi dan ARPU) masih berlaku. Ini target, bukan hasil.
- Commit yang ter-deploy, nama penguji, dan screenshot DevTools untuk verifikasi produksi 18 Desember 2026.
