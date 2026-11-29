# 05 · Glosarium

> **Status:** Draf · **Diperbarui:** 2026-11-27
>
> **Ringkasan:** istilah domain yang dipakai di UI (Bahasa Indonesia) beserta padanannya di kode (bahasa Inggris).
> Pakai padanan ini secara konsisten untuk nama berkas, type, tabel, dan fungsi.

## Konten belajar

| Istilah UI | Di kode | Arti |
|---|---|---|
| Cerita | `story` | Dunia tempat pelajar memerankan programmer baru, mis. SIMRS Quest. Dipilih sekali untuk semua jalur, bisa diganti. Status: tersedia atau "Segera". |
| Babak | — | Satu jalur yang dilihat dari dalam cerita (mis. babak 1 SIMRS Quest = jalur SQL). Istilah UI saja; di kode tetap `track`. |
| Slot | `slot` | Posisi misi di kurikulum jalur. Varian misi dari cerita berbeda bisa berbagi slot; progres dan XP dihitung per slot. |
| Jalur | `track` | Satu kursus utuh, mis. SQL atau JavaScript & TypeScript. Status: tersedia atau "Segera". |
| Tier | `tier` | Bab di dalam jalur, berisi beberapa misi dan diakhiri Boss. Jalur SQL punya 10 tier. |
| Misi | `mission` | Satu latihan. ID-nya stabil dan tidak boleh diubah (mis. `t1-select`). |
| Jenis misi | `mission.kind` | Misi SQL, Perbaiki Bug, Tebak Hasil, Lab Keamanan, Kartu Konsep, Boss Challenge. |
| Misi SQL | `kind: 'sql'` | Menulis query di editor, hasilnya dinilai otomatis. |
| Perbaiki Bug | `fix` (atribut misi SQL) | Editor sudah berisi query yang salah; pelajar memperbaikinya. Secara type tetap `kind: 'sql'`. |
| Tebak Hasil | `kind: 'predict'` | Membaca query tanpa menjalankannya, lalu memilih tabel hasil yang benar. |
| Lab Keamanan | `kind: 'injection'` | Simulasi SQL injection: mode rentan vs mode aman (prepared statement). |
| Kartu Konsep | `kind: 'concept'` | Materi konsep dengan contoh kode, ditutup kuis pilihan ganda. |
| Boss Challenge | `boss` (atribut misi SQL) | Soal gabungan di akhir tier. Tanpa hint, tidak mengunci tier berikutnya. Boss tier terakhir disebut **Final Boss**. |
| Materi / artikel | `article` | Bacaan untuk satu konsep: penjelasan, contoh yang bisa dijalankan, jebakan umum, beda dialek. |
| Skenario, Tugas | `scenario`, `task` | Cerita kasus dan perintah misi, selalu tampil di atas panel kiri. |
| Hint | `hint` | Petunjuk bertahap; mengurangi XP 20%. |
| Show Solution | `solution` | Menampilkan jawaban referensi; misi bernilai 0 XP. |
| Seed database | `seed` | Database contoh tempat query dijalankan. Jalur SQL: 8 tabel SIMRS (pasien, kunjungan, dokter, dll.). |

## Penilaian

| Istilah | Di kode | Arti |
|---|---|---|
| Penilai | `grader` | Kode yang menentukan jawaban benar/salah dan alasannya. Berjalan di browser. |
| Cara penilaian | `grading.type` (misi SQL) dan `mission.kind` | 9 cara di jalur SQL. Pada misi SQL: `result`, `state`, `index`, `schema` (DDL), ditambah konstruksi wajib dan syarat plan di atasnya. Jenis misi lain dinilai sesuai jenisnya: `injection`, kuis (`concept`), `predict`. |
| Expected Output / Seharusnya | `expected` | Hasil dari solusi referensi. |
| Perbedaan | `resultDiff` | Tab yang menunjukkan sel, baris, dan kolom yang berbeda dari hasil yang seharusnya. |
| Konstruksi wajib | `requiredPatterns` | Sintaks yang harus dipakai (mis. `WITH RECURSIVE`) walau hasilnya sudah benar. |
| Jenis kesalahan | `mistake kind` | Klasifikasi percobaan yang salah (sintaks, baris berlebih, baris kurang, dll.), dipakai Peta Kelemahan. |

## Mode dan fitur

