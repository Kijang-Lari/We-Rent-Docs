# Pengujian Backend

Terakhir diperbarui: 14 Desember 2026

> Nama file sebelumnya: `pengujian-backend.md` (diganti nama pada 15 Desember 2026 sesuai konvensi nama file).

Dokumen ini mencatat tes otomatis yang **tersedia** di repository [We-Rent-Backend](https://github.com/Kijang-Lari/We-Rent-Backend) dan status **hasil** pengujiannya. Keberadaan file tes bukan bukti bahwa tes lulus.

## 1. Cara menjalankan

Dari root repository Backend (lihat `package.json`):

```bash
npm test          # unit test (Jest)
npm run test:cov  # unit test dengan coverage
npm run test:e2e  # e2e, konfigurasi test/jest-e2e.json
```

## 2. File tes yang tersedia

Daftar ini dicek terhadap clone lokal branch `main` pada 14 Desember 2026.

| File | Cakupan (berdasarkan nama test case) |
|---|---|
| `src/app.controller.spec.ts` | Respons `GET /` |
| `src/products/products.controller.spec.ts` | Default pagination, detail produk, 400 untuk ID bukan UUID, endpoint tetap publik saat header `Authorization` dikirim, routing ke review summary |
| `src/products/products.service.spec.ts` | Halaman produk dan metadata, detail produk, 404 untuk produk tidak dikenal |
| `src/reviews/fit-summary.spec.ts` | Tanpa review, satu respons, fit feedback `null` dikecualikan, urutan review tidak berpengaruh, pembulatan persentase (largest remainder, tie-break, total tepat 100.00) |
| `src/reviews/reviews.service.spec.ts` | Jumlah review, review tanpa fit feedback hanya dihitung di `reviewCount`, summary kosong, 404 untuk produk tidak dikenal |
| `src/reviews/reviews.controller.spec.ts` | Controller dibuat dan subscribe event berdasarkan `productId` |
| `src/reviews/review-events.service.spec.ts` | Event per produk, isolasi antarproduk, unsubscribe, banyak listener, pembersihan subject |
| `src/reviews/reviews.sse.spec.ts` | Event dikirim melalui HTTP SSE ketika `publish()` dipanggil dari tes |
| `test/app.e2e-spec.ts` | `GET /` (e2e bawaan template) |

Catatan: tes SSE memanggil `publish()` secara langsung. Kode aplikasi belum memanggil `publish()`, sehingga lulusnya tes ini tidak membuktikan event terkirim di produksi.

## 3. Hasil pengujian

| Pemeriksaan | Status | Bukti |
|---|---|---|
| `npm test` | **NOT VERIFIED** | Tidak dijalankan saat penyusunan dokumen ini. Hasil, tanggal, dan commit: PERLU DIISI |
| `npm run test:e2e` | **NOT VERIFIED** | PERLU DIISI |
| Pengecekan endpoint produksi | Dilaporkan sudah dilakukan tim; lihat [Deployment dan Verifikasi Produksi](../10-deployment-and-submission/deployment-and-production-verification.md) | Tanggal, penguji, dan commit: PERLU DIISI |
| Pengujian integrasi FE + BE | **NOT VERIFIED** | Lihat [Integrasi Frontend dan Backend](../04-technical-design/frontend-backend-integration.md) §6 |

## 4. Template bukti

Gunakan template bukti pengujian di [Pengujian Frontend](frontend-testing.md) §4 agar format bukti FE dan BE seragam. Jangan sertakan connection string, host database, atau data pribadi. `prisma migrate status` mencetak host database, jadi hapus baris tersebut sebelum membagikan output.
