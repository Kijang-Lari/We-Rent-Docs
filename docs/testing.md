# Pengujian

Terakhir diperbarui: 18 Desember 2026

Dokumen ini menjelaskan cara menguji Frontend dan Backend, skenario manual yang harus dijalankan, dan bukti yang sudah tercatat. Ringkasan status ada di tabel status [README](../README.md).

Hal yang perlu diingat:

- Keberadaan file tes bukan bukti bahwa tes lulus.
- Tes unit Frontend memakai mock dan tidak membuktikan database, Backend, deployment, atau pengiriman email.
- Tes unit Backend tidak membuktikan integrasi dengan Frontend.

## 1. Tes otomatis Frontend

Jalankan dari root repository Frontend:

```bash
npm test                      # Vitest, sekali jalan
npm run test:watch            # mode watch saat mengembangkan
npx tsc --noEmit              # pemeriksaan tipe
npm run lint
npm run build
npm run format:check
```

Untuk satu file: `npm test -- src/features/reviews/hooks/use-review-summary.test.tsx`.

File tes di `src/features/reviews/` (E2: Frontend `main` `843b0e2`):

| File | Cakupan |
|---|---|
| `components/product-page.test.tsx` | Data produk dari API, gambar gagal dimuat, retry |
| `components/backend-fitting.test.tsx` | Adaptasi fitting dari Backend, grafik kosong atau tidak valid, count tetap tampil |
| `components/fit-support.test.tsx` | Payload formulir support, status, pencegahan kirim berulang, validasi, kegagalan |
| `hooks/use-review-summary.test.tsx` | Cache dan stream bersama, event salah atau duplikat, reconnect, loading/error/nol, cleanup, polling saat `EventSource` tidak tersedia |
| `services/fit-summary.test.ts` | Kategori dominan, seri, pembulatan, dan validasi |
| `services/review-summary.service.test.ts` | Mode mock dan API, request, count nol, payload tidak valid |

Tes polling khusus `hooks/use-review-summary.polling.test.tsx` yang dirujuk prosedur KAN-19 **tidak ada** di `main` Frontend pada commit di atas. File itu ada di `main` Frontend `5c4b7a5` dan seterusnya (E2, 18 Desember 2026), sehingga ada tujuh file tes.

## 2. Tes otomatis Backend

Jalankan dari root repository Backend:

```bash
npm test           # unit test (Jest)
npm run test:cov   # dengan coverage
npm run test:e2e   # e2e, konfigurasi test/jest-e2e.json
```

File tes (E2: Backend branch `docs/add-backend-erd` `67665e1`, bukan `main`):

| File | Cakupan |
|---|---|
| `src/app.controller.spec.ts` | Respons `GET /` |
| `src/products/products.controller.spec.ts` | Default pagination, detail produk, `400` untuk ID bukan UUID, endpoint tetap publik saat header `Authorization` dikirim, routing ke review summary |
| `src/products/products.service.spec.ts` | Halaman produk dan metadata, detail produk, `404` untuk produk tidak dikenal |
| `src/reviews/fit-summary.spec.ts` | Tanpa review, satu respons, fit feedback `null` dikecualikan, urutan tidak berpengaruh, pembulatan *largest remainder* dan total 100.00 |
| `src/reviews/reviews.service.spec.ts` | Jumlah review, review tanpa fit feedback hanya masuk `reviewCount`, summary kosong, `404` |
| `src/reviews/reviews.controller.spec.ts` | Controller dan subscribe event per `productId` |
| `src/reviews/review-events.service.spec.ts` | Event per produk, isolasi antarproduk, unsubscribe, banyak listener, pembersihan |
| `src/reviews/reviews.sse.spec.ts` | Event terkirim melalui HTTP SSE saat `publish()` dipanggil dari tes |
| `test/app.e2e-spec.ts` | `GET /` (bawaan template) |