| Istilah UI | Di kode | Arti |
|---|---|---|
| Playground | `playground` | Menjalankan query apa saja di database sesi, bisa di-reset. |
| Lab Performa | `perfLab` | Database besar sintetis (200 ribu kunjungan) untuk merasakan beda SCAN vs SEARCH. |
| Explain | `queryPlan` / `planTree` | Visualisasi `EXPLAIN QUERY PLAN` sebagai pohon langkah berwarna. |
| Urutan Eksekusi | `execSteps` | Menelusuri tahap query (FROM → JOIN → WHERE → … → LIMIT) dengan tabel antara. |
| Schema Explorer | `schemaExplorer` | Daftar tabel, kolom, index, dan relasi. |
| Mode Ujian | `exam` | Soal acak tanpa hint, dinilai saat dikumpulkan; tidak memberi XP. |
| Latihan ulang | `review` | Pengulangan terjadwal sistem kotak Leitner (1 → 3 → 7 → 14 → 30 → 60 hari). |
| Peta Kelemahan | `weakness` (data: `mistakes`) | Ringkasan jenis kesalahan berbobot waktu, dengan saran materi dan misi. |
| Cadangan progres | `backup` | Ekspor/impor progres ke file JSON. Di v2 juga menjadi jalur impor dari v1. |
| Karantina | `quarantine` | Salinan nilai penyimpanan yang rusak; disimpan, tidak dibuang diam-diam. |

## Gamifikasi

| Istilah UI | Di kode | Arti |
|---|---|---|
| XP | `xp` | Poin saat misi diselesaikan; dipotong bila pakai hint, 0 bila pakai solusi. Mengulang misi yang sudah selesai tidak menambah XP. Bila misi diselesaikan di dua perangkat sebelum sinkron, XP diambil dari penyelesaian terbaik. |
| Pangkat | `rank` | Gelar berdasarkan total XP. v1: 8 pangkat bertema rumah sakit. |
| Streak | `streak` | Hari aktif berturut-turut (tanggal lokal). |
| Lencana | `achievement` | Pencapaian yang dihitung dari data yang sudah ada. v1: 23 lencana dalam 6 kategori. |
| Lanjutkan | `resume` | Misi berikutnya yang disarankan. |
| Layar Lanjutkan | — | Layar utama pelajar yang kembali: kartu besar "Lanjutkan misi" dan pintu ke mode lain. |
| Peta cerita | — | Denah tempat kerja di sebuah cerita; setiap tier adalah titik. Dibuka dengan pembuka sinematik pada kunjungan pertama. |

## Platform dan arsitektur (v2)

| Istilah | Arti |
|---|---|
| Tamu | Pengunjung tanpa login. Progres disimpan di browser. |
| Sinkron | Mengirim dan menggabungkan kejadian belajar antara browser dan server untuk pengguna yang login. |
| Kejadian (event) | Satu catatan belajar (percobaan, penyelesaian, artikel dibaca, ujian, ulasan) dengan `eventId` unik. Sumber kebenaran progres. |
| Antrean kirim (outbox) | Kejadian di browser yang menunggu terkirim ke server lewat `POST /api/v1/progress/events`; dicoba ulang saat gagal/offline. |
| Store progres | Store Zustand (satu per tab), satu-satunya sumber data UI untuk progres. |
| Mesin sinkron | Kode non-React yang mengirim antrean dan menarik kejadian dari server; berjalan di satu tab (Web Lock). |
| Penanda sinkron | Teks status di halaman belajar: "Tersinkron", "Menyinkron…", "Belum tersinkron · dicoba lagi", dll. |
| Cursor sinkron | Nomor urut server (`seq`) kejadian terakhir yang sudah ditarik. |
| Hasil terbaik per misi | Aturan gabung: XP dan syarat lencana dari penyelesaian terbaik, sehingga angka tidak pernah turun karena sinkron. |
| `Result` | Bentuk hasil semua jalur: `{ ok: true, data }` atau `{ ok: false, error: { code } }`. Objek biasa, bukan kelas. |
| Kontrak operasi | Berkas di `packages/contracts/src/<domain>/<operasi>.ts` yang memuat payload, sukses, dan daftar error satu operasi (Server Action atau Route Handler). Dipakai backend dan frontend. |
| Entitas | Bentuk data domain di `contracts` yang dipakai beberapa kontrak (mis. `ProgressEvent`, `Profile`). |
| Operasi | Satu aksi bisnis yang melewati batas backend ↔ frontend (mis. `updateDisplayName`). Namanya sama di kontrak, service, adaptor, dan UI. |
| `ErrorCode` | Daftar kode error bersama server dan client (`@repo/contracts`); teks untuk pelajar dibuat di client dari kode. |
| A modular | Arsitektur terpilih: satu app Next.js; logika di `packages/`. |
| B | Arsitektur lanjutan: backend dipisah ke NestJS (`apps/api`) memakai paket yang sama. |
| Pemicu | Kondisi yang membuat pindah dari A ke B layak (lihat [03](03-arsitektur.md#pemicu-pindah-ke-b)). |
| Adaptor | Server Action atau Route Handler: validasi → panggil service → kembalikan hasil. Tanpa logika bisnis. |
| Service | Fungsi backend per domain di `@repo/services`; menerima `ServiceContext`. |
| `ServiceContext` | `{ db, userId, now }` yang diberikan adaptor kepada service. |
| Paket murni | Paket tanpa akses jaringan/database dan tanpa Next.js/React (kurikulum, penilai, aturan progres). |
| v1 / v2 | v1 = repo ini (SPA Vite, dibekukan). v2 = platform baru (Next.js, direncanakan). |
