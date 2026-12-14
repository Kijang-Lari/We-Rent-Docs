> **Dokumen historis (diarsipkan pada 14 Desember 2026)**
>
> Dokumen ini adalah draf awal proposal Backend untuk Sprint 0 dan disimpan tanpa perubahan isi sebagai catatan riwayat. Isinya **tidak lagi menjadi acuan kerja**.
>
> - Contoh endpoint `GET /products/:productId/rating` dan pagination review di dalamnya adalah scope Team 2, bukan scope Team 1.
> - Keputusan dan kontrak yang disepakati kemudian tercatat di [Team 1 Merged Implementation Specification](../04-technical-design/Team1-Merged-Implementation-Specification.md) dan [Keputusan Teknis Team 1](../05-decisions/Team1-Technical-Decisions.md).
> - Implementasi aktual dan perbedaannya dari rencana dijelaskan di [Integrasi Frontend dan Backend](../04-technical-design/frontend-backend-integration.md).
>
> Lokasi asal: `docs/04-technical-design/Backend-Technical-Proposal.md`.

---

# Pemilihan monorepo atau polyrepo

## alasan memilih polyrepo

[-] untuk project ini, saya merekomendasikan polyrepo karena frontend dan backend memiliki kebutuhan development, dependency, serta deployment yang berbeda. Selain itu, pendekatan ini lebih sesuai dengan workflow Git yang sudah kita pelajari selama Faculty. Dengan memisahkan repository, pengelolaan branch, pull request, dan deployment masing-masing aplikasi juga lebih sederhana.

## Analyze PRD and finalize acceptance criteria (T1-01)

hal-hal yang akan kukerjakan dari sisi backend bersama kak Rio dan kak Fajri
[-] Memastikan kebutuhan overall rating
[-] Memastikan keubutuhan review section
[-] Memahami kebutuhan data review dan rating
[-] Mengidentifikasi dependensi dengan fitur lain khususnya pembuatan review
[-] Memastikan Acceptance criteria bisa diuji

**Acceptance Criteria**
[-] overall rating Backend mengembalikan rata-rata rating dengan satu angka desimal
[-] rating kosong Backend mengembalikan nilai 0 dan jumlah review 0
[-] review section Backend mengembalikan review berdasarkan product ID
[-] Pagination Backend menyediakan cursor untuk mengambil review berikutnya

## Define technology stack and architecture (T1-02)

Menentukan teknologi dan gambaran bagaimana sistem backend akan dibangun.
**TechStack dari sisi backend** :
[-] NestJS
[-] Typescript
[-] Prisma ORM
[-] Real-time menggunakan SSE/Polling
dibagian realtime ini kita akan memilih dan akan diskusikan dengan tim frontend:
_SSE_ : Server-Sent Events ini nanti Frontend cuma membuka satu jalur koneksi ke backend, lalu backend secara otomatis push data dan angka rating _terbaru_ ke layar pengguna setiap kali ada orang lain mengirim ulasan. / SSE ini implementasinya sedikit sulit dan aku ga terlalu paham.
_Polling_ : Frontend yang aktif bertanya ke backend secara berkala (misalnya setiap 10 atau 30 detik) untuk mengecek apakah ada ulasan atau perubahan rating baru.
kelebihan dari polling ini, dia menggunakan endpoint REST API biasa (GET /products/:id/rating) sehingga tidak perlu konfigurasi tambahan, kekuranganya cuma ada jeda waktu sampai data terbaru muncul, • dan server tetap menerima request meskipun tidak ada ulasan baru.
[-] untuk database dan deployment masih harus dibicarakan dengan teman teman backend

**Backend Architecture**
seperti hal yang sudah kita pelajari di faculty, jadi alurnya:
Controller -> Service -> Prisma ORM -> PostgreSQL(Database) -> controller mengembalikan respon

## Set up repository and development environment (T1-03)

_Laporan dari sisi backend untuk kriteria selesai ditahap ini_

- [ ] Repository backend sudah tersedia
- [ ] Project Backend sudah bisa dijalankan secara lokal
- [ ] Dependency sudah terpasang
- [ ] Environment variable sudah disiapkan
- [ ] Koneksi database sudah dikonfigurasi
- [ ] Struktur folder backend sudah disepakati
- [ ] Git workflow dan aturan commit sudah jelas dan juga harus PR (pull request)

