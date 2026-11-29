# CLAUDE.md: aturan untuk Claude Code di repo v2

> **Templat.** Salin berkas ini ke root repo v2 saat repo dibuat. Semua path ditulis relatif terhadap root repo v2.
> Isinya WAJIB sama dengan `AGENTS.md`, kecuali bagian "Khusus Claude Code" di bawah. Bila satu diubah, ubah juga yang
> lain.

## Konteks proyek

- **Produk:** web belajar ngoding **gratis**, **multi-jalur** (mulai dari SQL), berbahasa Indonesia, praktik langsung
  di browser dengan umpan balik yang mendidik dan gamifikasi. Login opsional; akun hanya untuk menyinkronkan progres.
- **Pengembang:** satu orang (pemilik), paling kuat di TypeScript.
- **Asal:** v1 "SIMRS Quest" (SPA Vite, repo terpisah, dibekukan) menjadi sumber kode yang dipindahkan.
- **Baca lebih dulu:** `docs/README.md` (konteks cepat, keputusan inti, pertanyaan terbuka), lalu dokumen 01–08 sesuai
  urutan di sana. Istilah domain ada di `docs/05-glosarium.md`.

## Stack (rincian dan alasan di `docs/02-keputusan-tech-stack.md`)

| Bagian | Pilihan |
|---|---|
| Framework | Next.js 16 (App Router) + React 19 + TypeScript `strict` |
| Arsitektur | "A modular": satu app Next.js, logika di `packages/`, siap dipecah ke NestJS ("B") |
| Monorepo | npm workspaces + Turborepo, paket `@repo/*` |
| Database | PostgreSQL (Neon) lewat Prisma |
| Auth | Better Auth, login opsional |
| Kontrak | zod di `packages/contracts` |
| UI | Tailwind CSS v4 + Radix (pola shadcn/ui) + lucide |
| State client | Zustand (progres); IndexedDB lewat Dexie (penyimpanan lokal) |
| Uji | Vitest + Playwright |
| Hosting | Vercel + Neon (Singapura) |

## Peta folder

```
apps/web/src/app/(public|learn|account)/   [FE]  halaman (berkas rute saja, tanpa logika)
apps/web/src/features/<fitur>/             [FE]  UI per fitur: components/ hooks/ (+ store/ storage/ sync/ worker/) index.ts
apps/web/src/shared/                       [FE]  ui/ api-client/ errors/ auth/ keyboard/ hooks/
apps/web/src/app/api/                      [BE]  Route Handler (pintu masuk HTTP)
apps/web/src/server/                       [BE]  actions/<domain>/ queries/<domain>/ adapter/
packages/services/                         [BE]  logika bisnis backend (tanpa Next.js)
packages/db/  packages/auth/               [BE]  Prisma, Better Auth
packages/contracts/                        [BERSAMA]  kontrak payload/sukses/error per operasi
packages/progress/ track-model/ curriculum-*/ grader-*/   [BERSAMA]  aturan dan konten murni
packages/sql-engine/ sql-tools/            [FE]  mesin SQL di browser, alat editor
packages/config/                           [ALAT]  tsconfig, ESLint, Prettier
```

Struktur lengkap: `docs/03-arsitektur.md`. Alur data: `docs/06-alur-data.md`. Alur kerja multi-agen (peran, kartu
tugas, gerbang mutu): `docs/08-alur-kerja-agen.md`. Kalau kamu menerima kartu tugas, sentuh hanya berkas yang
disebut di kartu itu.

## Aturan kerja

