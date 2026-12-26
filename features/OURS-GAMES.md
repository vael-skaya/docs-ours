# OURS — Games

> **Status:** Draft spesifikasi fitur  
> **Platform awal:** Android — Kotlin + Jetpack Compose  
> **Cakupan:** Katalog permainan, akses permainan, pengalaman bermain, dan arah pengembangan Games

## 1. Overview

Games merupakan bagian dari Ours yang menyediakan permainan untuk digunakan oleh Sakha dan Aya.

Games dirancang sebagai fitur hiburan di dalam ekosistem Ours. Pengguna dapat melihat permainan yang tersedia melalui Home dan membuka katalog untuk menjelajahi seluruh permainan.

Games belum termasuk ruang lingkup v0.1. Implementasi dan spesifikasi masing-masing permainan akan dikembangkan secara bertahap setelah fitur inti Ours selesai.

## 2. Akses dan Navigasi

### 2.1 Akses dari Home

Games menjadi salah satu bagian dari halaman Home dan tidak memiliki item tersendiri pada bottom navigation.

Ketentuan:

- Home menampilkan bagian Games berisi pilihan permainan yang tersedia.
- Setiap permainan ditampilkan menggunakan kartu atau komponen visual yang sesuai dengan identitas Ours.
- Pengguna dapat membuka permainan langsung melalui kartu permainan.
- Tindakan **Lihat semua** membuka halaman katalog Games.
- Permainan yang belum tersedia tidak boleh ditampilkan sebagai permainan aktif.

### 2.2 Katalog Games

Katalog Games menampilkan daftar permainan yang tersedia untuk dimainkan.

Setiap item permainan setidaknya memiliki identitas visual dan nama permainan agar pengguna dapat mengenalinya sebelum membuka permainan.

Detail struktur katalog, kategori, pengurutan, pencarian, dan informasi tambahan setiap permainan masih TBD.

### 2.3 Halaman Detail Permainan

Halaman detail permainan dapat digunakan untuk menampilkan informasi sebelum pengguna memulai permainan.

Informasi yang dapat dipertimbangkan:

- Nama permainan.
- Ilustrasi atau identitas visual permainan.
- Deskripsi singkat.
- Informasi mode permainan apabila tersedia.
- Tindakan untuk memulai permainan.

Keberadaan halaman detail terpisah untuk setiap permainan belum menjadi keputusan final. Sebagian permainan dapat langsung dibuka dari kartu katalog apabila pengalaman pengguna lebih sesuai.

## 3. Daftar Permainan yang Direncanakan

Daftar awal permainan yang direncanakan:

### 3.1 UNO

Permainan kartu yang menggunakan mekanisme mencocokkan kartu berdasarkan warna atau angka serta kartu aksi sesuai aturan permainan.

Detail implementasi aturan, variasi permainan, jumlah pemain, dan mekanisme multiplayer masih TBD.

### 3.2 Ludo

Permainan papan dengan pion yang bergerak berdasarkan hasil lemparan dadu.

Detail aturan pergerakan, jumlah pemain, kondisi kemenangan, dan mekanisme multiplayer masih TBD.

### 3.3 Ular Tangga

Permainan papan yang menggunakan dadu untuk menggerakkan pion melalui jalur permainan.

Detail aturan, jumlah pemain, variasi papan, dan kondisi kemenangan masih TBD.

### 3.4 Wordle

Permainan tebak kata dengan percobaan terbatas dan feedback berdasarkan kecocokan huruf.

Detail bahasa, kamus kata, jumlah percobaan, frekuensi pergantian kata, dan aturan permainan masih TBD.

### 3.5 Susun Kata

Permainan menyusun huruf menjadi kata berdasarkan mekanisme permainan yang akan ditentukan.

Detail aturan, sumber kata, tingkat kesulitan, dan sistem penilaian masih TBD.

Daftar tersebut merupakan rencana awal dan tidak berarti seluruh permainan harus dirilis secara bersamaan.

## 4. Mode dan Sesi Permainan

Games mendukung permainan melawan komputer dan permainan realtime
bersama pasangan, sesuai karakteristik masing-masing game.

