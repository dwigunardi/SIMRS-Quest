# 09 · Cerita, alur pengalaman, dan arah visual

> **Status:** Draf · **Diperbarui:** 2026-11-29
>
> **Ringkasan:** v2 adalah platform umum. Benang merahnya adalah **cerita**: pelajar memerankan programmer baru di
> sebuah tempat kerja, dan setiap jalur belajar menjadi satu **babak** dalam cerita itu. "SIMRS Quest" menjadi cerita
> pertama, bukan nama produk. Dokumen ini mencatat konsep cerita dan end game, model data cerita dan slot, alur layar
> dari landing sampai misi, arah visual bergaya game, aturan aset, dan sikap terhadap performa.

## Keputusan

| # | Keputusan | Alasan |
|---|---|---|
| 1 | Platform bernama umum; **cerita** adalah benang merah. "SIMRS Quest" = cerita pertama | Tema rumah sakit saja membuat pelajar di luar bidang kesehatan merasa situs ini bukan untuk mereka |
| 2 | Cerita **dipilih sekali untuk semua jalur**, bisa diganti kapan saja | End game menjadi satu sistem utuh dari database sampai aplikasi |
| 3 | Bertahap **C → B → A** (lihat [Tahapan](#tahapan-c--b--a)); **model data siap untuk A sejak awal**, fiturnya menyusul | Beban konten satu orang tetap realistis, tanpa perlu merombak model nanti |
| 4 | Progres dihitung **per slot** | Satu aturan yang membuat progres C dan B ikut pindah, sedangkan A mulai dari nol, tanpa kode khusus |
| 5 | Rilis pertama: hanya SIMRS Quest yang aktif; cerita lain ditandai **"Segera"** | Prinsip jujur: tidak menjanjikan cerita yang isinya belum ada |
| 6 | Alur pengunjung baru: **landing pilih cerita → peta cerita (sinematik) → misi** | Membangun rasa penasaran dan kesan sinematik; tambahan satu klik masih dalam target 2 menit |
| 7 | Tawaran login/simpan progres muncul **setelah misi pertama selesai**, tidak di depan | Pelajar sudah merasakan manfaatnya; progres lokal tidak hilang bila menolak |
| 8 | Gaya **game single-player**; aset dari **AI dan aset gratis berlisensi jelas** | Menarik orang awam; sesuai kemampuan satu pengembang |
| 9 | Landing dan layar pilih cerita **boleh berat**, dengan **loading progresif** | Rasa game lebih penting di dua layar ini; halaman SEO tetap ringan |
| 10 | **Nama platform ditunda** sampai arah visual ada; repo memakai nama kerja | Nama harus cocok dengan gaya visualnya |

## Cerita dan end game

Pelajar memerankan programmer baru. Setiap cerita adalah satu tempat kerja fiktif, dan setiap jalur membangun satu
lapisan sistem di tempat itu.

| Babak | Jalur | Contoh di SIMRS Quest |
|---|---|---|
| 1 | SQL | Database rumah sakit: pasien, kunjungan, resep, tagihan |
| 2 | JavaScript & TypeScript | Logika tagihan, validasi BPJS, jadwal dokter |
| 3 | REST API | Layanan pendaftaran dan rekam medis |
| 4 | React | Layar pendaftaran dan dashboard poli |
| Akhir | Framework (NestJS · Next.js · Laravel) | Semua lapisan disatukan menjadi SIMRS mini yang utuh |

**End game punya dua tingkat:**
- **Tamat jalur:** Boss akhir berupa proyek kecil, mis. "laporan bulanan direktur" di jalur SQL.
- **Tamat cerita:** pelajar punya sistem utuh buatan sendiri dan mencapai pangkat tertinggi. Hasilnya nyata dan bisa
  diceritakan saat melamar kerja, tanpa sertifikat palsu.

**Daftar cerita (nama kerja):**

| Cerita | Peran pelajar | Status |
|---|---|---|
| SIMRS Quest | Staf IT rumah sakit | Aktif (isi dari v1) |
| Kedai Kopi | Developer sistem pesanan online kedai kecil | Segera |
| Startup SaaS | Engineer pertama startup aplikasi berlangganan | Segera |

## Tahapan C → B → A

| Tahap | Isi | Beban konten | Progres saat ganti cerita |
|---|---|---|---|
| **C** (rilis pertama) | Misi inti memakai dunia SIMRS. Pilihan cerita sungguhan baru muncul di **proyek akhir** tiap jalur | Kecil: hanya proyek akhir yang punya varian | Ikut pindah |
| **B** | Konsep dan urutan misi sama, tetapi cerita, skema, data, dan kunci jawaban berbeda per cerita ("kulit") | Varian per misi; kerangka kurikulum dan penilai dipakai bersama; tiap varian diverifikasi otomatis | Ikut pindah |
| **A** | Setiap cerita punya misi khususnya sendiri, di luar kerangka bersama | Paling besar | Mulai dari nol untuk misi khusus |

Selama tahap C, landing menampilkan SIMRS Quest sebagai satu-satunya cerita aktif. Pilihan cerita di landing baru
dibuka saat tahap B siap untuk cerita tersebut.

## Model data: cerita dan slot

Dimiliki `packages/track-model`. Nama final ditentukan saat implementasi.

```ts
type Story = { id: StoryId; title: string; role: string; status: 'available' | 'coming-soon' };

// Satu posisi di kurikulum jalur. Varian B dari cerita berbeda berbagi slot yang sama.
type MissionSlot = { id: SlotId; trackId: TrackId; tierId: TierId; order: number };

type Mission = { id: MissionId; slotId: SlotId; storyId: StoryId /* ...isi misi seperti v1 */ };
```

**Aturan:**
- **Slot selesai** bila salah satu misi di slot itu selesai. Progres, XP, dan lencana dihitung per slot, **sekali**.
- **C dan B:** varian berbagi slot, sehingga progres ikut pindah. **A:** misi khusus punya slot sendiri, sehingga
  mulai dari nol. Tidak ada percabangan per mode di kode.
- **72 misi v1** masuk cerita `simrs` dengan `slotId` = ID misi itu sendiri. **ID misi v1 tidak berubah.**
- **Event progres tetap memakai `missionId`.** Cerita dan slot dibaca dari kurikulum. Skema `progress_event` dan
  protokol sinkron di [06](06-alur-data.md) tidak berubah.
- Cerita pilihan pelajar adalah **preferensi** (disimpan seperti preferensi lain), bukan bagian dari progres.
- Bila suatu slot belum punya varian untuk cerita pilihan pelajar, yang tampil adalah varian cerita bawaan (SIMRS)
  dengan label yang jelas. *(Keputusan penulis, bisa dikoreksi.)*

## Alur pengalaman

```
Pengunjung baru
  Landing = pilih cerita (kartu SIMRS sudah terbuka)
    └─ "Mulai cerita"
        └─ Peta cerita: pembuka sinematik 5–8 detik (bisa dilewati, hanya kunjungan pertama),
           kamera berhenti di titik misi 1 yang menyala
            └─ Misi 1
                └─ selesai → "Simpan progresmu?" (bisa ditutup)

Pengunjung yang kembali (punya progres lokal atau akun)
  Layar Lanjutkan
    ├─ "Lanjutkan misi" → misi terakhir
    ├─ peta cerita, latihan ulang, Mode Ujian, Playground, Peta Kelemahan, lencana
    └─ "Ganti cerita" → layar pilih cerita
```

| Layar | Isi | Pola tata letak |
|---|---|---|
| **Landing / pilih cerita** | Deret kartu cerita horizontal. Kartu aktif melebar: peran, sinopsis, daftar babak, "Mulai cerita". Kartu "Segera" tetap bisa dibuka untuk dibaca | Layar pilih kampanye di game konsol |
| **Peta cerita** | Denah tempat kerja (mis. denah rumah sakit). Setiap tier adalah titik yang terhubung garis. Karakter rekan kerja di samping. Panel babak berisi progres dan lencana hadiah | Peta operasi di game konsol |
| **Peta babak** | Misi sebagai titik di jalur; misi terkunci redup; artikel Materi yang sudah dibaca menjadi koleksi ("codex") | Peta bab di game konsol |
| **Ruang kerja misi** | Seperti v1 | — |
| **Layar Lanjutkan** | Sapaan, kartu besar "Lanjutkan misi", kartu latihan ulang, ujian, tantangan dengan progres | Home hub di game konsol |
| **Landing cerita** | Halaman publik per cerita untuk SEO dan tautan yang dibagikan. Bukan langkah wajib | — |

**Di ponsel:** kartu cerita tersusun ke bawah seperti akordeon; peta memakai geser dan zoom.

Referensi pemilik dipakai untuk **tata letak dan alur saja**. Tampilan akhirnya tetap milik sendiri, tidak meniru game
tertentu.

## Arah visual (usulan, belum final)

- Gaya game single-player: adegan atmosferik, karakter besar di samping, panel bergaya menu game.
- Tingkat animasi, bertahap:

  | Tingkat | Isi | Kapan |
  |---|---|---|
  | 1 · 2.5D CSS/SVG | Ilustrasi dipecah menjadi beberapa lapisan kedalaman (parallax), kartu miring mengikuti kursor, partikel, loop kecil, transisi antar layar (View Transitions API) | Rilis pertama |
  | 2 · Karakter 2D | Rekan kerja bereaksi saat jawaban benar/salah, Boss kalah, naik pangkat | Setelah rilis pertama |
  | 3 · 3D pra-render | Diorama 3D diekspor menjadi gambar atau video loop | Bila aset tersedia |
  | 4 · 3D real-time | Diorama yang bisa diputar | Paling akhir |

- Library baru (Rive/Lottie untuk tingkat 2, Three.js/React Three Fiber untuk tingkat 4) **perlu persetujuan pemilik**.
  `motion` sudah ada di rencana ([07](07-instalasi-dan-setup.md)).
- **WAJIB:** tombol jeda animasi, menghormati `prefers-reduced-motion`, bisa dipakai dengan keyboard.
- Mockup arah visual final dibuat sebelum nama platform ditentukan.

## Aset visual

- Sumber: generator gambar/video AI dan aset gratis dengan lisensi yang jelas boleh dipakai bebas, mis. CC0 (Kenney,
  Quaternius). **DILARANG** aset berlisensi "hanya penggunaan pribadi" atau yang lisensinya tidak jelas.
- Syarat penggunaan setiap generator AI diperiksa sebelum hasilnya dipakai.
- Setiap aset dicatat di satu berkas kredit di repo: sumber, lisensi, tanggal, dan prompt (untuk aset AI).
- Satu **panduan gaya dan templat prompt per cerita**, supaya gaya antar gambar dan wajah karakter yang muncul berulang
  tetap konsisten.

## Performa

- **Landing dan pilih cerita:** HTML dan gambar poster (versi diam adegan) tampil lebih dulu, dan tombol "Mulai cerita"
  sudah bisa diklik. Aset berat dimuat di belakang dengan indikator kecil, lalu poster berganti menjadi adegan hidup.
  Splash layar penuh hanya muncul bila aset belum siap **dan** pengunjung belum berinteraksi.
- **Peta cerita:** asetnya dimuat saat dibutuhkan, boleh dengan layar loading bergaya game.
- **Artikel materi dan landing jalur:** tetap ringan, karena mengandalkan SEO (target Core Web Vitals "Good" tetap
  berlaku untuk halaman ini).

## Nama platform

Ditunda sampai arah visual ada, karena nama harus cocok dengan gayanya. Repo memakai nama kerja yang netral, lalu
diganti (GitHub mengalihkan URL lama; paket memakai `@repo/*`, jadi nama tidak tertanam di kode).

Kandidat yang sudah dibahas dan belum cocok: Lakon, Rantau, Kiprah, Ngulik, Hikayat.

## Pertanyaan terbuka

1. Arah visual final, lewat mockup.
2. Nama platform, setelah arah visual.
3. Nama final cerita Kedai Kopi dan Startup SaaS.
4. Efek suara menu: dipakai (dengan tombol bisu) atau tidak?