- Bahasa komunikasi, UI, dan dokumen: **Indonesia**. Identifier kode, nama berkas, dan nama paket: **Inggris**.
- Commit memakai Conventional Commits singkat (`feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `test:`).
  **Tanpa atribusi AI** di commit maupun deskripsi PR (tanpa `Co-Authored-By`, tanpa "Generated with").
- Commit dan push **hanya bila diminta pemilik**. Kerja di branch, merge lewat PR. Pengecualian: dalam alur kerja
  multi-agen, persetujuan rencana fase = izin commit di branch fase dan branch kartu, tanpa push
  (`docs/08-alur-kerja-agen.md`).
- **Sebelum menambah library**, sebutkan nama dan alasannya kepada pemilik, lalu catat di
  `docs/07-instalasi-dan-setup.md`.
- **Jangan mengusulkan ulang alternatif yang sudah ditolak** di `docs/02-keputusan-tech-stack.md` kecuali ada informasi
  baru. Sebutkan informasi barunya.
- Saat keputusan berubah, perbarui ADR terkait (Status, tanggal) dan tabel ringkas di `docs/README.md`. Jangan menghapus
  ADR lama.
- Jangan pernah menyimpan rahasia di repo. Nilai asli hanya di `.env.local` dan pengaturan Vercel; `.env.example` berisi
  nama variabel saja.
- Data pribadi pengguna seminimal mungkin dan tidak pernah masuk log (UU PDP).

## Aturan arsitektur

- **Lapisan:** rute → fitur → adaptor (`server/`, `app/api/`) → `@repo/services` → `@repo/db`/`@repo/auth` → paket
  murni. Lapisan bawah DILARANG mengimpor lapisan di atasnya. Diperiksa ESLint.
- **[FE] DILARANG mengimpor [BE]** (`@repo/services`, `@repo/db`, `@repo/auth` server). [BE] DILARANG mengimpor React
  atau `features/`. [BERSAMA] DILARANG mengimpor keduanya.
- **Fitur** hanya diimpor lewat `features/<fitur>/index.ts`. Fitur DILARANG mengimpor isi dalam fitur lain.
- **Kontrak WAJIB untuk setiap operasi** backend ↔ frontend: payload, sukses, dan error dalam satu berkas
  `packages/contracts/src/<domain>/<operasi>.ts`. Backend memvalidasi payload; frontend memvalidasi response HTTP.
- **Satu operasi = satu nama di setiap lapisan:** kontrak `<operasi>Contract`, service `<operasi>`, adaptor
  `<operasi>Action`/`<operasi>Query`, type `<Operasi>Payload`/`Success`/`ErrorCode`.
- **Hasil** selalu `Result` (`{ ok: true, data }` atau `{ ok: false, error: { code } }`). Error yang diharapkan
  dikembalikan sebagai `Result`; bug di-`throw`.
- **Adaptor tipis:** `parsePayload` → `getUserServiceContext` → service → petakan hasil. Tanpa logika bisnis, tanpa
  query database. Service menerima `ServiceContext` dan DILARANG membaca session/cookie sendiri.
- **Type model Prisma DILARANG keluar dari `services`.** Service memetakan hasil query ke bentuk kontrak.
- **Progres local-first:** UI membaca store Zustand. Komponen DILARANG memanggil `fetch`, Dexie, atau service langsung,
  dan DILARANG memakai `useLiveQuery`.
- **Tanpa fungsi induk berkonfigurasi:** tanpa wrapper fetch serbaguna, pipeline middleware/interceptor, atau
  `defineAction(...)`. Setiap jalur ditulis dari langkah bernama.
- **Halaman publik** DILARANG membaca session atau cookie di server (harus tetap statis). Mesin SQL dan editor hanya
  dimuat di halaman belajar, atau atas klik.
- **Kode pelajar** dijalankan dan dinilai di browser. Server tidak menjalankan kode pelajar.
- **Kurikulum** adalah data TypeScript di repo. ID misi DILARANG diubah.
- **DILARANG** folder penampung tanpa makna (`utils/`, `helpers/`, `lib/`, `misc/`, `common/`).

## Gaya kode

Berlaku untuk semua kode. Tujuannya: kode **mudah dibaca dan mudah dirawat** oleh satu orang. Bila ragu, pilih bentuk
yang paling mudah dibaca.

**Fungsi: selalu dipecah, satu fungsi satu langkah proses bisnis**

- **WAJIB** satu fungsi mengerjakan satu langkah proses bisnis, dan tugasnya bisa dijelaskan dalam satu kalimat tanpa
  kata "dan".
- **DILARANG** satu fungsi induk yang mengendalikan banyak proses bisnis, apalagi yang alurnya berbeda. Alur berbeda =
  fungsi berbeda; pemilihnya cukup satu percabangan di awal.
- Fungsi induk hanya merangkai langkah bernama, sehingga terbaca seperti urutan proses bisnis.
- **DILARANG** parameter boolean yang mengubah alur (`saveProgress(progress, true)`). Buat dua fungsi bernama.
- Komponen React: satu komponen = satu bagian UI. Logika dipindah ke hook atau fungsi terpisah.

```ts
// WAJIB: fungsi induk terbaca seperti urutan proses bisnis
function submitMissionAnswer(input: SubmitAnswerInput) {
  const gradingResult = gradeAnswer(input.mission, input.answer);
  if (!gradingResult.isCorrect) return recordFailedAttempt(input, gradingResult);
  return recordMissionCompletion(input, gradingResult);
}
```

**Alur: early return, tanpa bersarang**

- **WAJIB** early return (guard clause) untuk kasus gagal/kosong di awal fungsi.
- **DILARANG** `if` di dalam `if`, perulangan di dalam perulangan, dan `if` di dalam perulangan. Satu fungsi paling
  banyak satu tingkat blok.
- **DILARANG** `else` setelah `return`/`throw`, dan ternary bersarang.
- Pengganti bersarang: fungsi kecil bernama jelas, atau `filter`/`map`/`flatMap`/`some`/`find`.

```ts
// WAJIB
function getExamScore(attempt?: ExamAttempt): number {
  if (!attempt) return 0;
  if (!attempt.isFinished) return 0;
  return calculateScore(attempt.answers);
}

const completedMissionCount = tiers.flatMap((tier) => tier.missions).filter(isMissionCompleted).length;
```

**Penamaan: mengikuti proses bisnis**

- **WAJIB** nama variabel, fungsi, tipe, komponen, dan berkas menyebut apa yang terjadi di proses bisnis, bukan cara
  teknisnya.
- Fungsi = kata kerja + objek bisnis: `recordMissionCompletion`, `unlockNextTier`, `importV1Progress`.
  **DILARANG** `handleData`, `process`, `doCheck`, `update2`.
- Boolean diawali `is`/`has`/`can`/`should`.
- Variabel menyebut isinya: `completedMissionIds`. **DILARANG** `data`, `res`, `temp`, `obj`, `arr`, `list`, `x`
  (kecuali parameter callback satu baris yang jelas).
- Koleksi jamak, satu item tunggal. Angka bersatuan menyebut satuannya (`timeoutMs`).
- Tanpa singkatan, kecuali `id`, `url`, `sql`, `db`, `api`.
- Berkas komponen `PascalCase.tsx`, berkas lain `camelCase.ts`, folder `kebab-case`.

Penegakan otomatis (ESLint): `max-depth: 1`, `no-else-return`, `no-lonely-if`, `no-nested-ternary`, `complexity: 6`,
`max-lines-per-function: 40`, `max-params: 3`, `@typescript-eslint/naming-convention` untuk boolean. TypeScript
`strict`, tanpa `any`, `@ts-ignore`, atau `as unknown as`.

## Perintah

```
npm install                          pasang semua workspace
npm run dev                          jalankan apps/web (http://localhost:3000)
npm run typecheck                    tsc di semua workspace
npm run lint                         ESLint (lapisan + gaya kode)
npm run test                         Vitest di semua workspace
npm run e2e                          Playwright (apps/web)
npm run build                        build semua workspace
npm run db:migrate                   prisma migrate dev (packages/db)
npm install <paket> -w @repo/<nama>  tambah library ke satu workspace
```

## Sebelum menyatakan selesai

1. `npm run typecheck`, `npm run lint`, dan `npm run test` hijau.
2. Perubahan UI dicek di browser, di tema terang **dan** gelap, lebar ponsel dan desktop.
3. Perubahan alur penting punya tes (unit atau E2E). Perubahan kontrak punya tes kontrak.
4. Laporkan hasil apa adanya: bila ada yang gagal atau dilewati, sebutkan.

## Khusus Claude Code

- **Model:** tugas kecil dan pasti (rename, format, pencarian, perubahan mekanis) boleh didelegasikan ke subagent Sonnet.
  Pemeriksaan, review, perbaikan bug, dan keputusan arsitektur tetap di Opus.
- **Orkestrasi multi-agen** mengikuti `docs/08-alur-kerja-agen.md` (Fable merencanakan, Opus mengorkestrasi dan
  mereview, Sonnet di `packages/`, Gemini di `apps/web`). Tool Workflow hanya bila pemilik memintanya secara eksplisit.
- **Waktu tunggu selalu dibatasi.** Laptop pemilik sering tidur. Jangan menunggu proses tanpa batas waktu, dan hentikan
  proses latar yang menggantung.
- **Memori:** jangan menyimpan hal yang sudah tercatat di repo (kode, `docs/`, riwayat git). Simpan preferensi pemilik
  yang tidak terlihat dari repo.
- **Pertanyaan ke pemilik:** satu per giliran, sertakan rekomendasi dan alasannya. Untuk hal kecil, putuskan sendiri dan
  sebutkan sebagai "keputusan saya" agar bisa dikoreksi.
- **Diskusi desain** (gaya `/grill-me`): telusuri cabang keputusan satu per satu, lalu catat hasilnya ke `docs/` di akhir
  sesi.
