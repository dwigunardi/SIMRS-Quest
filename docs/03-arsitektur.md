# 03 · Arsitektur

> **Status:** Draf · **Diperbarui:** 2026-11-28
>
> **Ringkasan:** satu aplikasi Next.js (`apps/web`) melayani UI dan backend ringan. Semua logika ada di `packages/`
> yang tidak mengimpor Next.js atau React (kecuali paket UI client). Server Action dan Route Handler hanyalah adaptor
> tipis: validasi → panggil service → kembalikan hasil. Karena itu backend bisa dipindah ke NestJS (`apps/api`) dengan
> membungkus service yang sama. Kode pelajar dijalankan di browser. Progres bersifat local-first: tamu dan pengguna
> yang login sama-sama menyimpan di browser, dan progres pengguna yang login disinkronkan sebagai kumpulan **kejadian**
> (event) yang idempoten. Alur data lengkap (fetch, payload, status menunggu, error) ada di
> [06-alur-data.md](06-alur-data.md).

## Gambaran sistem

```
┌──────────────────────────── Browser ────────────────────────────┐
│  Halaman publik (HTML dari server)   Halaman belajar (client)   │
│                                      ├─ editor, hasil, Explain   │
│                                      ├─ Web Worker: sql.js       │
│                                      ├─ penilai (@repo/grader-*) │
│                                      └─ store progres (Zustand)  │
│                                         + IndexedDB (Dexie)      │
│                                         + antrean kirim (outbox) │
└──────────────┬──────────────────────────────┬────────────────────┘
               │ HTML/RSC                      │ Server Action / fetch
┌──────────────▼──────────────────────────────▼────────────────────┐
│ apps/web (Next.js)                                               │
│  app/ (rute)  →  server/actions, app/api/**  (adaptor tipis)     │
│                         │                                        │
│                         ▼                                        │
│              @repo/services  (logika backend per domain)         │
│                         │                                        │
│              @repo/db (Prisma)  ·   @repo/auth (Better Auth)     │
└─────────────────────────┬────────────────────────────────────────┘
                          ▼
                PostgreSQL (Neon)
```

Konten kurikulum (`@repo/curriculum-*`) di-bundle ke dalam aplikasi saat build. Konten ini tidak disimpan di database.

## Struktur monorepo

Prinsip folder:

- **Nama folder menyebut domain atau perannya.** DILARANG folder penampung tanpa makna (`utils/`, `helpers/`, `misc/`,
  `lib/`, `common/`).
