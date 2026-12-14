> **Dokumen historis (diarsipkan pada 14 Desember 2026)**
>
> Dokumen desain T1-05 ini disimpan tanpa perubahan isi sebagai catatan riwayat. Sebagian isinya **sudah digantikan**:
>
> - Kontrak API pada §8 (`totalReviews`, `responseCount`, field `status` dengan `AVAILABLE`/`NO_DATA`/`TIED`, persentase satu desimal) digantikan oleh kontrak di [Team 1 Merged Implementation Specification](../04-technical-design/Team1-Merged-Implementation-Specification.md) §10.
> - Rekomendasi real-time pada §8.2 dan §11 digantikan oleh keputusan polling di [Keputusan Teknis Team 1](../05-decisions/Team1-Technical-Decisions.md).
> - Data model dan aturan agregasi di dokumen ini menjadi dasar Merged Specification §8–§9. Skema yang benar-benar dipakai ada di repository Backend (`prisma/schema.prisma`); lihat [Ringkasan Backend](../08-backend/ringkasan-backend.md).
>
> Lokasi asal: `docs/04-technical-design/T1-05-Review-and-Fit-Feedback-Data-Model.md`.

---

# WeRent — Team 1

## Dokumen Desain Teknis T1-05: Review dan Fit-Feedback Data Model

**Status:** Draft untuk ditinjau dan disepakati bersama tim  
**Versi:** 0.1   
**Tanggal:** 3 Desember 2026  
**Task:** T1-05 — Design Review and Fit-Feedback Data Model  
**PIC pada Gantt:** Rio dan Fajri  
**Sprint:** Sprint 0



> \*\*Tujuan dokumen\*\*  
> Menyatukan pemahaman tim mengenai ruang lingkup Team 1, rancangan data review dan fit feedback, aturan agregasi, kontrak API, arsitektur backend, serta keputusan teknis yang perlu disepakati sebelum implementasi Sprint 1.
>
> \*\*Catatan penting:\*\* Dokumen ini adalah proposal desain berdasarkan dokumen yang tersedia. Struktur database aktual belum dapat dipastikan sebelum repository dan schema yang sudah ada diperiksa. Bagian yang berstatus \*usulan\* bukan keputusan final sampai disetujui oleh pihak terkait.

\---

# 1\. Project Scope and Assumptions

## 1.1 Project Objective

WeRent adalah platform penyewaan pakaian. PRD menjelaskan bahwa calon penyewa membutuhkan informasi yang lebih dapat dipercaya mengenai kualitas produk, deskripsi, dan pengalaman penyewa sebelumnya.

Fitur review membantu calon penyewa memahami pengalaman orang lain sebelum memutuskan untuk menyewa produk.

## 1.2 In-Scope Team 1

Berdasarkan dokumen **PRD Implementation**, Team 1 mendapatkan dua user story pada Product Detail Page:

### Fitur A — Number of Reviews

* Menampilkan jumlah review untuk suatu produk.
* Jumlah review diperbarui ketika review baru ditambahkan, tanpa pengguna perlu memuat ulang halaman secara manual.
* Jika belum ada review, frontend menampilkan teks **“Be the first to review”**.

### Fitur B — Overall Fitting

* Menampilkan penilaian umum mengenai bagaimana pakaian tersebut terasa ketika dikenakan oleh penyewa sebelumnya.
* Mengelompokkan feedback ke tiga kategori: **Runs Small**, **True to Size**, dan **Runs Large**.
* Menghitung distribusi setiap kategori.
* Menampilkan hasil agregasi dalam bentuk visual.
* Jika tidak ada fit feedback, frontend menampilkan CTA untuk menghubungi customer support.

## 1.3 Out of Scope

Fitur berikut bukan tanggung jawab implementasi utama Team 1 berdasarkan pembagian user story pada PRD Implementation:

* Perhitungan Overall Rating atau rata-rata star rating — Team 2.
* Full Review Section dan pagination review — Team 2.
* Filter dan sorting review.
* Helpful button dan helpful count.
* Upload foto/video review.
* Fitur lengkap pengukuran tubuh reviewer (waist, hips, bust).



> \*\*Rekomendasi koordinasi lintas tim:\*\* Team 1 perlu menyepakati dengan Team 2 apakah keduanya menggunakan model `Review`, database, dan repository backend yang sama. Jika sumber datanya sama, sebaiknya gunakan satu model `Review` bersama dan koordinasikan perubahan schema agar tidak terjadi duplikasi data. Pemisahan repository atau aplikasi hanya perlu dilakukan jika memang menjadi keputusan arsitektur project; jangan membuat tabel `Review` terpisah hanya karena pembagian tugas tim.



## 1.4 Istilah penting: Overall Fitting

**Overall Fitting** adalah rangkuman pengalaman penyewa sebelumnya mengenai kecocokan ukuran pakaian terhadap ukuran yang mereka harapkan.

Tiga kategori yang digunakan:

