# Panduan aplikasi Frontend WeRent

Dokumen ini menjelaskan implementasi dalam repository [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend) pada 14 Desember 2026. Audiens: anggota FE/BE, reviewer, dan penguji. Status fitur berasal dari inspeksi kode, bukan klaim kelulusan integrasi produksi atau seluruh PRD.

> **Catatan pemindahan:** Pada 14 Desember 2026 dokumen ini dipindahkan dari root repository dokumentasi ke `docs/07-frontend/`, lalu pada 15 Desember 2026 diganti nama dari `panduan-frontend.md` menjadi `frontend-guide.md` sesuai konvensi nama file. Indeks bagian Frontend: [README Frontend](README.md). Source code tetap berada di repository Frontend; dokumen ini hanya merujuknya. Ketidaksesuaian antara rencana dan implementasi dicatat di [Integrasi Frontend dan Backend](../04-technical-design/frontend-backend-integration.md).
>
> **Catatan verifikasi:** Klaim inspeksi kode di bawah telah dicocokkan ulang terhadap clone lokal branch `main` repository Frontend pada 14 Desember 2026 untuk hal berikut: daftar route, environment variable di `.env.example`, proxy di `next.config.ts`, endpoint SSE, dan adapter key distribusi. Versi paket pada bagian 2 **NOT VERIFIED** karena `node_modules` tidak tersedia pada clone tersebut dan sebagian dependency memakai `latest`.

## 1. Tujuan dan cakupan

Pengguna dapat memeriksa produk sewa, melihat jumlah ulasan, serta menilai kecocokan ukuran sebelum mengambil keputusan. Implementasi menggunakan pendekatan mobile first sesuai arahan tugas untuk mengadaptasi pengalaman aplikasi mobile ke web.

| Kemampuan                | Status implementasi                       | Batasan                                                                            |
| ------------------------ | ----------------------------------------- | ---------------------------------------------------------------------------------- |
| Detail produk            | Service API dan mock tersedia             | Memerlukan produk valid di BE saat mode API                                        |
| Number of Review         | Ringkasan REST dan cache bersama          | Count dihitung BE; bukan panjang kartu di layar                                    |
| Overall Fitting          | Distribusi dan label overall dari agregat | Fitting invalid menyembunyikan grafik, count valid tetap dipertahankan             |
| Pembaruan otomatis       | Polling; SSE opsional                     | Endpoint SSE BE ada, tetapi belum mengirim event. **PERLU KONFIRMASI** (polling vs SSE) |
| Daftar/filter review     | Contoh lokal dalam mode mock              | Belum mengambil detail review dari BE; label Photos/Videos saat ini memfilter foto |
| Suka review              | State UI lokal                            | Tidak persisten dan tidak dikirim ke BE                                            |
| Bantuan ukuran           | POST ke Formspree                         | Penerimaan inbox perlu diuji tim. Nama env berbeda dari rencana: **PERLU KONFIRMASI** |
| Checkout / tambah review | Belum tersedia                            | ADD disabled; tidak ada form submit review                                         |

## 2. Teknologi dan alasan penggunaan

Versi berikut adalah snapshot paket lokal saat dokumentasi dibuat. Beberapa dependency di `package.json` memakai `latest`; gunakan `package-lock.json` dan `npm ci` untuk instalasi yang konsisten. Persetujuan SDC belum dibuktikan dalam dokumentasi ini.

| Teknologi                  | Versi lokal             | Penggunaan                                      |
| -------------------------- | ----------------------- | ----------------------------------------------- |
| Next.js                    | 16.5.1                  | App Router, route produk, proxy backend         |
| React                      | 19.3.1                  | Komponen dan interaksi UI                       |
| TypeScript                 | 6.0.3                   | Model data dan pemeriksaan tipe                 |
| Tailwind CSS               | 4.3.5                   | Styling bersama CSS aplikasi                    |
| TanStack Query             | 5.108.7                 | Cache data, refetch, polling                    |
| Vitest                     | 5.1.2                   | Pengujian otomatis dengan Testing Library/jsdom |
| shadcn/ui, Base UI, Lucide | Lihat package-lock.json | Komponen/primitif UI dan ikon                   |
| ESLint dan Prettier        | Lihat package-lock.json | Pemeriksaan kode dan format                     |

