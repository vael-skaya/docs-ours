# OURS — UI/UX Direction

> **Status:** Draft arah desain
> **Platform awal:** Android — Kotlin + Jetpack Compose
> **Cakupan:** Home, mini player, motion design, dan arah aset Games

## 1. Prinsip pengalaman

Ours menggunakan arah visual **Balanced Playful**: modern minimalism sebagai fondasi, dengan sentuhan playful melalui ilustrasi, bentuk komponen yang rounded, dan detail interaksi yang halus. Aplikasi harus terasa hangat dan menyenangkan tanpa kehilangan kesan profesional.

Prinsip desain:
- Modern, minimal, bersih, dan mudah dipahami.
- Sentuhan cute dan playful digunakan secara terukur, bukan membuat aplikasi terasa kekanak-kanakan.
- Komponen menggunakan bentuk rounded dengan proporsi yang konsisten.
- Menghindari gradient, glow, neon, dan dekorasi visual berlebihan.
- Mengutamakan hierarki informasi, keterbacaan, dan konsistensi antarhalaman.
- Animasi membantu pengguna memahami perubahan state dan kontinuitas navigasi.
- Performa, aksesibilitas, dan kenyamanan penggunaan tetap menjadi prioritas.
- Mendukung Light Mode dan Dark Mode dengan warna latar yang soft, bukan pure white atau pure black.

### 1.1 Design Direction

Arah visual Ours menggunakan:
- **Design direction:** Balanced Playful.
- **Typography:** Plus Jakarta Sans.
- **Component style:** Rounded, modern, dan konsisten.
- **Illustration:** Ilustrasi sederhana dengan karakter playful yang tetap profesional.
- **Iconography:** Ikon visual, bukan emoji sebagai pengganti ikon antarmuka.
- **Motion:** Smooth transition, shared-element, morphing, dan micro-interaction yang memiliki tujuan.

### 1.2 Appearance

Ours menyediakan tiga pilihan Appearance:
- `LIGHT`
- `DARK`
- `SYSTEM`

Appearance mengatur mode tampilan aplikasi secara keseluruhan. Pilihan `SYSTEM` mengikuti pengaturan tema perangkat.

Light Mode dan Dark Mode harus menggunakan palet warna soft yang dirancang khusus. Hindari menjadikan `#FFFFFF` sebagai warna latar utama Light Mode atau `#000000` sebagai warna latar utama Dark Mode.

### 1.3 Color Theme

Ours menyediakan dua pilihan Color Theme:
- **Skaya Blue:** `#6A7BFF`
- **Pink:** `#FE0094`

Keduanya merupakan pilihan tema utama dengan kedudukan yang setara.

Color Theme mengatur sistem warna aksen aplikasi secara menyeluruh melalui semantic color tokens, bukan hanya mengubah warna tombol atau satu komponen tertentu.

Warna yang memiliki makna semantik, seperti error, success, warning, dan information, tetap mempertahankan maknanya dan tidak otomatis mengikuti warna aksen.

### 1.4 Appearance dan Color Theme

Appearance dan Color Theme merupakan dua pengaturan yang terpisah dan dapat dikombinasikan secara independen.

Kedua preferensi disimpan secara terpisah untuk setiap role:
- Sakha memiliki Appearance dan Color Theme sendiri.
- Aya memiliki Appearance dan Color Theme sendiri.

Ketika pengguna berpindah role, aplikasi memuat preferensi milik role yang sedang aktif. Perubahan preferensi pada satu role tidak mengubah preferensi role lainnya.

Preferensi disimpan di perangkat dan backend. Aplikasi menerapkan perubahan secara lokal terlebih dahulu, kemudian menyinkronkannya ke backend. Perubahan yang dibuat saat offline tetap disimpan dan dikirim ketika koneksi tersedia kembali.

## 2. Home dan mini player

### 2.1 Posisi

Mini player menggunakan posisi **fixed** di atas bottom navigation. Mini player tidak menjadi bagian dari konten scroll dan tetap berada pada posisi yang sama ketika pengguna menggulir halaman.

### 2.2 State visual

Mini player memiliki beberapa state konseptual:

1. **Playing:** menampilkan artwork album, judul lagu, artis, Previous, Pause, dan Next.
2. **Paused/idle dengan track tersedia:** artwork mengalami transisi menggulung ke kiri dan mengecil. Visual kaset muncul, kemudian container menyusut dari kanan ke kiri hingga menyisakan kontrol Previous, Play, dan Next.
3. **Tidak ada track atau queue:** jangan menampilkan kontrol Previous dan Next yang tidak memiliki fungsi. Mini player dapat disembunyikan atau menampilkan empty state sesuai rancangan Home final.

Ketika mini player berada dalam kondisi tidak aktif, tampilan collapsed menggunakan visual kaset sebagai elemen utama.

Animasi hanya mengubah representasi visual dan ukuran komponen. Animasi tidak boleh menyebabkan audio berjalan atau mengubah status playback secara tidak sengaja.

### 2.3 Expanded player dan shared element

Ketika mini player ditekan, mini player berkembang menjadi halaman full player dengan shared element transition. Artwork, kontainer, dan informasi lagu mempertahankan kontinuitas posisi/ukuran sejauh memungkinkan.

Teknologi Compose yang dapat dievaluasi:
- `SharedTransitionLayout`, `sharedElement`, dan `sharedBounds` untuk shared transition.
- `AnimatedContent` untuk pergantian state/konten.
- `animateContentSize` untuk perubahan ukuran container.
- `graphicsLayer` untuk transformasi, clipping, scale, dan translation.
- Spring-based animation untuk gerakan natural.

Nama API dan kompatibilitas harus diverifikasi terhadap versi Compose yang dipakai saat implementasi.

### 2.4 Home dan Notification Center

Home menyediakan akses menuju Notification Center melalui ikon bell.

Ketentuan visual:
- Ikon notification menggunakan badge angka dengan bentuk rounded untuk menunjukkan jumlah notifikasi yang belum dibaca.
- Ketika notifikasi baru diterima, ikon bell dapat menjalankan animasi ringing sebagai feedback visual.
- Membuka Notification Center menggunakan shared-element transition dari ikon bell pada Home.
- Perubahan state dan kemunculan notifikasi menggunakan animasi list yang halus dan konsisten.

Notification Center menampilkan notifikasi sebagai riwayat aktivitas. Notifikasi yang sudah dibaca tetap ditampilkan.

Pengguna tidak dapat menghapus notifikasi individual maupun menghapus seluruh notifikasi melalui antarmuka. Notifikasi yang sudah dibaca tidak otomatis dihapus berdasarkan usia.

Notifikasi yang berasal dari Signals tetap menjadi bagian dari riwayat meskipun Signal terkait sudah kedaluwarsa.

## 3. Motion design

Jenis animasi yang dapat digunakan:
- Shared element/shared bounds.
- Morphing bentuk dan ukuran.
- Spring animation.
- Fade dan slide.
- Expand/collapse.
- Gesture-driven animation.

Aturan:
- Animasi tidak boleh memblokir aksi utama.
- Hindari animasi yang berjalan terus tanpa kebutuhan.
- Gunakan durasi dan easing yang konsisten.
- Sediakan perilaku yang layak ketika sistem meminta pengurangan animasi.
- Uji performa pada perangkat target kelas menengah.

### 3.1 Motion dan interaksi antarkomponen

Motion design Ours mengutamakan kontinuitas visual dan feedback yang jelas.

Jenis interaksi yang dapat digunakan:
- Shared-element transition untuk perpindahan antarkomponen atau halaman yang memiliki elemen visual yang sama.
- Morphing untuk perubahan bentuk dan ukuran komponen.
- Micro-interaction untuk memberikan feedback terhadap tindakan pengguna.
- Spring animation untuk gerakan yang terasa natural.
- Expand dan collapse untuk komponen yang berubah ukuran.
- Gesture-driven animation untuk interaksi berbasis sentuhan.

Implementasi harus memastikan:
- Konten tidak berkedip, tertinggal, atau menghilang secara tidak sengaja selama transisi.
- Ikon dan teks tetap terlihat pada state yang semestinya.
- Perubahan ukuran tidak menyebabkan layout mengalami lompatan yang mengganggu.
- Animasi tidak menghambat navigasi atau interaksi utama.
- Perangkat dengan kemampuan terbatas tetap dapat menjalankan antarmuka dengan lancar.

### 3.2 Icon System

Ours menggunakan ikon sebagai representasi visual untuk navigasi, tindakan, status, dan informasi.

