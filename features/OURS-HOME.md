# OURS — Home

> Dokumentasi teknis fitur Home pada aplikasi Ours.  
> Status dokumen: active  
> Platform: Android — Kotlin + Jetpack Compose  
> Domain: Home

---

## 1. Gambaran Umum

Home merupakan halaman utama Ours sekaligus pusat akses menuju fitur-fitur yang relevan bagi Sakha dan Aya.

Halaman ini dirancang untuk menampilkan informasi penting secara ringkas, menyediakan akses ke fitur utama, serta memberikan gambaran aktivitas yang relevan tanpa terasa seperti dashboard administratif.

Home menggabungkan informasi personal, status koneksi, akses fitur, notifikasi, dan kontrol pemutar musik dalam satu halaman.

Home tidak bertanggung jawab atas aturan bisnis setiap fitur yang ditampilkan. Setiap fitur tetap memiliki domain, pengelolaan data, dan mekanisme operasional masing-masing.

## 2. Tujuan dan Tanggung Jawab

Tanggung jawab utama Home meliputi:

1. Menampilkan sapaan dan informasi personal.
2. Menampilkan tanggal serta durasi hubungan secara dinamis.
3. Menampilkan informasi status koneksi aplikasi.
4. Menyediakan akses menuju fitur utama Ours.
5. Menampilkan bagian Games dan akses menuju katalog permainan.
6. Menampilkan mini player ketika terdapat musik yang relevan untuk dikontrol.
7. Menyediakan akses ke Notification Center.
8. Menyusun informasi secara ringkas dan mudah dipahami.

Home bertindak sebagai penghubung antarmodul. Pengambilan keputusan, penyimpanan data, dan pemrosesan khusus fitur tetap dilakukan oleh modul terkait.

## 3. Struktur Halaman

Home direncanakan memiliki beberapa bagian utama:

- Header dan sapaan.
- Informasi tanggal serta durasi hubungan.
- Status koneksi pasangan.
- Akses menuju fitur Ours.
- Bagian Games.
- Komponen informasi atau aktivitas yang relevan.
- Notification Center melalui ikon notifikasi.
- Mini Player ketika tersedia.

Urutan akhir, ukuran, dan susunan visual setiap bagian mengikuti hasil perancangan UI/UX.

## 4. Informasi Personal

### 4.1 Sapaan

Home menyediakan informasi sapaan atau sambutan ketika pengguna membuka halaman utama.

Konten sapaan dapat menyesuaikan role yang sedang aktif, sehingga konteks penggunaan Sakha dan Aya tetap jelas.

Format kalimat, variasi sapaan, serta aturan personalisasi belum ditentukan.

### 4.2 Tanggal Mulai Hubungan

Home menampilkan tanggal mulai hubungan:

**15 Agustus 2025.**

Tanggal tersebut menjadi nilai acuan untuk perhitungan durasi hubungan.

### 4.3 Durasi Hubungan

Durasi hubungan dihitung secara dinamis berdasarkan tanggal mulai hubungan dan tanggal saat ini.

Perhitungan tidak menggunakan angka durasi statis yang disimpan secara permanen.

Format penyajian, pembaruan nilai, serta penanganan perbedaan zona waktu perlu mengikuti implementasi tanggal dan waktu yang digunakan aplikasi.

## 5. Status Koneksi

Home menyediakan informasi mengenai status koneksi aplikasi pasangan terhadap server Ours.

Informasi ini digunakan untuk memberikan gambaran apakah aplikasi pasangan sedang memiliki koneksi yang terdeteksi oleh sistem.

### 5.1 Makna Status

Status koneksi menunjukkan konektivitas aplikasi terhadap server, bukan bukti bahwa seseorang sedang memegang atau menggunakan perangkat.

Informasi ini tidak boleh disajikan sebagai indikator aktivitas manusia secara langsung.

### 5.2 Informasi Terakhir Terhubung

Home dapat menampilkan informasi terakhir terhubung berdasarkan status koneksi yang diterima sistem.

Jika tidak tersedia informasi koneksi yang relevan, bagian tersebut dapat disembunyikan atau menampilkan keadaan kosong.

