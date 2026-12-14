# WeRent Frontend

Frontend web mobile untuk melihat detail produk sewa, jumlah review, dan ringkasan kecocokan ukuran (overall fitting). Dibangun dengan Next.js App Router, React, TypeScript, Tailwind CSS, dan TanStack Query.

> Cakupan repository saat ini adalah detail produk dan pengalaman review/fitting. Checkout, pengiriman review, serta daftar review dari backend belum tersedia. Dokumentasi ini tidak menyatakan seluruh PRD WeRent telah selesai.

## Live demo

- Produk: https://we-rent-frontend-pi.vercel.app/products/product-123
- Review: https://we-rent-frontend-pi.vercel.app/products/product-123/reviews

Versi live di Vercel memakai data contoh (`NEXT_PUBLIC_USE_MOCK_API=true`) karena backend belum terhubung. Setelah backend siap, ubah variabel tersebut menjadi `false`, isi `API_BASE_URL`, lalu redeploy.

## Konteks repository dokumentasi

Dokumen ini menjelaskan aplikasi di [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend). Jalankan perintah npm dan konfigurasi environment di checkout frontend, bukan repository We-Rent-Docs.

Materi berikut merupakan snapshot dokumentasi implementasi FE. Acuan scope tim adalah [Frontend PRD dan Acceptance Criteria](../03-requirements/Frontend-PRD-Acceptance-Criteria.md) serta [keputusan teknis tim](../05-decisions/Team1-Technical-Decisions.md). Polling adalah mekanisme utama yang disepakati. SSE menjelaskan dukungan opsional FE, bukan perubahan keputusan tim. Interaksi review mock merupakan demo UI di luar scope utama Team 1.

Informasi yang ditandai belum terverifikasi pada snapshot perlu dicocokkan dengan dokumen perencanaan tim yang sudah tersedia. Draf task card tidak menggantikan pembagian Jira/Gantt yang telah disepakati. Angka hasil tes merujuk pemeriksaan lokal pada tanggal yang tercantum.

## Dokumentasi

| Dokumen                                                                  | Isi                                                                                                            |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| [Panduan aplikasi FE](frontend-guide.md)                            | Setup, teknologi, arsitektur, fitur, panduan pengguna, integrasi, deployment, troubleshooting                  |
| [Perencanaan dan pengumpulan](project-deliverables.md)              | Pemetaan ketentuan tugas, user stories, task cards, pembagian poin, bukti tim, alur demo, checklist submission |
| [Pengujian FE](frontend-testing.md)                                 | Perintah pemeriksaan, cakupan tes, skenario manual, pencatatan hasil                                           |
| [Kontrak review summary dan SSE](review-count-backend-contract.md)  | Payload API, event SSE, fitting, dan koordinasi FE/BE                                                          |
| [Verifikasi polling KAN-19](review-summary-polling-verification.md) | Prosedur uji polling bersama BE dan bukti untuk tiket                                                          |

Markdown adalah sumber utama dokumentasi. PDF dapat diekspor untuk pengumpulan setelah informasi tim dan hasil verifikasi dilengkapi; PDF bukan format wajib dalam ketentuan tugas yang diberikan.

## Mulai cepat

Prasyarat: Git, npm, dan Node.js minimal 20.9 sesuai panduan Next.js yang terpasang. Gunakan versi Node yang kompatibel dengan seluruh dependency dan sama dengan lingkungan tim/CI.

```bash
git clone https://github.com/Kijang-Lari/We-Rent-Frontend.git
cd We-Rent-Frontend
npm ci
cp .env.example .env.local
```

Jika `.env.local` sudah ada, sesuaikan isinya tanpa menimpa konfigurasi pribadi.

**Demo tanpa backend:** ubah `NEXT_PUBLIC_USE_MOCK_API=true` di `.env.local`, lalu:

```bash
npm run dev
```

Buka URL yang ditampilkan terminal (biasanya `http://localhost:3000`). `/` mengarahkan ke `/products/00000000-0000-4000-a000-000000000002`. Mode mock menampilkan data contoh; jumlah agregat 24 bukan jumlah kartu contoh yang tersedia.

**Integrasi backend:** gunakan `NEXT_PUBLIC_USE_MOCK_API=false`, `API_BASE_URL=http://localhost:3002`, `NEXT_PUBLIC_API_BASE_URL=/api/backend`, dan `NEXT_PUBLIC_REALTIME_MODE=polling`. Pastikan ID produk ada di BE atau buka `/products/<id-produk-BE>` secara langsung. Restart FE setelah mengubah environment.

## Perintah pengembangan

```bash
npm run lint
npx tsc --noEmit
npm test
npm run build
npm start
```

`npm start` menjalankan hasil build produksi. Jalankan `npm run format:check` untuk memeriksa format; `npm run format` memformat seluruh repository, sehingga periksa diff sebelum commit.

## Status fitur

- Detail produk: API atau mock, termasuk harga, durasi sewa, gambar, loading, dan retry.
- Jumlah review dan fitting: agregat API, polling, dukungan SSE dengan polling cadangan.
- Review contoh: filter rating/foto, urutan terbaru, baca selengkapnya, pembesaran foto, dan suka lokal; hanya mode mock.
- Bantuan ukuran: formulir Formspree dengan status pengiriman dan retry. Keberhasilan penerimaan email harus diverifikasi dengan akun tim.
- Checkout: tombol `ADD` dinonaktifkan.

Aset gambar dan font Montserrat tersimpan di `public/images/werent` dan `public/fonts`. Tautan repository: [We-Rent-Frontend](https://github.com/Kijang-Lari/We-Rent-Frontend). Tautan demo FE tercantum di atas. Ketersediaan deployment, integrasi BE, dan bukti persetujuan tim belum diverifikasi dalam penggabungan dokumentasi ini; lengkapi [checklist submission](project-deliverables.md).

## Materi presentasi dan pengujian

- [Presentasi fitur dan demo FE](WeRent-Frontend-Fitur-dan-Demo.pptx)
- [Panduan pengujian SSE Team 1](WeRent-Panduan-Pengujian-SSE-Team-1.pdf) — skenario opsional jika tim mengaktifkan SSE.

Kode aplikasi, tes otomatis, dan seed tetap berada di repository frontend. Path source code dalam panduan merujuk repository tersebut.
