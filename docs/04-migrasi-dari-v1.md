# 04 · Migrasi dari v1

> **Status:** Draf · **Diperbarui:** 2026-11-27
>
> **Ringkasan:** dari ±61 ribu baris v1 (src ±46 ribu, skrip ±15 ribu), sekitar 25–30 ribu bisa dibawa langsung atau
> dengan sedikit penyesuaian. Yang paling berharga dan paling mudah dibawa adalah kurikulum, penilai, mesin SQL, dan
> alat editor. Hampir seluruh `src/lib` v1 tidak bergantung pada React; satu-satunya pengecualian adalah `backup.ts`,
> yang mengimpor dua hook. Logika progres (ujian, latihan ulang, Peta Kelemahan) perlu dirombak lebih banyak karena
> masih terikat pada type khusus SQL. Yang ditulis ulang adalah cangkangnya: router, shell, halaman, dan penyimpanan.
> Progres pengguna v1 dipindah lewat file cadangan v1 yang sudah ada.

## Status v1

- Repo ini (`SIMRS-Quest`, branch `main`) adalah v1 dan **dibekukan**. Perbaikan hanya untuk bug yang mengganggu
  pengguna. Fitur baru masuk ke v2.
- v1 tetap bisa dijalankan sebagai acuan perilaku: `npm install`, `npm run dev -- --port 5199`. Jangan pakai port 5173,
  karena progres asli pemilik ada di origin itu.
- **Diputuskan (2026-11-29):** v2 di **repo baru**, sehingga riwayat v1 tetap bersih dan v2 mulai dengan struktur
  monorepo. Kode dipindah dengan menyalin per berkas, bukan dengan memindahkan riwayat git.

## Inventaris per area

Angka adalah jumlah baris v1 (termasuk komentar). "Dibawa" = perkiraan porsi yang dipakai ulang.

