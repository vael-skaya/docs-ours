# OURS — Music

> **Status:** Active — spesifikasi fitur
> **Platform awal:** Android — Kotlin + Jetpack Compose  
> **Cakupan:** Music Library, For You, Playlists, playback, downloader, dan pengelolaan musik lokal

## 1. Overview

Music merupakan fitur pemutar dan pengelola musik di Ours. Fitur ini memungkinkan pengguna menemukan, mengelola, dan memutar musik yang tersedia pada perangkat, termasuk musik dari folder eksternal yang dipilih pengguna dan musik yang diunduh melalui Downloader.

Music mengutamakan pengalaman pemutaran musik yang terintegrasi dengan antarmuka Ours, termasuk Mini Player pada Home dan Full Player.

Music memiliki tiga bagian utama:

- **Untuk Kamu** (`for_you`)
- **Koleksi** (`library`)
- **Daftar Putar** (`playlists`)

Unduhan menjadi bagian dari Koleksi dan tidak memiliki tab utama tersendiri.

## 2. Struktur dan Navigasi Music

### 2.1 Halaman Musik

Halaman Musik memiliki tiga tab utama:

1. Untuk Kamu.
2. Koleksi.
3. Daftar Putar.

Header halaman menyediakan akses ke:

- Search.
- Downloads.
- Downloader.
- Settings.

Tindakan Downloads membuka bagian unduhan di dalam Koleksi. Downloader digunakan untuk mencari dan mengelola proses pengunduhan musik.

### 2.2 Untuk Kamu

Untuk Kamu merupakan halaman yang menyajikan musik berdasarkan koleksi dan aktivitas pemutaran pengguna.

Section yang direncanakan:

- Terakhir Ditambahkan.
- Baru Diputar.
- Paling Sering Diputar.
- Unggulan.

Section Paling Sering Diputar menampilkan jumlah pemutaran setiap lagu apabila informasi tersebut tersedia.

Section Unggulan dapat menampilkan beberapa lagu yang dipilih oleh sistem berdasarkan aktivitas pemutaran dan kriteria relevan lainnya. Frekuensi pemutaran bukan satu-satunya faktor penentuan.

Tampilan awal Unggulan menampilkan sekitar tiga item dan konten berikutnya dapat dimuat secara bertahap ketika pengguna menggulir.

Detail algoritma pemilihan Unggulan masih TBD.

### 2.3 Koleksi

Koleksi menampilkan musik yang berhasil dideteksi Ours pada perangkat.

Sumber musik mencakup:

- Direktori penyimpanan yang dikelola Ours.
- Folder eksternal yang dipilih pengguna.
- File musik hasil pengunduhan melalui Downloader.

Pengguna dapat memilih beberapa folder sumber musik dalam satu proses. Folder yang tidak memiliki file audio tidak perlu ditampilkan sebagai pilihan sumber.

Musik dari folder eksternal dapat diputar tanpa harus disalin ke penyimpanan Ours.

Pengguna juga dapat melakukan import untuk menyalin musik eksternal ke penyimpanan yang dikelola Ours.

### 2.4 Penyimpanan Musik

Direktori musik yang dikelola Ours menggunakan struktur:

`/Music/Ours/Library/`

File musik hasil unduhan disimpan di dalam direktori tersebut dan menjadi bagian dari Koleksi setelah berhasil diproses.

Ours tidak membuat folder artis secara otomatis di dalam Library. Pengelompokan berdasarkan artis dilakukan melalui metadata dan tampilan aplikasi, bukan struktur folder fisik.

Ketentuan pemindaian, penanganan file duplikat, serta penggantian dan penghapusan file mengikuti keputusan pada bagian 11.2 dan 11.3.

### 2.5 Daftar Putar

Pengguna dapat membuat dan mengelola playlist untuk mengelompokkan lagu sesuai kebutuhan.

Kepemilikan playlist bersifat role-separated:

- Playlist milik Sakha hanya tersedia pada role Sakha.
- Playlist milik Aya hanya tersedia pada role Aya.

Playlist dari satu role tidak otomatis ditampilkan atau disinkronkan sebagai playlist milik role lainnya.

Playlist Favorit tersedia sebagai playlist khusus untuk menyimpan lagu yang ditandai pengguna.