Multiplayer Ours bersifat privat antara role Sakha dan Aya.
Games tidak menyediakan matchmaking publik atau akun pemain
komputer sebagai pengguna Ours.

### 4.1 Pemilihan Lawan

Untuk permainan yang mendukung lawan, pengguna memilih:

- **Komputer:** bermain melawan sistem.
- **Pasangan:** mengirim ajakan kepada role pasangan.

Mode yang tersedia mengikuti aturan setiap permainan. Permainan
yang tidak membutuhkan lawan tidak wajib menampilkan pemilihan ini.

Komputer memiliki tingkat kesulitan:

- **Easy:** strategi sederhana dengan keputusan yang mudah dihadapi.
- **Medium:** strategi lebih baik dengan tingkat tantangan seimbang.
- **Hard:** strategi lebih kuat sesuai aturan permainan.

Implementasi strategi ditentukan per permainan. Komputer tetap
harus mengikuti aturan yang sama dengan pemain.

### 4.2 Ajakan Bermain

1. Pengirim memilih permainan dan mode Pasangan.
2. Sistem membuat ajakan dan mengirim notifikasi kepada role pasangan.
3. Notifikasi menampilkan nama pengirim, misalnya
   "Aya mengajakmu bermain!"
4. Ketika notifikasi dibuka, aplikasi mengarahkan penerima ke Pesan
   dan menampilkan kartu ajakan beserta nama permainan.
5. Penerima dapat menerima atau menolak ajakan.
6. Setelah diterima, sistem menyiapkan sesi permainan bersama.
7. Kedua pemain dapat membuka permainan dan mengakses percakapan
   melalui Pesan selama sesi berlangsung.

Ajakan tidak langsung memulai permainan sebelum diterima.
Pengirim dapat membatalkan ajakan yang masih menunggu.

| Status | Makna |
|---|---|
| `pending` | Menunggu respons penerima |
| `accepted` | Penerima menyetujui ajakan |
| `declined` | Penerima menolak ajakan |
| `expired` | Ajakan melewati batas waktu |
| `cancelled` | Pengirim membatalkan ajakan |

Status ajakan terpisah dari status sesi permainan. Durasi
kedaluwarsa dan penanganan beberapa ajakan bersamaan masih TBD.

### 4.3 Game Session dan Identitas Pemain

Game session mencatat permainan, mode, peserta, state, dan hasil.
Pemain manusia menggunakan role aktif Sakha atau Aya. Komputer
merupakan lawan yang dikelola sistem, bukan role atau akun pengguna.

Untuk permainan bersama, server menjadi otoritas state dan
memvalidasi setiap tindakan sebelum menyebarkannya kepada peserta.
Klien tidak dapat menetapkan hasil, giliran, atau identitas lawan
secara sepihak.

Hasil sesi bersama dipisahkan dari statistik personal masing-masing
role. Aturan statistik dan hasil ditentukan per permainan.

### 4.4 Permainan Realtime

Permainan bersama menggunakan sinkronisasi realtime sesuai aturan
game. Wordle multiplayer menggunakan perlombaan menebak kata secara
realtime, bukan bergantian menggunakan satu perangkat.

Percakapan selama bermain menggunakan modul Pesan. Games tidak
membuat sistem pesan tersendiri.

Aturan reconnect, resume, batas waktu, dan pemain yang meninggalkan
sesi masih TBD dan perlu ditentukan per permainan.

## 5. Gameplay dan Interaksi

Setiap permainan dapat memiliki mekanisme interaksi yang berbeda sesuai karakteristiknya.

Jenis interaksi yang dapat digunakan:

- Tap untuk memilih atau menjalankan tindakan.
- Drag-and-drop untuk memindahkan objek.
- Gesture untuk interaksi tertentu.
- Animasi untuk menunjukkan perpindahan atau perubahan state.
- Feedback visual ketika tindakan diterima atau ditolak.

Interaksi harus dirancang agar mudah dipahami dan tidak menghambat jalannya permainan.

Aturan gameplay tidak boleh hanya diterapkan sebagai perubahan visual pada antarmuka. Sistem harus memastikan setiap tindakan sesuai dengan aturan permainan yang berlaku.