Ketentuan:
- Ikon harus konsisten dalam gaya visual, ketebalan garis, proporsi, dan ukuran.
- Jangan menggunakan emoji sebagai pengganti ikon antarmuka.
- Aset ikon harus tersedia secara lokal di dalam aplikasi agar tetap dapat digunakan tanpa koneksi internet.
- Gunakan Android Vector Drawable untuk ikon yang membutuhkan skalabilitas dan pewarnaan dinamis.
- Ikon harus menggunakan semantic color tokens agar dapat menyesuaikan Appearance dan Color Theme.
- Ikon yang memiliki makna status khusus harus tetap mudah dibedakan dan tidak hanya mengandalkan warna.

### 3.3 App Icon dan Identitas Visual

App icon Ours menggunakan konsep **Interlocking Shapes**.

Konsep ini terdiri dari dua bentuk abstrak rounded yang saling terhubung, menggambarkan dua individu yang memiliki identitas masing-masing tetapi tetap terhubung.

Ketentuan:
- Menggunakan bentuk sederhana dan mudah dikenali.
- Tidak menggunakan gradient, glow, atau dekorasi berlebihan.
- Mempertahankan identitas visual yang konsisten pada berbagai ukuran ikon.
- Mendukung Android Adaptive Icon.
- Aset ikon dibuat dan disimpan secara lokal di dalam project Android.
- App icon tidak otomatis berubah mengikuti Color Theme yang dipilih pengguna.

App icon merupakan bagian dari identitas merek Ours, sehingga tampilannya tetap konsisten baik pengguna memilih Skaya Blue maupun Pink.

## 4. Games awal

Daftar game yang direncanakan:
- UNO.
- Ludo.
- Ular Tangga.
- Wordle.
- Susun Kata.

Games belum termasuk ruang lingkup v0.1. Aturan permainan, multiplayer, reconnect, dan model state akan dirancang pada tahap berikutnya.

## 5. Strategi aset Games

Gunakan format berdasarkan jenis aset, bukan memaksakan satu format untuk semua:

| Kebutuhan | Pilihan utama | Catatan |
|---|---|---|
| Kartu, ikon, simbol, pion | SVG sebagai sumber; konversi ke VectorDrawable bila diperlukan | Tajam pada berbagai ukuran dan dapat diberi warna dinamis |
| Papan geometris dan elemen dinamis | Jetpack Compose Canvas | Cocok untuk koordinat, perubahan state, dan animasi |
| Grid, tile huruf, tombol, label | Compose UI | Tidak perlu file gambar terpisah |
| Ilustrasi raster/tekstur | WebP | Gunakan ukuran yang sesuai layar |
| Animasi gameplay | Compose Animation/Canvas | Lebih mudah dikontrol daripada GIF untuk interaksi |

Rekomendasi per game:
- UNO: kartu dan simbol vector; efek kartu dan perpindahan kartu dengan Compose.
- Ludo: papan dapat dibuat dengan Canvas atau vector; pion dan dadu vector/Compose; gerak pion dengan animasi Compose.
- Ular Tangga: grid papan dengan Canvas/vector; ular dan tangga sebagai vector paths; gerak pion dengan Compose.
- Wordle: grid dan huruf menggunakan Compose UI; feedback melalui animasi dan warna.
- Susun Kata: tile huruf menggunakan Compose UI; drag-and-drop dan feedback menggunakan gesture/animation Compose.

Semua aset harus memiliki lisensi yang jelas atau dibuat sendiri. Hindari GIF untuk animasi gameplay yang membutuhkan kontrol state, gesture, atau sinkronisasi multiplayer.

## 6. Batasan dan hal yang belum ditetapkan

Dokumen ini mencatat arah desain dan keputusan UI/UX yang telah disepakati. Namun, beberapa detail implementasi masih membutuhkan desain dan prototipe lebih lanjut.

Hal yang belum ditetapkan secara final:
- Ukuran, spacing, dan dimensi detail setiap komponen.
- Nilai lengkap semantic color tokens untuk Light Mode dan Dark Mode.
- Detail visual setiap halaman selain komponen yang telah dibahas.
- Durasi, easing, dan spesifikasi animasi untuk setiap interaksi.
- Desain final seluruh ilustrasi dan aset produksi.
- Detail tampilan full player dan interaksi playback.
- Detail visual dan interaksi setiap game.

Keputusan yang sudah ditetapkan dalam dokumen ini tidak perlu dianggap sebagai hal yang masih terbuka hanya karena detail implementasinya belum selesai.
