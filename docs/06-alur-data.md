# 06 · Alur data end-to-end

> **Status:** Draf · **Diperbarui:** 2026-11-28
>
> **Ringkasan:** setiap jenis data punya **satu jalur**:
>
> - **Konten** dibaca saat build.
> - **Progres** bersifat local-first: UI berubah seketika dari store Zustand, data disimpan di IndexedDB (Dexie), lalu
>   dikirim ke server lewat antrean kirim.
> - **Data akun** dibaca lewat Server Component dan diubah lewat Server Action.
>
> Semua jalur memakai satu bentuk hasil (`Result`) dan satu daftar `ErrorCode`. Tidak ada library fetch, form, atau
> toast di client, dan tidak ada fungsi induk berkonfigurasi.

## Keputusan sesi alur data (2026-11-28)

Diputuskan pemilik lewat tanya-jawab per cabang. Hal kecil yang diputuskan agen ditandai **(usulan)** di bagian
terkait.

| # | Cabang | Keputusan |
|---|---|---|
| 1 | Jalur progres | **Local-first**, juga untuk pengguna yang login. UI tidak pernah menunggu server untuk progres. |
| 2 | Penyelesaian ganda | **Hasil terbaik per misi.** Angka tidak pernah turun karena sinkron. |
| 3 | Membaca data | **Tanpa library fetch** di client (tanpa TanStack Query/SWR). |
| — | Client HTTP | Buatan sendiri, **fungsi terpisah per method**, tanpa fungsi induk berkonfigurasi. |
| 4 | Form | `useActionState` (React 19), **tanpa library form**. |
| 5 | Error | **Ditampilkan di dekat penyebabnya.** Toast hanya untuk kabar sukses atau kabar dari latar belakang, memakai toast buatan sendiri dari v1. |
| 6 | State progres | **Zustand** (`zustand/vanilla` + hook React), satu store per tab. |
| 7 | Penyimpanan lokal | **IndexedDB lewat Dexie** untuk progres. `localStorage` hanya untuk preferensi kecil. |
| 8 | Kepercayaan server | Server memeriksa **bentuk dan kewajaran** kejadian, tanpa menilai ulang. Client **tidak pernah** mengirim angka total. **Teks jawaban disimpan.** |

## Empat jenis data

| Jenis | Contoh | Dibaca dari | Diubah lewat |
|---|---|---|---|
| Konten | misi, tier, artikel materi | Server Component, data TS di `@repo/curriculum-*`, **saat build** | deploy ulang (ADR-009) |
| Progres | percobaan, penyelesaian, ujian, latihan ulang, artikel dibaca | **store Zustand** di browser | aksi store → IndexedDB → antrean kirim → `POST /api/v1/progress/events` |
| Data akun | profil, pengaturan, impor v1, hapus akun | Server Component → `server/queries/*` → service, **per request** | Server Action → service |
| Eksekusi kode | menjalankan dan menilai query | Web Worker di browser | tidak ada (bukan data tersimpan) |

## Jalur komunikasi

| Jalur | Dipakai untuk | Letak |
|---|---|---|
| Server Component → service (panggilan fungsi di server, tanpa HTTP) | membaca data akun | `apps/web/src/server/queries/` |
| Server Action → service | mengubah data akun | `apps/web/src/server/actions/` |
| HTTP client `getJson`/`postJson` → Route Handler | **hanya** mesin sinkron (tarik dan kirim kejadian) | `apps/web/src/shared/api-client/` |
| Better Auth client | masuk, keluar, session | `apps/web/src/shared/auth/` |
| `postMessage` ke Web Worker | menjalankan dan menilai query | `apps/web/src/features/sql-track/worker/` |

Aturan:

- **DILARANG** komponen memanggil `fetch`, Dexie, atau `@repo/services` langsung. Komponen membaca store dan memanggil
  aksi store atau Server Action.