Ketentuan pengelolaan playlist, pemisahan berdasarkan role, pengurutan, dan penghapusan mengikuti keputusan pada bagian 11.3.

## 3. Metadata Musik

Ours membaca metadata dari file musik untuk menampilkan informasi lagu secara konsisten.

### 3.1 Informasi Metadata

Metadata yang diupayakan untuk dideteksi:

- Judul lagu.
- Nama artis.
- Nama album.
- Artwork album.
- Durasi lagu.
- Lirik apabila tersedia pada metadata atau sumber yang dapat digunakan.

Pembacaan metadata menggunakan informasi yang tertanam di dalam file musik, bukan hanya mengandalkan nama file.

Format metadata yang digunakan bergantung pada format file dan dukungan library pembaca metadata yang dipilih saat implementasi.

### 3.2 Metadata Tidak Tersedia

Metadata bukan persyaratan wajib agar file musik dapat ditampilkan dan diputar.

Jika metadata tertentu tidak tersedia atau gagal dibaca, aplikasi tetap harus dapat memproses dan memutar file audio selama formatnya didukung.

Nilai fallback metadata dan ketentuan pemrosesan artwork mengikuti keputusan pada bagian 11.1.

### 3.3 Konsistensi Metadata

Informasi metadata digunakan pada:

- Koleksi.
- Untuk Kamu.
- Daftar Putar.
- Mini Player.
- Full Player.
- Notification atau media session apabila diperlukan oleh integrasi Android.

Perubahan metadata harus tercermin secara konsisten pada tampilan yang menggunakan informasi lagu tersebut.

## 4. Playback

### 4.1 Mini Player

Mini Player berada pada Home dengan posisi fixed di atas bottom navigation.

Mini Player menampilkan informasi dan kontrol playback sesuai state pemutaran.

Ketentuan:

- Ketika musik sedang diputar, Mini Player menampilkan artwork, judul lagu, artis, Previous, Pause, dan Next.
- Ketika playback paused atau idle tetapi masih terdapat track, Mini Player dapat menampilkan visual kaset dengan kontrol Previous, Play, dan Next.
- Ketika tidak terdapat track atau queue, kontrol yang tidak memiliki fungsi tidak boleh ditampilkan.
- Mini Player dapat dikembangkan menjadi Full Player melalui shared-element transition.

Animasi Mini Player hanya mengubah representasi visual dan tidak boleh mengubah status playback secara tidak sengaja.

### 4.2 Full Player

Full Player merupakan tampilan pemutaran musik dengan informasi dan kontrol yang lebih lengkap.

Elemen utama:

- Artwork lagu berukuran awal sekitar 100 × 100 dp dan ditempatkan di tengah.
- Judul lagu.
- Nama artis.
- Nama album apabila tersedia.
- Progress dan durasi pemutaran.
- Previous.
- Play/Pause.
- Next.
- Repeat.
- Bagian lirik apabila tersedia.

Perpindahan dari Mini Player ke Full Player menggunakan shared-element transition agar artwork dan elemen terkait mempertahankan kontinuitas visual.

### 4.3 Playback Control

Kontrol playback yang direncanakan:

- Play.
- Pause.
- Previous.
- Next.
- Repeat.

Ketentuan pengelolaan queue, shuffle, repeat, dan pemulihan posisi playback mengikuti keputusan pada bagian 11.4.

### 4.4 Playback Lifecycle

Playback perlu dirancang agar tidak bergantung pada halaman Musik yang sedang terbuka.

Pengguna harus dapat meninggalkan halaman Musik atau berpindah ke halaman lain tanpa menghentikan playback secara otomatis.

Implementasi perlu mempertimbangkan:

- Android media playback service.
- Media session dan integrasi kontrol sistem.
- Audio focus.
- Interupsi audio.
- Perubahan koneksi perangkat audio.
- Lifecycle aplikasi.
- Pemulihan state playback ketika proses aplikasi dihentikan oleh sistem.

Ketentuan implementasi playback menggunakan Media3/ExoPlayer, MediaSessionService, persistensi state, dan pengelolaan audio focus mengikuti keputusan pada bagian 11.4 dan 11.5.

## 5. Lyrics