Home tidak menampilkan teks seperti "Lokasi terakhir diperbarui 3 menit lalu" sebagai pengganti informasi status koneksi.

### 5.3 Sumber Data

Informasi koneksi berasal dari mekanisme status koneksi aplikasi ke server yang dikelola backend dan kanal realtime.

Detail heartbeat, timeout, dan penentuan status koneksi mengikuti dokumentasi arsitektur serta implementasi teknis terkait.

## 6. Akses Fitur

Home menyediakan akses menuju fitur utama Ours.

### 6.1 Jejak

Jejak merupakan nama tampilan untuk area yang mengintegrasikan Whereabouts dan Signals.

Pengguna dapat membuka area Jejak melalui komponen akses yang tersedia di Home.

Jejak tidak mengambil alih tanggung jawab domain Whereabouts maupun Signals. Kedua fitur tetap memiliki aturan bisnis dan dokumentasi tersendiri.

### 6.2 Our Chats

Home menyediakan akses menuju Our Chats untuk membaca arsip percakapan yang telah diimpor ke Ours.

Our Chats merupakan fitur pembacaan arsip, bukan sistem percakapan realtime.

Pengelolaan arsip, pesan, media, pencarian, serta metadata pesan menjadi tanggung jawab modul Our Chats.

### 6.3 Our Memories

Home menyediakan akses menuju Our Memories untuk melihat dan mengelola momen yang disimpan oleh pengguna.

Our Memories merupakan fitur penyimpanan kenangan yang dibuat secara manual.

Pengelolaan momen dan media menjadi tanggung jawab modul Our Memories.

### 6.4 Pesan

Home menyediakan akses menuju Pesan, yaitu percakapan realtime
antara role Sakha dan Aya.

Pesan berbeda dari Our Chats yang digunakan untuk membaca arsip
percakapan. Home tidak mengelola pengiriman, penyimpanan, atau
sinkronisasi pesan secara mandiri.

Notifikasi ajakan Games dapat membuka Pesan dan menampilkan
kartu ajakan terkait. Penerima dapat menerima atau menolak
ajakan sebelum sesi permainan dimulai.

Akses dan indikator pesan mengikuti role aktif. Pergantian role
tidak boleh menampilkan percakapan milik role sebelumnya.

## 7. Games

Games ditampilkan sebagai bagian khusus pada Home.

### 7.1 Tampilan

Bagian Games menampilkan pilihan permainan yang tersedia melalui kartu atau komponen visual yang sesuai dengan identitas Ours.

Setiap permainan perlu memiliki identitas visual yang cukup jelas agar pengguna dapat mengenalinya sebelum membuka permainan.

### 7.2 Membuka Permainan

Pengguna dapat membuka permainan langsung melalui kartu permainan yang dipilih.

Home hanya bertanggung jawab menyediakan akses menuju permainan. Pengelolaan sesi, state permainan, multiplayer, dan pemulihan koneksi berada di domain Games.

### 7.3 Lihat Semua

Bagian Games menyediakan tindakan **"Lihat semua"** untuk membuka halaman katalog Games di dalam aplikasi.

Katalog hanya menampilkan permainan yang tersedia dan dapat dimainkan.

Permainan yang belum tersedia tidak boleh ditampilkan seolah-olah sudah dapat dimainkan.

### 7.4 Batas Navigasi

Games bukan bagian tersendiri dari bottom navigation.

Akses Games tersedia melalui Home dan halaman katalog Games.

### 7.5 Ajakan Bermain

Home menyediakan akses menuju Games. Ajakan yang diterima
melalui notifikasi membuka Pesan dengan konteks permainan,
bukan langsung memulai sesi.

Pemilihan lawan, status ajakan, dan pengelolaan sesi menjadi
tanggung jawab modul Games.

## 8. Mini Player

Home dapat menampilkan Mini Player ketika terdapat musik yang sedang diputar atau ketika terdapat track yang tersedia untuk dikontrol.

Mini Player merupakan bagian dari integrasi Music dan tidak mengelola pemutaran audio secara mandiri.

### 8.1 Posisi

