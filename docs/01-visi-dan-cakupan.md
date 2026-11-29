# 01 · Visi dan cakupan

> **Status:** Draf · **Diperbarui:** 2026-11-27
>
> **Ringkasan:** web belajar ngoding gratis dan multi-jalur, berbahasa Indonesia, praktik langsung di browser dengan
> umpan balik yang mendidik dan gamifikasi. Belajar tanpa wajib login; akun hanya untuk menyinkronkan progres. Rilis
> pertama memindahkan jalur SQL v1 ke fondasi baru dan menambah akun serta sinkron.

## Masalah

Belajar ngoding gratis dalam Bahasa Indonesia umumnya berupa video atau artikel. Pelajar jarang mendapat praktik
langsung yang dinilai otomatis dengan penjelasan kenapa jawabannya salah. v1 membuktikan pendekatan itu untuk SQL, tetapi:

- hanya satu jalur;
- progres terkunci di satu browser (hilang bila cache dibersihkan, tidak ikut ke perangkat lain);
- halaman tidak terindeks mesin pencari (SPA dengan URL hash), jadi sulit ditemukan;
- arsitekturnya tidak dirancang untuk banyak jalur dan backend (router buatan sendiri, struktur folder campuran).

## Tujuan

1. **Gratis dan terbuka:** materi dan latihan inti bisa dipakai tanpa bayar dan tanpa wajib login.
2. **Multi-jalur:** satu platform untuk SQL, JavaScript & TypeScript, REST API, React, dan framework (NestJS, Next.js,
   Laravel), dengan pola belajar yang sama.
3. **Praktik yang dinilai:** setiap konsep dilatih dengan soal yang dinilai otomatis dan umpan balik yang menjelaskan
   kesalahan.
4. **Progres yang aman:** progres tersinkron antar perangkat bagi yang login. Progres v1 bisa diimpor.
5. **Mudah ditemukan:** halaman publik (Beranda, katalog, landing jalur, artikel materi) terindeks dengan baik.
6. **Mudah dirawat oleh satu orang:** struktur yang jelas, aturan lapisan yang tegas, dan siap tumbuh tanpa ditulis ulang.

## Pengguna

