# 02 · Keputusan tech stack

> **Status:** Draf · **Diperbarui:** 2026-11-28
>
> **Ringkasan:** Next.js 16 full-stack dalam monorepo npm workspaces + Turborepo; PostgreSQL (Neon) lewat Prisma; Better Auth;
> zod untuk semua batas data; Tailwind v4 + Radix; kode pelajar dijalankan di browser; deploy di Vercel. Di client:
> Zustand untuk state progres, Dexie (IndexedDB) untuk penyimpanan lokal, tanpa library fetch, form, atau toast. Setiap
> keputusan dicatat sebagai ADR beserta alternatif yang ditolak dan kapan perlu ditinjau ulang.

Konteks yang berlaku untuk semua ADR:

- Pengembang satu orang, paling kuat di TypeScript.
- Butuh SEO untuk halaman publik.
- Butuh backend untuk akun dan sinkron progres, tetapi bebannya ringan: CRUD dan agregasi.
- Hitungan kasar: 10 ribu pelajar aktif per hari × ±50 penyimpanan per sesi ≈ 500 ribu request per hari ≈ 6
  request/detik rata-rata, ±60 saat puncak. Ini ringan untuk satu Postgres kecil.
- Penilaian jawaban berjalan di browser, jadi server tidak terbebani oleh eksekusi kode.

Format setiap ADR: **Status**, **Keputusan**, **Alasan**, **Alternatif yang ditolak**, **Konsekuensi**, **Tinjau ulang
bila**.

---

## ADR-001 · Framework: Next.js (App Router) + React 19 + TypeScript strict

- **Status:** Draf (dipilih pemilik 2026-11-27)
- **Keputusan:** Next.js versi stabil terbaru dari lini 16.x saat proyek dimulai (catat versi persisnya di sini saat
  inisialisasi), App Router, React 19, TypeScript `strict`.
- **Alasan:**
  - Render di server (SSG/ISR/SSR) untuk halaman publik, sehingga terindeks dan punya pratinjau tautan.
  - Routing berbasis berkas: tidak perlu router buatan sendiri (masalah v1).
  - Satu bahasa dari UI sampai backend, dan kode TypeScript v1 bisa dibawa hampir apa adanya.
  - Ekosistem dan dukungan hosting paling luas.
- **Alternatif yang ditolak:**
  - **React SPA (Vite) seperti v1:** SEO lemah, dan backend tetap harus dibuat terpisah.
  - **Laravel + React (Inertia):** dua bahasa. Kurikulum dan penilai TypeScript tidak bisa dipakai bersama di backend.
    SSR tetap butuh Node.
  - **Next.js + Go:** keunggulan Go (konkurensi, performa) belum dibutuhkan untuk beban CRUD. Dua bahasa, dan type harus
    disinkronkan lewat OpenAPI.
  - **React Router v7 (framework mode) / TanStack Start:** layak secara teknis, tetapi ekosistem dan dukungan hosting
    lebih kecil, dan pemilik memilih Next.js.
- **Konsekuensi:** perlu memahami batas Server/Client Component. Komponen interaktif (editor, worker SQL) WAJIB
  `"use client"`.
- **Tinjau ulang bila:** Next.js mengubah model rendering secara besar, atau biaya/batas hosting menjadi masalah.

## ADR-002 · Arsitektur: "A modular", siap dipecah ke "B"

- **Status:** Draf (dipilih pemilik 2026-11-27)
- **Keputusan:** satu aplikasi Next.js yang juga menjadi backend (Server Actions, Route Handlers). Logika domain dan
  akses data berada di `packages/` tanpa impor Next.js atau React, sehingga backend bisa dipindah ke NestJS (`apps/api`)
  tanpa menulis ulang. Rincian di [03-arsitektur.md](03-arsitektur.md).
