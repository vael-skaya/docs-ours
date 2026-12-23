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

Model penggunaan Games perlu mendukung kemungkinan beberapa jenis pengalaman bermain.

Mode yang dapat dievaluasi:

- **Single Player:** permainan dimainkan oleh satu pengguna.
- **Local / Shared Device:** beberapa pemain menggunakan perangkat yang sama secara bergantian atau bersama.
- **Multiplayer:** beberapa pemain bermain melalui perangkat masing-masing.

Ketersediaan setiap mode bergantung pada karakteristik dan aturan permainan.

Belum ditetapkan apakah seluruh permainan harus mendukung multiplayer atau apakah setiap permainan dapat memiliki mode yang berbeda.

### 4.1 Game Session

Game session merupakan konteks satu sesi permainan yang sedang berlangsung.

Jika permainan membutuhkan penyimpanan sesi, sistem perlu mempertimbangkan:

- Identitas sesi.
- Permainan yang digunakan.
- Pemain yang terlibat.
- Status sesi.
- State permainan.
- Hasil akhir permainan.

Struktur dan lifecycle game session belum ditetapkan secara final.

### 4.2 Player dan Role

Games harus mempertimbangkan identitas pengguna Ours berdasarkan role Sakha dan Aya.

Namun, belum diputuskan apakah setiap permainan akan menggunakan identitas role secara langsung, nama tampilan khusus, atau sistem identitas pemain tersendiri.

Batas akses dan kepemilikan data permainan juga perlu ditentukan berdasarkan model permainan yang dipilih.

### 4.3 State dan Progress Permainan

Permainan yang memiliki state perlu mempertahankan konsistensi kondisi permainan ketika pengguna melakukan tindakan.

Untuk permainan multiplayer, server perlu menjadi otoritas state atau memvalidasi setiap transisi state.

Detail berikut masih TBD:

- Penyimpanan state permainan.
- Validasi tindakan pemain.
- Urutan event permainan.
- Pemulihan sesi.
- Reconnect.
- Resume setelah aplikasi ditutup.
- Penanganan pemain yang keluar dari sesi.
- Kondisi sesi berakhir atau dibatalkan.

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

Untuk multiplayer, server harus menjadi otoritas state atau memvalidasi setiap transisi state agar pemain tidak dapat mengirim perubahan yang bertentangan dengan aturan permainan.

Detail pemilihan REST API, WebSocket / Socket.IO, background worker, dan strategi sinkronisasi masih TBD.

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
5. Mode permainan yang didukung oleh masing-masing game.
6. Aturan final UNO, Ludo, Ular Tangga, Wordle, dan Susun Kata.
7. Identitas pemain dan penggunaan role Sakha/Aya.
8. Sistem game session dan lifecycle-nya.
9. Mekanisme multiplayer dan matchmaking apabila diperlukan.
10. Strategi realtime dan sinkronisasi state.
11. Mekanisme reconnect dan resume.
12. Penyimpanan hasil dan riwayat permainan.
13. Sistem skor, statistik, dan progress.
14. Kebijakan penggunaan aset dan sumber konten permainan.
15. Kebutuhan backend dan struktur API.
16. Struktur database final.
17. Kebijakan permainan ketika salah satu pemain meninggalkan sesi.
18. Pengujian gameplay, fairness, dan konsistensi state.

## 13. Related Documentation

- `OURS-UI-UX.md`
- `../OURS-PROJECT-OVERVIEW.md`
- `../technical/OURS-ANDROID.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `../technical/OURS-API.md`
- `../technical/OURS-DATA-MODEL.md`
- `../technical/OURS-SECURITY.md`

Dokumen ini menjelaskan arah dan ruang lingkup fitur Games. Spesifikasi aturan permainan, API, struktur data, dan implementasi Android akan dikembangkan melalui dokumentasi lanjutan ketika Games memasuki tahap pengembangan.