## 3. Instalasi dan konfigurasi

Ikuti bagian *Menjalankan aplikasi* di [README Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/README.md). Backend merupakan proyek terpisah; perintah migrasi, seed, dan menjalankan BE harus mengikuti dokumentasi BE. File [`docs/seed/`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/docs/seed) di repository Frontend adalah bahan koordinasi data, bukan perintah instalasi FE.

| Environment                        | Nilai contoh                      | Fungsi                                                                           |
| ---------------------------------- | --------------------------------- | -------------------------------------------------------------------------------- |
| `API_BASE_URL`                     | `http://localhost:3002`           | Tujuan proxy Next.js di sisi server. **PERLU KONFIRMASI:** dokumentasi BE memakai port lokal `3001` |
| `NEXT_PUBLIC_API_BASE_URL`         | `/api/backend`                    | Prefix request browser                                                           |
| `NEXT_PUBLIC_USE_MOCK_API`         | `false`                           | `false` persis mengaktifkan API; nilai lainnya termasuk tidak diisi memakai mock |
| `NEXT_PUBLIC_REALTIME_MODE`        | `polling`                         | `polling` menonaktifkan SSE; gunakan `sse` untuk integrasi SSE                   |
| `NEXT_PUBLIC_POLLING_INTERVAL_MS`  | `10000`                           | Interval polling; nilai tidak valid/tidak positif kembali ke 10 detik            |
| `NEXT_PUBLIC_API_WITH_CREDENTIALS` | `false`                           | `true` mengaktifkan credentials lintas origin                                    |
| `NEXT_PUBLIC_FORMSPREE_ENDPOINT`   | `https://formspree.io/f/xdegnwoz` | Tujuan pengiriman bantuan ukuran                                                 |

Isi mode realtime secara eksplisit: kode mencoba SSE jika mode bukan `polling`, mode API aktif, dan EventSource tersedia. Semua nilai `NEXT_PUBLIC_*` terlihat di browser dan dibundel saat build; jangan gunakan untuk rahasia. Perubahan konfigurasi produksi memerlukan build/deploy ulang. Jangan commit `.env.local`.

Mode mock tidak mengakses API produk/review maupun SSE, tetapi pengiriman formulir support tetap dapat mengakses Formspree.

## 4. Struktur dan alur data

```text
src/app/                         Route, layout, dan CSS global
  page.tsx                       Redirect ke produk default
  products/[productId]/          Detail produk dan subroute reviews
src/features/reviews/
  components/                    ProductPageView, ReviewsPage, ringkasan, support
  hooks/                         useReviewSummary dan tes hook
  services/                      Product API, validasi summary, konfigurasi, SSE
  types/                         Tipe review summary
  data/                          Review contoh untuk mode mock
src/lib/                         QueryProvider dan utility
src/components/ui/               Komponen UI bersama
src/test/                        Setup pengujian
public/                          Gambar dan font lokal
docs/                            Dokumentasi dan bahan koordinasi
```

Alur produk: route meneruskan ID produk ke komponen → query `['product', productId]` → `getProduct` → API atau mock → tampilan produk.

Alur ringkasan: komponen → `useReviewSummary` → query `['review-summary', productId]` → REST → validasi/adaptasi respons → count dan fitting. Komponen dengan ID produk sama berbagi cache. Polling mengganti data dengan agregat terbaru, bukan menambah count lokal.

Dalam mode SSE, satu stream dipakai bersama per produk dan QueryClient. Event `review-summary.updated` atau `message` dengan productId sesuai menginvalidasi query dan memicu REST ulang. Saat stream terbuka/reconnect, agregat diambil ulang. Cleanup menutup stream setelah consumer terakhir dilepas. Polling tetap menjadi cadangan. Fokus tab dan pemulihan jaringan juga memicu refetch; interval background mengikuti perilaku browser.

## 5. Route dan panduan pengguna

| Route                           | Fungsi                                                |
| ------------------------------- | ----------------------------------------------------- |
| `/`                             | Redirect ke ID `00000000-0000-4000-a000-000000000002` |
| `/products/[productId]`         | Detail produk, biaya sewa, review summary, fitting    |
| `/products/[productId]/reviews` | Halaman review, fitting, filter dan kartu mock        |

