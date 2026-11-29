# 08 · Alur kerja multi-agen

> **Status:** Draf · **Diperbarui:** 2026-11-29
>
> **Ringkasan:** cara membangun v2 dengan beberapa agen AI di T3 Code. Fable 5.2 merencanakan, Opus mengorkestrasi dan
> mereview, Sonnet 5.5 mengerjakan `packages/`, dan Gemini 4 Hydrogen mengerjakan `apps/web`. Pemilik menyetujui di
> dua titik: rencana fase dan merge akhir fase. Dokumen ini berisi peran, pembagian area, siklus satu fase, templat
> kartu tugas dan brief, gerbang mutu, dan [cara memulai fase 0](#memulai-fase-0).

## Keputusan

| # | Keputusan | Alasan |
|---|---|---|
| 1 | v2 dibangun di **repo baru**. Repo v1 tetap dibekukan | Riwayat v1 tetap bersih, v2 mulai dengan struktur monorepo |
| 2 | Kerja dibagi **per area**, bukan per jenis tugas atau bergiliran | Worktree tidak bertabrakan, dan gaya di satu area tetap konsisten |
| 3 | Gemini → `apps/web`, Sonnet → `packages/*` | Gemini kuat di UI. `packages` adalah TypeScript murni yang aturannya ketat dan bisa dicek otomatis |
| 4 | Fable hanya merencanakan dan mengaudit, **tidak** mengorkestrasi | Model termahal dipakai sekali jalan di titik yang dampaknya paling besar |
| 5 | Pengecekan dan perbaikan tetap Opus | Aturan pemilik: Sonnet hanya untuk tugas kecil dan pasti |
| 6 | Reviewer adalah anak baru dengan konteks bersih | Tidak ikut terbawa penilaian orkestrator atau pekerja |

## Peran dan model

| Peran | Model (`delegate_task` target) | Tugas | Umur |
|---|---|---|---|
| **Perencana** | `claudeAgent` / `claude-fable-5-2` | Memecah satu fase menjadi kartu tugas di `docs/plans/fase-<n>-<nama>.md` | Sekali per fase |
| **Orkestrator** | `claudeAgent` / `claude-opus-5-5` (thread utama) | Membagikan kartu, memantau, menjalankan pemeriksaan, memperbaiki temuan kecil, menggabungkan, melapor | Sepanjang fase |
| **Pekerja packages** | `claudeAgent` / `claude-sonnet-5-5` | Mengerjakan kartu `packages/*` yang ditandai `mekanis` | Satu kartu |
| **Pekerja web** | `antigravity` / `gemini-4-hydrogen`, `thought_level: high` | Mengerjakan kartu `apps/web` | Satu kartu |
| **Pekerja sulit** | `claudeAgent` / `claude-opus-5-5` | Kartu yang ditandai `penilaian` di area mana pun | Satu kartu |
| **Reviewer** | `claudeAgent` / `claude-opus-5-5`, role `review` | Memeriksa diff satu kartu terhadap `docs/` | Satu kartu |
| **Auditor fase** | `claudeAgent` / `claude-fable-5-2`, role `review` | Mencocokkan hasil fase dengan rencana dan kriteria "Fase selesai bila" | Sekali per fase |

```
Fable ──rencana──► Pemilik setujui ──► Orkestrator Opus
                                        ├─ Sonnet: packages/* (mekanis) ─┐
                                        ├─ Gemini: apps/web             ─┼─► Reviewer Opus ─► perbaikan Opus
                                        └─ Opus: kartu "penilaian"      ─┘
                                        ▼
                                 Fable audit fase ──► Pemilik putuskan merge
```

## Pembagian area

| Area | Pekerja | Catatan |
|---|---|---|
| `packages/contracts`, `track-model`, `curriculum-*`, `sql-engine`, `sql-tools`, `grader-*` | Sonnet | Porting dari v1 yang tinggal disalin dan dirapikan |
| `packages/progress`, `services`, `db`, `auth` | Opus | Hampir semua kartunya `penilaian`: aturan bisnis, sinkron, keamanan |
| `packages/config` (tsconfig, Prettier) | Sonnet | |
| `packages/config` (aturan ESLint lapisan dan gaya) | Opus | Salah aturan = semua kode lolos atau semua gagal |
| `apps/web/src/app`, `features`, `shared`, `styles` | Gemini | Termasuk komponen UI, tata letak, tema terang/gelap |
| `apps/web/src/server`, `app/api` (adaptor) | Gemini, dengan reviewer yang memeriksa lapisan dan kontrak | Kalau ada logika bisnis yang bocor ke adaptor, kartunya ditolak |
| Berkas root, CI, `turbo.json` | Orkestrator | Disentuh semua pihak, jadi satu pemilik saja |

**Urutan dalam fase:** gelombang `packages` jalan lebih dulu, karena web bergantung padanya. Sambil menunggu, Gemini
mengerjakan kartu web yang tidak bergantung pada packages (kerangka layout, token tema, halaman statis).

**Penanda kartu:**
- `mekanis`: hasilnya bisa dipastikan dari brief, tes, dan lint. Boleh diberikan ke Sonnet.
- `penilaian`: butuh keputusan desain. Selalu diberikan ke Opus.

Kalau ragu, kartu ditandai `penilaian`.

## Siklus satu fase

1. **Rencana.** Orkestrator menjalankan Fable dengan [brief perencana](#brief-perencana). Fable menulis
   `docs/plans/fase-<n>-<nama>.md`.
2. **Gerbang pemilik 1.** Pemilik membaca dan mengoreksi rencana, lalu menyetujuinya. Tanpa persetujuan, tidak ada
   kartu yang dijalankan.
3. **Gelombang.** Orkestrator menjalankan kartu yang ketergantungannya sudah selesai, paralel, masing-masing di
   worktree sendiri (`isolation: worktree`).
4. **Pemeriksaan otomatis.** Orkestrator menjalankan `npm run typecheck`, `npm run lint`, dan `npm run test` di
   worktree kartu. Kalau ada yang merah, kartu dikembalikan ke pekerja yang sama (paling banyak dua kali), lalu naik ke
   Opus.
5. **Review.** Reviewer Opus baru membaca diff dengan [brief reviewer](#brief-reviewer). Temuan kecil diperbaiki
   langsung oleh orkestrator. Temuan besar diperbaiki oleh pekerja Opus di worktree yang sama.
6. **Gabung.** Kartu yang lolos digabung ke branch fase. Ulangi langkah 3–6 sampai semua kartu selesai.
7. **Audit fase.** Fable membandingkan branch fase dengan rencana dan kriteria "Fase selesai bila" di
   [04](04-migrasi-dari-v1.md#urutan-pemindahan-usulan).
8. **Gerbang pemilik 2.** Orkestrator melapor: kartu selesai, temuan, yang dilewati, dan hasil pemeriksaan apa adanya.
   Pemilik memutuskan PR dan merge ke `main`.

## Branch, worktree, dan commit (usulan)

- Satu branch per fase: `phase/<n>-<nama>`, mis. `phase/0-foundation`.
- Satu worktree dan branch per kartu, bercabang dari branch fase: `phase/0-foundation--<id-kartu>`.
- **Persetujuan rencana fase = izin commit** di branch fase dan branch kartu, tanpa push. Push, PR, dan merge ke `main`
  tetap menunggu perintah pemilik.
- Pesan commit memakai Conventional Commits singkat dan **tanpa atribusi AI**. Aturan ini ditulis di setiap brief,
  karena pekerja dari provider lain tidak membaca `CLAUDE.md`.
- Worktree kartu dihapus setelah kartunya digabung.

## Batas kerja

| Batas | Nilai awal |
|---|---|
| Pekerja paralel | 2 Sonnet + 2 Gemini + 1 Opus |
| Ukuran kartu | Satu tujuan; sekitar ≤ 400 baris diff; bisa direview dalam sekali baca |
| Percobaan ulang per kartu | 2 kali oleh pekerja yang sama, lalu naik ke Opus |
| Kartu macet di Opus | Berhenti dan tanya pemilik |
| Waktu tunggu | Selalu berbatas. Laptop pemilik bisa tidur, jadi orkestrator memeriksa status saat bangun, bukan menunggu tanpa batas |

## Kapan berhenti dan bertanya ke pemilik

Agen **WAJIB** berhenti dan bertanya bila:
- butuh library yang belum berstatus "Disetujui" di [07](07-instalasi-dan-setup.md);
- ingin mengubah keputusan di ADR, kontrak yang sudah dipakai, atau ID misi;
- rencana ternyata salah atau tidak lengkap. Rencana diperbaiki dulu, bukan diakali di kode;
- menyentuh rahasia, akun layanan, atau data pengguna asli.

## Tugas yang hanya bisa dikerjakan pemilik

| Tugas | Kapan |
|---|---|
| Membuat repo kosong di GitHub dan menambahkannya sebagai project di T3 Code | Sebelum fase 0 |
| Menyalin `docs/`, `AGENTS.md`, dan `CLAUDE.md` ke repo baru, lalu commit pertama | Sebelum fase 0 |
| Menyetujui library berstatus "Perlu persetujuan" | Saat rencana fase menyebutnya |
| Akun Vercel dan menghubungkan repo | Akhir fase 0 |
| Akun Neon, aplikasi OAuth Google/GitHub, isi `.env.local` dan variabel Vercel | Fase 4 |
| Menyetujui rencana fase, PR, dan merge ke `main` | Setiap fase |

## Templat kartu tugas

Fable menulis setiap kartu dengan bentuk ini:

```md
### F0-03 · Paket kosong contracts, track-model, progress

- **Area:** packages · **Penanda:** mekanis · **Pekerja:** Sonnet
- **Bergantung pada:** F0-01
- **Tujuan (satu kalimat):** tiga paket kosong terpasang di workspace dan bisa diimpor oleh apps/web.
- **Boleh menyentuh:** packages/contracts/**, packages/track-model/**, packages/progress/**
- **Dilarang menyentuh:** berkas root, apps/**
- **Acuan:** docs/03-arsitektur.md#struktur-monorepo, docs/07-instalasi-dan-setup.md#boilerplate-paket
- **Selesai bila:**
  - `npm run typecheck` dan `npm run lint` hijau;
  - `import {} from '@repo/contracts'` di apps/web lolos typecheck.
- **Di luar cakupan:** isi kontrak apa pun.
```

## Brief perencana

```
Kamu perencana fase <n> (<nama>) untuk repo ini. Baca docs/README.md, lalu dokumen 01–08, dan AGENTS.md.
Tulis docs/plans/fase-<n>-<nama>.md:
- tujuan fase dan kriteria "Fase selesai bila" dari docs/04 (salin, jangan diubah);
- kartu tugas sesuai templat di docs/08#templat-kartu-tugas, dengan id F<n>-01, F<n>-02, …;
- pembagian area dan penanda mengikuti docs/08#pembagian-area; bila ragu, tandai "penilaian";
- grafik ketergantungan dan gelombang (kartu mana yang bisa paralel);
- daftar library yang dibutuhkan beserta statusnya di docs/07;
- tugas pemilik dan pertanyaan terbuka yang menghalangi fase ini.
Jangan menulis kode. Jangan commit. Laporkan ringkasan rencana dan pertanyaan untuk pemilik.
```

## Brief pekerja

```
Kerjakan satu kartu: <id dan judul>. Isi kartu ada di docs/plans/<berkas>#<anchor>.
Baca AGENTS.md (aturan wajib) dan dokumen yang disebut di "Acuan".
- Sentuh hanya berkas di "Boleh menyentuh". Kalau perlu lebih, berhenti dan laporkan.
- Library baru: dilarang, kecuali berstatus "Disetujui" di docs/07.
- Sebelum selesai jalankan npm run typecheck, npm run lint, npm run test.
- Commit di branch ini dengan Conventional Commits singkat. Tanpa Co-Authored-By, tanpa "Generated with". Jangan push.
Laporan akhir: berkas yang diubah, hasil ketiga perintah (apa adanya), hal yang dilewati, keraguan.
```

## Brief reviewer

Reviewer hanya diberi kartu, diff, dan `docs/`. Ia **tidak** diberi pendapat orkestrator atau laporan pekerja.

```
Review diff branch <branch> terhadap kartu <id> di docs/plans/<berkas>.
Periksa, berurutan menurut bobot:
1. kartu tercapai, dan tidak ada yang di luar cakupan;
2. aturan lapisan dan batas FE/BE/BERSAMA (AGENTS.md "Aturan arsitektur");
3. kontrak: payload/sukses/error satu berkas, nama operasi sama di setiap lapisan;
4. gaya kode: early return, tanpa bersarang, satu fungsi satu langkah, penamaan proses bisnis;
5. tes yang ada benar-benar menguji perilaku.
Setiap temuan: berkas:baris, masalahnya, skenario gagal, bobot (wajib-perbaiki | sebaiknya | catatan).
Jangan mengubah kode.
```

## Memulai fase 0

1. **Pemilik:** buat repo kosong di GitHub, tambahkan sebagai project di T3 Code, salin `docs/` dari repo v1, salin
   `docs/AGENTS.md` dan `docs/CLAUDE.md` ke root, lalu commit pertama (`docs: add v2 planning docs`).
2. **Pemilik:** buka thread baru di project itu dengan model Opus 5.5, lalu kirim prompt pembuka di bawah.
3. **Orkestrator:** menjalankan Fable untuk menulis `docs/plans/fase-0-fondasi.md`, lalu meminta pemilik
   mereviewnya.
4. Setelah rencana disetujui, siklus berjalan dari langkah 3.

Prompt pembuka thread orkestrator:

```
Kamu orkestrator v2. Baca docs/README.md dan docs/08-alur-kerja-agen.md, lalu ikuti siklus di 08.
Mulai fase 0: jalankan perencana (Fable 5.2) dengan brief perencana di 08, lalu tunjukkan rencananya kepadaku.
Jangan jalankan kartu apa pun sebelum aku menyetujui rencana.
```

## Ditinjau ulang bila

- Satu model sering gagal di areanya (≥ 3 kartu berturut-turut naik ke Opus): pindahkan area itu ke model lain.
- Biaya per fase terasa terlalu besar: kurangi pekerja paralel, atau ganti auditor fase menjadi Opus.
- Kartu sering bertabrakan antar area: perbaiki pembagian area di rencana, bukan dengan menggabungkan secara paksa.
