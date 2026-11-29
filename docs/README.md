# Dokumentasi SIMRS Quest v2

> **Status:** Draf, menunggu review pemilik · **Diperbarui:** 2026-11-28
>
> Folder ini adalah **sumber kebenaran** untuk arah v2: tujuan, keputusan teknis, arsitektur, dan rencana pemindahan
> kode dari v1. `README.md` di root repo menjelaskan **v1** (aplikasi yang ada sekarang).

## Konteks cepat (baca ini dulu)

- **v1 (repo ini):** aplikasi belajar SQL bergamifikasi bertema rumah sakit (SIMRS). Vite + React 18 + TypeScript +
  Tailwind 3.4 + sql.js. Berjalan 100% di browser, tanpa backend dan tanpa akun. Progres disimpan di `localStorage`.
  Isinya: 72 misi dalam 10 tier, 39 artikel materi, Playground, Lab Performa, Mode Ujian, latihan ulang, lencana,
  Peta Kelemahan, Beranda, katalog, dan landing per jalur. Tema terang/gelap. **Status: dibekukan** sebagai acuan dan
  sumber kode. Perbaikan hanya untuk bug yang mengganggu.
- **v2 (direncanakan):** web belajar ngoding **gratis**, **multi-jalur** (bukan hanya SQL), **dengan backend** (akun
  opsional, progres tersinkron antar perangkat) dan **SEO** yang baik.
- **Pengembang:** satu orang (pemilik), paling kuat di TypeScript. v2 dibangun di **repo baru** dengan alur kerja
  multi-agen ([08](08-alur-kerja-agen.md)).
