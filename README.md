# Pandali
Pandali adalah aplikasi web manajemen dokumen untuk program studi. Pandali membantu dosen dan pengelola mencatat kegiatan tridharma dan penunjang, dari perencanaan sampai laporan akhir, lalu menyimpan semua berkasnya di satu tempat yang mudah dicari.

# Memasang Pandali di CloudPanel (htdocs)

Yang dibutuhkan: PHP 8.1 atau lebih baru dengan ekstensi `pdo_sqlite` dan `mbstring`. Tidak perlu Node.js, tidak perlu membuat database, dan tidak perlu mengubah pengaturan NGINX.

## Pemasangan

1. Di CloudPanel, buka **Sites**. Jika domain Anda belum ada, klik **Add Site**, pilih **Create a PHP Site**, pilih aplikasi **Generic** dan PHP 8.1 ke atas, lalu buat.
2. Buka situs itu, pilih **File Manager**, lalu masuk ke folder `htdocs/nama-domain-anda`.
3. Unggah `pandali-1.0.zip` (atau versi yang lebih baru) ke folder itu, lalu ekstrak di sana. Berkas `index.php` harus berada langsung di dalam folder `htdocs/nama-domain-anda`. Jika diminta, setujui menimpa `index.php` bawaan.
4. Di tab **SSL/TLS**, pasang sertifikat Let's Encrypt jika belum ada.
5. Buka domain Anda **segera** dan buat akun administrator, karena orang pertama yang membuka halaman itu menjadi administrator.
6. Isi identitas program studi, kota, nama dan NIP pimpinan, dan logo laporan di menu **Settings**, tab **Program identity**. Data ini dipakai di surat dan laporan. Tambahkan dosen dan staf di menu **Users**.

Menu **Research** dan **Community service** punya submenu sendiri. Tiap submenu punya form sendiri. Menu **Supporting activities** mencatat kegiatan dengan dosen sebagai panitia.

## Menu Tools dan anggaran

Di halaman kegiatan, tombol titik tiga berisi **Tools** untuk membuat file Word: usulan SK, daftar hadir, berita acara, dokumentasi kegiatan, laporan keuangan, dan kwitansi. Laporan keuangan dan kwitansi aktif setelah tab **Budget** diisi. Biaya tiap rincian adalah banyak × frekuensi × harga satuan, dan bukti nota bisa diunggah di tiap rincian.

**Pos belanja** di tiap rincian bersifat opsional dan tidak tampil di laporan. Nama yang pernah dipakai muncul sebagai saran. Tabel anggaran bisa disaring menurut pos belanja.

**No.** di tiap rincian juga opsional: ketik 1 dan hasilnya 001. Beberapa rincian boleh memakai nomor yang sama jika masuk satu kwitansi. Nomor ini tidak tampil di laporan keuangan maupun di tabel kwitansi.

**Buat kwitansi** dari menu Tools membuat satu kwitansi untuk tiap No., semuanya dalam satu file Word. Tiap kwitansi mulai di halaman baru. Jika daftar barangnya panjang, daftar itu pindah utuh ke halaman berikutnya, dan kwitansi sesudahnya mulai di halaman baru lagi. Rincian tanpa No. tidak ikut dan disebutkan di jendelanya. Anda juga bisa memilih satu pos belanja, atau mencentang rincian tertentu di tabel. Nomornya berbentuk `007/KWT/BHP/V/2026`: nomor urut, inisial pos belanja (bisa diubah), serta bulan dan tahun dari tanggal kwitansi. Kode dilewati jika pos belanja kosong atau berbeda-beda. Volume di daftar barang adalah banyak × frekuensi. Jabatan pemberi terisi Ketua Peneliti untuk menu Penelitian dan untuk jenis kegiatan "Kegiatan penelitian".

Isian paragraf punya tombol tebal, miring, garis bawah, daftar butir, daftar bernomor, dan subjudul.

Tombol **Arsip** di jendela Tools menyimpan dokumen yang sama sebagai PDF di berkas kegiatan, kecuali untuk usulan SK. Berkas wajib yang sesuai langsung terpenuhi. Jika berkas itu sudah diisi dengan unggahan Anda, unggahan itu tidak diganti dan PDF baru masuk ke **Dokumen lain**. Mengarsipkan dokumen yang sama lagi menambah versi baru.

## Tanda tangan pada PDF

Buka dokumen PDF di arsip, lalu tekan **Tanda tangani**. Tulis langsung di halaman dengan stylus, jari, atau mouse, atau tekan **Gambar** untuk memakai tanda tangan tersimpan. Tombol **Buat baru** di menu itu menggambar atau mengunggah tanda tangan dan menyimpannya dengan nama pemiliknya. Latar kertas pada foto dihilangkan otomatis. Tanda tangan di halaman juga bisa disimpan lewat **Simpan yang dipilih**. Daftar ini hanya terlihat oleh akun yang menyimpannya.

