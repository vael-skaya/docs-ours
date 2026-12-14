# OURS — UI/UX Direction

> **Status:** Draft arah desain
> **Platform awal:** Android — Kotlin + Jetpack Compose
> **Cakupan:** Home, mini player, motion design, dan arah aset Games

## 1. Prinsip pengalaman

Ours diarahkan menjadi aplikasi privat yang ringan, hangat, sederhana, dan terasa responsif. Animasi digunakan untuk menjelaskan perubahan state dan menjaga kontinuitas visual, bukan sebagai dekorasi yang menghambat interaksi.

Prinsip:
- Mobile-first dan adaptif terhadap ukuran layar.
- Transisi halus dan konsisten.
- Menghindari animasi berlebihan atau gerakan yang tidak memiliki tujuan.
- Menghormati pengaturan sistem untuk mengurangi animasi.
- Performa dan aksesibilitas tetap diprioritaskan.

## 2. Home dan mini player

### 2.1 Posisi

Mini player menggunakan posisi **fixed** di atas bottom navigation. Mini player tidak menjadi bagian dari konten scroll dan tetap berada pada posisi yang sama ketika pengguna menggulir halaman.

### 2.2 State visual

Mini player memiliki tiga state konseptual:
1. **Playing:** artwork album, judul, artis, Previous, Pause, dan Next.
2. **Paused/idle dengan track tersedia:** artwork melakukan transisi menggulung ke kiri dan mengecil, visual kaset muncul, lalu container menyusut dari kanan ke kiri hingga menyisakan Previous, Play, dan Next.
3. **Tidak ada track/queue:** jangan tampilkan kontrol Previous/Next yang tidak memiliki fungsi. Tampilkan state kosong atau sembunyikan mini player sesuai rancangan Home final.

State paused/idle tidak berarti audio harus terus berjalan. Animasi hanya mengubah representasi visual dan ukuran kontrol.

### 2.3 Expanded player dan shared element

Ketika mini player ditekan, mini player berkembang menjadi halaman full player dengan shared element transition. Artwork, kontainer, dan informasi lagu mempertahankan kontinuitas posisi/ukuran sejauh memungkinkan.

Teknologi Compose yang dapat dievaluasi:
- `SharedTransitionLayout`, `sharedElement`, dan `sharedBounds` untuk shared transition.
- `AnimatedContent` untuk pergantian state/konten.
- `animateContentSize` untuk perubahan ukuran container.
- `graphicsLayer` untuk transformasi, clipping, scale, dan translation.
- Spring-based animation untuk gerakan natural.

Nama API dan kompatibilitas harus diverifikasi terhadap versi Compose yang dipakai saat implementasi.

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

## 6. Bukan ruang lingkup dokumen ini

Dokumen ini belum menetapkan desain visual final, ukuran komponen, token warna final, spesifikasi animasi per frame, atau aset produksi. Hal tersebut akan ditentukan melalui desain dan prototipe UI.