- **Utama:** pelajar dan pemula sampai programmer junior di Indonesia yang ingin keterampilan siap kerja.
- **Kedua (usulan):** programmer yang ingin menyegarkan atau menguji pemahaman (Mode Ujian, latihan ulang).
- Bahasa antarmuka dan materi: **Indonesia**. Istilah teknis tetap dalam bentuk aslinya (`SELECT`, `JOIN`, dll.).
- Banyak pelajar kemungkinan siswa sekolah (di bawah 18 tahun) yang memakai komputer bersama (lab sekolah, warnet).
  Ini memengaruhi pendaftaran akun (UU PDP: data anak butuh persetujuan orang tua/wali) dan alur login/logout (lihat
  [03](03-arsitektur.md#alur-tamu--login--sinkron)).

## Prinsip produk

1. **Buka langsung belajar.** Tamu bisa mulai misi pertama dalam hitungan detik. Login tidak pernah menjadi syarat untuk
   mencoba.
2. **Praktik lebih dulu dari teori.** Materi selalu tersedia, tetapi latihanlah pusatnya.
3. **Umpan balik yang mendidik.** Bukan sekadar benar/salah: jelaskan perbedaannya dan tautkan ke materi.
4. **Jujur.** Tidak ada angka, testimoni, atau fitur karangan. Jalur yang belum ada ditandai "Segera". (Aturan ini sudah
   berlaku di v1.)
5. **Aksesibel.** Kontras WCAG AA di tema terang dan gelap, bisa dipakai dengan keyboard, menghormati
   `prefers-reduced-motion`.
6. **Cepat.** Halaman konten (artikel materi, landing jalur) ringan. Mesin dan editor yang berat hanya dimuat di halaman
   latihan. Landing utama dan layar pilih cerita boleh memuat aset berat demi rasa game, asalkan dimuat bertahap dan
   tidak menahan pengunjung ([09](09-cerita-dan-pengalaman.md#performa)).
7. **Data pribadi seminimal mungkin.** Hanya yang dibutuhkan untuk akun dan progres. Mematuhi UU PDP.

## Cerita

Benang merah v2 adalah **cerita**: pelajar memerankan programmer baru di sebuah tempat kerja fiktif, dan setiap jalur
menjadi satu babak di cerita itu. "SIMRS Quest" adalah cerita pertama. Konsep, end game, model data, alur layar, dan
arah visual ada di [09-cerita-dan-pengalaman.md](09-cerita-dan-pengalaman.md).

## Jalur

| Jalur | Status v1 | Cara mengerjakan (rencana) |
|---|---|---|
| SQL | Tersedia (72 misi, 10 tier) | Editor di browser, SQLite (sql.js) di Web Worker |
| JavaScript & TypeScript | Segera | Editor di browser, kode dijalankan di sandbox browser |
| REST API | Segera | Editor di browser, API tiruan di browser |
| React | Segera | Editor di browser, pratinjau di browser |
| NestJS · Next.js · Laravel | Segera | VS Code + runner lokal yang melaporkan hasil ke API v2 |

Keputusan lama yang tetap berlaku:

- JS/TS dikerjakan sebelum jalur lain.
- Jalur baru boleh "lompat tier" dengan lulus Boss tier itu. Ini **berbeda** dengan aturan jalur SQL v1, di mana Boss
  baru terbuka setelah semua misi lain di tier-nya selesai. Karena itu aturan membuka misi adalah **pengaturan per
  jalur** di `track-model`. Jalur SQL tetap memakai aturan v1. Jalur baru boleh membuka Boss lebih awal sebagai "uji
  lompat": lulus Boss menandai tier itu tuntas.

## Cakupan rilis pertama (usulan)

**Termasuk:**

1. Fondasi v2: monorepo, CI, aturan lapisan, deploy.
2. Halaman publik yang dirender di server: Beranda, katalog jalur, landing jalur, dan **artikel materi SQL**.
3. Jalur SQL dengan fitur **setara v1**: misi (6 jenis), 9 cara penilaian, Materi, Playground, Lab Performa, Explain,
   Urutan Eksekusi, Mode Ujian, latihan ulang, lencana, Peta Kelemahan, tema terang/gelap.
4. Mode tamu: progres di browser seperti v1. Halaman yang sudah terbuka tetap berfungsi saat koneksi putus. Offline
   penuh (PWA) menyusul setelah rilis pertama.
5. Akun opsional: daftar/masuk, sinkron progres antar perangkat, hapus akun.
6. Impor progres v1 (dari file cadangan v1).

**Bukan cakupan rilis pertama:**

- jalur baru (JS/TS dan seterusnya), menyusul setelah rilis pertama;
- aplikasi mobile native (web responsif dulu, PWA menyusul);
- runner kode di server;
- forum, komentar, atau fitur komunitas;
- papan peringkat;
- sertifikat;
- pembayaran atau donasi;
- multi-bahasa (i18n);
- tutor AI;
- fitur real-time.

## Anti-tujuan

Hal yang membuat proyek gagal walau secara teknis berjalan:

- materi atau latihan inti dikunci di balik paywall atau login;
- pengguna v1 kehilangan progres tanpa jalan untuk memindahkannya;
- halaman publik lambat atau tidak terindeks;
- kode kembali bercampur (logika bisnis di komponen atau route), sehingga sulit dirawat satu orang.

## Ukuran sukses (usulan)

| Ukuran | Target |
|---|---|
| Tamu menyelesaikan misi pertama tanpa login | < 2 menit sejak membuka Beranda |
| Core Web Vitals halaman publik (data lapangan) | Semua "Good" |
| Artikel materi SQL terindeks Google | Seluruhnya, dalam 2 bulan setelah rilis |
| Progres tersinkron | Selesai misi di perangkat A terlihat di perangkat B setelah muat ulang |
| Impor progres v1 | Nol kehilangan data: setiap nilai yang terlihat di v1 terlihat sama di v2 setelah impor (definisi rinci di [04](04-migrasi-dari-v1.md#memindahkan-progres-pengguna-v1); diuji dengan fixture emas v1) |
| Kontras | 0 pasangan gagal AA di kedua tema (dicek otomatis seperti v1) |

## Pertanyaan terbuka

1. Nama platform. Tema sudah diputuskan: platform umum dengan cerita sebagai benang merah, "SIMRS Quest" menjadi cerita
   pertama. Nama ditentukan setelah arah visual ada ([09](09-cerita-dan-pengalaman.md#nama-platform)).
2. Setuju dengan isi rilis pertama di atas?