|Kategori|Enum|Arti|
|-|-|-|
|Runs Small|`RUNS\_SMALL`|Pakaian terasa lebih kecil atau lebih ketat dari yang diharapkan.|
|True to Size|`TRUE\_TO\_SIZE`|Pakaian terasa sesuai dengan ukuran yang diharapkan.|
|Runs Large|`RUNS\_LARGE`|Pakaian terasa lebih besar atau lebih longgar dari yang diharapkan.|

Overall Fitting **bukan** Overall Rating. Rating mengukur kepuasan menggunakan bintang 1–5, sedangkan fitting merangkum pengalaman ukuran pakaian menggunakan tiga kategori di atas.

Physical measurements seperti waist, hips, dan bust juga bukan fit feedback. Ukuran tubuh reviewer dan persepsi reviewer mengenai fit pakaian merupakan dua jenis data yang berbeda.

\---

# 2\. Ringkasan Kebutuhan Backend Team 1

Backend Team 1 perlu menyediakan data agar frontend dapat menampilkan dua fitur berikut.

|Kebutuhan|Sumber data|Proses backend|Hasil untuk frontend|
|-|-|-|-|
|Jumlah review|Review yang terkait dengan Product ID|Menghitung review yang memenuhi kriteria|`totalReviews`|
|Overall Fitting|Review yang memiliki fit feedback valid|Mengelompokkan feedback, menghitung count dan persentase, menentukan kategori dominan|`fitSummary`|
|Empty review state|Tidak ada review untuk produk|Mengembalikan jumlah 0|Frontend menampilkan “Be the first to review”|
|Empty fit state|Tidak ada fit feedback valid|Mengembalikan status tanpa data|Frontend menampilkan CTA customer support|
|Update summary|Ada review baru atau perubahan data review|Memperbarui data yang dikirim ke frontend|Tampilan berubah tanpa reload manual|

**Ketergantungan penting:** fitur agregasi membutuhkan sumber review dan fit feedback yang sudah tersimpan. Dokumen yang tersedia belum menetapkan siapa pemilik implementasi proses submit/persist review. Karena itu, Team 1 perlu mengintegrasikan data dari proses review yang sudah ada atau meminta penetapan scope jika proses tersebut belum tersedia. Jangan mengasumsikan Team 1 otomatis bertanggung jawab membangun seluruh proses review submission. Jika review baru tidak memiliki fit feedback, perubahan `totalReviews` tetap harus tercermin, sedangkan distribusi fitting hanya berubah ketika ada fit feedback valid.

\---

# 3\. Proposal Arsitektur Backend

## 3.1 Stack yang diusulkan

Mengikuti proposal pada `BackendFile.md`:

|Komponen|Usulan|Status|
|-|-|-|
|Framework backend|NestJS|Usulan|
|Bahasa|TypeScript|Usulan|
|ORM|Prisma|Usulan|
|Database|PostgreSQL|Usulan|
|API|REST API|Usulan|
|Validasi|`class-validator` dan `class-transformer`|Usulan|
|Konfigurasi environment|`@nestjs/config`|Usulan|
|Dokumentasi API|Swagger/OpenAPI|Usulan|

Pemilihan framework dan teknologi harus mendapatkan persetujuan SDC sebagaimana diminta dalam dokumen PRD Implementation.

## 3.2 Arsitektur backen layer yang diusulkan

Pada `BackendFile.md`, alur yang dicantumkan adalah Controller → Service → Prisma ORM → PostgreSQL. Untuk Team 1, kami mengusulkan penambahan **Repository Layer**, mengikuti pola yang pernah digunakan pada proyek ATMOZ.

```text
Frontend — Product Detail Page
             |
             | HTTP request
             v
       ReviewsController
             |
             v
        ReviewsService
       (business logic)
             |
             v
      ReviewsRepository
        (data access)
             |
             v
         PrismaService
             |
             v
         PostgreSQL
```

### Tanggung jawab setiap layer

|Layer|Tanggung jawab|Contoh|
|-|-|-|
|Controller|Menerima HTTP request, mengambil parameter, memanggil service, dan mengembalikan response|`GET /products/:productId/review-summary`|
|Service|Menjalankan aturan bisnis dan menggabungkan hasil query menjadi summary|Menghitung total review dan distribusi fit|
|Repository|Mengisolasi operasi pengambilan/agregasi data dari business logic|Menghitung review dan mengelompokkan fit feedback menggunakan Prisma|
|PrismaService|Menyediakan akses Prisma Client dan koneksi database sesuai konfigurasi project|`count`, `groupBy`, query database|
|PostgreSQL|Menyimpan data Product dan Review|Tabel `Product`, `Review`|

### Mengapa menggunakan Repository Layer?

