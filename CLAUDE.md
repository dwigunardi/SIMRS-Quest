# Konteks proyek untuk agen AI

Baca [docs/README.md](docs/README.md) lebih dulu: konteks cepat, keputusan inti, dan pertanyaan terbuka.

## Status repo

- **Repo ini = v1** "SIMRS Quest": aplikasi belajar SQL bergamifikasi (Vite + React 18 + TypeScript + Tailwind 3.4 +
  sql.js), 100% di browser, tanpa backend. Perilaku dan fiturnya dijelaskan di [README.md](README.md).
- **v1 dibekukan.** Hanya perbaikan bug yang mengganggu. Fitur baru masuk ke **v2**.
- **v2 direncanakan:** Next.js full-stack dalam monorepo "A modular", siap dipecah ke NestJS ("B"). Lihat `docs/`.

## Aturan kerja

- Bahasa komunikasi, UI, dan dokumen: Indonesia. Identifier kode, nama berkas, dan nama paket: Inggris.
- Commit memakai Conventional Commits singkat (`feat:`, `fix:`, `chore:`, `refactor:`, `docs:`, `test:`).
  **Tanpa atribusi AI** di commit maupun deskripsi PR (tanpa `Co-Authored-By`, tanpa "Generated with").
- Commit dan push hanya bila diminta pemilik. Kerja di branch, merge lewat PR.
- **Jangan membuka aplikasi di `http://localhost:5173`.** Progres asli pemilik tersimpan di origin itu. Pakai port lain
  (`npm run dev -- --port 5199`) atau harness E2E (port acak).
- Sebelum menambah library, sebutkan nama dan alasannya kepada pemilik.
- Jangan mengusulkan ulang alternatif yang sudah ditolak di `docs/02-keputusan-tech-stack.md` tanpa informasi baru.

## Gaya kode

Berlaku untuk semua kode baru dan kode yang diubah, di v1 maupun v2. Kode v1 lama tidak dirombak hanya demi gaya.
Tujuannya satu: kode **mudah dibaca dan mudah dirawat** oleh satu orang. Bila ragu, pilih bentuk yang paling mudah dibaca.

**Fungsi: selalu dipecah, satu fungsi satu langkah proses bisnis**

- **WAJIB** satu fungsi mengerjakan satu langkah proses bisnis, dan tugasnya bisa dijelaskan dalam satu kalimat
  tanpa kata "dan".
- **DILARANG** satu fungsi induk yang mengendalikan banyak proses bisnis, apalagi yang alurnya berbeda (mis. alur tamu
  dan alur pengguna login dicampur dalam satu fungsi bercabang-cabang). Alur berbeda = fungsi berbeda. Pemilih alurnya
  cukup satu percabangan di awal.
- Fungsi induk hanya merangkai langkah yang sudah bernama, sehingga terbaca seperti urutan proses bisnis. Detail
  tiap langkah ada di fungsinya sendiri.
- **DILARANG** parameter boolean yang mengubah alur (`saveProgress(progress, true)`). Buat dua fungsi bernama.
- Sama untuk komponen React: satu komponen = satu bagian UI. Logika dipindah ke hook atau fungsi terpisah.

```ts
// WAJIB: fungsi induk terbaca seperti urutan proses bisnis
function submitMissionAnswer(input: SubmitAnswerInput) {
  const gradingResult = gradeAnswer(input.mission, input.answer);
  if (!gradingResult.isCorrect) return recordFailedAttempt(input, gradingResult);
  return recordMissionCompletion(input, gradingResult);
}

// WAJIB: alur berbeda = fungsi berbeda, dipilih di awal
function saveProgress(progress: Progress, session: Session | null) {
  if (!session) return saveGuestProgress(progress);
  return syncUserProgress(progress, session.userId);
}
```

**Alur: early return, tanpa bersarang**

- **WAJIB** early return (guard clause): tangani kasus gagal/kosong di awal fungsi lalu `return`, sehingga jalur
  utama tidak masuk ke dalam blok.
- **DILARANG** `if` di dalam `if`, perulangan di dalam perulangan, dan `if` di dalam perulangan. Satu fungsi paling
  banyak satu tingkat blok.
- **DILARANG** `else` setelah `return`/`throw`, dan ternary bersarang.
- Pengganti bersarang: pecah ke fungsi kecil bernama jelas, atau pakai `filter`/`map`/`flatMap`/`some`/`find`.

```ts
// DILARANG
function getExamScore(attempt?: ExamAttempt) {
  if (attempt) {
    if (attempt.isFinished) {
      return calculateScore(attempt.answers);
    }
  }
  return 0;
}

// WAJIB
function getExamScore(attempt?: ExamAttempt): number {
  if (!attempt) return 0;
  if (!attempt.isFinished) return 0;
  return calculateScore(attempt.answers);
}

// DILARANG: for di dalam for, if di dalam for
// WAJIB
const completedMissionCount = tiers.flatMap((tier) => tier.missions).filter(isMissionCompleted).length;
```

**Penamaan: mengikuti proses bisnis**

- **WAJIB** nama variabel, fungsi, tipe, komponen, dan berkas menyebut apa yang terjadi di proses bisnis, bukan cara
  teknisnya. Pembaca harus paham maksudnya tanpa membaca isi fungsi.
- Fungsi = kata kerja + objek bisnis: `recordMissionCompletion`, `unlockNextTier`, `importV1Progress`,
  `gradeQueryResult`. **DILARANG** `handleData`, `process`, `doCheck`, `update2`.
- Boolean diawali `is`/`has`/`can`/`should`: `isBossUnlocked`, `hasCompletedTier`, `canStartExam`.
- Variabel menyebut isinya: `completedMissionIds`, `remainingHintCount`, `expectedRows`. **DILARANG** `data`, `res`,
  `temp`, `obj`, `arr`, `list`, `x` (kecuali indeks/parameter callback satu baris yang jelas).
- Koleksi jamak, satu item tunggal: `missions` / `mission`.
- Angka bersatuan menyebut satuannya: `timeoutMs`, `durationSeconds`.
- Tanpa singkatan, kecuali yang umum: `id`, `url`, `sql`, `db`, `api`.
- Istilah domain mengikuti [docs/05-glosarium.md](docs/05-glosarium.md) (mis. "Peta Kelemahan" di UI = `weakness`).

## Arsitektur v2 (ringkas, rincian di `docs/`)

- **Kontrak WAJIB** untuk setiap operasi backend ↔ frontend:
  - payload, sukses, dan error ada dalam satu berkas `packages/contracts/src/<domain>/<operasi>.ts`;
  - backend memvalidasi payload, frontend memvalidasi response HTTP.

  Lihat [docs/06-alur-data.md](docs/06-alur-data.md#kontrak-payload-sukses-dan-error).
- **Satu operasi = satu nama di setiap lapisan:** kontrak `<operasi>Contract`, service `<operasi>`, adaptor
  `<operasi>Action`/`<operasi>Query`. Lihat [docs/03-arsitektur.md](docs/03-arsitektur.md#struktur-monorepo).
- **DILARANG** folder penampung tanpa makna (`utils/`, `helpers/`, `lib/`, `misc/`, `common/`).
- **Progres local-first:** UI membaca store Zustand; komponen DILARANG memanggil `fetch`, Dexie, atau service langsung.

## Pemeriksaan v1

`npx tsc --noEmit` · `npm run verify` · `npm run build` · `npm run e2e` (dev) · `npm run e2e -- --preview` (build produksi)