Mini Player menggunakan posisi fixed di atas bottom navigation.

Komponen tetap berada pada posisi yang sama ketika pengguna menggulir konten Home.

### 8.2 State Visual

Mini Player memiliki beberapa state konseptual:

- **Playing:** menampilkan artwork album, judul lagu, artis, serta kontrol Previous, Pause, dan Next.
- **Paused/idle dengan track tersedia:** menampilkan visual collapsed dengan transisi artwork dan kaset, serta kontrol Previous, Play, dan Next.
- **Tidak ada track atau queue:** komponen dapat disembunyikan atau menampilkan empty state sesuai rancangan final.

Ketika berada dalam kondisi tidak aktif, tampilan collapsed menggunakan visual kaset sebagai elemen utama.

### 8.3 Interaksi

Mini Player menyediakan kontrol pemutaran sesuai state yang sedang aktif.

Ketika Mini Player ditekan, aplikasi membuka halaman Full Player melalui shared-element transition.

Transisi harus mempertahankan kontinuitas visual antara Mini Player dan Full Player sejauh memungkinkan.

### 8.4 Batas Tanggung Jawab

Home hanya bertanggung jawab menampilkan dan meneruskan interaksi kontrol pemutaran.

Pengelolaan playback, queue, metadata lagu, playlist, serta proses download menjadi tanggung jawab modul Music.

## 9. Notification Center

Home menyediakan akses menuju Notification Center melalui ikon bell.

### 9.1 Ikon dan Badge

Ikon notifikasi menampilkan badge angka berbentuk rounded yang menunjukkan jumlah notifikasi belum dibaca.

Jumlah tersebut mengikuti status baca pada role yang sedang aktif.

### 9.2 Animasi

Ketika notifikasi baru diterima, ikon bell dapat menjalankan animasi ringing sebagai feedback visual.

Ketika ikon ditekan, aplikasi membuka Notification Center menggunakan shared-element transition.

### 9.3 Cakupan Role

Data notifikasi dan status pembacaan mengikuti role.

Notifikasi Sakha hanya ditampilkan pada Notification Center Sakha, sedangkan notifikasi Aya hanya ditampilkan pada Notification Center Aya.

Home harus menampilkan jumlah notifikasi berdasarkan konteks role aktif.

### 9.4 Batas Tanggung Jawab

Home tidak mengelola penyimpanan, penghapusan, maupun status notifikasi secara mandiri.

Pengelolaan Notification Center mengikuti dokumentasi fitur dan kontrak API terkait.

## 10. Navigasi Utama

Navigasi utama Ours menggunakan empat menu:

1. Home.
2. Jejak.
3. Musik.
4. Settings.

Games tidak memiliki item tersendiri pada bottom navigation.

Mini Player berada di atas bottom navigation dan tidak menggantikan navigasi utama.

Perpindahan halaman harus mempertahankan konsistensi posisi, ikon, label, dan feedback interaksi.

## 11. State dan Penanganan Kondisi

Home perlu menangani kondisi data dan koneksi yang berbeda.

### 11.1 Loading

Ketika data Home sedang dimuat, aplikasi menampilkan indikator atau placeholder yang sesuai dengan desain UI Ours.

Loading satu bagian tidak harus menghalangi bagian lain yang datanya telah tersedia untuk ditampilkan.

### 11.2 Empty State

Ketika suatu bagian belum memiliki data, aplikasi menampilkan keadaan kosong yang sesuai atau menyembunyikan bagian tersebut jika memang tidak relevan.

Contohnya mencakup:

- Belum terdapat aktivitas yang dapat ditampilkan.
- Belum tersedia permainan.
- Tidak terdapat track atau queue untuk Mini Player.
- Informasi koneksi belum tersedia.

### 11.3 Error State

Ketika pengambilan data gagal, aplikasi tidak boleh menampilkan data seolah-olah berhasil diperbarui.

Error ditangani sesuai konteks masing-masing bagian agar kegagalan satu komponen tidak selalu menghalangi penggunaan seluruh Home.

### 11.4 Offline