Alat di sisi kiri: **Tulis** untuk menulis, **Geser** untuk memindahkan tanda tangan dan halaman, **Warna** dan **Hapus** untuk tanda tangan yang dipilih, **Gambar**, dan **Urungkan**. Bilah di bawah halaman berisi navigasi halaman dan penggeser zoom. Di layar sentuh, dua jari selalu memperbesar dan menggeser halaman. Setelah stylus dipakai, jari dan telapak tangan tidak ikut menulis.

Ukuran tanda tangan diatur dengan menarik titik di sudut kanan bawah bingkainya.

**Simpan PDF** menyimpan semua tanda tangan dalam satu versi baru. Berkas tanpa tanda tangan tetap ada di **Versi**. Ini gambar tanda tangan, bukan tanda tangan elektronik tersertifikasi. PDF yang dilindungi kata sandi tidak bisa ditandatangani.

## Laporan dan album foto

Di sisi kanan tab **Report** ada daftar bagian wajib yang tercentang saat diisi, dan pratinjau cetak yang diperbarui setelah laporan disimpan atau diajukan. Di layar kecil, pratinjau baru dimuat setelah tombol **Show preview** ditekan.

Di bagian **Signatures**, tanda tangan selain ketua bisa ditambah satu per satu: keterangan seperti Mengetahui atau Menyetujui, peran, nama, NIP (opsional), dan barisnya (1 sampai 3). Tiap baris diisi dari kanan ke kiri, dan ketua selalu berada paling kanan di baris 1.

Laporan bisa diajukan setelah latar belakang, bentuk dan metode, hasil, dan penutup terisi serta berkas wajibnya lengkap. Bagian lain tidak wajib, dan bagian yang kosong tidak tampil di laporan. Judul laporan mengikuti jenisnya, misalnya Laporan Penelitian, dan ditandatangani Ketua Peneliti. Ekspor PDF beserta lampiran menggabungkan berkas PDF dan gambar di akhir laporan. Berkas Word, Excel, dan tautan Google Drive tidak ikut digabung.

Kegiatan yang sudah selesai tetap bisa diedit. PDF laporan di arsip baru berubah setelah admin atau pengelola menekan **Update the archived report** di tab Report.

Foto di tab **Photo album** dipakai di laporan dan di dokumentasi kegiatan. Hilangkan centang **Show in report** untuk foto yang tidak perlu tampil di laporan.

Foto bisa dikelompokkan dalam folder. Centang beberapa foto, lalu tarik salah satunya ke folder, atau pakai tombol **Move to**. Foto dari komputer juga bisa langsung ditarik ke folder. Menu titik tiga di folder berisi **Download** (semua foto dalam satu ZIP), **Rename**, dan **Move to trash**. Folder yang dipindahkan ke sampah membawa semua fotonya, dan admin atau pengelola bisa memulihkannya di menu **Trash**. Di arsip, foto tiap kegiatan tampil sebagai satu baris album.

## Profil dan CV

Menu **My account** punya tab **Profile** dan **Change password**. Profil berisi foto, identitas, riwayat pendidikan, akun akademik, dan sertifikat, dan hanya bisa dilihat pemilik akunnya. Sertifikat yang diunggah disimpan di arsip sebagai dokumen rahasia, jadi admin dan pengelola juga bisa membukanya.

Tombol **Print CV** membuat CV satu kolom (ATS friendly) dalam PDF atau Word, berbahasa Indonesia atau Inggris. Data penelitian, pengabdian, artikel, HKI, pembicara, jabatan, dan kegiatan diambil dari Pandali jika nama Anda ada di tim atau panitianya. Gelar tidak berpengaruh. Jika nama Anda juga ditulis dengan cara lain, misalnya "Contoh, B.", isi di **Other spellings of your name**. Data yang dibatalkan atau belum dimulai tidak ikut.

## Pencarian dan notifikasi

Bilah di atas selalu terlihat. Isinya pencarian, bahasa, mode gelap atau terang, notifikasi, dan menu akun.

- **Pencarian:** mencari di arsip, kegiatan, penelitian, pengabdian, dan penunjang sekaligus. Pilih kategorinya untuk mempersempit. **Ctrl+K** membukanya dari halaman mana pun, dan tombol panah atas dan bawah memilih hasilnya.
- **Notifikasi:** laporan yang diajukan (untuk admin dan pengelola), laporan yang disetujui atau dikembalikan (untuk pembuatnya), tugas dan berkas yang ditugaskan kepada Anda, serta tenggat dalam 7 hari ke depan. Notifikasi tidak dikirim lewat email. Hal yang Anda kerjakan sendiri tidak diberitahukan.

## Tampilan dan pengguna

Di menu **Settings**, tab **Personalization** mengatur warna gradient, jenis huruf, logo aplikasi, serta judul, teks, dan latar halaman masuk. Latar bisa memakai gradient atau gambar. Gambar langsung tersimpan saat dipilih, sedangkan warna, huruf, dan teks tersimpan setelah tombol **Save** ditekan. Logo aplikasi terpisah dari logo laporan.