- **Keputusan inti:** Next.js full-stack dalam monorepo **"A modular"**. Logika domain ada di `packages/` tanpa
  ketergantungan pada Next.js, sehingga backend bisa dipecah ke NestJS (**"B"**) dengan mudah bila salah satu
  **pemicu** terjadi. Lihat [03-arsitektur.md](03-arsitektur.md#pemicu-pindah-ke-b).
- **Alur data:** progres **local-first** untuk tamu maupun pengguna login:
  - UI membaca store Zustand, data disimpan di IndexedDB (Dexie), lalu antrean kirim mengirimnya ke
    `/api/v1/progress/events`.
  - Data akun lewat Server Component dan Server Action.
  - Semua jalur memakai satu bentuk `Result` + `ErrorCode`, tanpa library fetch, form, atau toast.

  Lihat [06-alur-data.md](06-alur-data.md).
- **Cerita:** platform umum dengan cerita sebagai benang merah. Pelajar memerankan programmer baru, setiap jalur menjadi
  babak, dan "SIMRS Quest" adalah cerita pertama. Gaya UI seperti game. Lihat
  [09-cerita-dan-pengalaman.md](09-cerita-dan-pengalaman.md).
- **Bisa dibawa dari v1:** ±25–30 ribu dari ±61 ribu baris (kurikulum, penilai, mesin SQL, logika progres, palet
  tema). Lihat [04-migrasi-dari-v1.md](04-migrasi-dari-v1.md).

## Urutan baca

| # | Dokumen | Isi | Status |
|---|---|---|---|
| 1 | [01-visi-dan-cakupan.md](01-visi-dan-cakupan.md) | Tujuan, pengguna, prinsip produk, cakupan rilis pertama, yang bukan cakupan, ukuran sukses | Draf |
| 2 | [02-keputusan-tech-stack.md](02-keputusan-tech-stack.md) | Keputusan teknis (ADR-001…013): pilihan, alasan, alternatif yang ditolak, biaya | Draf |
| 3 | [03-arsitektur.md](03-arsitektur.md) | Struktur monorepo, aturan lapisan, alur data tamu → login → sinkron, pemicu dan langkah pindah ke B | Draf |
| 4 | [04-migrasi-dari-v1.md](04-migrasi-dari-v1.md) | Inventaris kode v1 per berkas → paket v2, migrasi progres pengguna, urutan pemindahan | Draf |
| 5 | [05-glosarium.md](05-glosarium.md) | Istilah domain dan padanannya di kode | Draf |
| 6 | [06-alur-data.md](06-alur-data.md) | Alur data end-to-end: fetch, payload, Server Action, status menunggu, error, store dan penyimpanan progres, protokol sinkron, worker | Draf |
| 7 | [07-instalasi-dan-setup.md](07-instalasi-dan-setup.md) | Prasyarat, langkah setup fase 0, boilerplate, daftar paket per workspace dan statusnya | Draf |
| 8 | [08-alur-kerja-agen.md](08-alur-kerja-agen.md) | Alur kerja multi-agen: peran dan model, pembagian area, siklus fase, templat kartu dan brief, gerbang mutu, cara memulai | Draf |
| 9 | [09-cerita-dan-pengalaman.md](09-cerita-dan-pengalaman.md) | Konsep cerita dan end game, model cerita dan slot, alur layar landing → peta cerita → misi, arah visual bergaya game, aset, performa | Draf |
| — | [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md) | **Templat** aturan agen AI untuk root repo v2 (disalin saat repo dibuat; isi keduanya sama kecuali bagian khusus Claude Code) | Draf |

## Keputusan inti (ringkas)

| ID | Keputusan |
|---|---|
| ADR-001 | Next.js 16.x (App Router) + React 19 + TypeScript strict |
| ADR-002 | Arsitektur A modular: satu app Next.js; logika di `packages/`; siap dipecah ke NestJS (B) |
| ADR-003 | Monorepo npm workspaces + Turborepo |
| ADR-004 | PostgreSQL, di-host di Neon pada awalnya |
| ADR-005 | Prisma ORM + prisma migrate |
| ADR-006 | Better Auth; login opsional (tamu tetap bisa belajar) |
| ADR-007 | Skema zod bersama di `packages/contracts` untuk semua batas masuk/keluar |
| ADR-008 | Tailwind CSS v4 + Radix (pola shadcn/ui) + token tema terang/gelap dari v1 |
| ADR-009 | Kurikulum tetap berupa data TypeScript bertipe di repo; database hanya menyimpan data pengguna |
| ADR-010 | Kode pelajar dijalankan dan dinilai di browser; server tidak menjalankan kode pelajar |
| ADR-011 | Hosting Vercel + Neon; jalan keluar: Docker `standalone` ke VPS |
| ADR-012 | Vitest (unit) + Playwright (E2E) + verifikasi kurikulum di CI |
| ADR-013 | ESLint + Prettier, Conventional Commits, GitHub Actions |
| ADR-014 | Alur data client tanpa library fetch, form, dan toast; satu bentuk `Result` + `ErrorCode` |
| ADR-015 | Zustand untuk state progres di client (satu store per tab) |
| ADR-016 | IndexedDB lewat Dexie untuk progres; `localStorage` hanya untuk preferensi kecil |

## Pertanyaan terbuka (perlu jawaban pemilik)

Daftar ini dikumpulkan dari semua dokumen. Saat terjawab, pindahkan jawabannya ke dokumen terkait dan hapus dari sini.

1. **Nama platform.** Tema sudah diputuskan (platform umum, "SIMRS Quest" = cerita pertama). Nama ditentukan setelah
   mockup arah visual ada. ([09](09-cerita-dan-pengalaman.md#nama-platform))
2. **Isi rilis pertama.** Usulan: jalur SQL setara v1 + akun opsional + sinkron + impor progres v1; jalur baru setelah
   itu. Setuju? ([01](01-visi-dan-cakupan.md#cakupan-rilis-pertama-usulan))
3. **Apakah v1 sudah di-deploy dan di domain apa?** Menentukan cara memindahkan progres pengguna lama.
   ([04](04-migrasi-dari-v1.md#memindahkan-progres-pengguna-v1))
4. **Akun untuk pelajar di bawah 18 tahun.** UU PDP mensyaratkan persetujuan orang tua/wali untuk data anak. Pilihan:
   akun hanya untuk 18+ (yang lebih muda tetap bisa belajar sebagai tamu), atau dibuat alur persetujuan orang tua.
   ([03](03-arsitektur.md#kebutuhan-non-fungsional))
5. **Pangkat dan XP:** satu pangkat global lintas jalur, atau per jalur? Nama pangkat v1 bertema rumah sakit.
   ([04](04-migrasi-dari-v1.md#pertanyaan-terbuka))
6. **Skema URL dan halaman progres:** semua di bawah `/jalur/...`? Progres per jalur atau lintas jalur?
   ([03](03-arsitektur.md#rendering-dan-url-usulan))
7. **Penyedia login sosial:** Google dan GitHub? ([02](02-keputusan-tech-stack.md#adr-006--auth-better-auth-login-opsional))
8. **Layanan pendukung:** penyedia email transaksional, pemantauan error, analitik. ([02](02-keputusan-tech-stack.md#layanan-pendukung-belum-diputuskan))
9. **Lokasi data:** region Singapura untuk database dan fungsi server (usulan). Perlu dipastikan sesuai UU PDP sebelum
   rilis publik. ([02](02-keputusan-tech-stack.md#adr-004--database-postgresql-neon-pada-awalnya))

## Catatan untuk agen AI

- Baca dokumen dalam urutan di atas. Istilah domain ada di [05-glosarium.md](05-glosarium.md).
- **Jangan mengusulkan ulang alternatif yang sudah ditolak** kecuali ada informasi baru. Sebutkan informasi barunya.
  Yang sudah ditolak:
  - React SPA, Laravel, Go, Supabase, Clerk, auth buatan sendiri, NestJS sejak hari pertama;
  - TanStack Query/SWR, pipeline middleware atau wrapper fetch berkonfigurasi, kelas `Either`, react-hook-form, Sonner,
    `localStorage` untuk progres, `useLiveQuery` di komponen;
  - ts-rest, kontrak yang dikelompokkan per jenis (`payloads/`, `responses/`, `errors/`), dan folder `lib/`/`utils/`.

  Masing-masing punya kondisi "Tinjau ulang bila" di ADR-nya.
- Saat keputusan berubah, perbarui ADR terkait: ubah **Status** (mis. "Diganti oleh ADR-0xx"), isi tanggal, dan
  perbarui tabel ringkas di atas. Jangan menghapus ADR lama.
- Bedakan v1 dan v2. Path seperti `src/lib/compare.ts` merujuk ke **v1** (repo ini). Path seperti `packages/grader-sql`
  merujuk ke **v2** (belum dibuat).
- Bagian bertanda **(usulan)** belum disetujui pemilik.

## Konvensi dokumen

- Bahasa: Indonesia. Nama berkas, paket, dan identifier kode dalam bahasa Inggris.
- Status dokumen/ADR: `Draf` → `Disetujui` → (`Diganti oleh …` | `Ditinggalkan`).
- Kata kunci aturan: **WAJIB**, **DILARANG**, **BOLEH**. Selain itu dianggap panduan.