Full Player menyediakan bagian untuk menampilkan lirik lagu apabila tersedia.

Sumber lirik yang direncanakan dapat berasal dari metadata file atau sumber lirik yang dapat digunakan oleh aplikasi.

Tidak adanya lirik tidak boleh menghambat proses playback.

Ketentuan sumber lirik, pencarian provider, penerapan hasil pencarian, lirik tersinkronisasi, dan fallback ketika lirik tidak tersedia mengikuti keputusan pada bagian 11.6.

## 6. Downloader

### 6.1 Overview

Downloader digunakan untuk mencari dan mengunduh musik agar dapat disimpan secara lokal pada perangkat.

Hasil unduhan disimpan di:

`/Music/Ours/Library/`

Setelah berhasil diproses, file hasil unduhan menjadi bagian dari Koleksi.

### 6.2 Tampilan Downloader

Downloader menyediakan tampilan pencarian dan hasil yang menampilkan informasi musik seperti:

- Artwork.
- Judul lagu.
- Nama artis.
- Informasi sumber apabila tersedia.

Detail tampilan hasil pencarian dan informasi sumber bergantung pada provider yang digunakan.

### 6.3 Download Process

Proses download harus memberikan feedback yang jelas mengenai status dan progres.

Ketentuan:

- Download dapat tetap berjalan ketika pengguna meninggalkan halaman Downloader.
- Pengguna dapat memantau progres download melalui tampilan Downloader.
- Download yang sedang berjalan dapat dijeda.
- Download yang dijeda dapat dilanjutkan kembali.
- Status download harus tetap konsisten ketika pengguna berpindah halaman atau membuka kembali Downloader.
- File hasil download baru dianggap tersedia di Koleksi setelah berhasil diproses.

Ketentuan retry, pembatalan, penanganan koneksi offline, batas penyimpanan, pemulihan queue, dan konfirmasi pengunduhan ulang mengikuti keputusan pada bagian 11.7.

### 6.4 Provider dan Sumber Download

Provider Downloader, dukungan sumber, mekanisme pencarian, serta batasan penggunaannya belum ditetapkan secara final.

Implementasi harus mempertimbangkan ketentuan layanan dan hak penggunaan konten dari sumber yang digunakan.

## 7. Playlist Ownership dan Role

Data playlist dikelola secara terpisah berdasarkan role.

Role Sakha dan Aya memiliki ruang playlist masing-masing.

Ketentuan:

- Playlist yang dibuat pada role Sakha menjadi milik role Sakha.
- Playlist yang dibuat pada role Aya menjadi milik role Aya.
- Playlist Favorit juga mengikuti pemisahan role.
- Pergantian role tidak boleh menyebabkan playlist dari role sebelumnya tampil sebagai milik role aktif.
- Pengelolaan playlist harus mempertahankan batas kepemilikan berdasarkan role.

Ketentuan penyimpanan lokal, pemisahan kepemilikan berdasarkan role, dan pengelolaan playlist mengikuti keputusan pada bagian 11.3. Playlist tidak disinkronkan ke backend.

## 8. States dan Error Handling

Antarmuka Music perlu menangani kondisi berikut:

### 8.1 Koleksi

- Loading: aplikasi sedang memindai atau memuat koleksi.
- Empty: belum terdapat musik yang terdeteksi.
- Permission denied: akses terhadap sumber musik tidak tersedia.
- Scan error: proses pemindaian gagal.
- Partial result: sebagian sumber musik berhasil diproses, sementara sumber lainnya mengalami kegagalan.

### 8.2 Playback

- Idle: belum terdapat lagu yang diputar.
- Playing: lagu sedang diputar.
- Paused: pemutaran dijeda.
- Buffering atau preparing: audio sedang dipersiapkan apabila diperlukan oleh sumber playback.
- Error: file tidak dapat diputar atau mengalami kegagalan.

### 8.3 Downloader

- Idle.
- Searching.
- Downloading.
- Paused.
- Completed.
- Failed.
- Cancelled.

Daftar status di atas merupakan state konseptual. Model status dan transisi final perlu diselaraskan dengan implementasi Downloader.

## 9. UI/UX dan Motion

Music mengikuti prinsip desain Ours dengan arah Balanced Playful.