Ketika perangkat tidak memiliki koneksi, Home dapat mempertahankan informasi lokal yang masih layak ditampilkan.

Informasi yang tidak dapat diverifikasi tidak boleh ditampilkan sebagai status terkini.

Kebijakan cache, masa berlaku data lokal, dan strategi sinkronisasi perlu ditentukan lebih lanjut.

## 12. Integrasi Backend

Home menggunakan data dari beberapa domain backend.

Sumber data yang relevan meliputi:

- Informasi status koneksi aplikasi.
- Jumlah notifikasi belum dibaca untuk role aktif.
- Status atau informasi playback dari modul Music jika tersedia.
- Daftar permainan yang tersedia dari modul Games jika diperlukan.
- Informasi lain yang ditampilkan pada komponen Home.

Home tidak boleh membuat salinan data permanen hanya untuk menampilkan informasi yang sebenarnya dikelola modul lain.

Endpoint, payload, strategi pengambilan data, dan mekanisme realtime mengikuti dokumentasi API masing-masing domain.

## 13. UI/UX dan Motion

Home mengikuti arah desain Balanced Playful yang telah ditetapkan pada dokumentasi UI/UX.

Prinsip implementasi:

- Modern, minimal, dan hangat.
- Menggunakan Plus Jakarta Sans.
- Komponen rounded dengan proporsi konsisten.
- Tidak menggunakan gradient, glow, neon, maupun dekorasi berlebihan.
- Mengutamakan hierarki informasi dan keterbacaan.
- Mendukung Light Mode dan Dark Mode.
- Mengikuti Color Theme aktif pada role yang sedang digunakan.
- Menggunakan animasi untuk memperjelas perubahan state dan kontinuitas navigasi.
- Memperhatikan performa, aksesibilitas, dan kenyamanan penggunaan.

Detail spacing, ukuran komponen, palet warna, dan motion mengikutOURS-UI-UX.md`.

## 14. Privasi dan Keamanan

Home harus mengikuti konteks role aktif dan otorisasi backend.

Ketentuan:

1. Data yang ditampilkan harus sesuai dengan hak akses role aktif.
2. Pergantian role tidak boleh menyebabkan informasi privat dari role sebelumnya terbawa ke tampilan role tujuan.
3. Status koneksi tidak boleh diklaim sebagai bukti aktivitas fisik pengguna.
4. Home tidak boleh melewati mekanisme otorisasi backend untuk mengambil data.
5. Data lokal yang ditampilkan harus mengikuti kebijakan penyimpanan dan perlindungan data aplikasi.

## 15. Hal yang Belum Ditentukan (TBD)

Hal berikut masih memerlukan pembahasan sebelum implementasi final:

1. Susunan visual final dan urutan setiap section pada Home.
2. Format sapaan dan personalisasi berdasarkan role.
3. Format tampilan durasi hubungan.
4. Detail informasi status koneksi dan interval pembaruannya.
5. Daftar aktivitas lain yang nantinya ditampilkan pada Home.
6. Kebijakan cache dan masa berlaku data Home ketika offline.
7. Strategi agregasi atau pengambilan data dari beberapa domain backend.
8. Perilaku final Mini Player ketika tidak terdapat track atau queue.
9. Detail skeleton, placeholder, dan animasi loading setiap section.
10. Detail respons Home terhadap perubahan role ketika halaman sedang aktif.

## 16. Dokumen Terkait

- `../OURS-PROJECT-OVERVIEW.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-UI-UX.md`
- `OURS-SIGNALS.md`
- `OURS-WHEREABOUTS.md`
- `OURS-CHAT-IMPORT.md`
- `../technical/OURS-API.md`
- `../technical/OURS-DATA-MODEL.md`
- `../technical/OURS-ANDROID.md`
- `../technical/OURS-SECURITY.md`

---

## Catatan Pemeliharaan

Perbarui dokumen ini ketika terdapat perubahan pada tanggung jawab Home, struktur halaman, integrasi antarmodul, atau keputusan UI/UX.

Keputusan yang belum disepakati harus tetap ditandai sebagai TBD dan tidak boleh dianggap sebagai spesifikasi final.