Tes SSE memanggil `publish()` langsung. Pada branch di atas, kode aplikasi tidak memanggilnya. Pada Backend `main` `e496605`, `ReviewsService` memanggil `publish()` setelah review dibuat atau diubah, dan `src/reviews/reviews.write.spec.ts` menguji endpoint tulis tersebut (E2, 18 Desember 2026). Unit test tetap tidak membuktikan event sampai ke browser; bukti produksinya P-09 di [deployment.md](deployment.md#5-checklist-verifikasi-produksi).

## 3. Rencana dan kenyataan pengujian

Rencana awal (dokumen kerja Frontend dan Merged Specification §13) mencakup component test dengan Jest dan React Testing Library, integration test, dan E2E dengan Playwright. Kenyataannya:

| Jenis | Rencana | Yang ada |
|---|---|---|
| Unit dan component Frontend | Jest + React Testing Library | Vitest + Testing Library dengan jsdom (D-V5) |
| Unit Backend | Jest | Jest |
| Integrasi FE + BE otomatis | Ada | Tidak ada. Hanya skenario manual |
| E2E browser | Playwright | Tidak ada |

## 4. Bukti yang tercatat

| Pemeriksaan | Status | Keterangan |
|---|---|---|
| `npm test` Frontend | E3 | 18 Desember 2026, Claude (asisten AI, atas permintaan tim), clone baru `main` `beb9ced` (kode aplikasi sama dengan `5c4b7a5`), `npm ci` lalu `npm test`: 7 file, 61 tes lulus. Run yang sama pada `5c4b7a5` tanggal 17 Desember 2026 juga 61/61. Angka 61 di slide 10 [presentasi Frontend](reference/WeRent-Frontend-Fitur-dan-Demo.pptx) berasal dari working tree lokal 14 Desember 2026 dan tidak diverifikasi terpisah |
| Lint, typecheck, build Frontend | `NOT VERIFIED` | Belum ada run tercatat |
| `npm test` Backend | E3 | 18 Desember 2026, Claude, clone baru `main` `e496605`, `npm ci --ignore-scripts` lalu `npm test`: 9 suite, 54 tes lulus. Prisma client memakai folder `generated/` dari working copy lokal tim, karena engine Prisma tidak dapat diunduh di lingkungan uji. Run pada 17 Desember 2026 juga 54/54 |
| `npm run test:e2e` Backend | `NOT VERIFIED` | Belum ada run tercatat |
| Skenario manual M-01 sampai M-14 | `NOT VERIFIED` | Belum ada hasil tercatat per skenario. Pemeriksaan produksi terkait M-06, M-07, dan M-14 dicatat di [deployment.md §5](deployment.md#5-checklist-verifikasi-produksi) (P-04 sampai P-06, P-09) |
| Verifikasi polling KAN-19 | `NOT VERIFIED` | Prosedur di [bagian 6](#6-verifikasi-polling-kan-19) belum dijalankan di lingkungan testing. Pembaruan tanpa reload di produksi sudah terverifikasi (P-06), tetapi saat itu SSE juga aktif, sedangkan KAN-19 menguji polling saja |
| Penerimaan email Formspree | `NOT VERIFIED` | Dilaporkan sudah dikonfirmasi pengguna (Panduan SSE, 13 Desember 2026) dan tim (17 Desember 2026); bukti tidak terlampir |

Unit test memakai mock dan tidak membuktikan integrasi Frontend dan Backend.

Saat menambahkan hasil, pakai [template bukti](#7-template-bukti) dan ubah label menjadi `E3` dengan commit, tanggal, dan penguji.

## 5. Pengujian manual

Semua baris adalah skenario yang harus dijalankan, bukan laporan lulus. Jalankan Frontend dan Backend dengan ID produk yang diketahui (lihat [local-development.md](local-development.md)).

Skenario yang menyebut data atau lingkungan testing memerlukan persiapan lebih dulu. Lingkungan testing yang terpisah belum didokumentasikan atau dikonfirmasi, jadi tim perlu mengonfirmasi dan menyiapkan lingkungan yang sesuai sebelum skenario tersebut dijalankan. Setiap penulisan ke database memerlukan persetujuan eksplisit dari Backend Lead.

| ID | Mode/prasyarat | Langkah | Hasil yang diharapkan |
|---|---|---|---|
| M-01 | Mock | Buka `/`, kemudian halaman reviews | Produk contoh muncul, tautan route benar, tidak ada request API produk/summary atau SSE |
| M-02 | API; produk tersedia | Buka `/products/<id>` | Nama/harga/durasi cocok dengan BE; gambar memiliki fallback |
| M-03 | API; count 0 | Buka detail dan reviews | Be the first to review; tidak ada rating/kartu contoh palsu |
| M-04 | API; fitting valid | Sediakan tiap kategori dominan dan hasil seri | Label, jumlah jawaban, dan persentase cocok respons; seri Mixed fit |
| M-05 | API; fitting kosong/invalid | Ubah payload pada lingkungan testing | Grafik disembunyikan, bantuan tersedia, count valid tidak hilang |
| M-06 | API; polling | Catat baseline, ubah review di BE, tunggu interval | Count/fitting terbaru muncul tanpa reload; data identik tidak menambah count |
| M-07 | API; SSE aktif | Kirim event sesuai, duplikat, ID produk lain; putus/sambung stream | Refetch hanya untuk event valid; tidak double count; fallback polling/reconnect bekerja |
| M-08 | API; dapat simulasi gagal | Gagalkan request awal dan refetch, kemudian pulihkan | Error/retry awal; refetch gagal mempertahankan data terakhir; pemulihan memperbarui data |
| M-09 | API; dua produk | Pindah produk lalu tinggalkan halaman | Data tidak tercampur; stream/timer lama berhenti jika tidak ada consumer |
| M-10 | Mock; count positif | Filter rating/foto, pilih terbaru, perluas teks/foto, tekan Escape | Hasil sesuai contoh, teks/foto dapat dibuka dan ditutup; suka hanya lokal |
| M-11 | Form tim testing | Kirim email/pertanyaan valid, lalu simulasi kegagalan | Status sending/success/error benar; kegagalan mempertahankan input; cek dashboard/inbox terpisah |
| M-12 | Mobile | Uji viewport 360×800 dan 390×844 serta ponsel nyata bila tersedia | Konten terbaca, tidak overflow horizontal, kontrol dapat disentuh, footer tidak menutupi konten penting |
| M-13 | Keyboard | Tab melalui tautan, filter, tombol dan form | Fokus terlihat, label dapat dimengerti, aksi utama dapat digunakan tanpa mouse |
| M-14 | Deployment FE/BE | Buka URL publik dan ulangi produk, summary serta polling | Proxy/HTTPS/environment benar, tidak bergantung pada localhost penguji |

Catatan:

- M-07 kini dapat dijalankan: Backend `main` `e496605` mengirim event SSE setelah review dibuat atau diubah. Di produksi, koneksi SSE dan pembaruan tanpa reload sudah terverifikasi (P-06, P-09), tetapi skenario event duplikat, event produk lain, dan putus-sambung belum diuji. Panduan skenario SSE ada di [Panduan Pengujian SSE](archive/WeRent-Panduan-Pengujian-SSE-Team-1.pdf) (dokumen historis).
- M-06 dan KAN-19 memerlukan penulisan review pengujian ke database. Lihat catatan database di [bagian 6](#6-verifikasi-polling-kan-19) sebelum menjalankannya.
- Kontrak dan prosedur FE + BE versi Frontend: [`docs/review-count-backend-contract.md`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/docs/review-count-backend-contract.md).

## 6. Verifikasi polling (KAN-19)

Cakupan tiket KAN-19: pembaruan count dan fitting melalui polling, tanpa form review dan tanpa reload. SSE bukan prasyarat.

### Konfigurasi Frontend

```env
API_BASE_URL=http://localhost:3001
NEXT_PUBLIC_API_BASE_URL=/api/backend
NEXT_PUBLIC_USE_MOCK_API=false
NEXT_PUBLIC_REALTIME_MODE=polling
NEXT_PUBLIC_POLLING_INTERVAL_MS=10000
```

Catatan port: prosedur KAN-19 asli memakai `API_BASE_URL=http://localhost:3002`. Nilai itu tidak sesuai port lokal Backend yang terdokumentasi (`3001` di `.env.example` Backend), jadi panduan ini memakai `3001`. Lihat [local-development.md §3](local-development.md#3-port). Restart Frontend setelah konfigurasi berubah. Contoh halaman: `http://localhost:3000/products/00000000-0000-4000-a000-000000000002`.

### Bukti otomatis

Prosedur asli merujuk `hooks/use-review-summary.polling.test.tsx`, yang memeriksa: request pada interval yang dikonfigurasi, data diganti agregat terbaru (bukan ditambah lokal), respons identik tidak menggandakan count, polling lama berhenti setelah pindah produk, polling berhenti setelah consumer terakhir unmount, dan request gagal mempertahankan agregat terakhir. **File ini tidak ada di `main` Frontend** (lihat [bagian 1](#1-tes-otomatis-frontend)). Tes polling yang ada di `main` adalah kasus polling saat `EventSource` tidak tersedia di `use-review-summary.test.tsx`.

### Langkah manual FE + BE

**Catatan database.** Database atau lingkungan testing yang terpisah dari database Team 1 belum didokumentasikan atau dikonfirmasi. Sampai lingkungan tersebut dikonfirmasi, setiap penulisan data (langkah 3 dan 8) memerlukan persetujuan eksplisit dari Backend Lead. Gunakan satu review pengujian dengan ID yang dicatat sebelumnya, hapus hanya review tersebut setelah selesai, dan jangan menyentuh review lain.

| Langkah | PIC | Tindakan | Hasil yang diharapkan |
|---|---|---|---|
| 1 | FE | Buka produk; DevTools Network, filter review-summary. Catat count dan fitting awal. | Request REST sukses; jumlah dan grafik sesuai respons. |
| 2 | FE | Biarkan tab aktif dan tunggu beberapa interval. | Request berkala mengikuti interval; data tidak bertambah jika BE tidak berubah. |
| 3 | BE | Insert satu review RUNS_SMALL untuk produk tersebut melalui script/database testing. Catat ID dan waktu commit. | Summary REST mengembalikan aggregate baru setelah commit. Tidak perlu menerbitkan event SSE. |
| 4 | FE | Tetap pada tab yang sama, tanpa reload atau berpindah fokus. | Polling berikutnya memperbarui count dan fitting; latensi termasuk interval dan waktu respons. |
| 5 | FE | Pindah ke produk lain melalui navigasi aplikasi; amati request setelah transisi selesai. | Data cocok dengan produk baru; tidak ada polling berkala untuk produk lama jika tidak ada consumer lain. |
| 6 | FE + BE | Simulasikan API gagal pada lingkungan testing, lalu pulihkan. | Halaman tidak crash; data valid terakhir tetap ada, error terlihat, polling pulih. |
| 7 | FE | Navigasikan tab keluar dari halaman produk/review atau tutup tab. | Timer consumer dibersihkan; tidak ada request berkala dari halaman yang ditinggalkan. |
| 8 | BE + FE | Hapus hanya review pengujian; buka kembali produk dan cek summary. | Aggregate kembali ke baseline. |

Navigasi dari detail produk ke halaman reviews produk yang sama dapat tetap memiliki consumer summary; polling yang berlanjut pada kondisi ini memang diperlukan. Tab tersembunyi berbeda dari unmount: polling tidak dipaksakan di background, dan fokus atau reconnect dapat memicu refetch tambahan.

### Hasil yang dicatat di tiket

- Tanggal, PIC FE/BE, commit FE/BE.
- Lingkungan dan URL FE/BE.
- Product ID dan review ID pengujian.
- Count dan fitting sebelum dan sesudah.
- Interval, waktu commit BE, waktu respons polling, waktu perubahan UI.
- Hasil pindah produk, pemulihan error, dan unmount.
- Tautan rekaman Network dan UI tanpa reload.
- Status pembersihan data pengujian.
- URL PR, reviewer, hasil review, dan merge commit.

### Batas status Done

Tes otomatis yang lulus tidak menggantikan uji manual dengan Backend dan deployment. PR yang dibuat belum berarti sudah direview atau di-merge. Lengkapi bukti pengujian bersama, persetujuan reviewer, dan merge sesuai Definition of Done sebelum menutup tiket.

## 7. Template bukti

```text
Tanggal / penguji:
Commit FE / BE:
Lingkungan / URL FE / BE:
Browser / perangkat / viewport:
Mode mock/API dan polling/SSE:
Product ID / ID review testing:
Skenario:
Prasyarat dan data awal:
Langkah aktual:
Hasil yang diharapkan:
Hasil aktual:
Status: PASS / FAIL / BLOCKED / NOT RUN
Bukti screenshot/rekaman/Network (tanpa token/data pribadi):
Bug / URL tiket tindak lanjut:
Status pembersihan data testing:
```

Jangan menyertakan connection string, host database, atau data pribadi. Output `prisma migrate status` mencetak host database; hapus baris itu sebelum dibagikan.