- **Satu operasi memakai satu nama di setiap lapisan** (lihat [tabel di bawah](#satu-operasi-satu-nama-di-setiap-lapisan)),
  jadi cukup mencari satu nama untuk menemukan kontrak, service, adaptor, dan UI-nya.
- **Nama domain sama di setiap lapisan:** `progress`, `profile`, `v1-import`, … dipakai sebagai nama folder di
  `contracts/`, `services/`, dan `server/`.

```
.
├─ CLAUDE.md                Konteks dan aturan untuk agen AI
├─ apps/
│  └─ web/                  Next.js: UI + backend ringan (satu-satunya app di fase A)
├─ packages/
│  ├─ track-model/          Type dasar konten untuk semua jalur: Track, Tier, Mission, Article, Story, MissionSlot, aturan ID
│  ├─ curriculum-sql/       Konten jalur SQL: tier, misi, materi, seed database (data murni + tes verifikasi)
│  ├─ sql-engine/           sql.js: loader, Web Worker, protokol pesan, penjaga batas waktu/baris, data besar
│  ├─ sql-tools/            Analisis SQL untuk editor & visualisasi: autocomplete, highlight, urutan eksekusi, query plan
│  ├─ grader-sql/           Penilai jawaban SQL (9 cara penilaian), diff hasil, penjelasan error
│  ├─ progress/             Aturan murni: XP, pangkat, streak, lencana, latihan ulang, Peta Kelemahan, ujian
│  ├─ contracts/            Skema zod untuk semua batas data + type turunannya
│  ├─ db/                   Skema Prisma, migrasi, pembuat client database
│  ├─ auth/                 Konfigurasi Better Auth (dipakai web sekarang, api nanti)
│  ├─ services/             Logika backend per domain (pakai db); tanpa Next.js/React
│  └─ config/               tsconfig, ESLint, Prettier bersama
├─ docs/                    Dokumen ini
├─ turbo.json · package.json (field "workspaces": apps/*, packages/*) · package-lock.json
```

Nama paket: `@repo/<nama-folder>`, mis. `@repo/grader-sql`. Jalur baru menambah paket sejenis, mis.
`curriculum-js` dan `grader-js`.

Komponen UI bersama (tombol, `Kbd`, `BrandMark`, `ThemeToggle`) tinggal di `apps/web/src/shared/ui` selama hanya
ada satu aplikasi web. Komponen itu dipindah ke `packages/ui` hanya bila muncul aplikasi web kedua.

### Peta FE, BE, dan bersama

Di fase A, `apps/web` berisi FE **dan** pintu masuk BE (sifat Next.js full-stack). Batasnya adalah folder `app/api/` dan
`server/`; saat pindah ke B, dua folder itu yang diangkat ke `apps/api` (NestJS).

| Bagian | Folder | Pakai apa |
|---|---|---|
| **FE** | `apps/web/src/app/(public)/`, `(learn)/`, `(account)/`, `features/`, `shared/`, `styles/` | Next.js, React, Tailwind, Zustand, Dexie |
| **FE** | `packages/sql-engine`, `packages/sql-tools` | sql.js di Web Worker |
| **BE (pintu masuk)** | `apps/web/src/app/api/`, `apps/web/src/server/` | Next.js Route Handler, Server Action |
| **BE (logika)** | `packages/services` | TypeScript biasa, tanpa framework |
| **BE (data, auth)** | `packages/db`, `packages/auth` | Prisma, Better Auth |
| **Bersama** | `packages/contracts`, `progress`, `track-model`, `curriculum-*`, `grader-*` | zod, TypeScript murni |
| **Alat** | `packages/config` | tsconfig, ESLint, Prettier |

Aturan batas (diperiksa ESLint): FE DILARANG mengimpor BE; BE DILARANG mengimpor React atau `features/`; paket bersama
DILARANG mengimpor FE maupun BE.

### Isi `packages/contracts`

Kontrak semua batas backend ↔ frontend. Pengelompokannya per domain, dengan **satu berkas per operasi** yang memuat
payload, sukses, dan error-nya (keputusan pemilik 2026-11-29). Pola isinya ada di
[06](06-alur-data.md#kontrak-payload-sukses-dan-error).

```
packages/contracts/src/
├─ shared/
│  ├─ result.ts                 Result<TData, TErrorCode>, success(), failure(), resultSchema()
│  ├─ errorCodes.ts             kode umum (VALIDATION_FAILED, UNAUTHORIZED, …, INTERNAL_ERROR)
│  │                            + kode client (NETWORK_OFFLINE, TIMEOUT, CONTRACT_VIOLATION)
│  └─ operationContract.ts      type HttpContract, ActionContract, ContractResult, HttpCallResult (hanya type)
├─ progress/
│  ├─ progressEvent.ts          entitas: skema ProgressEvent per type
│  ├─ progressErrorCodes.ts     UNKNOWN_MISSION, EVENT_TIME_INVALID
│  ├─ recordProgressEvents.ts   kontrak operasi: method, path, payload, success, errorCodes
│  └─ listProgressEvents.ts     kontrak operasi
├─ profile/
│  ├─ profile.ts                entitas Profile
│  ├─ getCurrentProfile.ts      kontrak operasi (dibaca Server Component)
│  └─ updateDisplayName.ts      kontrak operasi (Server Action)
├─ v1-import/
│  ├─ v1Backup.ts               format file cadangan v1
│  ├─ v1ImportErrorCodes.ts     V1_BACKUP_INVALID, V1_IMPORT_ALREADY_DONE
│  └─ importV1Progress.ts       kontrak operasi
├─ errorCode.ts                 gabungan seluruh ErrorCode (dipakai errorMessages di web)
└─ index.ts                     ekspor publik paket
```

- Berkas **entitas** (`progressEvent.ts`, `profile.ts`) berisi bentuk data domain yang dipakai beberapa kontrak.
- Berkas **kontrak operasi** diberi nama sesuai operasinya (`updateDisplayName.ts`) dan mengekspor
  `<operasi>Contract` beserta type `Payload`, `Success`, dan `ErrorCode`.

### Isi `packages/services`

Mengikuti domain dan nama operasi yang sama dengan `contracts`:

```
packages/services/src/
├─ context.ts                   ServiceContext { db, userId, now }
├─ progress/
│  ├─ recordProgressEvents.ts   menerima RecordProgressEventsPayload → ContractResult<recordProgressEventsContract>
│  ├─ listProgressEvents.ts
│  └─ recalculateTrackStats.ts  langkah internal (tanpa kontrak, tidak dipanggil adaptor)
├─ profile/
│  ├─ getCurrentProfile.ts
│  └─ updateDisplayName.ts
├─ v1-import/
│  └─ importV1Progress.ts
└─ index.ts
```

Paket lain mengikuti tanggung jawabnya: `db/prisma/schema.prisma` + `db/prisma/migrations/` + `db/src/createDatabaseClient.ts`, `progress/src/<aturan>/` (`xp/`,
`streak/`, `achievements/`, `review/`, `weakness/`, `exam/`), `curriculum-sql/src/` (`tiers/`, `missions/`,
`articles/`, `seed/`). Setiap paket punya `README.md` berisi tanggung jawabnya dalam satu kalimat.

### Isi `apps/web/src`

```
apps/web/src/
├─ app/                         HANYA berkas rute Next.js: page, layout, route, loading, error, not-found, metadata.
│  │                            Berkas rute merakit komponen dari features; tanpa logika.
│  ├─ (public)/                 Halaman publik yang dirender di server: Beranda, katalog, landing jalur, artikel materi
│  ├─ (learn)/                  Halaman belajar: kerangka dari server, isi interaktif dari client
│  ├─ (account)/                Masuk, daftar, pengaturan akun
│  └─ api/
│     ├─ auth/[...all]/route.ts Handler Better Auth
│     ├─ v1/progress/events/route.ts   Sinkron progres (GET tarik, POST kirim) + route.test.ts (tes kontrak)
│     └─ cron/…                 Dipanggil penjadwal (dibuat saat dibutuhkan)
├─ features/                    Satu folder = satu fitur bisnis (isi tiap fitur: lihat bawah)
│  ├─ sql-track/                Ruang kerja misi, editor, hasil, Perbedaan, Explain, Urutan Eksekusi, Playground, Lab Performa
│  │  └─ worker/                Titik rakit Web Worker: menyatukan sql-engine + grader-sql + sql-tools + kurikulum,
│  │                            plus client worker di main thread (batas waktu, tombol Hentikan)
│  ├─ progress/                 Ringkasan progres, lencana, Peta Kelemahan, cadangan
│  │  ├─ store/                 Store Zustand: selector dan aksi pencatatan kejadian
│  │  ├─ storage/               Dexie (IndexedDB): skema, versi, karantina, deteksi perubahan antar tab
│  │  └─ sync/                  Mesin sinkron: antrean kirim, tarik, jadwal, Web Lock, penanda status
│  ├─ exam/                     Mode Ujian dan latihan ulang
│  ├─ marketing/                Section Beranda, katalog, landing jalur
│  └─ account/                  Form masuk/daftar, pengaturan akun, impor progres v1
├─ server/                      Adaptor backend khusus Next.js (tipis)
│  ├─ actions/<domain>/         Server Action, satu berkas per operasi: <operasi>Action.ts
│  ├─ queries/<domain>/         Pembacaan untuk Server Component, satu berkas per operasi: <operasi>Query.ts
│  └─ adapter/                  Langkah bersama adaptor, semuanya mengembalikan Result:
│                               parsePayload.ts, getUserServiceContext.ts, toJsonResponse.ts, readJsonBody.ts
├─ shared/                      Dipakai ≥ 2 fitur
│  ├─ ui/                       Primitif UI (Button, Kbd, Dialog, BrandMark, ThemeToggle) + toast/
│  ├─ api-client/               getJson.ts, postJson.ts, sendRequest.ts, readJsonResponse.ts, withQueryString.ts
│  ├─ errors/                   errorMessages.ts: ErrorCode → teks Bahasa Indonesia
│  ├─ auth/                     authClient.ts (Better Auth client), mapAuthError.ts
│  ├─ keyboard/                 keyboardShortcuts.ts (deteksi OS, label pintasan)
│  └─ hooks/                    Hook umum lintas fitur (mis. useMediaQuery)
└─ styles/                      CSS global dan token tema
```

**Isi satu folder fitur:**

```
features/<fitur>/
├─ components/                  Satu komponen per berkas (PascalCase.tsx)
├─ hooks/                       Hook khusus fitur ini (useXxx.ts)
├─ store/ storage/ sync/ worker/   Hanya bila fitur membutuhkannya
└─ index.ts                     Ekspor publik fitur
```

- `app/` dan fitur lain **hanya** mengimpor dari `features/<fitur>/index.ts`. Fitur DILARANG mengimpor isi dalam fitur
  lain. Ini diperiksa dengan aturan batas impor ESLint yang sama dengan aturan lapisan.
- Sesuatu dipindah ke `shared/` baru bila dipakai **dua fitur atau lebih**.

**Letak tes:** tes unit diletakkan di samping berkasnya (`recordProgressEvents.test.ts`). E2E Playwright ada di
`apps/web/e2e/`.

### Satu operasi, satu nama di setiap lapisan

Contoh operasi `updateDisplayName`:

| Lapisan | Berkas | Ekspor |
|---|---|---|
| Kontrak | `packages/contracts/src/profile/updateDisplayName.ts` | `updateDisplayNameContract`, `UpdateDisplayNamePayload`, `UpdateDisplayNameSuccess`, `UpdateDisplayNameErrorCode` |
| Service | `packages/services/src/profile/updateDisplayName.ts` | `updateDisplayName(context, payload)` |
| Adaptor | `apps/web/src/server/actions/profile/updateDisplayNameAction.ts` | `updateDisplayNameAction` |
| UI | `apps/web/src/features/account/components/DisplayNameForm.tsx` | `DisplayNameForm` |
| Nanti (B) | `apps/api/src/profile/profile.controller.ts` | memakai `updateDisplayNameContract` dan `updateDisplayName` yang sama |

Untuk Route Handler, path berkasnya mengikuti URL (`app/api/v1/progress/events/route.ts`). Nama kontrak dan service tetap
mengikuti operasinya (`recordProgressEventsContract`, `recordProgressEvents`).

## Aturan lapisan

Arah ketergantungan dari atas ke bawah. Lapisan bawah tidak pernah mengimpor lapisan di atasnya.

| # | Lapisan | Lokasi | Boleh mengimpor | Isi yang DILARANG |
|---|---|---|---|---|
| 1 | Rute | `apps/web/src/app/**` | features, server, shared, paket murni | Logika bisnis, query database |
| 2 | Fitur (UI) | `apps/web/src/features/**` | shared, server/actions, paket murni | Query database, impor `@repo/db` atau `@repo/services` |
| 3 | Adaptor | `apps/web/src/server/**`, `app/api/**/route.ts` | services, contracts, auth; `db` hanya untuk membuat koneksi di `server/adapter/getUserServiceContext.ts` | Logika bisnis (hanya validasi → panggil → petakan hasil), query database |
| 4 | Service | `packages/services` | db, auth, contracts, paket murni | Impor `next`, `react`, apa pun dari `apps/` |
| 5 | Data | `packages/db`, `packages/auth` | `db`: contracts · `auth`: db, contracts | Logika bisnis |
| 6 | Murni | `track-model`, `curriculum-*`, `grader-*`, `sql-*`, `progress`, `contracts` | sesama paket murni sesuai arah di bawah | Akses jaringan atau database. Impor `next` dan `react`. |

Ketergantungan antar paket (selain pustaka pihak ketiga):

| Paket | Boleh bergantung pada |
|---|---|
| `contracts` | — (hanya zod) |
| `track-model` | — |
| `progress` | `track-model`, `contracts` |
| `curriculum-sql` | `track-model`; `progress` hanya untuk definisi lencana dan pangkat jalur SQL |
| `sql-engine` | — (hanya sql.js) |
| `grader-sql` | `sql-engine`, `track-model`; `curriculum-sql` hanya di berkas tes verifikasi kurikulum |
| `sql-tools` | `sql-engine`, `track-model` |
| `db` | `contracts` |
| `auth` | `db`, `contracts` |
| `services` | `db`, `auth`, `contracts`, `progress`, `track-model`, `curriculum-*` (untuk memeriksa ID misi dan XP) |
| `apps/web` | semua paket |

Tidak ada siklus: `progress` dan `track-model` tidak pernah mengimpor kurikulum. Paket untuk jalur lain mengikuti pola
yang sama (`curriculum-<jalur>`, `grader-<jalur>`). Paket generik (`progress`, `track-model`) DILARANG mengimpor paket
khusus satu jalur. Data khusus jalur (jenis kesalahan, definisi lencana, daftar pangkat) diberikan kepada paket generik
sebagai parameter.

Letak tes verifikasi kurikulum:

- Tes data murni (ID unik, tautan materi valid, tidak ada jawaban bocor di contoh): di `curriculum-sql`.
- Tes yang butuh penilai (solusi setiap misi lolos, pilihan Tebak Hasil benar): di `grader-sql`, yang boleh mengimpor
  `curriculum-sql` di berkas tes.

Aturan tambahan:

- **WAJIB:** setiap Server Action dan Route Handler memvalidasi input dengan skema dari `@repo/contracts` dan memeriksa
  session sebelum memanggil service. Server Action adalah endpoint publik.
- **WAJIB:** service menerima `ServiceContext` sebagai parameter pertama. Service DILARANG membaca session, cookie,
  header, atau variabel global sendiri.
- **WAJIB:** komponen interaktif yang memakai Web Worker, `window`, `localStorage`, atau store progres diberi
  `"use client"`. Komponen
  berat (mesin SQL, editor) dimuat di halaman belajar, atau di halaman publik hanya atas klik (lihat aturan berikut).
- **DILARANG:** `@repo/sql-engine` (wasm) dan editor dimuat saat halaman publik dibuka. BOLEH dimuat atas klik
  pengguna (mis. tombol "Coba jalankan" di artikel materi) lewat impor dinamis.
- **Contoh di artikel materi:** hasil contoh dihitung saat build dan ditampilkan sebagai tabel statis, sehingga ikut
  terindeks dan halaman tetap ringan. Tombol "Coba jalankan" memuat mesin atas permintaan. Tombol "Buka di Playground"
  tetap ada seperti v1. (Keputusan builder check, bisa dikoreksi pemilik.)
- **Mesin SQL tetap hidup selama di dalam jalur:** penyedia mesin (Web Worker) dipasang di layout halaman belajar
  jalur. Layout App Router tidak di-mount ulang saat berpindah antar misi, Playground, dan Ujian lewat navigasi client,
  jadi mesin tidak dimuat ulang. Ini pengganti "jalur hangat" v1. Keluar dari jalur (mis. ke Beranda) melepas mesinnya.
- **DILARANG:** folder penampung tanpa makna seperti `utils/`, `helpers/`, atau `misc/` di level atas. Nama folder
  menjelaskan domain atau perannya.
- Aturan impor ini diperiksa otomatis dengan ESLint (aturan batas impor) di CI.

## Contoh pola: menyimpan penyelesaian misi

Contoh ini memperlihatkan kenapa pindah ke B nanti murah: service yang sama dipanggil oleh dua adaptor berbeda, dengan
URL yang sama. Penyelesaian misi tidak dikirim sendiri-sendiri, melainkan bersama kejadian lain lewat antrean kirim
(lihat [06](06-alur-data.md#protokol-sinkron)).

```ts
// packages/contracts/src/progress/progressEvent.ts  (entitas)
export const MissionCompletedEvent = z.object({
  type: z.literal('mission_completed'),
  eventId: z.string().uuid(),                 // dibuat di browser → penyimpanan idempoten
  trackId: z.string(),                        // "sql"
  missionId: z.string(),                      // "t1-select" (ID stabil)
  occurredAt: z.string().datetime(),
  usedHint: z.boolean(),
  usedSolution: z.boolean(),
  attemptsBeforeSuccess: z.number().int().min(1),
  answerText: z.string().max(4000).nullable(), // null untuk penyelesaian hasil impor v1
});
export const ProgressEvent = z.discriminatedUnion('type', [
  MissionAttemptedEvent, MissionCompletedEvent, ExamFinishedEvent, ReviewAnsweredEvent, ArticleReadEvent,
]);

// packages/contracts/src/progress/recordProgressEvents.ts  (kontrak operasi; isi lengkap di 06)
export const recordProgressEventsContract = {
  method: 'POST',
  path: '/api/v1/progress/events',
  payload: z.object({ events: z.array(ProgressEvent).min(1).max(100) }),
  success: RecordProgressEventsSuccessSchema,
  errorCodes: z.enum(['VALIDATION_FAILED', 'UNAUTHORIZED', 'RATE_LIMITED']),
} as const satisfies HttpContract;

// packages/services/src/context.ts
export interface ServiceContext {
  db: Database;
  userId: string;
  now: () => Date;
}

// packages/services/src/progress/recordProgressEvents.ts  (tanpa Next.js)
export async function recordProgressEvents(
  context: ServiceContext,
  payload: RecordProgressEventsPayload,
): Promise<ContractResult<typeof recordProgressEventsContract>> {
  // periksa tiap kejadian (ID misi, waktu wajar); insert idempoten per (userId, eventId);
  // hitung ulang statistik jalur dengan @repo/progress
}

// apps/web/src/app/api/v1/progress/events/route.ts  (fase A: adaptor Next.js)
export async function POST(request: Request) {
  const payload = parsePayload(recordProgressEventsContract, await readJsonBody(request));
  if (!payload.ok) return toJsonResponse(payload);
  const context = await getUserServiceContext(); // session → userId; gagal → UNAUTHORIZED
  if (!context.ok) return toJsonResponse(context);
  return toJsonResponse(await recordProgressEvents(context.data, payload.data));
}

// apps/api/src/progress/progress.controller.ts  (fase B, nanti: adaptor NestJS, URL dan kontrak sama)
@Post('v1/progress/events')
postProgressEvents(@ContractPayload(recordProgressEventsContract) payload: RecordProgressEventsPayload, @UserContext() context: ServiceContext) {
  return recordProgressEvents(context, payload); // Result dipetakan ke status HTTP oleh interceptor
}
```

## Data dan sinkron progres (usulan)

### Prinsip

- **Kejadian sebagai sumber kebenaran.** Yang disimpan adalah kejadian belajar (lihat tabel). Setiap kejadian punya
  `eventId` (UUID) yang dibuat di browser, sehingga mengirim ulang kejadian yang sama tidak menggandakan data.
- **Nilai turunan dihitung, bukan disimpan sebagai kebenaran.** Total XP, pangkat, streak, lencana, dan status kartu
  latihan ulang dihitung dengan aturan di `@repo/progress` dari: (1) **baseline impor v1** bila ada, ditambah (2) semua
  kejadian sesudahnya. Hasilnya boleh di-cache dan dihitung ulang setiap ada kejadian baru. Ini meneruskan cara v1
  (lencana v1 juga dihitung dari data yang ada).
- **Hari aktif untuk streak:** hari (tanggal lokal pelajar) yang berisi minimal satu jawaban misi yang benar (termasuk
  mengulang misi yang sudah selesai), atau satu sesi ujian/latihan ulang yang selesai dengan minimal satu jawaban dinilai.
  Ini sama dengan aturan v1.

### Tabel (usulan, nama final ditentukan saat implementasi)

Semua kejadian ada di **satu tabel** `progress_event` **(usulan dari sesi alur data)**. Alasannya:

- satu cursor untuk tarik sinkron;
- satu jalur insert idempoten;
- jenis kejadian baru (mis. untuk jalur baru) tidak butuh migrasi tabel.

Harganya, query analitik di JSONB kurang nyaman. View atau indeks bisa ditambah saat dibutuhkan.

| Tabel | Jenis | Isi |
|---|---|---|
| `user`, `session`, `account`, `verification` | Dikelola Better Auth | — |
| `progress_event` | Kejadian | `seq` (nomor urut server, untuk cursor tarik), `eventId` (dari browser; unik per pengguna), `userId`, `trackId`, `type`, `occurredAt`, `payload` (JSONB, divalidasi skema `contracts` per `type`), `receivedAt` |
| `v1_baseline` | Snapshot impor (satu per pengguna per jalur) | Nilai v1 yang tidak bisa diubah menjadi kejadian: streak (sekarang, terbaik, hari aktif terakhir), jumlah percobaan pada misi yang belum selesai, hint/solusi yang sudah dibuka pada misi yang belum selesai, misi terakhir dibuka, status kartu latihan ulang, materi yang sudah dibaca (tanpa waktu), waktu impor. Rincian di [04](04-migrasi-dari-v1.md#memindahkan-progres-pengguna-v1). |
| `user_track_stats` | Cache | XP, pangkat, streak, jumlah selesai per jalur (selalu bisa dihitung ulang) |

Jenis kejadian (`type`) dan isi `payload`:

| `type` | Isi |
|---|---|
| `mission_attempted` | missionId, benar/salah, jenis kesalahan, pakai hint/solusi |
| `mission_completed` | missionId, pakai hint, pakai solusi, `attemptsBeforeSuccess`, `answerText` (kosong untuk hasil impor v1). XP tidak disimpan; dihitung dari kejadian. |
| `exam_finished` | pengaturan, jawaban dan nilai per soal |
| `review_answered` | missionId, benar/salah/dilewati. Status kotak Leitner dihitung dari sini. |
| `article_read` | articleId. Status "sudah dibaca" = ada minimal satu; waktu yang dipakai = paling awal. |

### Penyimpanan lokal di browser

- Progres disimpan di **IndexedDB lewat Dexie**. `localStorage` hanya untuk preferensi kecil (tema, intro, panel
  dilipat). Rinciannya (tabel lokal, versi skema, aturan akses) ada di
  [06](06-alur-data.md#state-dan-penyimpanan-progres-di-client).
- Nama database dan kunci v2 memakai **namespace baru** (prefiks ditentukan bersama nama produk). Kunci v1
  (`simrs-sql-quest:*`, `simrs-quest:*`) hanya **dibaca** saat impor dan tidak pernah ditulis oleh v2, sehingga v1 dan
  v2 di origin yang sama tidak saling merusak.
- Data lokal dipisah per **pemilik**: `guest` atau `user:<userId>`, masing-masing di database Dexie sendiri. Data tamu
  dan data akun tidak pernah tercampur tanpa persetujuan pelajar.

### Alur tamu → login → sinkron

1. **Tamu:** kejadian disimpan di data lokal `guest`. Halaman yang sudah terbuka tetap berfungsi saat koneksi putus
   (mesin dan penilai berjalan di browser). Offline penuh, termasuk berpindah halaman tanpa jaringan, datang bersama
   PWA setelah rilis pertama.
2. **Login, dan ada progres tamu di perangkat ini:** tampilkan ringkasan (mis. "12 misi, 1.250 XP di perangkat ini")
   dan tanyakan **"Gabungkan ke akun ini?"**. Ya → kejadian tamu dikirim (batch, idempoten) dan data `guest` dikosongkan.
   Tidak → data tamu dibiarkan terpisah. Pertanyaan ini mencegah progres orang lain di komputer bersama (lab sekolah,
   warnet) masuk ke akun yang salah.
3. **Setelah login:** kejadian dari server diambil ke data lokal `user:<userId>`. Setiap kejadian baru ditulis ke lokal
   **dan** dimasukkan ke antrean kirim (outbox). Antrean dikirim lewat `POST /api/v1/progress/events` dan dicoba ulang
   bila gagal atau offline. Bukan lewat Server Action, karena:
   - Server Action dijalankan berurutan sehingga akan menahan form;
   - `sendBeacon` dan service worker butuh URL biasa;
   - URL berversi itu sama dengan controller NestJS nanti.

   Rincian protokolnya ada di [06](06-alur-data.md#protokol-sinkron).
4. **Keluar (logout):** kejadian di antrean dicoba dikirim lebih dulu. Lalu data lokal `user:<userId>` dihapus dari
   perangkat, karena salinannya ada di server. Data tamu tidak tersentuh. Bila antrean gagal terkirim, pelajar
   diperingatkan sebelum keluar.
5. **Perangkat lain:** kejadian dari server diambil dan digabung. UI selalu membaca dari data lokal hasil gabungan.

Aturan penggabungan bersifat deterministik, tidak menghilangkan data, dan **tidak pernah menurunkan angka**
(keputusan pemilik 2026-11-28):

| Data | Aturan |
|---|---|
| Kejadian dengan `eventId` sama | Dianggap satu |
| Penyelesaian misi yang sama di dua perangkat (sebelum sempat sinkron) | **Hasil terbaik per misi**: XP dari penyelesaian dengan XP tertinggi; syarat lencana terpenuhi bila ada satu penyelesaian yang memenuhi; waktu selesai = yang paling awal. Di satu perangkat, mengulang misi yang sudah selesai hanya dicatat sebagai percobaan benar (berpengaruh ke streak, tidak menambah XP), sama seperti v1. |
| Percobaan, hasil ujian, jawaban latihan ulang | Digabung (union) |
| Artikel dibaca | Digabung; simpan waktu paling awal |
| Streak, total XP, pangkat, lencana, status kartu latihan ulang | Dihitung ulang dari baseline v1 + hasil gabungan |

### Impor progres v1

File cadangan v1 dibaca dengan parser v1 yang dipindah ke v2 dan divalidasi dengan skema zod. Lalu:

- Data yang bisa menjadi kejadian diubah menjadi kejadian: misi selesai (termasuk jumlah percobaan sampai berhasil),
  riwayat kesalahan, hasil ujian.
- Sisanya (streak, percobaan dan hint/solusi pada misi yang belum selesai, status kartu latihan ulang, materi dibaca
  tanpa waktu) disimpan sebagai `v1_baseline`.
- Semuanya diproses dengan aturan penggabungan yang sama.

"Nol kehilangan data" artinya setiap nilai yang terlihat di v1 setelah impor terlihat sama di v2. Rinciannya ada di
[04-migrasi-dari-v1.md](04-migrasi-dari-v1.md#memindahkan-progres-pengguna-v1).

## Rendering dan URL (usulan)

URL tanpa hash, sehingga setiap halaman punya alamat sendiri yang bisa diindeks.

| URL | Halaman | Cara render | Diindeks |
|---|---|---|---|
| `/` | Landing = pilih cerita ([09](09-cerita-dan-pengalaman.md#alur-pengalaman)). Pengunjung yang kembali diarahkan ke Layar Lanjutkan di client | Statis; poster dulu, aset berat dimuat bertahap | Ya |
| `/cerita/[story]` | Landing cerita | Statis | Ya |
| `/cerita/[story]/peta` | Peta cerita (pembuka sinematik, titik tier) | Kerangka server + isi client | Tidak |
| `/lanjutkan` | Layar Lanjutkan | Client | Tidak |
| `/jalur` | Katalog jalur | Statis | Ya |
| `/jalur/[track]` | Landing jalur | Statis (`generateStaticParams`) | Ya |
| `/jalur/[track]/materi/[slug]` | Artikel materi | Statis | **Ya (target SEO utama)** |
| `/jalur/[track]/misi/[missionId]` | Ruang kerja misi | Kerangka server + isi client | Tidak |
| `/jalur/[track]/playground`, `/ujian`, `/progres` | Mode lain | Client | Tidak |
| `/masuk`, `/daftar`, `/akun` | Akun | Dinamis | Tidak |

Semua halaman di bawah `/jalur/...` menghindari tabrakan dengan rute lain, sehingga tidak perlu daftar kata terlarang
seperti di v1. `[track]` yang tidak dikenal menghasilkan 404 (`dynamicParams = false`).

## Pemicu pindah ke B

Pindahkan backend ke `apps/api` (NestJS) bila **salah satu** dari ini terjadi:

1. Butuh proses yang hidup terus: websocket/real-time, antrean berat, atau orkestrasi runner kode di server.
2. API dipakai **dua atau lebih** klien non-web (mis. aplikasi mobile dan ekstensi VS Code) dan butuh versi yang stabil.
3. Ada developer kedua dengan pembagian kerja frontend/backend.
4. Batas atau biaya serverless mulai terasa (durasi fungsi, cold start, tagihan).

Selama tidak ada pemicu, tetap di A. Pindah lebih awal hanya menambah biaya tanpa manfaat.

### Langkah pindah ke B

1. Buat `apps/api` (NestJS). Pasang validasi zod dan `ServiceContext` dari session.
2. Buat controller per domain yang memanggil fungsi `@repo/services` yang **sama** (lihat contoh pola di atas).
3. Auth: pindahkan handler Better Auth ke `apps/api` (konfigurasi tetap dari `@repo/auth`). Atur cookie untuk domain
   induk (`.domain`) dan CORS dengan kredensial untuk asal web.
4. Web: ganti isi setiap Server Action dari "panggil service" menjadi "panggil API" (satu berkas client per domain).
   Komponen tidak berubah karena tetap memanggil action yang sama.
5. Pindahkan cron dan antrean ke `apps/api`.
6. Ganti isi `server/queries/*` menjadi panggilan API yang meneruskan cookie. Server Component tidak berubah.
7. Sinkron progres: pindahkan `/api/v1/progress/events` ke `apps/api` dengan path yang sama, lalu arahkan alamat dasar
   HTTP client (`shared/api-client`) ke API. Mesin sinkron dan store tidak berubah.

**Yang tidak berubah:** semua paket di `packages/`, skema database, migrasi, komponen UI, dan kurikulum.

## Kebutuhan non-fungsional

| Aspek | Ketentuan |
|---|---|
| Performa | Halaman publik statis dari CDN. Mesin SQL (wasm) dan editor hanya dimuat di halaman belajar (impor dinamis). Target Core Web Vitals "Good". Anggaran ukuran JS ditetapkan saat fondasi dibangun. |
| SEO | Metadata per halaman (Metadata API), `sitemap.xml`, `robots.txt`, JSON-LD (`Course` hanya untuk jalur yang tersedia, seperti v1), URL kanonis. |
| Aksesibilitas | Kontras AA di kedua tema, diperiksa otomatis seperti v1. Navigasi keyboard. `prefers-reduced-motion` dan tombol jeda animasi. Fokus pindah ke judul saat berpindah halaman. |
| Tema | Satu tema untuk seluruh aplikasi; belum memilih = ikut sistem; tanpa kedipan saat halaman dibuka (skrip sebelum render, seperti v1). |
| Keamanan | Validasi zod di setiap batas. Pemeriksaan session di setiap action dan route. `userId` selalu dari session, tidak pernah dari payload. Rate limit di auth (bawaan Better Auth) dan di action tulis. Sinkron dibatasi 100 kejadian per kiriman; rate limit per pengguna menyusul bila ada penyalahgunaan. Header keamanan. Tidak ada data pribadi di log. |
| Privasi (UU PDP) | Data minimal: email, nama, avatar OAuth, dan kejadian belajar. Fitur ekspor data (format cadangan) dan hapus akun (semua baris terhapus). Kebijakan privasi sebelum rilis publik, termasuk lokasi penyimpanan data (usulan: region Singapura untuk database dan fungsi server, diungkapkan di kebijakan privasi). Pendaftaran akun untuk pelajar di bawah 18 tahun: lihat pertanyaan terbuka. Mode tamu tidak mengumpulkan data pribadi, jadi tetap terbuka untuk semua umur. |
| Offline | Rilis pertama: halaman yang sudah terbuka tetap berfungsi saat koneksi putus, dan antrean kirim menunggu koneksi kembali. Offline penuh (berpindah halaman tanpa jaringan) lewat PWA setelah rilis pertama. |

## Konvensi penamaan

- Berkas komponen React: `PascalCase.tsx`. Berkas lain: `camelCase.ts`. Folder: `kebab-case`.
- Nama berkas menjelaskan isinya. Hindari `index.ts` berisi logika; `index.ts` hanya untuk ekspor publik paket atau
  fitur.
- Satu operasi memakai satu nama yang mengikuti proses bisnis (`recordProgressEvents`, bukan `pushEvents`) di setiap
  lapisan. Akhiran penanda lapisan:

  | Lapisan | Akhiran | Contoh |
  |---|---|---|
  | Kontrak | `Contract` | `recordProgressEventsContract` |
  | Type kontrak | `Payload`, `Success`, `ErrorCode` | `RecordProgressEventsPayload` |
  | Server Action | `Action` | `updateDisplayNameAction` |
  | Query Server Component | `Query` | `getCurrentProfileQuery` |
  | Service | tanpa akhiran | `recordProgressEvents` |
- Satu paket = satu tanggung jawab yang bisa dijelaskan dalam satu kalimat. Kalimat itu ditulis di `README.md` paket.
- Istilah domain mengikuti [05-glosarium.md](05-glosarium.md): UI berbahasa Indonesia, identifier berbahasa Inggris
  (mis. "Peta Kelemahan" di UI = `weakness` di kode).
- Gaya kode (fungsi kecil satu langkah proses bisnis, early return, tanpa bersarang, penamaan mengikuti proses bisnis)
  dan contohnya ada di
  [CLAUDE.md](../CLAUDE.md#gaya-kode). Penegakannya lewat ESLint dijelaskan di
  [ADR-013](02-keputusan-tech-stack.md#adr-013--kualitas-kode-dan-alur-kerja).

## Pertanyaan terbuka

1. Skema URL di atas (semua di bawah `/jalur/...`) sudah sesuai, atau mau yang lebih pendek (mis. `/sql/misi/...`)?
2. Halaman progres: per jalur (`/jalur/sql/progres`) atau satu halaman lintas jalur (`/progres`)?
3. Akun untuk pelajar di bawah 18 tahun (UU PDP mensyaratkan persetujuan orang tua/wali untuk data anak): dibatasi
   18+ (yang lebih muda tetap bisa belajar sebagai tamu), atau dibuat alur persetujuan orang tua?

## Keputusan dari builder check (2026-11-27)

Diputuskan saat peninjauan dokumen oleh agen tanpa konteks; pemilik bisa mengoreksi:

- Contoh artikel materi: hasil dihitung saat build, mesin dimuat atas klik.
- Offline rilis pertama: halaman yang terbuka tetap berfungsi; offline penuh lewat PWA sesudahnya.
- Login dengan progres tamu: tanya dulu sebelum menggabung; logout menghapus data akun dari perangkat.
- Impor v1: baseline untuk nilai yang tidak bisa menjadi kejadian, sehingga semua nilai v1 tetap sama.
- Kunci penyimpanan v2 memakai namespace baru; kunci v1 hanya dibaca.