| Area v1 | Baris | Tujuan v2 | Dibawa | Perubahan yang dibutuhkan |
|---|---|---|---|---|
| `src/data/missions`, `src/data/materi` (72 misi, 39 artikel) | 7.720 | `packages/curriculum-sql` | ~100% | Hanya jalur impor type |
| `src/db/seed.ts` (8 tabel SIMRS) | 291 | `packages/curriculum-sql` | 100% | — |
| `src/types.ts` | 645 | `packages/track-model` (umum) + `packages/curriculum-sql` (khusus SQL) | ~100% | Dipecah: type umum vs khusus SQL |
| `src/lib` (logika) | 8.892 | `sql-engine`, `grader-sql`, `sql-tools`, `progress`, `track-model` | ~80% | Mesin, penilai, dan alat editor ~90%; logika progres ~60% karena perlu dibuat generik. Lihat pemetaan per berkas. |
| `src/workers` | 193 | `apps/web/src/features/sql-track/worker` | ~90% | Pemuatan wasm untuk Next.js |
| `src/hooks` | 1.336 | `apps/web/src/features/*` | ~80% | Hook progres (`useProgress`, `useMistakes`, `useReviewDeck`, `useArticleReads`, …) diganti satu store Zustand; penyimpanan pindah ke Dexie + sinkron ([06](06-alur-data.md#state-dan-penyimpanan-progres-di-client)) |
| `src/components` (UI jalur SQL) | 8.996 | `apps/web/src/features/sql-track`, `progress`, `exam` | ~70–80% | `"use client"`, ditata ulang per fitur, Tailwind v4 |
| `src/theme.css`, `src/index.css`, palet di `tailwind.config.js` | ±370 + konfigurasi | `apps/web/src/styles` | 100% (nilai) | Ditulis ulang ke format Tailwind v4 |
| `src/platform/landing` (Beranda, katalog, landing jalur) | 15.638 | `apps/web/src/features/marketing` | ~50% | Isi dan section dipakai ulang; router, meta, dan riwayat diganti fitur Next.js |
| `src/platform` (router, shell, layar) + `src/App.tsx` | ±1.900 | — | 0% | Diganti routing dan layout Next.js |
| `scripts/verify-missions.ts`, `scripts/verify/*` | 6.980 | Tes di paket (Vitest) | ~70% | Dipecah per paket |
| `scripts/fixtures/*` (fixture emas data v1) | — | Tes impor v1 | 100% | — |
| `scripts/e2e/*` (harness CDP buatan sendiri) | 4.727 | Spesifikasi Playwright | Skenario saja | Ditulis ulang dengan Playwright |

## Pemetaan `src/lib` dan `src/workers` per berkas

Disusun dari impor yang sebenarnya di v1, sehingga arah ketergantungan di v2 tetap bersih (lihat
[03-arsitektur.md](03-arsitektur.md#aturan-lapisan)).

### `packages/sql-engine`: menjalankan SQLite

| Berkas v1 | Catatan porting |
|---|---|
| `sqlEngine.ts` (869) | v1 mengimpor `../db/seed` langsung. Di v2, seed **diberikan sebagai parameter** supaya mesin tidak terikat pada satu kurikulum. |
| `sqlLoader.ts` (22) | Memakai sintaks Vite `sql-wasm.wasm?url`. **Wajib ditulis ulang** untuk Next.js (wasm disajikan sebagai aset statis). |
| `queryPlan.ts` (228) | Menjalankan dan mengurai `EXPLAIN QUERY PLAN`. Dipakai penilai dan visualisasi, jadi diletakkan di sini. |

### `packages/grader-sql`: menilai jawaban

| Berkas v1 | Catatan porting |
|---|---|
| `validator.ts` (608) | Inti penilaian (9 cara). Dibawa apa adanya. |
| `compare.ts` (230), `resultDiff.ts` (223) | Perbandingan hasil dan diff untuk tab Perbedaan. |
| `schemaCheck.ts` (264), `requiredPatterns.ts` (40), `tableSnapshot.ts` (53), `transactionTrace.ts` (70) | Penilaian DDL, konstruksi wajib, isi tabel, dan transaksi. `tableSnapshot` mengimpor seed langsung, jadi diubah menjadi parameter. |
| `injection.ts` (193), `predict.ts` (78) | Lab injection dan Tebak Hasil. |
| `errorTopics.ts` (41) | Pesan error SQLite → materi terkait. |
| `mistakes.ts` (185), bagian klasifikasi | Mengklasifikasi jenis kesalahan SQL. Bagian penyimpanan kejadian pindah ke `progress`. |

### `packages/sql-tools`: editor dan visualisasi

| Berkas v1 | Catatan porting |
|---|---|
| `sqlHighlight.ts` (194), `sqlComplete.ts` (461) | Penyorot dan autocomplete editor. |
| `execSteps.ts` (696), `exec/parseSelect.ts` (385) | Urutan Eksekusi. |
| `planTree.ts` (630), `plan/*` (1.097) | Visualisasi Explain dan saran index. |
| `perfLab.ts` (199), `bigData.ts` (129) | Lab Performa dan pembangkit data besar. |

### `packages/progress`: aturan belajar (generik untuk semua jalur)

Bagian ini **bukan pemindahan apa adanya**. Di v1, `exam.ts` mengimpor `classifyCheck` dari `mistakes.ts`, yang
mengimpor `sqlEngine` dan `validator`. `review.ts` mengimpor `exam.ts`. `MistakeKind` berisi nilai khusus SQL.
Agar generik, paket ini bekerja dengan antarmuka yang diberikan oleh jalur:

- hasil penilaian generik: benar/salah, jenis kesalahan (string yang didefinisikan jalur), pakai hint/solusi;
- daftar jenis kesalahan beserta labelnya, dari kurikulum jalur;
- daftar misi dan tier, dari kurikulum jalur.

| Berkas v1 | Catatan porting |
|---|---|
| `progress.ts` (285) | Dipisah: aturan murni (XP saat penyelesaian, penalti hint 20%, solusi 0 XP, streak, syarat misi terbuka) ke sini, ditambah aturan "hasil terbaik per misi" untuk penyelesaian ganda dari beberapa perangkat. Baca/tulis penyimpanan pindah ke `features/progress/storage/` (Dexie). |
| `ranks.ts` (49) | Mesin pangkat ke sini; **daftar** pangkat dan ambang XP menjadi data per jalur (lihat pertanyaan terbuka). |
| `achievements.ts` (155) | Mesin lencana ke sini. Definisi lencana khusus SQL (DDL, JSON, lab injection) pindah ke `curriculum-sql`, yang boleh mengimpor `progress` untuk itu. |
| `exam.ts` (313), `review.ts` (175) | Aturan ujian dan Leitner dibuat generik. Klasifikasi kesalahan diterima dari penilai jalur, tidak dipanggil langsung. Status kartu latihan ulang dihitung dari kejadian `review_answered` (lihat [03](03-arsitektur.md#tabel-usulan-nama-final-ditentukan-saat-implementasi)). |
| `weakness.ts` (204), `mistakes.ts` bagian kejadian | Bobot waktu Peta Kelemahan dan model kejadian kesalahan, dengan jenis kesalahan dari jalur. |
| `resume.ts` (37), `boss.ts` (37) | Misi "Lanjutkan" dan syarat Boss. `boss.ts` mengimpor data misi langsung; di v2 daftar misi diberikan sebagai parameter. |

### `packages/track-model`: model konten umum

| Berkas v1 | Catatan porting |
|---|---|
| `types.ts`, bagian umum | Track, Tier, Mission dasar, Article. Baru di v2: Story dan MissionSlot ([09](09-cerita-dan-pengalaman.md#model-data-cerita-dan-slot)). 72 misi v1 masuk cerita `simrs` dengan `slotId` = ID misi. |
| `quiz.ts` (10) | Penilaian kuis Kartu Konsep, berlaku untuk semua jalur. |
| `materiSearch.ts` (73) | Pencarian artikel, generik. |

### `apps/web`: adaptor dan komposisi

| Berkas v1 | Tujuan | Catatan porting |
|---|---|---|
| `workers/sqlWorker.ts`, `handleRequest.ts`, `protocol.ts` | `features/sql-track/worker/` | Titik rakit worker; menyatukan mesin, penilai, alat, dan kurikulum. |
| `lib/sqlGuard.ts` (186) | `features/sql-track/worker/` | Client worker di main thread: batas waktu 8 detik, tombol Hentikan, fallback tanpa worker. |
| `lib/storageKeys.ts`, `storageGuard.ts` | `features/progress/storage/` | Modul penyimpanan v2 di atas Dexie (IndexedDB), dengan **namespace baru** dan satu database per pemilik (lihat [03](03-arsitektur.md#penyimpanan-lokal-di-browser)). Daftar kunci `localStorage` v1 disimpan hanya untuk dibaca saat impor. Perilaku karantina dipertahankan sebagai tabel `quarantine`. Bentuk data divalidasi dengan skema di `contracts`. |
| `lib/backup.ts`, `backupImport.ts` | `contracts` (skema format cadangan v1) + `features/account` (UI impor) + `services` (impor sisi server) | `backup.ts` v1 mengimpor hook React. Pelanggaran lapisan ini diperbaiki saat porting. |
| `lib/platform.ts` (21) | `shared/keyboard/keyboardShortcuts.ts` | Nama v1 membingungkan (deteksi OS, bukan "platform"). Folder `lib/` tidak dipakai di v2. |

## Bagian yang tidak dibawa

- `src/platform/router.ts` dan `PlatformShell.tsx`: router hash dan "jalur hangat" (jalur tetap ter-mount saat pengguna
  ke Beranda). Di v2 diganti routing Next.js:
  - Mesin SQL dipasang di layout halaman belajar, jadi tetap hidup saat berpindah antar misi, Playground, dan Ujian di
    dalam jalur (lihat [03](03-arsitektur.md#aturan-lapisan)).
  - Keluar dari jalur melepas mesinnya. Kembali ke jalur memuat ulang mesin (beberapa ratus milidetik, wasm sudah ada di
    cache browser).
  - Timer ujian v1 sudah berbasis tenggat, jadi tetap benar walau komponennya dilepas.
  - **Draf editor adalah pekerjaan baru.** Di v1, `useMissionDrafts` hanya menyimpan di memori (komentarnya: tidak
    disimpan ke `localStorage`) dan draf bertahan karena jalur tetap ter-mount. Di v2, draf disimpan di penyimpanan
    lokal per misi supaya bertahan saat pindah halaman dan muat ulang.
- `scripts/e2e/browser.ts`, `server.ts`: diganti Playwright.
- `usePageMeta`, `historyMemory`, dan pemulihan scroll buatan sendiri: diganti Metadata API dan perilaku bawaan Next.js.

## Memindahkan progres pengguna v1

Progres v1 tersimpan di `localStorage` browser dan terikat pada **origin** tempat v1 dibuka. Kuncinya didaftar di
README root bagian "Kunci localStorage" (`simrs-sql-quest:*`, `simrs-quest:*`).

| Jalur | Kapan berlaku | Cara |
|---|---|---|
| **File cadangan** (selalu ada) | Semua kasus | Pengguna menekan "Ekspor ke file" di v1 (Progres → Cadangan progres), lalu "Impor progres v1" di v2. Parser v1 dipakai ulang, divalidasi zod, diubah menjadi kejadian (lihat [03](03-arsitektur.md#impor-progres-v1)). |
| **Baca langsung** (opsional) | Hanya bila v2 berjalan di **origin yang sama** dengan v1 | Saat pertama dibuka, v2 mendeteksi kunci v1 di `localStorage` dan menawarkan impor satu klik. |

Pemetaan isi cadangan v1 (`src/lib/backup.ts`, `src/types.ts`) ke v2:

| Data v1 | Menjadi di v2 |
|---|---|
| Misi selesai (`completedAt`, `earnedXp`, `hintUsed`, `solutionShown`, `attempts`) | Kejadian `mission_completed`. `attempts` v1 menjadi `attemptsBeforeSuccess` (v1 memang menghitung percobaan sampai berhasil). `answerText` kosong karena v1 tidak menyimpan jawaban. |
| Status misi yang **belum** selesai: hint sudah dibuka (`hintUsed`, `hintsRevealed`), solusi sudah dibuka (`solutionShown`) | `v1_baseline`. Penalti XP tetap berlaku saat misi itu nanti diselesaikan di v2. |
| Misi terakhir dibuka (`lastMissionId`) | `v1_baseline` (untuk "Lanjutkan") |
| Riwayat Peta Kelemahan (punya waktu) | Kejadian `mission_attempted` yang salah |
| Riwayat ujian/latihan | Kejadian `exam_finished` |
| Streak (sekarang, terbaik, hari aktif terakhir) | `v1_baseline`. Streak v2 berlanjut dari nilai ini. |
| Jumlah percobaan pada misi yang **belum** selesai (tanpa waktu) | `v1_baseline` |
| Kartu latihan ulang (kotak, jatuh tempo, jumlah ulasan dan lupa) | `v1_baseline`. Kejadian `review_answered` sesudahnya melanjutkan dari status ini. |
| Materi yang sudah dibaca (tanpa waktu) | `v1_baseline` (daftar ID artikel) |

Aturan impor:

- **Nol kehilangan data** artinya setiap nilai yang terlihat di v1 (XP, pangkat, misi selesai, streak sekarang dan
  terbaik, jumlah percobaan, Peta Kelemahan, riwayat ujian, jadwal latihan ulang, materi dibaca, lencana) terlihat sama
  di v2 tepat setelah impor.
- Fixture emas v1 (`scripts/fixtures/storage-v1.json`, `backup-format1.json`) WAJIB lolos dengan definisi di atas.
- Nilai yang rusak tidak dibuang diam-diam. Perilaku karantina v1 dipertahankan.
- Impor ke akun yang sudah punya progres memakai aturan penggabungan, bukan menimpa. Di v1, impor **mengganti**
  progres. Di v2 diubah menjadi menggabung karena ada data server. Bila akun sudah punya baseline v1, impor kedua
  ditolak dengan pesan yang jelas.

## Urutan pemindahan (usulan)

Setiap fase diakhiri dengan pemeriksaan hijau di CI. Rencana kerja rinci ditulis terpisah setelah dokumen ini disetujui.

| Fase | Isi | Selesai bila |
|---|---|---|
| 0 · Fondasi | Monorepo, CI, aturan lapisan (ESLint), Next.js kosong, token tema, deploy preview | Halaman kosong ter-deploy; CI hijau; pelanggaran lapisan terdeteksi |
| 1 · Paket murni | `track-model`, `curriculum-sql`, `sql-engine`, `grader-sql`, `sql-tools`, `progress` + tes dari verifikasi v1 | Solusi semua 72 misi lolos penilai di Node; tes v1 setara hijau |
| 2 · Halaman publik | Beranda, katalog, landing jalur, artikel materi (render di server), SEO dasar | Halaman terindeks secara teknis (metadata, sitemap); kontras AA |
| 3 · Jalur SQL (tamu) | Ruang kerja misi, Playground, Lab Performa, Explain, Urutan Eksekusi, Ujian, latihan ulang, lencana, Peta Kelemahan | Fitur setara v1 dalam mode tamu; skenario E2E v1 utama lolos di Playwright |
| 4 · Akun & sinkron | Better Auth, skema db, service progres, antrean sinkron, impor v1, ekspor data, hapus akun | Progres tersinkron dua perangkat; fixture v1 terimpor tanpa kehilangan |
| 5 · Rilis | Pemantauan error, analitik, kebijakan privasi, domain, uji performa | Rilis publik |

## Pertanyaan terbuka

1. Apakah v1 sudah di-deploy, dan di domain apa? Bila v2 akan memakai domain yang sama, impor satu klik bisa dipakai.
2. Pangkat dan XP: satu pangkat global lintas jalur, atau pangkat per jalur? Nama pangkat v1 bertema rumah sakit
   ("IT Intern" … "Direktur Transformasi Digital RS") dan ambangnya dihitung dari XP jalur SQL.