Jika keputusan akhir dari tim backend nanti akan menggunakan NestJS, PrismaORM, dan PostgreeSQL, maka beberapa dependecy inti ini akan kita install:
[-] @nestjs/core, @nestjs/common, @nestjs/config (NestJS)
[-] Prisma, @prisma/client (Prisma)
[-] class-validator, class-transformer (Validasi data)

Misal kak Rio dan kak fajri setuju kami akan menggunakan supabase, maka aku akan setup dan memberikan akses dashboard ke anggota backend, dan aku akan send connection string dari url database lewat wa
supaya bisa disimpan di env lokal masing-masing.

---

## Tambahan: Git workflow dan collaboration

Agar seluruh anggota backend memiliki cara kerja yang sama, saya mengusulkan workflow Git sebagai berikut:

**1. Branch strategy**

- `main` digunakan sebagai branch utama yang berisi kode stabil.
- Setiap task atau fitur dikerjakan pada branch terpisah.
- Developer tidak melakukan perubahan langsung ke branch `main`.

Contoh penamaan branch:

- `feature/review-count`
- `feature/review-summary`
- `feature/review-pagination`
- `fix/review-validation`

**2. Pull Request (PR)**

Alur pengerjaan yang diusulkan:

1. Developer mengambil task dari backlog.
2. Developer membuat feature branch dari `main`.
3. Developer mengerjakan task dan melakukan commit.
4. Developer melakukan push ke repository.
5. Developer membuat Pull Request menuju `main`.
6. Anggota backend lain melakukan code review.
7. Setelah disetujui dan tidak ada konflik, PR dapat di-merge.

**3. Commit convention**

Saya mengusulkan penggunaan Conventional Commits agar riwayat perubahan lebih mudah dibaca.

Contoh:

- `feat: add review count aggregation`
- `feat: implement review summary endpoint`
- `fix: handle empty review rating`
- `docs: update backend README`
- `test: add review service unit tests`

---

## Tambahan: Environment configuration dan keamanan

Setiap anggota backend perlu memiliki konfigurasi environment lokal masing-masing.

File yang digunakan:

- `.env` untuk menyimpan konfigurasi dan credential lokal.
- `.env.example` sebagai contoh variabel yang dibutuhkan project tanpa berisi credential asli.

Contoh isi `.env.example`:

```env
DATABASE_URL="your_database_connection_string"
PORT=3000
```

Hal yang perlu aku dan tim backend diperhatikan:

- File `.env` tidak boleh di-commit ke repository.
- Pastikan `.env` masuk ke `.gitignore`.
- Credential database tidak boleh dibagikan secara terbuka melalui repository.
- Jika menggunakan Supabase, akses dashboard dan credential perlu diberikan dengan cara yang aman.
- Setiap anggota backend harus bisa menjalankan project menggunakan konfigurasi lokal masing-masing.

---

## Tambahan: Backend project structure

Jika tim menyepakati penggunaan NestJS, saya mengusulkan struktur folder awal seperti berikut:

```text
backend/
├── src/
│   ├── products/
│   │   ├── products.controller.ts
│   │   ├── products.service.ts
│   │   └── products.module.ts
│   │
│   ├── reviews/
│   │   ├── reviews.controller.ts
│   │   ├── reviews.service.ts
│   │   └── reviews.module.ts
│   │
│   ├── prisma/
│   │   ├── prisma.module.ts
│   │   └── prisma.service.ts
│   │
│   ├── app.module.ts
│   └── main.ts
│
├── prisma/
│   └── schema.prisma
│
├── test/
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

Struktur ini masih berupa usulan awal saya dan dapat disesuaikan dengan kebutuhan serta pembagian module backend.

---

## Tambahan: API contract dan koordinasi dengan frontend

Sebelum backend mulai mengimplementasikan endpoint, saya mengusulkan agar tim backend dan frontend menyepakati API contract terlebih dahulu.

API contract merupakan kesepakatan mengenai endpoint, parameter request, dan bentuk response yang akan digunakan frontend untuk berkomunikasi dengan backend.

Contoh endpoint yang dibutuhkan:

**1. Overall Rating**

`GET /products/:productId/rating`

Contoh response:

```json
{
  "productId": "product-123",
  "averageRating": 4.5,
  "totalReviews": 120
}
```

**2. Review Section**

`GET /products/:productId/reviews?limit=10&cursor=review-001`

Contoh response:

```json
{
  "data": [
    {
      "id": "review-001",
      "rating": 5,
      "comment": "The product is great!",
      "createdAt": "2026-12-01T10:00:00Z"
    }
  ],
  "pagination": {
    "nextCursor": "review-001",
    "hasNextPage": true
  }
}
```

Format tersebut merupakan contoh awal. Nama endpoint, parameter, dan struktur response akan disepakati bersama tim frontend.

---

## Tambahan: Testing dan quality assurance

Saya mengusulkan agar setiap fitur backend memiliki pengujian sebelum diintegrasikan ke branch utama.

Hal yang perlu diuji:

- [ ] Endpoint overall rating mengembalikan rata-rata yang benar.
- [ ] Rata-rata rating dibulatkan menjadi satu angka desimal.
- [ ] Produk tanpa review mengembalikan nilai rata-rata 0 dan jumlah review 0.
- [ ] Review yang dikembalikan sesuai dengan Product ID.
- [ ] Cursor-based pagination dapat mengambil kumpulan review berikutnya.
- [ ] Tidak ada review yang terduplikasi atau terlewat dalam pagination.
- [ ] Validasi rating memastikan nilai berada dalam rentang 1–5.
- [ ] Response API sesuai dengan API contract yang telah disepakati.

Pengujian dapat dilakukan melalui unit testing, integration testing, dan pengujian endpoint menggunakan Postman.

---

## Tambahan: Dokumentasi backend

Saya mengusulkan agar repository backend memiliki dokumentasi yang memudahkan anggota tim lain menjalankan dan memahami project.

Dokumentasi minimal mencakup:

- [ ] Penjelasan singkat mengenai project.
- [ ] Tech stack yang digunakan.
- [ ] Prasyarat instalasi.
- [ ] Cara melakukan instalasi dependency.
- [ ] Cara mengatur environment variable.
- [ ] Cara menjalankan backend secara lokal.
- [ ] Informasi endpoint API.
- [ ] Penjelasan workflow Git dan Pull Request.

Untuk dokumentasi API, tim dapat menggunakan Swagger apabila disepakati.

---

## Tambahan: Hal yang perlu diputuskan bersama tim backend

Sebelum implementasi dimulai, ada beberapa keputusan yang perlu disepakati bersama Kak Rio dan Kak Fajri:

| Topik           | Hal yang perlu diputuskan                                                 |
| --------------- | ------------------------------------------------------------------------- |
| Repository      | Siapa yang membuat dan mengelola repository backend?                      |
| Tech stack      | Apakah seluruh anggota setuju menggunakan NestJS, TypeScript, dan Prisma? |
| Database        | Apakah menggunakan PostgreSQL melalui Supabase atau layanan lain?         |
| Deployment      | Platform apa yang akan digunakan untuk deployment backend?                |
| Real-time       | Apakah menggunakan SSE atau polling?                                      |
| Review creation | Siapa yang bertanggung jawab atas fitur pembuatan review?                 |
| Database schema | Apakah model Product dan Review sudah tersedia?                           |
| Git workflow    | Apakah semua perubahan harus melalui Pull Request?                        |
| Code review     | Berapa minimal approval sebelum PR di-merge?                              |
| API contract    | Bagaimana format request dan response yang disepakati bersama frontend?   |

---

## Definition of Done — Backend Sprint 0

Sprint 0 dari sisi backend dapat dianggap selesai apabila:

- [ ] Repository backend tersedia dan dapat diakses seluruh anggota backend.
- [ ] Tech stack dan arsitektur backend telah disepakati.
- [ ] Project backend berhasil dijalankan secara lokal.
- [ ] Dependency utama sudah terpasang.
- [ ] Environment variable sudah dikonfigurasi.
- [ ] Koneksi database berhasil dilakukan.
- [ ] Struktur folder dan module backend sudah disepakati.
- [ ] Git workflow, branch strategy, dan Pull Request sudah ditentukan.
- [ ] README berisi panduan menjalankan project.
- [ ] Acceptance Criteria untuk fitur backend sudah jelas.
- [ ] Backlog pekerjaan backend siap dikerjakan pada Sprint 1.