1. Buka detail produk. Tunggu data selesai dimuat; pilih **Try again** jika request gagal.
2. Periksa nama, gambar, harga, dan durasi sewa. Jika gambar gagal, UI menampilkan informasi gambar tidak tersedia.
3. Baca jumlah review. Nilai nol menampilkan **Be the first to review**; loading/error bukan dianggap nol.
4. Baca fitting: Runs small, True to size, Runs large, atau Mixed fit. Jika tidak ada jawaban, grafik disembunyikan dan bantuan ukuran ditampilkan.
5. Masuk ke halaman reviews melalui tautan review. Mode mock memungkinkan filter rating/foto dan urutan terbaru; perluas teks atau foto, lalu tutup foto dengan tombol tutup/Escape.
6. Pada mode API, count positif tidak berarti detail review telah tersedia; UI menampilkan **Review details are currently unavailable.**
7. Jika perlu bantuan ukuran, pilih **Contact customer support**, isi email serta pertanyaan, lalu kirim. Saat gagal input dipertahankan untuk retry. Konfirmasi sukses hanya berarti request diterima endpoint.

## 6. Integrasi backend

Proxy di `next.config.ts` meneruskan `/api/backend/products/:path*` ke `${API_BASE_URL}/products/:path*`. Proxy ini hanya mencakup prefix produk. Browser menggunakan origin FE yang sama dengan konfigurasi default.

| Metode dan endpoint BE                           | Tujuan              |
| ------------------------------------------------ | ------------------- |
| `GET /products/:productId`                       | Detail produk       |
| `GET /products/:productId/review-summary`        | Count dan fitting   |
| `GET /products/:productId/review-summary/events` | Stream SSE opsional |

Contoh respons produk:

```json
{
  "id": "product-123",
  "name": "Black Kaftan with Embellishment",
  "description": null,
  "rentalPrice": 300000,
  "rentalDurationDays": 4,
  "imageUrl": null
}
```

`id` wajib sesuai request; nama berupa string; deskripsi/gambar string atau null; harga finite dan tidak negatif; durasi integer positif. Request produk memiliki timeout 10 detik dan mendukung pembatalan.

Respons minimal summary adalah `{"reviewCount": 0}`. Count harus integer tidak negatif. Fitting bersifat opsional; key distribusi enum dari BE diadaptasi ke model UI. Respons fitting yang tidak konsisten tidak menghilangkan count valid. Lihat [kontrak rinci di repository Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/docs/review-count-backend-contract.md) (salinan referensi: [snapshot kontrak](review-count-backend-contract.md)), terutama bagian integrasi fitting BE untuk perilaku adapter saat ini. Prosedur verifikasi polling bersama BE: [Verifikasi polling KAN-19](../09-testing/kan-19-polling-verification.md).

**PERLU KONFIRMASI:** BE saat ini mengirim key distribusi `RUNS_SMALL`/`TRUE_TO_SIZE`/`RUNS_LARGE` dengan persentase hingga dua desimal, sedangkan kontrak yang disepakati memakai `runsSmall`/`trueToSize`/`runsLarge` dan bilangan bulat. Adapter FE menerima kedua format dan mengubahnya ke model UI internal yang memakai key camelCase. Rincian: [Integrasi Frontend dan Backend](../04-technical-design/frontend-backend-integration.md).

Saat API gagal di awal, tampilkan error/retry. Jika refetch gagal setelah data valid tersedia, simpan data terakhir. Detail review, autentikasi aplikasi, serta checkout tidak boleh diasumsikan tersedia dari endpoint summary.

Untuk akses BE langsung, konfigurasi CORS dan cookie perlu disepakati. EventSource native tidak mendukung custom Authorization header. SSE perlu `text/event-stream`, event setelah commit database, heartbeat, dan proxy tanpa buffering agar pembaruan segera diterima.

## 7. Build dan deployment

Gunakan hosting yang menjalankan Next.js/Node server dan mendukung rewrites. Static export saja tidak menyediakan proxy server pada konfigurasi ini.

Status deployment: [README Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/README.md) mencantumkan URL Vercel `https://we-rent-frontend-pi.vercel.app` dan menyatakan versi live memakai data contoh (`NEXT_PUBLIC_USE_MOCK_API=true`). Konfigurasi environment produksi dan integrasi produksi FE ke BE **NOT VERIFIED**. Lihat [Deployment dan Verifikasi Produksi](../10-deployment-and-submission/deployment-and-production-verification.md).