Untuk permainan multiplayer, validasi state dan tindakan harus mempertimbangkan konsistensi antara seluruh pemain.

## 6. Arah Aset dan Rendering

Games menggunakan kombinasi aset vector, Compose UI, Canvas, dan raster sesuai kebutuhan masing-masing permainan.

Strategi aset:

| Kebutuhan | Pilihan utama | Catatan |
|---|---|---|
| Kartu, ikon, simbol, dan pion | SVG sebagai sumber; konversi ke VectorDrawable jika diperlukan | Mendukung tampilan tajam dan pewarnaan dinamis |
| Papan geometris dan elemen dinamis | Jetpack Compose Canvas | Cocok untuk koordinat, perubahan state, dan animasi |
| Grid, tile huruf, tombol, dan label | Compose UI | Tidak memerlukan aset gambar terpisah |
| Ilustrasi raster dan tekstur | WebP | Gunakan ukuran sesuai kebutuhan layar |
| Animasi gameplay | Compose Animation / Canvas | Dapat dikendalikan berdasarkan state dan interaksi |

### 6.1 Arah Aset per Permainan

**UNO**
- Kartu dan simbol menggunakan aset vector.
- Efek perpindahan kartu dan perubahan state menggunakan Compose.
- Animasi kartu harus mengikuti state permainan.

**Ludo**
- Papan menggunakan Canvas atau vector.
- Pion dan dadu menggunakan vector atau Compose.
- Pergerakan pion menggunakan animasi Compose.

**Ular Tangga**
- Grid papan menggunakan Canvas atau vector.
- Ular dan tangga dapat dibuat menggunakan vector paths.
- Pergerakan pion menggunakan animasi Compose.

**Wordle**
- Grid dan huruf menggunakan Compose UI.
- Feedback kecocokan huruf menggunakan perubahan warna dan animasi.

**Susun Kata**
- Tile huruf menggunakan Compose UI.
- Interaksi penyusunan kata menggunakan gesture dan animasi Compose.

### 6.2 Ketentuan Aset

- Aset harus memiliki lisensi yang jelas atau dibuat sendiri.
- Aset harus disimpan dan dikelola secara terstruktur di dalam project Android.
- Ikon dan simbol mengikuti sistem iconography Ours.
- Warna aset harus dapat menyesuaikan Appearance dan Color Theme apabila relevan.
- Hindari GIF untuk animasi gameplay yang membutuhkan kontrol state, gesture, atau sinkronisasi multiplayer.

## 7. Motion Design

Motion design Games digunakan untuk memperjelas perubahan state dan memberikan feedback terhadap tindakan pemain.

Contoh penggunaan:

- Pergerakan kartu.
- Pergerakan pion.
- Perubahan state tile.
- Animasi hasil dadu.
- Feedback tindakan yang valid atau tidak valid.
- Transisi antarhalaman permainan.

Ketentuan:

- Animasi harus mengikuti state permainan.
- Animasi tidak boleh menyebabkan state visual berbeda dari state permainan sebenarnya.
- Animasi tidak boleh menghambat tindakan utama pemain.
- Perangkat dengan kemampuan terbatas tetap harus dapat menjalankan gameplay dengan lancar.
- Perilaku animasi harus mempertimbangkan pengaturan pengurangan animasi pada sistem.

## 8. Backend dan Arsitektur

Kebutuhan backend Games bergantung pada mode permainan yang akan didukung.

Permainan single-player atau local tidak otomatis membutuhkan komunikasi realtime dengan backend.

Permainan multiplayer dapat membutuhkan:

- Pembuatan dan pengelolaan game session.
- Registrasi peserta.
- Validasi tindakan pemain.
- Sinkronisasi state.
- Pengiriman event realtime.
- Penanganan disconnect dan reconnect.
- Penyimpanan hasil permainan apabila diperlukan.

Multiplayer privat menggunakan backend untuk validasi sesi dan sinkronisasi realtime. Ajakan menggunakan Notification Center, sedangkan percakapan menggunakan modul Pesan. Kontrak API dan rancangan data mengikuti dokumentasi teknis terkait.

Detail transport realtime, reconnect, resume, dan batas waktu masih perlu ditetapkan pada tahap implementasi.