Ketentuan visual:

- Menggunakan Plus Jakarta Sans.
- Menggunakan komponen rounded dengan proporsi konsisten.
- Menggunakan semantic color tokens.
- Mendukung Light Mode dan Dark Mode.
- Mendukung Skaya Blue dan Pink.
- Menghindari gradient, glow, neon, dan emoji sebagai ikon antarmuka.

Motion design digunakan untuk memberikan feedback dan kontinuitas visual.

Interaksi utama yang menggunakan motion:

- Mini Player menjadi Full Player.
- Perubahan state playback.
- Pergantian lagu.
- Expand dan collapse komponen.
- Transisi antarbagian Music.

Animasi tidak boleh menghambat playback atau interaksi utama.

## 10. Security dan Permissions

Music harus menggunakan akses penyimpanan yang sesuai dengan mekanisme permission Android.

Ketentuan:

- Akses terhadap folder eksternal harus berdasarkan izin yang diberikan pengguna.
- Aplikasi tidak boleh mengakses folder eksternal yang tidak dipilih atau tidak diizinkan.
- File musik lokal tidak otomatis diunggah ke backend.
- Import harus dilakukan melalui tindakan pengguna.
- Akses terhadap file hasil download mengikuti kepemilikan dan lokasi penyimpanan yang dikelola aplikasi.
- Data playlist harus mengikuti batas role masing-masing.
- Informasi sensitif dari sumber musik tidak boleh dikirim ke backend tanpa kebutuhan yang jelas.

Detail permission, penggunaan Android Storage Access Framework, serta kebijakan penyimpanan file masih perlu diselaraskan dengan dokumentasi Android dan Security.

## 11. Keputusan Music dan Detail Implementasi

### 11.1 Format dan Metadata

Format yang ditargetkan: MP3, FLAC, M4A/AAC, WAV,
OGG, dan Opus. Dukungan aktual mengikuti codec dan
container yang tersedia pada perangkat serta player.

File tanpa ekstensi tidak dimasukkan ke hasil pemindaian.

Jika metadata tidak tersedia:

- Judul: `Ours-Music-[id acak 8 digit]`.
- Artis: `Unknown Artist`.
- Album: `Unknown Album`.
- Artwork: ilustrasi vector bawaan Ours.
- Durasi: `--:--` jika tidak dapat dibaca.

Artwork statis dapat ditampilkan sebagai WebP dan dimuat
secara lazy ketika mendekati area layar. File asli tetap
dipertahankan dan unduhan file asli menggunakan format
aslinya. Artwork animasi atau format lain tidak boleh
diubah secara destruktif.

### 11.2 Pemindaian dan Duplikat

Pemindaian berjalan asinkron saat aplikasi dibuka tanpa
menghalangi tampilan koleksi yang sudah tersimpan di cache.

Ketika duplikat terdeteksi saat import, popup selalu
ditampilkan. Tidak ada pilihan default untuk melewati
duplikat secara otomatis.

Judul popup: "File duplikat ditemukan"

Tampilkan informasi file yang sudah ada dan file baru
agar pengguna dapat membandingkannya.

Pilihan:
- Lewati: tidak mengimpor file baru.
- Simpan salinan: mempertahankan file lama dan menambah salinan.
- Ganti: mengganti file yang dikelola Ours setelah konfirmasi.

File eksternal tidak dihapus atau diganti otomatis.
Jika file lama bukan milik penyimpanan Ours, pilihan
penggantian tidak tersedia.

### 11.3 Playlist

Playlist dan Favorit terpisah berdasarkan role dan disimpan
lokal. Playlist tidak otomatis disinkronkan ke role lain.

Pengguna dapat mengganti nama playlist, memilih cover,
mengatur urutan lagu dengan drag-and-drop, dan mengurutkan
berdasarkan judul, artis, atau tanggal ditambahkan.

Cover default menggunakan artwork lagu terakhir ditambahkan
yang tersedia. Menghapus playlist tidak menghapus file audio.

Penghapusan permanen file audio yang dikelola Ours
memerlukan konfirmasi. File eksternal tidak dihapus
melalui tindakan penghapusan koleksi Ours.

### 11.4 Queue dan Playback