- **DILARANG** fungsi induk berkonfigurasi, yaitu:
  - wrapper serbaguna dengan opsi `skip…`/`retry…`;
  - pipeline middleware/interceptor;
  - pembungkus action seperti `defineAction(...)`.

  Setiap jalur ditulis eksplisit dari langkah-langkah bernama, sesuai [gaya kode](../CLAUDE.md#gaya-kode).
- Halaman publik **DILARANG** membaca session atau cookie di server, supaya tetap statis di CDN. Bagian personal di
  halaman publik (Lanjutkan, avatar, progres jalur) adalah komponen client kecil yang membaca store.
- Saat pindah ke B, yang berubah hanya isi `server/queries/*`, `server/actions/*`, dan alamat dasar HTTP client
  (`/api/v1/...` dilayani NestJS). Komponen tidak berubah.

## Kontrak: payload, sukses, dan error

**Setiap operasi** (Server Action maupun Route Handler) punya **kontrak** di `packages/contracts`, yang dipakai
backend dan frontend. Pengelompokannya per domain, **satu berkas per operasi**, dan satu berkas memuat payload, bentuk
sukses, dan daftar error operasi itu (keputusan pemilik 2026-11-29). Struktur foldernya ada di
[03](03-arsitektur.md#isi-packagescontracts).

```ts
// packages/contracts/src/progress/recordProgressEvents.ts
/** Kirim antrean kejadian progres ke server. */
export const recordProgressEventsContract = {
  method: 'POST',
  path: '/api/v1/progress/events',
  payload: z.object({ events: z.array(ProgressEvent).min(1).max(100) }),
  success: z.object({
    results: z.array(z.object({
      eventId: z.string().uuid(),
      status: z.enum(['accepted', 'duplicate', 'rejected']),
      code: ProgressErrorCode.optional(),
    })),
  }),
  errorCodes: z.enum(['VALIDATION_FAILED', 'UNAUTHORIZED', 'RATE_LIMITED']),
} as const satisfies HttpContract;

export type RecordProgressEventsPayload = z.infer<typeof recordProgressEventsContract.payload>;
export type RecordProgressEventsSuccess = z.infer<typeof recordProgressEventsContract.success>;
export type RecordProgressEventsErrorCode = z.infer<typeof recordProgressEventsContract.errorCodes>;
```

- Kontrak adalah **data**, bukan fungsi pembungkus. `HttpContract` (punya `method` dan `path`) dan `ActionContract`
  (tanpa keduanya) hanyalah type di `contracts/src/shared/operationContract.ts`.
- Untuk `GET`, `payload` adalah skema query string (pakai `z.coerce` untuk angka).
- Nama ekspor: `<operasi>Contract`, plus type `<Operasi>Payload`, `<Operasi>Success`, dan `<Operasi>ErrorCode`.
- `contracts` hanya bergantung pada zod (ADR-007). **DILARANG** type model Prisma atau baris database masuk ke kontrak.
  Service memetakan baris database ke bentuk `Success`.

**Yang dijamin kontrak:**

| | Backend | Frontend |
|---|---|---|
| **Payload** | **WAJIB** divalidasi dengan `contract.payload` (`parsePayload`) sebelum service dipanggil | type payload diambil dari kontrak. Form BOLEH memvalidasi lebih dulu dengan skema yang sama |
| **Sukses** | service mengembalikan type `Success` dari kontrak. Setiap Route Handler punya tes kontrak: balasannya cocok dengan `resultSchema(contract.success, contract.errorCodes)` | HTTP: divalidasi saat runtime oleh `readJsonResponse`; tidak cocok berarti `CONTRACT_VIOLATION`. Server Action: type dari kontrak (satu build, jadi tidak divalidasi ulang) |
| **Error** | hanya boleh mengembalikan kode di `contract.errorCodes`, dicek TypeScript. Bug di-`throw` dan dibalas `INTERNAL_ERROR` | penanganan error bisa dibuat lengkap dengan `switch` + `never`. Teks dari `errorMessages` |

**Bentuk hasil:**

```ts
// packages/contracts/src/shared/result.ts
export type Result<TData, TErrorCode extends string = string> =
  | { ok: true; data: TData }
  | { ok: false; error: AppError<TErrorCode> };

export interface AppError<TErrorCode extends string = string> {
  code: TErrorCode;
  fieldErrors?: Record<string, string[]>; // pesan per field dari skema zod (Bahasa Indonesia)
}

// packages/contracts/src/shared/operationContract.ts
/** Hasil dari service atau Server Action. */
export type ContractResult<TContract extends ActionContract> =
  Result<z.infer<TContract['success']>, z.infer<TContract['errorCodes']>>;
/** Hasil di HTTP client: ditambah error dari server yang tak terduga dan error sisi client. */
export type HttpCallResult<TContract extends HttpContract> =
  Result<z.infer<TContract['success']>, z.infer<TContract['errorCodes']> | 'INTERNAL_ERROR' | ClientErrorCode>;
```

- **Amplopnya sama** untuk Server Action dan Route Handler: `{ ok: true, data }` atau `{ ok: false, error }`.
- **Objek biasa, bukan kelas.** Server Action hanya bisa mengembalikan objek yang bisa diserialisasi, jadi kelas seperti
  `Either`/`Left`/`Right` tidak bisa dikirim ke client. Hasil dibaca dengan early return: `if (!result.ok) return result;`.
- **Error yang diharapkan dikembalikan sebagai `Result`.** Contohnya input tidak valid, belum login, impor v1 kedua,
  dan ID misi tidak dikenal.
- **Bug dan error tak terduga di-`throw`.** Di Server Action, error itu ditangkap `error.tsx`, yang menampilkan `digest`
  sebagai kode laporan. Di Route Handler, dibalas `INTERNAL_ERROR`. Keduanya dicatat.

**Kode error:**

- Kode yang dipakai semua domain ada di `contracts/src/shared/errorCodes.ts`. Kode dari client ada di file yang sama.
- Kode khusus domain ada di `contracts/src/<domain>/<domain>ErrorCodes.ts`.
- Gabungan seluruh kode (`ErrorCode`) ada di `contracts/src/errorCode.ts`. Gabungan ini dipakai
  `apps/web/src/shared/errors/errorMessages.ts` sebagai `Record<ErrorCode, string>`, jadi TypeScript memaksa setiap kode
  punya teks.
- Server tidak mengirim teks UI, kecuali pesan per field yang berasal dari skema zod.
- Daftar awal **(usulan)**:

  | Kelompok | Kode | Status HTTP (Route Handler) |
  |---|---|---|
  | Umum | `VALIDATION_FAILED` | 400 |
  | | `UNAUTHORIZED` | 401 |
  | | `FORBIDDEN` | 403 |
  | | `NOT_FOUND` | 404 |
  | | `CONFLICT` | 409 |
  | | `RATE_LIMITED` | 429 |
  | | `INTERNAL_ERROR` | 500 |
  | Client | `NETWORK_OFFLINE` | — (dibuat client) |
  | | `TIMEOUT` | — (dibuat client) |
  | | `CONTRACT_VIOLATION` | — (dibuat client) |
  | Domain | `V1_BACKUP_INVALID` | 400 |
  | | `V1_IMPORT_ALREADY_DONE` | 409 |
  | | `UNKNOWN_MISSION` | per kejadian (lihat sinkron) |
  | | `EVENT_TIME_INVALID` | per kejadian (lihat sinkron) |

## Data akun: Server Component dan Server Action

Membaca:

```tsx
// apps/web/src/app/(account)/akun/page.tsx
export default async function AccountPage() {
  const currentProfile = await getCurrentProfileQuery(); // server/queries/profile/getCurrentProfileQuery.ts
  if (!currentProfile.ok) redirect('/masuk');
  return <AccountSettings profile={currentProfile.data} />;
}
```

Mengubah:

```ts
// apps/web/src/server/actions/profile/updateDisplayNameAction.ts
'use server';
type UpdateDisplayNameResult = ContractResult<typeof updateDisplayNameContract>;

export async function updateDisplayNameAction(
  _previousResult: UpdateDisplayNameResult | null,
  formData: FormData,
): Promise<UpdateDisplayNameResult> {
  const payload = parsePayload(updateDisplayNameContract, Object.fromEntries(formData));
  if (!payload.ok) return payload;
  const context = await getUserServiceContext();
  if (!context.ok) return context;
  const updatedProfile = await updateDisplayName(context.data, payload.data);
  if (updatedProfile.ok) refresh(); // next/cache (Next.js 16): render ulang halaman dengan data baru
  return updatedProfile;
}
```

```tsx
// apps/web/src/features/account/components/DisplayNameForm.tsx
'use client';
export function DisplayNameForm({ currentName }: { currentName: string }) {
  const [saveResult, saveDisplayName, isSaving] = useActionState(updateDisplayNameAction, null);
  return (
    <form action={saveDisplayName}>
      <input name="displayName" defaultValue={currentName} />
      <FieldErrors result={saveResult} field="displayName" />
      <button type="submit" disabled={isSaving}>{isSaving ? 'Menyimpan…' : 'Simpan'}</button>
    </form>
  );
}
```

- Setiap Server Action menjalankan langkah yang sama secara eksplisit: `parsePayload` → `getUserServiceContext` →
  service → `refresh()` bila berhasil. Kedua helper ada di `apps/web/src/server/adapter/` dan mengembalikan `Result`.
- Halaman akun tidak di-cache, jadi `refresh()` cukup untuk menampilkan data baru. Tidak ada cache di client yang perlu
  disamakan.
- Tombol dinonaktifkan selama `isSaving`, jadi form tidak terkirim dua kali.
- Skema zod yang sama BOLEH dipakai di client sebelum mengirim, supaya error muncul lebih cepat. Server tetap memvalidasi
  ulang.
- **Tinjau ulang bila** ada form dengan lebih dari 5 field atau field dinamis. Saat itu react-hook-form layak
  dipertimbangkan.

## HTTP client (khusus mesin sinkron)

```ts
// apps/web/src/shared/api-client/getJson.ts
export async function getJson<TContract extends HttpContract>(
  contract: TContract,
  query: z.infer<TContract['payload']>,
  signal?: AbortSignal,
): Promise<HttpCallResult<TContract>> {
  const response = await sendRequest(withQueryString(contract.path, query), { method: 'GET', signal });
  if (!response.ok) return response;
  return readJsonResponse(response.data, contract);
}

// apps/web/src/shared/api-client/postJson.ts
export async function postJson<TContract extends HttpContract>(
  contract: TContract,
  payload: z.infer<TContract['payload']>,
  signal?: AbortSignal,
): Promise<HttpCallResult<TContract>> {
  const response = await sendRequest(contract.path, { method: 'POST', body: JSON.stringify(payload), headers: JSON_HEADERS, signal });
  if (!response.ok) return response;
  return readJsonResponse(response.data, contract);
}

// dipakai mesin sinkron
const pushResult = await postJson(recordProgressEventsContract, { events: pendingEvents });
```

- **Satu fungsi per method.** `putJson`/`deleteJson` dibuat saat endpoint pertama membutuhkannya. Rilis pertama hanya
  butuh GET dan POST.
- **Path dan skema diambil dari kontrak**, jadi alamat, payload, dan bentuk balasan tidak mungkin tertukar.
- Langkah bersama adalah fungsi bernama dengan tugas tetap. Keduanya bukan induk berkonfigurasi:
  - `sendRequest`: memanggil `fetch` dengan batas waktu 10 detik (`AbortSignal.timeout`). Gagal jaringan menjadi
    `NETWORK_OFFLINE`, lewat batas waktu menjadi `TIMEOUT`.
  - `readJsonResponse`: membaca amplop `Result` dari server, lalu memvalidasinya dengan `contract.success` dan
    `contract.errorCodes`. JSON rusak atau tidak sesuai kontrak menjadi `CONTRACT_VIOLATION`, sehingga data rusak tidak
    pernah sampai UI.
- **Tanpa header auth, refresh token, atau enkripsi payload.** Session Better Auth adalah cookie httpOnly di origin yang
  sama, jadi dikirim otomatis oleh browser. HTTPS sudah melindungi isi request.
- Route Handler selalu membalas amplop `Result` yang sama dengan Server Action. Status HTTP mengikuti tabel `ErrorCode`.

## Auth

- Masuk, keluar, dan session memakai Better Auth client (`shared/auth/authClient.ts`) **tanpa dibungkus**.
- Error dari Better Auth dipetakan ke `ErrorCode` di satu tempat (`shared/auth/mapAuthError.ts`).
- Server Action atau Route Handler yang menolak karena session habis (`UNAUTHORIZED`) memicu dialog **"Masuk lagi"**
  tanpa meninggalkan halaman, supaya pekerjaan pelajar tidak hilang.

## Status menunggu

| Situasi | Yang tampil |
|---|---|
| Form akun dikirim | tombol nonaktif + "Menyimpan…" (`isSaving` dari `useActionState`) |
| Query pelajar berjalan | tombol "Menjalankan…" + tombol **Hentikan** (pola v1) |
| Sinkron progres | penanda sinkron di kepala halaman belajar (lihat [Protokol sinkron](#protokol-sinkron)). **Tidak ada spinner** untuk progres. |
| Halaman akun dimuat | `loading.tsx` berisi skeleton |
| Halaman belajar sebelum progres termuat | **(usulan)** bagian yang bergantung pada progres (gembok, centang, bar XP) tampil sebagai skeleton. Tombol Jalankan aktif setelah mesin **dan** store siap. |

Halaman belajar dirender di server tanpa tahu progres, karena progres ada di browser. Karena itu status "progres belum
termuat" selalu ada, apa pun media penyimpanannya.

## Error dan kabar sukses: tempat tampil

| Jenis | Contoh | Tampil di |
|---|---|---|
| Validasi | nama kosong, file bukan cadangan v1 | di bawah field yang salah |
| Domain (diharapkan) | cadangan v1 sudah pernah diimpor | dekat tombol aksinya, teks dari `ErrorCode` |
| Session habis | `UNAUTHORIZED` dari action/route | dialog "Masuk lagi" |
| Offline saat mutasi akun | `NETWORK_OFFLINE` | dekat tombol: "Tidak ada koneksi" + **Coba lagi** |
| Sinkron gagal | antrean belum terkirim | **tanpa pop-up**, penanda menjadi "Belum tersinkron · dicoba lagi" |
| Query pelajar salah | syntax error, timeout | panel hasil (bagian dari belajar, bukan error aplikasi) |
| Bug / tak terduga | throw, `CONTRACT_VIOLATION` | `error.tsx` per segmen: "Terjadi kesalahan" + **Muat ulang** + kode laporan |

Toast:

- **DILARANG** menampilkan error hanya lewat toast. Toast hilang sendiri, jadi bisa terlewat oleh pembaca lambat dan
  pengguna pembaca layar.
- Toast hanya untuk kabar sukses atau kabar dari latar belakang:
  - lencana baru;
  - "Progres dari perangkat lain digabung: +3 misi, +450 XP" (tanpa animasi perayaan);
  - "Nama tersimpan".
- Komponen toast berasal dari `AchievementToasts` v1 yang digeneralisasi (`shared/ui/toast/`), dengan `aria-live` dan
  tombol tutup, **tanpa library**. Sonner menjadi kandidat bila toast buatan sendiri mulai merepotkan.

## State dan penyimpanan progres di client

**Store (Zustand):**

- Ada satu store per tab, dibuat dengan `createStore` dari `zustand/vanilla` di
  `features/progress/store/progressStore.ts`. Store vanilla juga bisa dipakai mesin sinkron dan kode non-React.
- Komponen membaca lewat selector, misalnya `useProgressStore(selectTrackXp('sql'))`, sehingga hanya re-render bila
  bagian yang dibacanya berubah.
- Aksi store dinamai menurut proses bisnis: `recordMissionAttempt`, `recordMissionCompletion`, `recordExamFinished`,
  `recordReviewAnswer`, `recordArticleRead`.
- Setiap aksi:
  1. membuat kejadian dengan `eventId = crypto.randomUUID()`;
  2. menyimpannya ke IndexedDB, ke daftar kejadian dan ke antrean kirim, dalam satu transaksi;
  3. menghitung ulang nilai turunan (XP, pangkat, streak, lencana) dengan `@repo/progress`.
- Status store `loading` → `ready`. Di server, store selalu dianggap `loading`.
- Fitur `persist` Zustand **tidak dipakai**. Penyimpanan diatur modul penyimpanan di bawah.

**Penyimpanan (Dexie, IndexedDB):**

- **(usulan)** Satu database per pemilik: `<prefiks>-progress-guest` dan `<prefiks>-progress-user-<userId>`.
  - Data tamu dan data akun tidak bisa tercampur karena salah query.
  - Logout cukup menghapus satu database.
  - Prefiks ditentukan bersama nama produk.
- Tabel: `events` (kejadian lokal dan hasil tarikan), `outbox` (`eventId` yang belum terkirim), `syncState` (cursor,
  waktu sinkron terakhir), `drafts` (draf editor per misi), `quarantine` (data rusak; perilaku karantina v1
  dipertahankan).
- Perubahan bentuk data lokal memakai versi skema Dexie (`db.version(n).stores(...).upgrade(...)`).
- **Hanya** modul `features/progress/storage/` yang menyentuh Dexie. Komponen **DILARANG** memakai `useLiveQuery`,
  supaya hanya ada satu sumber data UI: store Zustand.
- Sinkron antar tab memakai deteksi perubahan bawaan Dexie di dalam modul penyimpanan. Bila tab lain menulis, store
  di tab ini memuat ulang. `BroadcastChannel` buatan sendiri tidak diperlukan.
- `localStorage` hanya untuk preferensi kecil yang harus terbaca sebelum halaman tampil atau tidak perlu disinkron:
  tema, intro sudah dilihat, panel dilipat.

**Aturan pencatatan penyelesaian:**

- `mission_completed` dicatat **hanya bila misi belum selesai menurut data lokal**. Mengulang misi yang sudah selesai
  dicatat sebagai `mission_attempted` yang benar. Ini tetap berpengaruh ke streak tetapi tidak menambah XP, sama
  seperti v1.
- Setiap `mission_completed` membawa catatannya sendiri: pakai hint, pakai solusi, jumlah percobaan sampai berhasil,
  dan teks jawaban.
- Bila satu misi punya beberapa penyelesaian (dari perangkat berbeda sebelum sinkron), berlaku aturan berikut:
  - XP misi diambil dari penyelesaian **terbaik**;
  - syarat lencana terpenuhi bila **ada satu** penyelesaian yang memenuhi;
  - waktu selesai yang ditampilkan adalah yang **paling awal**.

  Aturan gabung lengkap ada di [03](03-arsitektur.md#alur-tamu--login--sinkron).

## Alur lengkap: menjawab misi dengan benar

```mermaid
sequenceDiagram
  participant P as Pelajar
  participant UI as Ruang kerja misi
  participant W as Worker SQL
  participant S as Store progres (Zustand)
  participant D as IndexedDB (Dexie)
  participant Y as Mesin sinkron
  participant A as POST /api/v1/progress/events
  P->>UI: klik Jalankan
  UI->>W: check(missionId, sql)
  W-->>UI: hasil + penilaian: benar
  UI->>S: recordMissionCompletion(...)
  S->>D: simpan kejadian + antrean kirim (satu transaksi)
  S-->>UI: centang, +XP, lencana baru (seketika)
  Note over S,D: tab lain mendeteksi perubahan Dexie lalu memuat ulang store
  Y->>A: kirim antrean (±2 detik kemudian, digabung)
  A-->>Y: accepted / duplicate / rejected per kejadian
  Y->>D: keluarkan dari antrean
  Y-->>UI: penanda "Tersinkron"
```

Untuk tamu, langkah sampai "seketika" sama persis. Mesin sinkron tidak berjalan.

## Protokol sinkron

**Endpoint (Route Handler, versi `v1`):**

| Kontrak | Method dan path | Payload | Sukses (`data` di amplop `Result`) |
|---|---|---|---|
| `recordProgressEventsContract` | `POST /api/v1/progress/events` | `{ events: ProgressEvent[] }`, 1–100 kejadian per kiriman **(usulan)** | `{ results: { eventId, status: 'accepted' \| 'duplicate' \| 'rejected', code? }[] }` |
| `listProgressEventsContract` | `GET /api/v1/progress/events` | query `trackId`, `after` (cursor), `limit` (maks. 500) | `{ events: ProgressEvent[], nextCursor, hasMore, v1Baseline? }` (`v1Baseline` hanya pada tarikan pertama tanpa cursor) |

**Kapan berjalan:**

- **Tarik:** saat jalur dibuka, saat tab kembali aktif, saat koneksi kembali, dan setelah kirim berhasil. Tanpa polling
  berkala.
- **Kirim:**
  - sekitar 2 detik setelah kejadian baru (beberapa kejadian digabung jadi satu kiriman);
  - saat koneksi kembali;
  - sebelum logout;
  - saat tab ditutup lewat `navigator.sendBeacon`. Balasannya tidak bisa dibaca, jadi antrean baru dikosongkan pada
    kiriman berikutnya. Kiriman ulang itu aman karena idempoten.
- **Cursor** adalah nomor urut dari server (`seq`), bukan jam, karena jam perangkat bisa salah.

**Satu tab yang menyinkron (usulan):**

- Mesin sinkron hanya berjalan di tab yang memegang Web Lock `progress-sync:<userId>` (`navigator.locks`), pola yang
  sama dengan `menuscan-refresh` di repo kafe.
- Bila tab itu ditutup, tab lain mengambil alih.
- Di browser tanpa Web Locks, setiap tab menyinkron sendiri. Ini tetap aman karena idempoten.

**Saat gagal:**

| Kejadian | Tindakan |
|---|---|
| Jaringan putus / `TIMEOUT` / 5xx | coba lagi dengan jeda yang makin panjang (2 dtk, 4, 8, … maksimal 5 menit, plus jitter); segera saat event `online` |
| `UNAUTHORIZED` | sinkron berhenti; penanda "Sesi berakhir · Masuk lagi" |
| `rejected` per kejadian | **(usulan)** keluarkan dari antrean, pindahkan ke `quarantine` lokal (tidak dihitung), dan catat ke pemantauan error. Ini hanya terjadi karena bug atau data dipalsukan. |

**Pemeriksaan di server (keputusan 8):**

- Server memvalidasi setiap kejadian secara terpisah, sehingga satu kejadian rusak tidak menahan yang lain:
  - skema per `type`;
  - ID misi ada di kurikulum jalur itu (`UNKNOWN_MISSION`);
  - waktu tidak lebih dari 5 menit di masa depan (`EVENT_TIME_INVALID`).
- `userId` selalu diambil dari session, **tidak pernah** dari payload.
- Insert bersifat idempoten: unik per (`userId`, `eventId`), dan duplikat dibalas `duplicate`.
- Server **tidak menilai ulang** jawaban dan **tidak menerima angka total** dari client. XP, pangkat, streak, dan
  lencana dihitung server dengan `@repo/progress` dari baseline v1 ditambah kejadian, lalu di-cache di
  `user_track_stats`.
- Teks jawaban (`answerText`, maksimal 4.000 karakter) disimpan di `mission_completed`. Bila nanti ada sertifikat atau
  papan peringkat, semua jawaban bisa dinilai ulang sekaligus dengan penilai yang sama tanpa mengubah format data.

**Penanda sinkron:**

| Kondisi | Teks |
|---|---|
| Tamu | "Tersimpan di perangkat ini · Masuk agar tersimpan di akun" |
| Login, antrean kosong | "Tersinkron" |
| Sedang mengirim/menarik | "Menyinkron…" |
| Antrean belum terkirim (offline/gagal) | "Belum tersinkron · dicoba lagi" |
| Session habis | "Sesi berakhir · Masuk lagi" |

Alur login, gabung progres tamu, dan logout ada di [03](03-arsitektur.md#alur-tamu--login--sinkron).

## Alur worker (mesin SQL)

Dibawa dari v1 (`src/lib/sqlGuard.ts`, `src/workers/protocol.ts`), yang sudah teruji:

- Setiap permintaan punya `id` dan tipe hasil yang tegas (`WorkerRequest` → `WorkerResultMap`).
- Hasilnya selalu salah satu dari `done`, `timeout`, `cancelled`, `crashed`, atau `unavailable`.
- Batas waktu 8 detik (Lab Performa 30 detik). Lewat batas atau dihentikan pelajar → worker di-`terminate` dan dibuat
  ulang saat dibutuhkan.
- Worker Lab Performa terpisah dari worker penilaian.
- Bila worker gagal dimuat, query dijalankan di thread utama (tanpa batas waktu).
- Provider worker dipasang di layout halaman belajar, jadi mesin tidak dimuat ulang antar misi (lihat
  [03](03-arsitektur.md#aturan-lapisan)).

Tambahan v2 **(usulan)**: berpindah misi saat query masih berjalan akan menghentikan query itu, karena ia menahan
worker. Bila tidak ada yang berjalan, worker dibiarkan hidup.

## Letak kode

Struktur folder lengkap ada di [03](03-arsitektur.md#struktur-monorepo). Ringkasnya, untuk alur data:

| Path (v2) | Isi |
|---|---|
| `packages/contracts/src/shared/` | `result.ts` (`Result`, `success`, `failure`, `resultSchema`), `errorCodes.ts` (kode umum + client), `operationContract.ts` (`HttpContract`, `ActionContract`, `ContractResult`, `HttpCallResult`) |
| `packages/contracts/src/errorCode.ts` | gabungan seluruh `ErrorCode` |
| `packages/contracts/src/progress/` | `progressEvent.ts`, `progressErrorCodes.ts`, `recordProgressEvents.ts`, `listProgressEvents.ts` |
| `packages/services/src/progress/` | `recordProgressEvents`, `listProgressEvents`, `recalculateTrackStats` |
| `apps/web/src/app/api/v1/progress/events/route.ts` | adaptor `GET`/`POST` sinkron + tes kontraknya |
| `apps/web/src/server/actions/<domain>/` | Server Action, satu berkas per operasi (`<operasi>Action.ts`) |
| `apps/web/src/server/queries/<domain>/` | pembacaan data akun untuk Server Component (`<operasi>Query.ts`) |
| `apps/web/src/server/adapter/` | `parsePayload.ts`, `getUserServiceContext.ts`, `toJsonResponse.ts`, `readJsonBody.ts` (langkah bersama adaptor, mengembalikan `Result`) |
| `apps/web/src/shared/api-client/` | `getJson`, `postJson`, `sendRequest`, `readJsonResponse`, `withQueryString` |
| `apps/web/src/shared/errors/errorMessages.ts` | `ErrorCode` → teks Bahasa Indonesia |
| `apps/web/src/shared/auth/` | Better Auth client, `mapAuthError` |
| `apps/web/src/shared/ui/toast/` | toast dari `AchievementToasts` v1 |
| `apps/web/src/features/progress/store/` | store Zustand, selector, aksi |
| `apps/web/src/features/progress/storage/` | Dexie: skema, versi, baca/tulis, karantina, deteksi perubahan antar tab |
| `apps/web/src/features/progress/sync/` | mesin sinkron: antrean, tarik, jadwal, Web Lock, penanda status |
| `apps/web/src/features/sql-track/worker/` | client worker dari `sqlGuard` v1 |

## Tinjau ulang bila

| Kondisi | Yang ditinjau |
|---|---|
| Banyak data server dibaca dari client (forum, komentar, papan peringkat) | TanStack Query untuk data itu saja |
| Ada form dengan lebih dari 5 field atau field dinamis | react-hook-form |
| Toast buatan sendiri butuh banyak varian atau animasi tumpuk | Sonner |
| Ada papan peringkat atau sertifikat | penilaian ulang di server dari `answerText`; aturan "terbaik per misi" |
| Penyalahgunaan endpoint sinkron | rate limit per pengguna |
| PWA dibangun | sinkron di service worker (antrean sudah di IndexedDB) |