1. **Separation of concerns:** Service fokus pada aturan bisnis, bukan detail query database.
2. **Lebih mudah diuji:** Service dapat diuji dengan repository mock tanpa harus selalu mengakses database.
3. **Query terpusat:** Operasi data untuk review count dan fit aggregation berada pada satu tempat.
4. **Lebih mudah dirawat:** Jika cara akses data berubah, perubahan lebih terkonsentrasi pada repository.
5. **Konsisten dengan pola ATMOZ:** Tim dapat menggunakan pola arsitektur yang sudah pernah dipelajari dan diterapkan.

### Batasan agar tidak over-engineering

Repository Layer adalah **rekomendasi**, bukan ketentuan yang tertulis pada `BackendFile.md` dari Kak Kevin atau di dalam PRD Implementation. Implementasinya cukup satu repository untuk kebutuhan review Team 1 terlebih dahulu. Tidak perlu membuat abstraksi generik, base repository, atau banyak interface jika belum ada kebutuhan nyata.

Jika tim memutuskan untuk menggunakan pola repository, pola tersebut sebaiknya konsisten dengan struktur backend bersama, terutama jika Team 1 dan Team 2 berbagi modul `Review`.

## 3.3 Struktur folder backend yang diusulkan

```text
backend/
├── src/
│   ├── products/
│   │   ├── products.module.ts
│   │   └── products.service.ts
│   │
│   ├── reviews/
│   │   ├── reviews.module.ts
│   │   ├── reviews.controller.ts
│   │   ├── reviews.service.ts
│   │   ├── reviews.repository.ts
│   │   └── dto/
│   │       └── review-summary-response.dto.ts
│   │
│   ├── prisma/
│   │   ├── prisma.module.ts
│   │   └── prisma.service.ts
│   │
│   ├── app.module.ts
│   └── main.ts
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── test/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

Struktur ini merupakan contoh awal. Jika repository sudah memiliki struktur atau modul terkait Product dan Review, struktur yang sudah ada harus menjadi acuan dan tidak perlu digandakan.

\---

# 4\. Conceptual ERD — Review dan Fit Feedback

## 4.1 Proposed Entity

Untuk kebutuhan Team 1, model konseptual minimum adalah:

1. **Product:** produk pakaian yang disewakan.
2. **Review:** review yang dibuat untuk suatu produk.
3. **FitFeedback:** nilai kategori yang disimpan sebagai enum pada Review, bukan tabel terpisah pada desain awal.

## 4.2 Proposed Diagram Relationship

```mermaid
erDiagram
    PRODUCT ||--o{ REVIEW : has

    PRODUCT {
        string id PK
    }

    REVIEW {
        string id PK
        string productId FK
        FitFeedback fitFeedback "nullable"
        datetime createdAt
    }
```

Makna hubungan:

* Satu Product dapat memiliki nol atau banyak Review.
* Setiap Review terkait dengan satu Product.
* Pada rancangan awal, satu Review memiliki maksimal satu nilai fit feedback. Asumsi ini perlu dikonfirmasi terhadap alur review yang sebenarnya.
* Review yang tidak memiliki fit feedback tetap dapat dihitung sebagai review, jika review tersebut memenuhi kriteria review yang dihitung.

## 4.3 Catatan integrasi model data

Diagram tersebut adalah model konseptual minimum untuk Team 1, bukan pernyataan bahwa database yang ada saat ini hanya memiliki field tersebut.

Sebelum implementasi:

* Periksa apakah model `Product` sudah ada.
* Periksa apakah model `Review` sudah ada.
* Periksa tipe primary key Product yang sebenarnya.
* Periksa apakah Review sudah memiliki `userId`, `rating`, `comment`, status, atau field lain.
* Koordinasikan perubahan model `Review` dengan Team 2.

Jika Review sudah menjadi model bersama, Team 1 cukup mengusulkan penambahan field yang diperlukan, bukan membuat tabel Review kedua.

\---

# 5\. Data Dictionary

## 5.1 Product

|Field|Tipe usulan|Keterangan|
|-|-|-|
|`id`|Mengikuti schema yang sudah ada|Primary key produk|

Field Product lain berada di luar kebutuhan desain T1-05 dan harus mengikuti model aplikasi yang sudah ada.

## 5.2 Review

|Field|Tipe usulan|Nullable|Keterangan|
|-|-|-|-|
|`id`|Mengikuti standar project (misalnya UUID/String)|Tidak|Primary key review|
|`productId`|Sama dengan tipe `Product.id`|Tidak|Foreign key ke Product|
|`fitFeedback`|Enum `FitFeedback`|Ya pada proposal awal|Persepsi reviewer terhadap fit pakaian|
|`createdAt`|DateTime|Tidak|Waktu review dibuat|

### Field existing yang perlu dipertahankan jika sudah tersedia

|Field|Alasan|
|-|-|
|`userId`|Menghubungkan review dengan reviewer|
|`rating`|Kebutuhan Team 2 untuk Overall Rating|
|`comment`|Isi review pada sistem review yang lebih luas|
|`status` atau field moderasi|Jika aplikasi memiliki status publikasi/moderasi review|

Jangan menambahkan field di atas secara duplikat jika sudah ada. Field baru harus disepakati bersama pemilik model Review dan Team 2.

\---

# 6\. Fit-Feedback Enum

## 6.1 Nilai yang diusulkan

```prisma
enum FitFeedback {
  RUNS\_SMALL
  TRUE\_TO\_SIZE
  RUNS\_LARGE
}
```

Nilai disimpan secara konsisten agar tidak muncul variasi string seperti `Runs small`, `runs-small`, dan `Small` untuk makna yang sama.

## 6.2 Apakah fit feedback wajib?

**Usulan awal:** jadikan `fitFeedback` nullable sampai product/lead mengonfirmasi bahwa fit feedback wajib pada setiap review.

Alasannya:

* Total review dan fit response merupakan dua angka yang berbeda.
* Review tanpa fit feedback tetap bisa menjadi review yang valid.
* Acceptance criteria Team 1 menyebut review count dan agregasi berdasarkan fit feedback, tetapi tidak secara eksplisit menyatakan bahwa pengiriman fit feedback wajib pada setiap review.
* Gantt T1-13 menyebut pengujian partial data, sehingga desain perlu menangani review yang tidak memiliki fit feedback.

Jika product lead mengonfirmasi bahwa fit feedback wajib, kolom dapat dibuat non-null setelah data existing dan proses submission dipastikan memenuhi aturan tersebut.

\---

# 7\. Aggregation Business Rules

## 7.1 Review count

Review count adalah jumlah review yang memenuhi kriteria kelayakan untuk suatu Product ID.

```text
Total Reviews = COUNT(eligible reviews for productId)
```

Usulan aturan:

* Review harus terkait dengan Product ID yang diminta.
* Review yang tidak memiliki fit feedback tetap dihitung.
* Jika aplikasi memiliki status draft, hidden, rejected, atau deleted, hanya review yang memang boleh ditampilkan kepada pengguna yang dihitung.
* Kriteria status harus mengikuti aturan aplikasi yang sudah ada dan disepakati bersama.

Jangan mengasumsikan semua record di tabel Review otomatis termasuk dalam jumlah yang ditampilkan jika sistem memiliki moderasi atau soft delete.

## 7.2 Fit-feedback aggregation

Backend mengelompokkan review yang memiliki nilai fit feedback valid:

|Kategori|Enum|Contoh count|
|-|-|-:|
|Runs Small|`RUNS\_SMALL`|20|
|True to Size|`TRUE\_TO\_SIZE`|65|
|Runs Large|`RUNS\_LARGE`|15|
|**Total valid fit response**||**100**|

Review dengan `fitFeedback = null` tidak masuk ke distribusi fitting.

## 7.3 Persentase distribusi

```text
percentage = (categoryCount / totalValidFitResponses) \* 100
```

Contoh:

```text
True to Size = (65 / 100) \* 100 = 65%
```

**Usulan format:** kembalikan persentase dengan satu angka desimal. Pembulatan tiap kategori dapat membuat jumlah persentase tampil menjadi 99,9% atau 100,1%; frontend tidak boleh mengasumsikan jumlah nilai persentase yang sudah dibulatkan selalu tepat 100,0%. Aturan presisi ini merupakan usulan karena PRD belum menentukan jumlah angka desimal untuk fitting.

Jika `totalValidFitResponses = 0`, semua count dan persentase dikembalikan sebagai 0, sedangkan `overallFit` bernilai `null`.

## 7.4 Penentuan Overall Fitting

**Usulan awal:** gunakan kategori dengan jumlah respons terbanyak (*plurality/most frequent category*) sebagai Overall Fitting jika kategori tersebut memiliki jumlah tertinggi yang unik.

Contoh:

|Kategori|Count|
|-|-:|
|RUNS\_SMALL|20|
|TRUE\_TO\_SIZE|65|
|RUNS\_LARGE|15|

Hasil: `TRUE\_TO\_SIZE`.

### Penanganan status = TIED

Jika dua atau tiga kategori memiliki jumlah tertinggi yang sama, usulan awal adalah:

* `overallFit = null`
* `status = TIED`
* Distribusi tetap dikembalikan agar pengguna tetap melihat hasil feedback.

Keputusan ini harus disetujui product lead/PM karena PRD belum menentukan kebijakan tie.

### Minimum jumlah respons

PRD tidak menentukan minimum jumlah fit response sebelum Overall Fitting ditampilkan. Karena itu, proposal awal tidak menambahkan minimum threshold. Jangan membuat threshold sendiri tanpa persetujuan product.

## 7.5 Pembedaan jumlah review dan jumlah fit response

Contoh:

```text
Total review          = 100
Review dengan fit data = 80
Review tanpa fit data  = 20
```

Maka:

* `totalReviews = 100`
* `responseCount = 80`
* Denominator persentase fitting = 80

Dua angka ini tidak boleh disamakan.

## 7.6 Ringkasan skenario

|Kondisi|`totalReviews`|`responseCount`|`overallFit`|Status fit|
|-|-:|-:|-|-|
|Tidak ada review|0|0|`null`|`NO\_DATA`|
|Ada review, tidak ada fit feedback|> 0|0|`null`|`NO\_DATA`|
|Ada fit feedback dan satu kategori tertinggi|> 0|> 0|Kategori tertinggi|`AVAILABLE`|
|Ada fit feedback tetapi hasil tertinggi tie|> 0|> 0|`null`|`TIED`|

Status dan bentuk response pada tabel merupakan proposal kontrak API. Nilai `AVAILABLE`, `NO\_DATA`, dan `TIED` adalah status hasil perhitungan pada response API; status tersebut tidak harus disimpan sebagai kolom atau enum di database.

\---

# 8\. API Contract yang Diusulkan

## 8.1 Endpoint summary

```http
GET /products/:productId/review-summary
```

Endpoint ini menggabungkan dua kebutuhan Team 1: total review dan ringkasan fitting. Nama endpoint dan bentuk response masih berupa usulan untuk disepakati bersama pemilik API dan frontend.

### Contoh response — data tersedia

```json
{
  "productId": "product-123",
  "totalReviews": 100,
  "fitSummary": {
    "responseCount": 100,
    "overallFit": "TRUE\_TO\_SIZE",
    "status": "AVAILABLE",
    "distribution": {
      "runsSmall": {
        "count": 20,
        "percentage": 20.0
      },
      "trueToSize": {
        "count": 65,
        "percentage": 65.0
      },
      "runsLarge": {
        "count": 15,
        "percentage": 15.0
      }
    }
  }
}
```

### Contoh response — belum ada review

```json
{
  "productId": "product-123",
  "totalReviews": 0,
  "fitSummary": {
    "responseCount": 0,
    "overallFit": null,
    "status": "NO\_DATA",
    "distribution": {
      "runsSmall": { "count": 0, "percentage": 0.0 },
      "trueToSize": { "count": 0, "percentage": 0.0 },
      "runsLarge": { "count": 0, "percentage": 0.0 }
    }
  }
}
```

### Contoh response — ada review tetapi tidak ada fit feedback

```json
{
  "productId": "product-123",
  "totalReviews": 10,
  "fitSummary": {
    "responseCount": 0,
    "overallFit": null,
    "status": "NO\_DATA",
    "distribution": {
      "runsSmall": { "count": 0, "percentage": 0.0 },
      "trueToSize": { "count": 0, "percentage": 0.0 },
      "runsLarge": { "count": 0, "percentage": 0.0 }
    }
  }
}
```

### Contoh response — kategori tie

```json
{
  "productId": "product-123",
  "totalReviews": 10,
  "fitSummary": {
    "responseCount": 10,
    "overallFit": null,
    "status": "TIED",
    "distribution": {
      "runsSmall": { "count": 5, "percentage": 50.0 },
      "trueToSize": { "count": 5, "percentage": 50.0 },
      "runsLarge": { "count": 0, "percentage": 0.0 }
    }
  }
}
```

### Usulan HTTP behavior

* `200 OK`: Product ditemukan dan summary berhasil dihitung, termasuk ketika belum ada review.
* `404 Not Found`: Product ID tidak ditemukan.
* `400 Bad Request`: Format Product ID tidak valid, jika format ID dapat divalidasi oleh API.
* `500 Internal Server Error`: Kegagalan yang tidak terduga.

Respons error perlu mengikuti standar error response backend yang disepakati bersama.

## 8.2 Real-time update

Requirement Team 1 menyebut review count harus diperbarui ketika review baru ditambahkan. Gantt juga memiliki T1-12 untuk update summary tanpa reload halaman.

Pilihan teknis:

|Opsi|Cara kerja|Penilaian|
|-|-|-|
|Polling|Frontend memanggil endpoint summary secara berkala|Paling sederhana, tetapi update memiliki jeda sesuai interval; lebih tepat disebut near-real-time|
|SSE|Backend mengirim event ke frontend melalui koneksi satu arah|Lebih sesuai untuk update server-to-client yang perlu terasa real-time, tetapi membutuhkan event publishing dan pengelolaan koneksi|

**Rekomendasi awal:** Evaluasi SSE terlebih dahulu jika yang dimaksud product adalah update yang didorong server ke halaman pengguna tanpa reload. Polling lebih sederhana, tetapi menghasilkan jeda sesuai interval sehingga lebih tepat disebut near-real-time. Pilihan akhirnya perlu disetujui lead/product setelah mempertimbangkan batasan deployment, kompleksitas koneksi, dan toleransi jeda yang dapat diterima.

Implementasi real-time berada pada task lanjutan (T1-12), bukan bagian utama implementasi T1-05. T1-05 cukup mendokumentasikan keputusan/arah integrasinya.

\---

# 9\. Contoh Prisma Schema

> \*\*Penting:\*\* Kode berikut adalah contoh schema minimal untuk menjelaskan model yang diusulkan, bukan file `schema.prisma` lengkap atau siap ditempel langsung. Jangan mengganti schema project sebelum repository aktual diperiksa. Tipe `Product.id`, model Product, field Review yang sudah ada, generator, datasource, konfigurasi Prisma, dan relasi antar-model harus disesuaikan dengan project serta versi Prisma yang digunakan.

## 9.1 Contoh minimum jika project baru dan ID Product menggunakan String

```prisma
enum FitFeedback {
  RUNS\_SMALL
  TRUE\_TO\_SIZE
  RUNS\_LARGE
}

model Product {
  id      String   @id @default(uuid())
  reviews Review\[]
}

model Review {
  id          String       @id @default(uuid())
  productId   String
  fitFeedback FitFeedback?
  createdAt   DateTime     @default(now())

  product     Product      @relation(fields: \[productId], references: \[id])

  @@index(\[productId])
}
```

## 9.2 Jika Product model sudah tersedia

Jangan membuat model Product baru. Tambahkan relation list ke model Product yang sudah ada, dengan tipe ID dan aturan relasi yang sesuai:

```prisma
model Product {
  // Field Product existing tetap dipertahankan.
  // Contoh: id Int @id @default(autoincrement())

  reviews Review\[]
}
```

Lalu model Review harus menggunakan tipe foreign key yang sama dengan Product.id. Contoh jika `Product.id` bertipe `Int`:

```prisma
enum FitFeedback {
  RUNS\_SMALL
  TRUE\_TO\_SIZE
  RUNS\_LARGE
}

model Review {
  id          String       @id @default(uuid())
  productId   Int
  fitFeedback FitFeedback?
  createdAt   DateTime     @default(now())

  product     Product      @relation(fields: \[productId], references: \[id])

  @@index(\[productId])
}
```

Potongan kedua hanya ilustrasi tipe relasi. Jika model Review existing sudah memiliki `id`, `userId`, `rating`, `comment`, `status`, timestamps, atau relasi lain, field tersebut harus dipertahankan dan disesuaikan—bukan dihapus lalu diganti dengan contoh minimal ini.

## 9.3 Alasan index

```prisma
@@index(\[productId])
```

Index pada `productId` membantu query yang sering mengambil atau menghitung review untuk satu produk. Jika nanti query berdasarkan status atau urutan tanggal menjadi kebutuhan nyata, index tambahan dapat dipertimbangkan berdasarkan pola query dan hasil pengujian, bukan ditambahkan tanpa alasan.

## 9.4 Catatan migrasi

* Perubahan schema harus dilakukan melalui Prisma migration sesuai workflow project.
* Jangan mengubah database secara manual tanpa migration yang terdokumentasi.
* Pastikan perubahan Review dikoordinasikan dengan Team 2 jika modelnya digunakan bersama.
* Jika data Review sudah ada, periksa dampak nullable/non-nullable sebelum menjalankan migration.
* Jangan mengasumsikan `onDelete: Cascade` atau perilaku penghapusan lain sebelum kebijakan data Product disepakati.

\---

# 10\. Proposal Repository Layer

## 10.1 Contoh tanggung jawab repository

Repository mengurus query database dan mengembalikan data mentah/agregat yang dibutuhkan service. Jika project memutuskan tidak memakai Repository Layer, operasi Prisma dapat ditempatkan di Service sesuai konvensi backend bersama; yang terpenting, aturan bisnis tetap tidak diletakkan di Controller.

Contoh kontrak method dan tipe hasil (ilustratif):

```typescript
// Sesuaikan import dengan lokasi Prisma Client yang digunakan project.
import type { FitFeedback } from '@prisma/client';

type FitFeedbackGroup = {
  fitFeedback: FitFeedback | null;
  \_count: { \_all: number };
};

interface ReviewsRepositoryContract {
  countEligibleByProduct(productId: string): Promise<number>;
  groupFitFeedbackByProduct(productId: string): Promise<FitFeedbackGroup\[]>;
}
```

`FitFeedbackGroup` adalah tipe internal untuk hasil pengelompokan jumlah review berdasarkan nilai fit feedback. Interface di atas hanya contoh kontrak TypeScript; jika interface perlu digunakan sebagai dependency injection token di NestJS, tim harus menyediakan token atau menggunakan abstract class karena interface TypeScript tidak tersedia saat runtime.

Contoh implementasi konseptual menggunakan Prisma:

```typescript
@Injectable()
export class ReviewsRepository {
  constructor(private readonly prisma: PrismaService) {}

  countEligibleByProduct(productId: string) {
    return this.prisma.review.count({
      where: {
        productId,
        // Tambahkan filter status hanya jika model dan aturan status memang ada.
      },
    });
  }

  groupFitFeedbackByProduct(productId: string) {
    return this.prisma.review.groupBy({
      by: \['fitFeedback'],
      where: { productId },
      \_count: { \_all: true },
    });
  }
}
```

Kode tersebut perlu disesuaikan dengan tipe ID, nama model, field, status kelayakan review, dan versi Prisma aktual. Kriteria review yang dianggap eligible harus konsisten antara query `count` dan query `groupBy`. Group `fitFeedback = null` harus diabaikan oleh perhitungan distribusi fitting, tetapi record-nya tetap dapat masuk ke total review. Implementasi dapat memfilter nilai null pada query atau mengabaikannya di service; pilih satu pendekatan yang jelas dan uji hasilnya.

## 10.2 Tanggung jawab service

Service menggabungkan hasil repository dan menerapkan aturan bisnis:

* Menentukan total review.
* Menghitung jumlah respons valid untuk setiap kategori.
* Menghitung persentase.
* Menentukan hasil overall fit, termasuk tie dan no-data.
* Membentuk object summary yang akan dikembalikan oleh controller.

Controller tidak boleh berisi query Prisma atau algoritma agregasi.

\---

# 11\. Rekomendasi Keputusan atas Daftar Pertanyaan dari Backend-Lead (Kak Kevin)

Bagian ini menanggapi daftar keputusan yang sudah dicatat Kak Kevin dalam `BackendFile.md`. Tujuannya adalah memberi proposal awal agar diskusi tim dapat berfokus pada persetujuan, koreksi, atau penetapan PIC untuk setiap keputusan yang masih terbuka.

|Topik dari BackendFile.md|Proposal Team 1|Status / pihak yang mengonfirmasi|
|-|-|-|
|Repository: siapa membuat dan mengelola?|Setup awal mengikuti PIC T1-03 pada Gantt (Kevin dan Indira). Penanggung jawab akhir untuk administrasi akses, branch protection, dan pemeliharaan repository perlu ditegaskan oleh tim; jika backend dipakai bersama Team 1 dan Team 2, aturan akses dan kontribusinya juga perlu disepakati bersama.|PIC setup mengikuti Gantt; owner/pengelola jangka panjang perlu dikonfirmasi.|
|Tech stack|NestJS + TypeScript + Prisma ORM.|Rekomendasi; wajib mendapat persetujuan SDC sesuai brief.|
|Database|PostgreSQL. Supabase dapat dipilih sebagai provider jika disetujui dan sesuai kebutuhan akses tim.|Engine diusulkan; provider dan credential belum final.|
|Deployment|Gunakan platform yang disetujui tim dan konsisten dengan kebutuhan frontend-backend. Jangan memilih provider sebelum environment, akses, dan batasan program dikonfirmasi.|Belum diputuskan pada sumber yang tersedia.|
|Real-time: SSE atau Polling?|SSE lebih sesuai jika requirement real-time ditafsirkan sebagai push dari server. Polling adalah fallback lebih sederhana tetapi memiliki jeda dan harus disetujui sebagai near-real-time.|Rekomendasi teknis; T1-12 dan lead perlu menyetujui.|
|Review creation: siapa PIC?|Bukan user story yang secara eksplisit dialokasikan ke Team 1. Utamakan integrasi dengan proses review existing. Jika proses tersebut belum tersedia, lead perlu menetapkan PIC/scope tambahan.|Dependency/scope gap yang perlu ditetapkan lead.|
|Database schema: Product dan Review sudah ada?|Periksa repository/database yang tersedia sebelum migration. Jika ada, extend model existing. Jika belum ada, gunakan ERD dan Prisma draft pada dokumen ini sebagai starting point.|Belum diketahui dari dokumen.|
|Git workflow|`main` untuk kode stabil; setiap task memakai branch terpisah; perubahan masuk melalui Pull Request.|Rekomendasi, mengikuti BackendFile.md.|
|Code review: minimal approval?|Minimal satu approval dari anggota tim lain sebelum merge; perubahan schema/API sebaiknya ditinjau Kevin atau backend maintainer.|Usulan aturan tim, bukan requirement eksplisit.|
|API contract|Gunakan proposal `GET /products/:productId/review-summary` untuk menggabungkan review count dan fit summary.|Usulan; koordinasikan dengan Zaid, Kevin, dan frontend.|

## 11.1 Git branch dan commit proposal

Contoh branch:

```text
feature/review-summary-model
feature/review-count
feature/fit-aggregation
feature/review-summary-api
fix/fit-summary-empty-state
```

Contoh Conventional Commits:

```text
feat: add fit feedback enum
feat: add review summary repository
feat: implement fit distribution aggregation
test: cover empty fit feedback cases
fix: handle tied fit categories
docs: document review summary API
```

Setiap developer mengerjakan branch sendiri, push perubahan, membuat Pull Request, mendapatkan review, lalu merge ke `main` setelah disetujui.

## 11.2 Environment dan keamanan

Mengikuti proposal backend dari Kak Kevin:

* Gunakan `.env` untuk konfigurasi lokal.
* Sediakan `.env.example` tanpa secret asli.
* Masukkan `.env` ke `.gitignore`.
* Jangan commit database password, API key, atau credential.
* Bagikan akses database melalui mekanisme yang disetujui tim, bukan melalui repository publik.

Contoh `.env.example`:

```env
DATABASE\_URL="your\_database\_connection\_string"
PORT=3000
```

## 11.3 Testing dan dokumentasi

Pengujian minimal untuk fitur Team 1:

* Review count untuk produk dengan banyak review.
* Review count untuk produk tanpa review.
* Review tanpa fit feedback tetap dihitung sebagai review.
* Distribusi untuk ketiga kategori.
* Persentase menggunakan jumlah fit response valid.
* Produk dengan review tetapi tanpa fit feedback.
* Data partial.
* Kategori dengan jumlah tertinggi yang unik.
* Kondisi tie.
* Product ID tidak ditemukan.
* Response API sesuai kontrak.

README backend setidaknya menjelaskan stack, instalasi, environment, migration, cara menjalankan project, endpoint, testing, dan workflow Git/PR. Dokumentasi API dapat menggunakan Swagger jika disepakati.

\---

# 12\. Pembagian Tugas dan Hubungan dengan Gantt

Mengikuti Task Details yang tersedia, hubungan pekerjaan yang relevan adalah:

|Task|Deskripsi|PIC pada Gantt|Hubungan dengan T1-05|
|-|-|-|-|
|T1-05|Design review and fit-feedback data model|Rio + Fajri|Task desain dasar|
|T1-06|Review count aggregation|Kevin + Rio|Menggunakan definisi Review dan Product|
|T1-07|Fitting aggregation algorithm|Fajri + Fakhridho|Menggunakan enum dan aturan agregasi fit|
|T1-08|Build review summary API|Zaid + Kevin|Menggunakan kontrak API dan output agregasi|
|T1-12|Implement real-time review updates|Zaid + Anton|Menggunakan sumber summary yang diperbarui|
|T1-13|Unit tests for aggregation|Rio + Fakhridho|Menguji aturan bisnis yang ditetapkan|
|T1-17|Project documentation|Hennie + Rio|Mendokumentasikan keputusan dan penggunaan API|

**Implikasi:** hasil T1-05 harus dibagikan kepada Kevin, Fajri, Fakhridho, Zaid, dan developer frontend yang relevan agar implementasi tidak berjalan dengan asumsi berbeda.

\---

# 13\. Definition of Done — T1-05

T1-05 dapat dianggap selesai ketika:

* \[ ] Ruang lingkup Team 1 dan batasan terhadap Team 2 terdokumentasi.
* \[ ] ERD konseptual Product–Review disepakati.
* \[ ] Field Review dan relasinya didokumentasikan atau diverifikasi terhadap schema existing.
* \[ ] Tiga nilai FitFeedback didefinisikan.
* \[ ] Optionality fit feedback diputuskan atau dicatat sebagai keputusan yang menunggu product approval.
* \[ ] Aturan review count dan kelayakan review terdokumentasi.
* \[ ] Aturan distribusi, persentase, empty state, partial data, dan tie terdokumentasi.
* \[ ] API contract disiapkan dan ditinjau pihak terkait.
* \[ ] Repository layer dibahas sebagai rekomendasi arsitektur.
* \[ ] Pertanyaan teknis dari BackendFile.md memiliki proposal keputusan dan PIC konfirmasi.
* \[ ] Dokumen ditinjau bersama Kevin dan Fajri serta dibagikan ke anggota yang terdampak.

**Output akhir T1-05:** ERD, data dictionary, FitFeedback enum, business rules, API contract, contoh Prisma schema, dan daftar keputusan teknis.

\---

# 14\. Sumber Acuan

Dokumen ini disusun berdasarkan sumber yang diberikan untuk proyek WeRent:

1. **WeRent.pdf — Product Requirement Document (PRD):** konteks masalah, tujuan review page, sub-feature, user story, dan acceptance criteria.
2. **PRD Implementation.docx — RevoU Project Assignment:** tujuan project, persyaratan deliverable, pembagian Team 1/Team 2.
3. **WeRent\_Team1\_Gantt\_Schedule.xlsx:** jadwal, PIC, task dependency, story points, Task Details, dan CPM.
4. **BackendFile.md — Proposal Backend dari Kak Kevin:** pilihan stack, arsitektur awal, workflow Git, environment, struktur backend, API contract, testing, dokumentasi, dan daftar keputusan tim.

## Catatan akhir

Dokumen ini adalah proposal desain teknis untuk membantu Team 1 menyepakati fondasi data sebelum implementasi. Dokumen ini tidak mengklaim bahwa schema, endpoint, provider database, atau strategi real-time sudah tersedia atau telah disetujui. Semua contoh harus disesuaikan dengan repository, schema existing, dan keputusan project lead.