1. Pasang dependency dengan `npm ci`; gunakan runtime yang konsisten dengan tim.
2. Atur environment produksi sebelum build. `API_BASE_URL` harus dapat dijangkau server FE; `localhost:3002` hanya benar jika BE berjalan pada host/network yang sesuai.
3. Jalankan lint, typecheck, dan tes seperti [panduan pengujian Frontend](../09-testing/frontend-testing.md).
4. Jalankan `npm run build` (script proyek menggunakan `next build --webpack`).
5. Jalankan `npm start`, atau start command ekuivalen dari platform.
6. Uji URL FE, proxy produk/summary, perpindahan route, polling, dan SSE jika diaktifkan. Gunakan HTTPS untuk deployment publik dan endpoint browser yang sesuai.
7. Verifikasi Formspree, akses reviewer, dan ID produk default. Catat URL FE/BE serta commit deployment di checklist submission.

Untuk rollback, deploy ulang commit terakhir yang sudah diverifikasi beserta konfigurasi environment yang sesuai. Jangan menganggap build berhasil sebagai bukti koneksi BE berhasil.

## 8. Troubleshooting

| Gejala                                    | Pemeriksaan dan tindakan                                                                                                          |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Produk gagal dimuat                       | Pastikan BE hidup, ID produk ada, API_BASE_URL benar, dan Network menunjukkan payload sesuai kontrak                              |
| Data demo muncul saat berharap API        | Set NEXT_PUBLIC_USE_MOCK_API=false persis; restart/build ulang                                                                    |
| Count tidak berubah                       | Pastikan transaksi BE commit, REST mengembalikan nilai baru, tab aktif, interval benar; periksa response di Network               |
| SSE gagal tetapi count berubah            | Polling cadangan masih aktif; periksa endpoint events, content-type, buffering dan koneksi                                        |
| Grafik tidak muncul tetapi count tersedia | Fitting kosong/invalid; periksa total, distribusi dan overallFit sesuai kontrak                                                   |
| Daftar review kosong pada mode API        | Integrasi daftar review belum tersedia; bukan otomatis berarti count salah                                                        |
| API gagal saat membuka lewat ponsel       | Gunakan IP LAN komputer untuk URL FE; browser localhost berarti ponsel. Proxy server FE dapat tetap menuju BE lokal pada komputer |
| Perubahan env tidak terlihat              | Restart dev server; build/deploy ulang produksi                                                                                   |
| Support gagal dikirim                     | Periksa endpoint Formspree, Network, koneksi, domain/CAPTCHA dan aktivasi form; timeout form 20 detik                             |
| Email tidak masuk meski sukses            | Periksa dashboard, alamat penerima terverifikasi dan inbox/spam; HTTP sukses tidak membuktikan delivery                           |

## 9. Referensi dan pemeliharaan

- PRD WeRent: tersedia di repository dokumentasi sebagai [WeRent-PRD.pdf](../01-project-overview/WeRent-PRD.pdf) dan [PRD-Implementation.docx](../01-project-overview/PRD-Implementation.docx). Saat dokumen ini pertama disusun, PRD belum dapat dibaca dari tautan Google Drive; pemetaan PRD ke implementasi tetap **PERLU DIISI** dan harus divalidasi tim.
- Sumber implementasi (repository Frontend): [`src/`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/src), [`.env.example`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/.env.example), [`next.config.ts`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/next.config.ts), [`package.json`](https://github.com/Kijang-Lari/We-Rent-Frontend/blob/main/package.json), dan `package-lock.json`.
- Panduan Next.js terpasang (tersedia setelah `npm ci` di repository Frontend): `node_modules/next/dist/docs/app/getting-started/installation.md` dan `deploying.md`.

Setiap perubahan route, API, environment, atau status fitur perlu memperbarui dokumen terkait (di repository Frontend dan dokumen ini) melalui PR. Lihat [Panduan Dokumentasi](../06-team-workflow/documentation-guidelines.md). Simpan bukti uji dan tautan deployment untuk revisi yang benar-benar dikumpulkan.