Di menu **Users**, **Delete** menghapus akun, profil, dan fotonya secara permanen. Kegiatan, dokumen, dan laporan yang dibuatnya tetap ada. Isian penanggung jawab serta penugasan yang memakai akun itu dikosongkan. Akun sendiri tidak bisa dihapus. Untuk menutup akses sementara, pakai **Edit** lalu matikan **Can sign in**.

## Memilih beberapa data sekaligus

Centang baris di tabel untuk mengubah atau menghapus beberapa data sekaligus. Jika ada baris yang dicentang, ekspor hanya berisi baris itu. Kegiatan yang laporannya sudah disetujui harus dibuka kembali laporannya sebelum bisa dihapus.

## Impor dan ekspor

Menu Research, Community service, dan Supporting activities punya tombol **Export data** (PDF atau Excel) dan **Import Excel**. Templat dengan petunjuk pengisian bisa diunduh di jendela impor. Baris yang punya ID Pandali memperbarui data yang ada, dan baris tanpa ID ditambahkan. Sebelum disimpan, Pandali menampilkan jumlah baris baru, baris yang berubah, dan baris yang perlu diperbaiki.

## Subfolder

Pandali juga bisa dipasang di subfolder, misalnya `htdocs/nama-domain-anda/pandali`.

## Data dan cadangan

Saat pertama dibuka, Pandali membuat folder `pandali-data-...` di sebelah folder situs, yaitu di dalam `htdocs`. Folder itu berisi database dan semua dokumen, dan tidak bisa dibuka dari internet. Lokasinya tercatat di `config.php`.

Untuk mencadangkan, salin seluruh folder `pandali-data-...` beserta `config.php` pada saat tidak ada yang memakai Pandali.

## Tautan Google Drive

Dokumen bisa diunggah atau dicatat sebagai tautan Google Drive. Pandali hanya menyimpan tautannya, jadi berkas di Google Drive tidak ikut dicadangkan, isinya tidak bisa dicari, dan hak bukanya diatur di Google Drive.

## Memperbarui

**Dari dalam Pandali.** Admin membuka **Settings**, tab **System**. Pandali memeriksa versi yang ada di repositori GitHub, lalu versi mana pun yang cocok bisa dipasang dengan tombol **Install**. Database dan `config.php` dicadangkan dulu, dan data serta berkas Anda tetap ada. Versi lama yang tidak dapat membaca data Anda yang sekarang ditandai dan tidak bisa dipasang.

**Secara manual.** Ekstrak ZIP versi baru ke folder situs dan timpa berkas lama. ZIP tidak berisi `config.php` maupun data. Buat cadangan dulu untuk berjaga-jaga. Cara ini diperlukan satu kali untuk pindah ke versi 1.0 dari versi sebelumnya yang bernomor 1.1 sampai 1.16. Versi 1.0 ini lebih baru daripada semuanya, dan data lama ikut disesuaikan saat situs dibuka.

### Menerbitkan versi di GitHub

1. Repositorinya publik dan bernama `pandali`, di akun yang tertulis di tab **System**. Nama lain bisa ditulis di `config.php`, misalnya `'repository' => 'akun/nama'`.
2. Di halaman repositori, pilih **Add file**, **Upload files**, tarik ZIP versinya, lalu tekan **Commit changes**. Jangan mengubah nama ZIP, dan jangan mengekstraknya.
3. Di Pandali, tekan **Check for updates**. Versi lama boleh tetap di sana supaya bisa dipilih.

ZIP itu hanya berisi aplikasi. Jangan pernah mengunggah folder `pandali-data-...` atau `config.php` ke GitHub.

### Mengembalikan cadangan

Tab **System** menyimpan lima cadangan terbaru di folder `backups` di dalam folder data. Untuk memakainya, salin cadangan itu ke folder data dengan nama `pandali.sqlite`, lalu hapus `pandali.sqlite-wal` dan `pandali.sqlite-shm` jika ada. Data yang dimasukkan setelah cadangan itu dibuat akan hilang. Cadangan ini tidak memuat berkas unggahan, jadi tetap salin seluruh folder data secara berkala.

## Memindahkan ke server lain

Salin folder situs dan folder `pandali-data-...`, lalu ubah lokasi folder data di `config.php`.

## Jika ada masalah

- Muncul tulisan "Server ini masih memerlukan": ganti versi PHP di pengaturan situs, atau aktifkan ekstensi yang disebutkan.
- "Pandali tidak dapat membuat folder data": pastikan berkas diunggah lewat File Manager atau oleh pengguna situs itu, bukan oleh `root`.
- Galat lain: lihat log PHP di menu **Logs** pada situs tersebut.
- Isi dokumen hasil pindai (gambar) tidak bisa dicari. Judul, nomor, dan tag tetap bisa dicari.