- **Alasan:** untuk satu orang, B (Next.js + NestJS sejak awal) diperkirakan 1,5–2× lebih lambat di tahun pertama.
  Penyebabnya: dua deploy, kontrak API, cookie lintas subdomain, dan Server Component yang harus memanggil API lewat HTTP.
  Padahal beban backend ringan dan skalabilitas server bukan pembeda pada skala realistis.
- **Alternatif yang ditolak:**
  - **B sejak hari pertama:** overhead terlalu besar untuk satu orang (lihat alasan).
  - **A tanpa aturan lapisan:** cepat di awal, tetapi logika tersebar di komponen dan action, sehingga sulit dipecah
    dan sulit dirawat.
- **Konsekuensi:** disiplin lapisan WAJIB dijaga (aturan impor diperiksa otomatis, lihat
  [03](03-arsitektur.md#aturan-lapisan)).
- **Tinjau ulang bila:** salah satu [pemicu pindah ke B](03-arsitektur.md#pemicu-pindah-ke-b) terjadi.

## ADR-003 · Monorepo: npm workspaces + Turborepo

- **Status:** Draf (pemilik memilih npm 2026-11-29)
- **Keputusan:**
  - npm workspaces untuk paket, dideklarasikan lewat field `workspaces` di `package.json` root
    (`["apps/*", "packages/*"]`).
  - Turborepo untuk menjalankan tugas (build, test, lint, typecheck) dengan cache.
  - Nama paket internal memakai scope `@repo/*`, netral terhadap nama produk.
- **Alasan:**
  - Paket bersama dibutuhkan sejak awal, supaya pindah ke B tetap murah.
  - npm sudah dipakai di v1 dan sudah terpasang bersama Node, jadi tidak ada alat baru.
  - Turborepo ringan, mendukung npm workspaces, dan cache-nya mempercepat CI.
- **Alternatif yang ditolak:**
  - **pnpm:** lebih cepat dan lebih ketat. Pemilik memilih npm agar alatnya sama dengan v1. pnpm juga berjalan di Windows,
    jadi peralihan nanti tetap mungkin.
  - **Yarn:** tidak memberi keunggulan berarti dibanding npm untuk proyek ini, dan menambah satu alat lagi.
  - **Nx:** fitur lebih banyak, tetapi lebih berat dari yang dibutuhkan satu orang.
- **Konsekuensi:**
  - Perintah proyek memakai `npm` (mis. `npm run dev`, `npm install <paket> -w @repo/services`).
  - npm tidak ketat terhadap dependensi yang tidak dideklarasikan: paket bisa tanpa sengaja memakai library milik paket
    lain. Karena itu setiap paket WAJIB mendeklarasikan sendiri semua dependensinya di `package.json`-nya, dan ini dicek
    ESLint (aturan `no-extraneous-dependencies`).
- **Tinjau ulang bila:**
  - instalasi atau CI menjadi lambat;
  - masalah dependensi yang tidak dideklarasikan sering terjadi;
  - jumlah paket dan aplikasi tumbuh sampai butuh generator dan aturan modul yang lebih kuat.

## ADR-004 · Database: PostgreSQL (Neon pada awalnya)

- **Status:** Draf
- **Keputusan:** PostgreSQL. Di-host di Neon (paket gratis di awal, Launch saat tumbuh). Koneksi dari serverless WAJIB
  lewat driver serverless atau pooler Neon.
- **Alasan:** relasional (pengguna, progres, ujian), JSONB untuk data fleksibel, dan standar industri. Neon punya paket
  gratis, database tidur saat tidak dipakai, dan branch database untuk preview.
- **Alternatif yang ditolak:**
  - **Supabase:** proyek gratis dijeda setelah 7 hari tidak aktif, dan ada risiko logika tersebar di aturan database
    (RLS). Lock-in lebih tinggi.
  - **MySQL:** layak, tetapi Postgres lebih kaya fitur untuk kebutuhan ini dan didukung penuh oleh Prisma.
  - **SQLite terdistribusi (Turso/D1):** menarik, tetapi ekosistemnya lebih kecil untuk auth dan analitik.
- **Konsekuensi:** skema dan migrasi dikelola di `packages/db`. Hanya Postgres standar yang dipakai (tanpa fitur khusus
  Neon), sehingga bisa pindah penyedia. Region usulan: Singapura (terdekat ke pengguna Indonesia). Lokasi data di luar
  Indonesia diungkapkan di kebijakan privasi; pastikan kesesuaiannya dengan UU PDP sebelum rilis publik.
- **Tinjau ulang bila:** biaya Neon melewati biaya Postgres di VPS sendiri, atau butuh fitur di luar Postgres standar.

## ADR-005 · ORM: Prisma

- **Status:** Draf (pemilik memilih Prisma 2026-11-29, menggantikan usulan Drizzle)
- **Keputusan:**
  - Prisma ORM versi stabil terbaru saat inisialisasi. Catat versi persisnya di sini.
  - Skema ada di `packages/db/prisma/schema.prisma`.
  - Migrasi memakai `prisma migrate`, dan berkas migrasinya di-commit.
  - Koneksi ke Neon memakai driver adapter Neon untuk serverless.
- **Alasan:**
  - Pilihan pemilik.
  - Matang dan dokumentasinya luas.
  - Skema deklaratif mudah dibaca.
  - Studio membantu melihat data.
  - Didukung adapter resmi Better Auth.
  - Dipakai luas bersama NestJS, jadi pindah ke B tidak butuh ganti ORM.
- **Alternatif yang ditolak:**
  - **Drizzle:** lebih tipis dan lebih dekat ke SQL. Pemilik memilih Prisma.
  - **Query builder tanpa ORM (Kysely):** tidak mengurus skema dan migrasi.
- **Konsekuensi:**
  - Service menerima client database sebagai parameter (`ServiceContext.db`), tidak memakai global, agar mudah diuji dan
    mudah dibungkus NestJS.
  - Type model Prisma DILARANG keluar dari `services`. Service memetakan hasil query ke bentuk kontrak.
  - Client Prisma dibangkitkan (`prisma generate`) sebagai bagian dari build paket `db`.
- **Tinjau ulang bila:**
  - ada query yang tidak bisa diekspresikan dengan nyaman (gunakan `$queryRaw` bertipe dulu);
  - ukuran bundle atau cold start serverless menjadi masalah.

## ADR-006 · Auth: Better Auth, login opsional

- **Status:** Draf
- **Keputusan:** Better Auth, self-hosted, data di Postgres sendiri. Metode masuk usulan: email + password (dengan
  verifikasi email), Google, dan GitHub. Konfigurasinya di `packages/auth` supaya bisa dipakai `apps/web` sekarang dan
  `apps/api` nanti. **Login opsional:** tamu tetap bisa belajar dengan progres di browser.
- **Alasan:** auth buatan sendiri berisiko tinggi (hashing, rotasi session, CSRF, rate limit, token reset, OAuth, penautan
  akun). Better Auth gratis (MIT), tanpa tarif per pengguna, dan tanpa lock-in.
- **Alternatif yang ditolak:**
  - **Dibuat dari nol:** risiko keamanan, dan waktu habis untuk hal yang sudah dipecahkan.
  - **Clerk:** terkelola dengan tier gratis besar (±50 ribu pengguna per bulan), tetapi biaya naik tajam setelahnya dan
    data pengguna berada di pihak lain.
  - **Auth.js (NextAuth):** dalam mode pemeliharaan; timnya bergabung ke Better Auth.
  - **Supabase Auth:** mengikat ke Supabase (ditolak di ADR-004).
- **Konsekuensi:** session berbasis cookie pada origin yang sama. API untuk klien non-web memakai token (plugin bearer/API
  key) saat dibutuhkan.
- **Tinjau ulang bila:** butuh SSO organisasi (SAML) atau fitur enterprise.

## ADR-007 · Validasi dan kontrak: zod di `packages/contracts`

- **Status:** Draf
- **Keputusan:** setiap data yang melewati batas sistem WAJIB divalidasi dengan skema zod dari `packages/contracts`.
  Batas yang dimaksud: input Server Action, body Route Handler, response yang dibaca HTTP client, data dari penyimpanan
  lokal (IndexedDB dan `localStorage`), file cadangan v1, dan variabel lingkungan. Type diturunkan dari skema
  (`z.infer`), tidak ditulis dua kali.
  - **Setiap operasi** backend ↔ frontend (Server Action, Route Handler) punya kontrak: payload, sukses, dan error dalam
    satu berkas.
  - Kontrak dikelompokkan per domain, satu berkas per operasi (keputusan pemilik 2026-11-29). Contoh:
    `contracts/src/profile/updateDisplayName.ts`.
  - Bentuk hasil (`Result`) dan daftar `ErrorCode` juga ada di `contracts`.

  Lihat [06](06-alur-data.md#kontrak-payload-sukses-dan-error) dan [03](03-arsitektur.md#isi-packagescontracts).
- **Alasan:** satu sumber kebenaran untuk bentuk data. Bisa dipakai ulang oleh NestJS nanti (lewat integrasi zod).
  Penjaga data v1 (karantina, fixture emas) diteruskan dengan cara ini.
- **Alternatif yang ditolak:**
  - **class-validator:** gaya NestJS, tetapi tidak cocok untuk Server Actions dan browser.
  - **tRPC:** bagus untuk A, tetapi menambah lapisan yang harus dibongkar saat pindah ke B. Server Actions sudah
    type-safe.
  - **ts-rest:** kontrak REST siap pakai untuk Next.js dan NestJS. Belum perlu, karena endpoint HTTP baru dua dan
    ts-rest tidak mencakup Server Action. Objek kontrak buatan sendiri cukup.
  - **Kontrak dikelompokkan per jenis** (folder `payloads/`, `responses/`, `errors/`): satu endpoint tersebar di tiga
    folder, dan bagian error mudah terlupa.
- **Konsekuensi:** `packages/contracts` tidak boleh bergantung pada paket lain selain zod.
- **Tinjau ulang bila:** muncul standar kontrak yang lebih baik untuk kedua sisi.

## ADR-008 · Styling dan UI: Tailwind CSS v4 + Radix + token tema v1

- **Status:** Draf
- **Keputusan:**
  - Tailwind CSS v4. Palet terang/gelap v1 dipindah menjadi token di `@theme` atau variabel CSS. Nilai gelap tetap
    nilai asli, nilai terang yang sudah dihitung kontrasnya ikut dibawa.
  - Komponen primitif aksesibel dari Radix, dengan pola shadcn/ui (komponen disalin ke repo, bukan dependensi tertutup).
  - Ikon dari lucide.
- **Alasan:** v1 sudah memakai Tailwind dan Radix, dan pemilik sudah menyetujui shadcn/ui "secukupnya". Tailwind v4 lebih
  cepat dan konfigurasinya berbasis CSS.
- **Alternatif yang ditolak:**
  - **CSS-in-JS:** biaya runtime dan kurang cocok dengan Server Components.
  - **Tetap Tailwind 3.4:** v2 adalah titik yang tepat untuk naik versi.
- **Konsekuensi:** pemeriksaan kontras otomatis v1 (pasangan warna dari kode + pemindai halaman) diteruskan di v2.
- **Tinjau ulang bila:** butuh design system terpisah untuk banyak aplikasi.

## ADR-009 · Kurikulum sebagai data TypeScript di repo

- **Status:** Draf
- **Keputusan:**
  - Misi, tier, materi, dan seed database setiap jalur disimpan sebagai data TypeScript bertipe di paket kurikulum per
    jalur (mis. `packages/curriculum-sql`), seperti di v1.
  - Setiap misi punya **ID stabil** yang tidak boleh diubah (mis. `t1-select`).
  - Database hanya menyimpan **data pengguna** yang merujuk ID itu.
- **Alasan:** konten di-review lewat git, diverifikasi otomatis (solusi setiap misi benar-benar lolos penilai), dan
  bisa dibawa dari v1 tanpa diubah. Tidak perlu CMS atau panel admin di rilis pertama.
- **Alternatif yang ditolak (untuk saat ini):**
  - **Konten di database dengan panel admin:** butuh membangun CMS dulu.
  - **MDX untuk artikel:** bisa dipertimbangkan nanti; artikel v1 sudah berupa data terstruktur (contoh, jebakan, beda
    dialek).
- **Konsekuensi:** menambah atau mengubah konten berarti deploy ulang. Mengganti ID misi DILARANG; buat ID baru dan
  tandai yang lama usang.
- **Tinjau ulang bila:** ada penulis konten selain pemilik, atau frekuensi perubahan konten tinggi.

## ADR-010 · Kode pelajar dijalankan dan dinilai di browser

- **Status:** Draf
- **Keputusan:**
  - Jalur SQL: SQLite (sql.js, WebAssembly) di Web Worker dengan batas waktu dan batas baris, seperti v1.
  - Jalur JS/TS, REST, dan React (nanti): sandbox di browser.
  - Server **tidak menjalankan kode pelajar** di rilis pertama. Server menerima hasil penilaian sebagai klaim.
- **Alasan:** biaya server nol untuk eksekusi, aman (kode tidak menyentuh server), dan bisa dipakai offline.
- **Alternatif yang ditolak:** runner di server (container per eksekusi). Mahal, berisiko, dan baru diperlukan untuk
  jalur framework (yang memakai runner lokal di VS Code).
- **Konsekuensi:**
  - Pelajar bisa "curang" dengan memalsukan hasil, tetapi hanya merugikan dirinya sendiri karena tidak ada papan
    peringkat atau sertifikat.
  - Server memeriksa bentuk dan kewajaran setiap kejadian. Client tidak pernah mengirim angka total, karena XP dan
    pangkat dihitung server dari kejadian.
  - Teks jawaban disimpan di kejadian penyelesaian (keputusan pemilik 2026-11-28). Bila nanti ada papan peringkat atau
    sertifikat, penilai yang sama bisa menilai ulang semua jawaban di server (sql.js juga jalan di Node) tanpa mengubah
    format data.

  Rincian di [06](06-alur-data.md#protokol-sinkron).
- **Tinjau ulang bila:** ada papan peringkat, sertifikat, atau runner di server.

## ADR-011 · Hosting: Vercel + Neon, dengan jalan keluar ke VPS

- **Status:** Draf
- **Keputusan:**
  - `apps/web` di Vercel. Paket Hobby selama non-komersial; Pro ($20/bulan) begitu ada donasi, iklan, atau pemakaian
    komersial lainnya.
  - Database di Neon.
  - Region fungsi server dan database di Singapura, berdekatan supaya query tidak lintas benua.
  - Jalan keluar: Next.js dibangun dengan `output: "standalone"`, sehingga bisa dijalankan di Docker di VPS mana pun.
    Cloudflare (lewat OpenNext) juga bisa.
- **Alasan:** nol urusan server di awal, preview per PR, dan CDN global untuk halaman statis.
- **Perkiraan biaya (harga November 2026, bisa berubah):**

  | Tahap | Komponen | Perkiraan per bulan |
  |---|---|---|
  | Awal (< 1.000 pengguna) | Vercel Hobby + Neon Free | $0 (+ domain ±$10–15 per tahun) |
  | Tumbuh (±10 ribu pengguna aktif) | Vercel Pro + Neon Launch | ±$25–40 |
  | Setelah pindah ke B | + API NestJS (Railway ±$5–20 atau VPS ±€5–7) | ±$30–60 |

- **Alternatif yang ditolak:**
  - **VPS sejak awal:** murah tetapi butuh urusan server (keamanan, pembaruan, backup) yang memakan waktu satu orang.
  - **Supabase:** lihat ADR-004.
- **Konsekuensi:**
  - Tidak boleh bergantung pada fitur yang hanya ada di Vercel tanpa alternatif. Cron memakai Vercel Cron yang memanggil
    Route Handler biasa, sehingga bisa diganti cron sistem.
  - Persiapan: domain, aplikasi OAuth (Google/GitHub), variabel lingkungan per lingkungan (dev/preview/prod), backup
    database, kebijakan privasi (UU PDP).
- **Tinjau ulang bila:** tagihan Vercel atau Neon melewati ±$50/bulan, atau salah satu pemicu B terjadi.

## ADR-012 · Pengujian: Vitest + Playwright + verifikasi kurikulum

- **Status:** Draf
- **Keputusan:**
  - Vitest untuk unit test paket murni (penilai, progres, mesin SQL di Node) dan service (dengan Postgres uji).
  - Playwright untuk E2E di browser.
  - Verifikasi kurikulum v1 (`npm run verify`) dipindah menjadi tes. Tes data murni (ID unik, tautan materi, contoh tidak
    membocorkan jawaban) di `curriculum-sql`. Tes yang butuh penilai (solusi setiap misi lolos, pilihan Tebak Hasil
    benar) di `grader-sql`. Lihat [03](03-arsitektur.md#aturan-lapisan).
  - Fixture emas v1 (`storage-v1.json`, `backup-format1.json`) dipakai untuk menguji impor progres.
  - Pemeriksaan kontras tema diteruskan.
- **Alasan:** v1 sudah membuktikan nilai verifikasi otomatis. Playwright adalah standar, menggantikan harness CDP buatan
  sendiri di v1.
- **Alternatif yang ditolak:**
  - **Jest:** lebih lambat dan konfigurasi ESM/TypeScript lebih rumit.
  - **Harness E2E v1:** buatan sendiri; skenarionya dijadikan acuan saja.
- **Konsekuensi:** CI menjalankan typecheck, lint, unit, verifikasi kurikulum, build, dan E2E (E2E bisa per PR atau
  sebelum rilis).
- **Tinjau ulang bila:** waktu CI terlalu lama.

## ADR-013 · Kualitas kode dan alur kerja

- **Status:** Draf
- **Keputusan:**
  - ESLint (termasuk aturan batas impor antar lapisan) + Prettier.
  - TypeScript `strict`, tanpa `any`, `@ts-ignore`, atau `as unknown as`.
  - Gaya kode di [CLAUDE.md](../CLAUDE.md#gaya-kode) ditegakkan sebisa mungkin oleh aturan bawaan ESLint, tanpa
    library tambahan:
    - `max-depth: ["error", 1]` (tanpa bersarang);
    - `no-else-return`, `no-lonely-if`, `no-nested-ternary`;
    - fungsi kecil dan fokus (angka awal, bisa disetel saat fase 0): `complexity: 6`,
      `max-lines-per-function: 40` (tanpa baris kosong dan komentar), `max-params: 3` (lebih dari itu pakai objek);
    - `@typescript-eslint/naming-convention` untuk awalan boolean `is`/`has`/`can`/`should`;
    - penamaan yang mengikuti proses bisnis tidak bisa dicek mesin, jadi tetap dicek saat review.
  - Conventional Commits singkat (`feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `test:`), tanpa atribusi AI.
  - GitHub Actions untuk CI. Merge lewat PR.
- **Alasan:** satu orang butuh penjaga otomatis, terutama untuk aturan lapisan yang membuat B tetap murah.
- **Alternatif yang ditolak:** Biome sebagai pengganti ESLint + Prettier. Lebih cepat, tetapi aturan batas impor
  antar lapisan lebih matang di ekosistem ESLint.
- **Tinjau ulang bila:** Biome mendukung aturan batas impor yang setara.

## ADR-014 · Alur data client: tanpa library fetch, form, dan toast

- **Status:** Draf (dipilih pemilik 2026-11-28)
- **Keputusan:**
  - **Membaca data:**
    - Data akun dibaca lewat Server Component yang memanggil service.
    - Progres dibaca dari store lokal.
    - Tidak ada library fetch di client.
  - **Mengubah data:**
    - Data akun diubah lewat Server Action.
    - Sinkron progres lewat Route Handler `/api/v1/progress/events`, dengan HTTP client buatan sendiri (`getJson`,
      `postJson`). Ada satu fungsi per method, tanpa fungsi induk berkonfigurasi.
  - **Bentuk hasil:** semua jalur memakai satu bentuk hasil `Result` (union objek biasa) dan satu `ErrorCode` dari
    `contracts`.
  - **Form:** `useActionState` dari React 19.
  - **Tampilan error dan toast:** error ditampilkan di dekat penyebabnya. Toast hanya untuk kabar sukses atau kabar dari
    latar belakang, buatan sendiri dari toast lencana v1.

  Rincian di [06-alur-data.md](06-alur-data.md).
- **Alasan:**
  - Data utama (progres) sudah punya store lokal, jadi library cache data server akan menjadi cache kedua.
  - Session Better Auth berupa cookie di origin yang sama. Akibatnya tidak perlu header auth, refresh token, atau
    interceptor.
  - Form rilis pertama sedikit dan kecil.
  - Fungsi eksplisit lebih mudah dibaca dan dirawat satu orang daripada pembungkus yang dikendalikan opsi.
- **Alternatif yang ditolak:**
  - **TanStack Query / SWR:** menjadi cache kedua di samping store progres. Data akun sudah ditangani Server Component.
  - **Pipeline middleware/interceptor dan wrapper berkonfigurasi** (pola `apiTransport` di repo kafe, atau
    `next-safe-action`): tiga dari empat middleware repo kafe (auth, handshake, enkripsi) tidak relevan di sini, dan opsi
    `skip…`/`retry…` membuat alur sulit dibaca.
  - **Kelas `Either` (Left/Right):** instance kelas tidak bisa dikembalikan dari Server Action ke client.
  - **react-hook-form:** layak untuk form besar, belum dibutuhkan.
  - **Sonner:** toast error mudah terlewat, dan v1 sudah punya fondasi toast.
- **Konsekuensi:** retry dan backoff mesin sinkron ditulis sendiri (kecil dan teruji). Komponen DILARANG memanggil
  `fetch`, Dexie, atau service langsung.
- **Tinjau ulang bila:**
  - banyak data server dibaca dari client (forum, komentar, papan peringkat) → TanStack Query;
  - ada form dengan lebih dari 5 field atau field dinamis → react-hook-form;
  - toast butuh banyak varian → Sonner.

## ADR-015 · State progres di client: Zustand

- **Status:** Draf (dipilih pemilik 2026-11-28)
- **Keputusan:**
  - Satu store progres per tab, dibuat dengan `createStore` dari `zustand/vanilla` dan dibaca komponen lewat selector.
  - Aksi store dinamai menurut proses bisnis (`recordMissionCompletion`, dll.).
  - Nilai turunan dihitung dengan `@repo/progress`.
  - Fitur `persist` Zustand tidak dipakai, karena penyimpanan diatur modul penyimpanan sendiri (ADR-016).
- **Alasan:**
  - Store vanilla bisa dipakai juga oleh kode non-React (mesin sinkron).
  - Selector mencegah re-render yang tidak perlu.
  - Ukurannya sekitar 1 KB.
  - Pemilik sudah memakainya di proyek lain.
  - Memperbaiki masalah v1: setiap hook memegang salinan state sendiri, dan event `storage` tidak terpicu di tab yang
    sama.
- **Alternatif yang ditolak:**
  - **Store buatan sendiri (`useSyncExternalStore`):** nol dependensi, tetapi selector dan perbandingan kesamaan harus
    dirawat sendiri.
  - **Redux Toolkit:** terlalu banyak seremoni untuk satu store.
  - **Jotai:** model atom kurang cocok untuk satu store yang juga dipakai di luar React.
- **Konsekuensi:** store menjadi **satu-satunya** sumber data UI untuk progres.
- **Tinjau ulang bila:** state global lain (selain progres) bertambah banyak dan butuh pola berbeda.

## ADR-016 · Penyimpanan lokal: IndexedDB lewat Dexie

- **Status:** Draf (dipilih pemilik 2026-11-28)
- **Keputusan:**
  - Progres disimpan di IndexedDB lewat Dexie, dengan satu database per pemilik (tamu atau akun). Isinya: kejadian,
    antrean kirim, status sinkron, draf editor, dan karantina.
  - `localStorage` hanya untuk preferensi kecil (tema, intro, panel dilipat).
  - Hanya modul `features/progress/storage/` yang menyentuh Dexie.
- **Alasan:**
  - Kapasitas besar untuk banyak jalur. Perkiraan v1 0,2–1 MB per jalur, sedangkan batas `localStorage` sekitar 5 MB per
    origin.
  - Setiap kejadian ditulis per baris.
  - Bisa dibaca Web Worker dan service worker, jadi siap untuk sinkron latar belakang lewat PWA.
  - Dexie punya versi skema dan migrasi data lokal, jadi siap berkembang.
  - Keunggulan `localStorage` (dibaca sinkron) tidak berguna di sini, karena halaman dirender di server tanpa tahu
    progres.
- **Alternatif yang ditolak:**
  - **`localStorage` seperti v1:** batas kapasitas, seluruh data di-stringify ulang setiap kali menulis, dan tidak bisa
    dibaca service worker.
  - **`idb`:** lebih tipis (sekitar 1 KB), tetapi pemilik memilih Dexie karena versi skema dan fiturnya siap
    berkembang.
  - **`useLiveQuery` Dexie di komponen:** membuat dua sumber data UI (Dexie dan Zustand).
- **Konsekuensi:**
  - Ada status "progres belum termuat" di halaman belajar.
  - Parser dan karantina v1 dipindah ke modul penyimpanan baru.
- **Tinjau ulang bila:** data lokal perlu dienkripsi, atau ada kebutuhan query lokal yang berat.

---

## Layanan pendukung (belum diputuskan)

Diputuskan saat fitur yang membutuhkannya mulai dikerjakan:

| Kebutuhan | Kandidat | Kapan dibutuhkan |
|---|---|---|
| Email transaksional (verifikasi, reset password) | Resend, Postmark, Amazon SES | Saat auth email + password dibangun |
| Pemantauan error | Sentry (tier gratis) | Sebelum rilis publik |
| Analitik | Plausible / Umami (ramah privasi) atau Vercel Analytics | Sebelum rilis publik |
| Antrean/cron (pengingat streak) | Vercel Cron; antrean pihak ketiga bila perlu | Setelah rilis pertama |

## Sumber harga

Diperiksa 2026-11-27. Pastikan lagi sebelum memesan.

- [Vercel Pro plan](https://vercel.com/docs/plans/pro-plan) · [Vercel pricing](https://vercel.com/pricing)
- [Neon pricing](https://neon.com/pricing)
- [Supabase pricing](https://supabase.com/pricing)
- [Railway pricing plans](https://docs.railway.com/pricing/plans)
- [Cloudflare Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Hetzner price adjustment](https://docs.hetzner.com/general/infrastructure-and-availability/price-adjustment/)
- [Better Auth vs Clerk vs NextAuth vs Supabase Auth (Makerkit)](https://makerkit.dev/blog/tutorials/better-auth-vs-clerk)
- [Next.js 16](https://nextjs.org/blog/next-16) · [Next.js support policy](https://nextjs.org/support-policy)