Queue dapat diedit. Play Next menempatkan lagu setelah
lagu aktif; Previous mengikuti riwayat pemutaran.

Shuffle berlaku pada queue, bukan mengubah urutan playlist.
Repeat memiliki pilihan Off, Track, dan Queue.

Queue dan posisi playback disimpan lokal ketika berubah
dan secara berkala selama playback. Setelah aplikasi
dimulai ulang, state dapat dipulihkan tanpa autoplay.

Android menggunakan Media3/ExoPlayer dan
MediaSessionService. Versi library ditentukan saat
implementasi. State lokal disimpan melalui Room.

### 11.5 Audio Focus

Pengaturan menggunakan dialog "Putar musik dengan aplikasi lain".

- Toggle default nonaktif.
- Ketika aktif, tampilkan slider volume internal 10–100%.
- Batal menutup dialog tanpa menyimpan perubahan.
- Terapkan menyimpan pengaturan.
- Panggilan menjeda musik tanpa otomatis melanjutkan.
- Kehilangan audio focus sementara dapat dilanjutkan
  hanya jika sebelumnya sedang diputar dan kondisi mengizinkan.
- Headset terputus menjeda musik secara default;
  perilaku ini dapat diatur pengguna.

Perilaku akhir tetap mengikuti batasan audio focus Android.

### 11.6 Lyrics

Lirik dibaca dari metadata lokal terlebih dahulu. Jika
tidak tersedia, pengguna dapat mencari melalui provider
yang mengizinkan penggunaan lirik oleh Ours.

Hasil pencarian dapat menampilkan beberapa pilihan
berdasarkan judul dan artis. Pengguna memilih hasil
sebelum menerapkannya.

Lirik tersinkronisasi ditampilkan bertahap sesuai
posisi playback. Jika tidak ditemukan, tampilkan
"Liriknya tidak ditemukan nih :(" dengan tindakan
menambah atau mengedit lirik.

Perubahan dapat ditulis ke metadata file yang dikelola
Ours apabila format mendukungnya. Provider dan lisensi
lirik perlu ditetapkan sebelum integrasi.

### 11.7 Downloader

Pencarian metadata dapat menggunakan provider yang
mengizinkannya, termasuk Spotify sesuai ketentuan API.
Akses metadata tidak memberikan izin mengunduh audio.
Sumber audio harus memiliki hak penggunaan yang sesuai.

- Retry otomatis maksimal tiga kali dengan jeda 1–3 detik.
- Pengguna dapat membatalkan unduhan.
- Ketika offline, unduhan dijeda dan dapat dilanjutkan
  setelah koneksi kembali.
- Batas 1 GB digunakan untuk peringatan dan pemblokiran
  unduhan sesuai kebijakan penyimpanan.
- File rusak dibersihkan dan pengguna ditanya sebelum retry.
- Queue unduhan dipulihkan setelah restart; pengguna
  diminta mengonfirmasi retry sebelum melanjutkan.

Detail provider audio dan penerapan batas penyimpanan
ditentukan sebelum implementasi.

### 11.8 Aktivitas dan Untuk Kamu

Aktivitas pemutaran mencatat jumlah pemutaran, waktu
terakhir diputar, dan durasi per role.

Data lokal dapat disinkronkan ke backend untuk statistik
dan rekap tahunan di masa depan. File audio tidak otomatis
diunggah.

Unggulan mempertimbangkan frekuensi, kebaruan, dan
preferensi role. Bobot algoritma ditentukan saat implementasi.

Shared Music Activity merupakan rencana lanjutan,
bukan bagian dari implementasi awal.

Struktur data aktivitas pemutaran dan mekanisme sinkronisasinya mengikuti dokumentasi OURS-DATA-MODEL.md dan OURS-API.md.

## 12. Related Documentation

- `OURS-UI-UX.md`
- `../OURS-PROJECT-OVERVIEW.md`
- `../technical/OURS-ANDROID.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `../technical/OURS-API.md`
- `../technical/OURS-DATA-MODEL.md`
- `../technical/OURS-SECURITY.md`

Dokumen ini menjelaskan ruang lingkup dan perilaku fitur Music. Detail implementasi Android, API, struktur data, dan keamanan mengikuti dokumentasi teknis terkait.