## 9. Data Model Konseptual

Data Model Ours telah mencatat beberapa entitas potensial untuk pengembangan Games:

- `game_sessions`
- `game_participants`
- `game_events` atau snapshot `game_state`
- `game_results`

Entitas tersebut masih berupa rancangan konseptual dan belum menjadi skema database final.

Model final bergantung pada:

- Jenis permainan.
- Mode permainan.
- Jumlah pemain.
- Kebutuhan penyimpanan state.
- Kebutuhan riwayat permainan.
- Mekanisme reconnect dan resume.
- Kebutuhan statistik atau hasil permainan.

Tidak semua permainan harus menggunakan seluruh entitas tersebut.

## 10. States dan Error Handling

Games perlu mempertimbangkan beberapa kondisi antarmuka dan sesi.

### 10.1 Katalog

- Loading: katalog sedang dimuat.
- Available: permainan tersedia dan dapat dibuka.
- Empty: belum ada permainan yang tersedia.
- Error: katalog gagal dimuat.

### 10.2 Gameplay

State permainan bergantung pada aturan masing-masing game.

Secara umum, antarmuka dapat mempertimbangkan:

- Initializing.
- Ready.
- In Progress.
- Paused.
- Completed.
- Failed.
- Cancelled.

Daftar tersebut merupakan state konseptual dan bukan kontrak status final untuk seluruh permainan.

### 10.3 Multiplayer

Jika multiplayer diterapkan, sistem perlu menangani:

- Connecting.
- Connected.
- Disconnected.
- Reconnecting.
- Session expired.
- Player unavailable.
- Session ended.

Perilaku ketika koneksi terputus dan batas waktu reconnect masih TBD.

## 11. Security dan Fairness

Games harus memastikan bahwa tindakan pemain tidak dapat mengubah state permainan secara tidak sah.

Untuk permainan yang menggunakan backend:

- Backend memvalidasi tindakan berdasarkan aturan permainan.
- Identitas pemain harus berasal dari session Ours yang telah divalidasi.
- Klien tidak boleh dianggap sebagai sumber kebenaran tunggal untuk state multiplayer.
- Pemain tidak boleh mengubah identitas atau hak akses pemain lain.
- Akses ke sesi permainan harus dibatasi berdasarkan peserta dan kebijakan permainan.
- Event permainan harus divalidasi sebelum diterapkan pada state bersama.

Jika permainan hanya berjalan secara lokal, mekanisme keamanan disesuaikan dengan kebutuhan permainan tersebut.

Detail autentikasi sesi permainan, validasi event, dan kebijakan audit masih TBD.

## 12. Hal yang Belum Ditentukan

Keputusan berikut masih membutuhkan pembahasan dan spesifikasi lebih lanjut:

1. Urutan prioritas implementasi setiap permainan.
2. Daftar permainan yang benar-benar masuk rilis awal Games.
3. Struktur dan desain final katalog.
4. Apakah halaman detail permainan diperlukan.
5. Aturan final UNO, Ludo, Ular Tangga, Wordle, dan Susun Kata.
6. Sistem game session dan lifecycle-nya.
7. Strategi realtime dan sinkronisasi state.
8. Mekanisme reconnect dan resume.
9. Penyimpanan hasil dan riwayat permainan.
10. Sistem skor, statistik, dan progress.
11. Kebijakan penggunaan aset dan sumber konten permainan.
12. Kebutuhan backend dan struktur API.
13. Struktur database final.
14. Kebijakan permainan ketika salah satu pemain meninggalkan sesi.
15. Pengujian gameplay, fairness, dan konsistensi state.

## 13. Related Documentation

- `OURS-UI-UX.md`
- `../OURS-PROJECT-OVERVIEW.md`
- `../technical/OURS-ANDROID.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `../technical/OURS-API.md`
- `../technical/OURS-DATA-MODEL.md`
- `../technical/OURS-SECURITY.md`

Dokumen ini menjelaskan arah dan ruang lingkup fitur Games. Spesifikasi aturan permainan, API, struktur data, dan implementasi Android akan dikembangkan melalui dokumentasi lanjutan ketika Games memasuki tahap pengembangan.
