# Pandali

Pandali adalah aplikasi web manajemen dokumen untuk program studi. Pandali membantu dosen dan pengelola merencanakan kegiatan, mencatat tridharma dan kegiatan penunjang, menyusun laporan, lalu menyimpan semua berkasnya di satu tempat yang mudah dicari.

Tampilannya tersedia dalam bahasa Inggris dan Indonesia, dengan mode terang dan gelap, dan bisa dipakai di komputer maupun ponsel.

## Fitur utama

- **Kegiatan:** rencana, daftar tugas, anggaran, berkas wajib, dan album foto dalam satu halaman, lengkap dengan kalender.
- **Laporan:** laporan kegiatan dalam PDF dan Word, dengan tanda tangan, dokumentasi foto, dan alur pengajuan serta persetujuan. PDF bisa digabung dengan lampirannya.
- **Dokumen otomatis:** usulan SK, daftar hadir, berita acara, dokumentasi kegiatan, laporan keuangan, dan kwitansi.
- **Penelitian:** artikel, penelitian, dan paten/HKI, dengan ringkasan total artikel, keterlibatan mahasiswa, dan pendanaan. Rincian artikel tampil seperti halaman jurnal, lengkap dengan sampul, abstrak, dan cara mengutip, dan datanya bisa terisi otomatis dari tautan, DOI, PDF, atau file ekspor Mendeley (.ris dan .bib).
- **Pengabdian kepada masyarakat:** pengabdian, pembicara, manajer jurnal, dan posisi struktural.
- **Penunjang:** kegiatan yang melibatkan dosen sebagai panitia.
- **Impor dan ekspor:** data penelitian, pengabdian, penunjang, dan arsip bisa diimpor dari Excel, serta diekspor ke Excel atau PDF.
- **Arsip:** unggah berkas atau tautkan Google Drive, lihat pratinjau PDF, Word, Excel, dan tautan Drive, simpan riwayat versi, bagikan link publik khusus pratinjau, dan cari sampai ke isi dokumen.
- **Edit PDF:** tulis tanda tangan langsung di halaman atau pakai gambar tanda tangan yang tersimpan, lalu pindah, salin, hapus, putar, atau tambah halaman lewat thumbnail. Tanda tangan berupa gambar, bukan tanda tangan elektronik tersertifikasi.
- **Biodata dosen:** CV yang ramah ATS dalam bahasa Indonesia atau Inggris, terisi dari data di aplikasi.
- **Notifikasi:** pemberitahuan di dalam aplikasi tentang laporan, tugas, dan tenggat.
- **Personalisasi:** warna, jenis huruf, logo, dan halaman masuk bisa disesuaikan.
- **Claude dan ChatGPT:** admin bisa mengizinkan keduanya mencari dan membaca isi Pandali, serta memeriksa kondisinya, lewat MCP. Hanya membaca, awalnya mati, dan setiap akses tercatat.
- **Backup ke Google Drive:** database dan semua berkas dibackup otomatis saat data berubah atau sesuai jadwal, dan bisa dipulihkan kapan saja. Saat pindah hosting, Pandali yang baru dipasang bisa langsung mengambil semuanya dari sana.

## Peran pengguna

| Peran | Yang bisa dilakukan |
| --- | --- |
| Administrator | Semua hal, termasuk pengguna, pengaturan, dan pembaruan |
| Pengelola | Semua dokumen dan kegiatan, serta menyetujui laporan |
| Dosen | Dokumen dan kegiatan sendiri |
| Pembaca | Hanya membaca dan mengunduh |

## Kebutuhan server

- PHP 8.1 atau lebih baru dengan ekstensi `pdo_sqlite` dan `mbstring`.
- Ekstensi `zlib` jika ingin memperbarui langsung dari dalam aplikasi.
- Ekstensi `curl` jika ingin memakai backup ke Google Drive atau isian artikel otomatis.
- Izin bagi PHP untuk menulis ke folder situs dan folder induknya.

Pandali memakai SQLite, jadi tidak perlu menyiapkan MySQL. Node.js juga tidak diperlukan di server.

## Pemasangan

1. Unduh berkas `pandali-<versi>.zip` dengan versi terbaru dari repositori ini.
2. Ekstrak isinya ke folder situs, misalnya `htdocs/nama-domain-anda`. Berkas `index.php` harus berada langsung di folder itu.
3. Buka situsnya di browser, lalu isi formulir untuk membuat akun admin pertama, atau pilih **Pindahkan dari Google Drive** untuk mengambil data Pandali lama. Lakukan segera setelah mengekstrak.

Panduan yang lebih lengkap ada di `BACA-SAYA.md` di dalam ZIP.

## Pembaruan

Admin membuka **Pengaturan → Versi**, memilih versi, lalu menekan **Pasang**. Pandali mencadangkan database dan pengaturan sebelum memasangnya. Versi yang tidak bisa membaca data yang ada ditandai dan tidak bisa dipasang.

Cara manual: ekstrak ZIP versi baru menimpa versi lama. ZIP tidak berisi data maupun `config.php`, jadi data yang ada tetap tersimpan.

## Data dan keamanan

Dokumen dan database disimpan di server Anda sendiri, di folder `pandali-data-...` yang terpisah dari folder situs. Repositori ini hanya berisi aplikasi.

Jangan mengunggah folder `pandali-data-...` atau `config.php` ke repositori. Cadangkan keduanya secara berkala, misalnya lewat backup ke Google Drive di **Pengaturan → Restore dan backup**.

## Teknologi

TanStack Router, React, dan TypeScript untuk tampilan, dengan komponen affectUI. PHP dan SQLite untuk server. Dokumen PDF, Word, dan Excel dibuat di browser.
