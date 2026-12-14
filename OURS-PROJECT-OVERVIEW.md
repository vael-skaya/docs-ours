# OURS — Project Overview

> Dokumen gambaran umum proyek Ours  
> Status dokumen: Aktif  
> Status proyek: Perencanaan dan pengembangan bertahap  
> Platform utama: Android

---

## 1. Gambaran Umum

Ours merupakan aplikasi Android privat yang dikembangkan untuk digunakan oleh Sakha dan Aya. Aplikasi ini dirancang sebagai ruang digital bersama untuk menyimpan kenangan, mengakses arsip percakapan, mengirim sinyal sederhana, mengetahui status koneksi perangkat, meminta lokasi secara on-demand, serta menikmati berbagai aktivitas bersama.

Ours bukan aplikasi sosial publik maupun produk SaaS. Arah pengembangannya berfokus pada kebutuhan pribadi kedua pengguna dengan pengalaman yang hangat, sederhana, ringan, dan terintegrasi.

Ours dirancang agar dapat terus berkembang. Fitur baru dapat ditambahkan mengikuti kebutuhan dan hasil evaluasi selama pengembangan. Karena itu, daftar fitur dalam dokumen ini tidak dianggap sebagai batas akhir produk.

## 2. Identitas dan Prinsip Produk

### 2.1 Identitas

- Nama aplikasi: Ours
- Pengguna: Sakha dan Aya
- Platform: Android
- Distribusi: APK privat/sideload
- Bahasa dokumentasi: Bahasa Indonesia

### 2.2 Prinsip pengembangan

1. **Private by design** — akses aplikasi dan data dibatasi untuk pengguna serta perangkat yang telah diotorisasi.
2. **Lightweight** — penggunaan CPU, RAM, penyimpanan, jaringan, dan baterai perlu dijaga agar tetap efisien.
3. **Personal** — antarmuka dan pengalaman penggunaan terasa hangat, bukan seperti dashboard administratif.
4. **Modular** — fitur dapat dikembangkan secara bertahap tanpa mengharuskan seluruh fitur dimuat ketika aplikasi dibuka.
5. **Secure** — autentikasi, otorisasi, penyimpanan, dan komunikasi antarkomponen dirancang dengan memperhatikan keamanan.
6. **Expandable** — struktur aplikasi memungkinkan penambahan fitur baru tanpa mengunci arah pengembangan sejak awal.

## 3. Platform dan Teknologi

Teknologi yang direncanakan:

| Bagian | Teknologi |
|---|---|
| Android application | Kotlin |
| UI | Jetpack Compose |
| Backend | Node.js + Fastify |
| Database | PostgreSQL |
| Object/media storage | MinIO |
| Push notification | Firebase Cloud Messaging (FCM) |
| Realtime communication | WebSocket / Socket.IO |
| Transport | HTTPS |

Pemilihan library, versi, dan detail implementasi dapat berubah berdasarkan kebutuhan teknis dan hasil evaluasi.

## 4. Pengguna, Autentikasi, dan Perangkat

### 4.1 Google Sign-In

Sakha dan Aya menggunakan satu Google Account yang sama untuk mengakses Ours. Google Sign-In digunakan sebagai mekanisme autentikasi awal.

Akses tidak diberikan hanya karena proses Google Sign-In berhasil. Backend tetap memverifikasi Google ID token dan memeriksa nilai `sub` (subject ID) terhadap akun yang telah didaftarkan atau diizinkan sebelumnya.

Akun Google yang tidak terdaftar harus ditolak dengan pesan netral:

> Akun Google tidak terdaftar.

### 4.2 Identitas pengguna

Karena kedua pengguna menggunakan Google Account yang sama, identitas Sakha dan Aya dibedakan melalui peran perangkat yang dipilih ketika perangkat pertama kali didaftarkan.

Pilihan peran:
- Sakha
- Aya

### 4.3 Batas perangkat

- Maksimal satu perangkat untuk peran Sakha.
- Maksimal satu perangkat untuk peran Aya.
- Maksimal dua perangkat terdaftar secara keseluruhan.
- Tidak menggunakan pairing code.

Mekanisme penggantian perangkat, pencabutan perangkat lama, dan pemulihan akses ketika perangkat hilang atau diganti masih perlu dirancang.

### 4.4 Alur akses

Secara umum, alur akses direncanakan sebagai berikut:

1. Pengguna melakukan Google Sign-In.
2. Backend memverifikasi Google ID token.
3. Backend memeriksa apakah akun Google termasuk dalam daftar yang diizinkan.
4. Perangkat didaftarkan dan pengguna memilih peran Sakha atau Aya.
5. Backend memvalidasi ketersediaan peran dan batas perangkat.
6. Perangkat memperoleh kredensial autentikasi aplikasi.
7. Pengguna dapat mengakses Ours sesuai peran dan hak aksesnya.

Detail token perangkat dan mekanisme sesi masih perlu ditentukan.

## 5. Home

Home menjadi halaman utama Ours dengan pendekatan visual personal dan hangat.

Elemen yang direncanakan:
- Sapaan atau informasi selamat datang.
- Tanggal mulai hubungan.
- Durasi hubungan yang dihitung secara dinamis.
- Status pasangan.
- Akses ke Whereabouts melalui tindakan “Lacak Aya”.
- Akses ke Our Chats.
- Akses ke Our Memories.
- Akses ke Signals.
- Informasi aktivitas atau fitur lain yang nantinya relevan.

Tanggal mulai hubungan yang digunakan: **15 Agustus 2025**.

Informasi “Terakhir terhubung” merujuk pada koneksi aplikasi ke server, bukan bukti bahwa seseorang sedang memegang atau menggunakan perangkat.

Home tidak menampilkan teks seperti “Lokasi terakhir diperbarui 3 menit lalu”. Jika tidak ada informasi koneksi yang relevan, bagian status dapat disembunyikan atau ditampilkan dalam keadaan kosong.

## 6. Fitur Utama

### 6.1 Our Chats

Our Chats merupakan fitur untuk membaca arsip percakapan yang telah diimpor ke Ours. Fitur ini **bukan sistem chat baru** dan tidak menyediakan percakapan realtime untuk saling mengirim pesan.

Sakha menyiapkan dan mengimpor arsip percakapan. Aya tidak perlu melakukan proses impor. Setelah Aya masuk ke Ours, arsip yang tersedia dapat dibaca sesuai hak akses.

Rencana alur impor:

1. Arsip percakapan disiapkan.
2. Parser membaca isi arsip.
3. Data dinormalisasi ke format internal Ours.
4. Sistem melakukan deduplikasi.
5. Pesan disimpan sebagai record individual di PostgreSQL.
6. Media disimpan di MinIO dan metadata/referensinya dicatat di PostgreSQL.

Setiap pesan disimpan sebagai record tersendiri, bukan satu file JSON besar yang menampung seluruh percakapan.

Contoh atribut pesan (skema final belum ditentukan):

- `id`
- `conversation_id`
- `sender`
- `message_type`
- `content`
- `sent_at`
- `media_id`
- `message_hash`
- `created_at`

Proses impor harus idempotent: mengimpor arsip yang sama kembali tidak boleh menghasilkan duplikasi pesan. Strategi fingerprint/hash masih perlu ditentukan.

### 6.2 Our Memories

Our Memories digunakan untuk menyimpan momen yang dibuat secara manual oleh pengguna.

Informasi yang dapat dimiliki sebuah momen:
- Judul.
- Foto.
- Tanggal.
- Catatan.

Dua pendekatan tampilan yang direncanakan:

**Tampilan timeline/kartu**
- Judul momen dan tanggal ditampilkan pada bagian atas.
- Foto ditampilkan setelahnya.
- Catatan ditampilkan sebagai keterangan.

**Tampilan detail**
- Judul momen.
- Foto.
- Tanggal.
- Catatan.

Metadata momen disimpan di PostgreSQL, sedangkan file media disimpan di MinIO.

### 6.3 Signals

Signals merupakan fitur komunikasi sederhana berbasis sinyal atau notifikasi, bukan sistem chat.

Notifikasi dirancang menggunakan bahasa yang netral dan tidak menyebut identitas pengirim. Teks utama yang dipertimbangkan:

> Ada sinyal baru.

Alternatif:
- Ada notifikasi terbaru.
- Ada pembaruan terbaru.
- Ada aktivitas terbaru.

Ikon informasi dapat digunakan sebagai penanda visual. Bentuk dan perilaku akhir fitur masih dapat disesuaikan.

### 6.4 Whereabouts

Whereabouts memungkinkan pengguna memulai sesi pelacakan lokasi perangkat pasangan secara **on-demand**. Setelah sesi dimulai secara eksplisit, lokasi diperbarui berdasarkan perubahan jarak dan secara berkala setiap **3–5 detik** selama sesi aktif, dengan tetap mengikuti izin serta batasan background Android. Fitur tidak berjalan diam-diam dan berhenti ketika sesi dihentikan atau halaman pelacakan ditinggalkan.

#### Alur permintaan lokasi

1. Sakha memulai sesi pelacakan dan memilih perangkat Aya yang menjadi target.
2. Backend membuat request awal dengan masa berlaku 5 menit dan meneruskannya melalui FCM.
3. Perangkat Aya memvalidasi request serta izin, lalu memulai layanan lokasi yang sesuai jika kondisi Android memungkinkan.
4. Selama sesi aktif, perangkat mengirim pembaruan saat terjadi perubahan jarak dan secara berkala setiap 3–5 detik.
5. Backend memperbarui lokasi terbaru dan meneruskan pembaruan agar peta Sakha ikut diperbarui.
6. Sesi berhenti ketika Sakha menghentikan pelacakan atau meninggalkan halaman pelacakan.

Expiry 5 menit berlaku untuk request awal yang belum mendapat respons, bukan durasi maksimum sesi yang sudah berjalan. Perangkat target dapat berada di background atau layar terkunci jika izin dan aturan Android memungkinkan. Perangkat mati, kehabisan baterai, force-stop, pembatasan produsen, atau jaringan terputus dapat menghentikan atau menunda pembaruan.

#### Sumber lokasi

- **Fused Location Provider/GPS:** sumber utama ketika izin dan layanan lokasi tersedia.
- **IP-based location:** dapat dipertimbangkan sebagai fallback ketika perangkat online tetapi lokasi perangkat tidak tersedia. Hasilnya harus diberi label perkiraan dengan akurasi rendah dan tidak boleh ditampilkan seolah-olah merupakan hasil GPS.

Aplikasi harus mengikuti izin dan kontrol privasi Android. Fitur ini tidak boleh melewati izin sistem atau melakukan pelacakan tersembunyi.

#### Tampilan peta

Hasil pelacakan direncanakan dapat dibuka dalam tampilan peta interaktif. Peta akan memiliki pendekatan visual seperti aplikasi pencarian/peta modern, tetapi dengan desain antarmuka yang dibuat khusus agar sesuai dengan identitas Ours.

Informasi yang dapat ditampilkan:
- Penanda posisi perangkat.
- Nama atau informasi lokasi jika tersedia.
- Koordinat.
- Tingkat akurasi.
- Sumber lokasi.
- Waktu pelacakan.

Kandidat awal yang direkomendasikan adalah MapLibre Native untuk rendering Android dan MapTiler Cloud sebagai penyedia tile/style. Kombinasi ini masih berstatus kandidat dan perlu dikonfirmasi sebelum implementasi, termasuk pemeriksaan ketentuan penggunaan, biaya, serta kebijakan cache.

#### Riwayat lokasi

Data lokasi terbaru dan riwayat yang disimpan memiliki perlakuan berbeda:

- `latest_location`: diperbarui atau ditimpa oleh hasil pelacakan terbaru.
- `saved_location_history`: menyimpan hasil pelacakan yang secara eksplisit dipilih pengguna untuk disimpan.

Hasil pelacakan baru tidak otomatis menjadi riwayat permanen. Hasil tersebut baru masuk ke riwayat tersimpan ketika pengguna menekan tindakan **“Simpan pelacakan”**.

Atribut yang direncanakan meliputi waktu pelacakan, koordinat, informasi lokasi, akurasi, dan sumber lokasi. Skema final belum ditentukan.

### 6.5 Music

Music merupakan rencana pengembangan jangka panjang berupa fitur musik terintegrasi di dalam Ours.

Arah fitur yang ingin dieksplorasi:
- **Music Player:** memutar musik langsung dari aplikasi.
- **Music Search:** mencari musik berdasarkan judul, artis, album, dan informasi terkait.
- **Music Download:** mengunduh musik agar dapat disimpan dan diputar kembali.
- **Music Metadata:** menyimpan atau menampilkan informasi seperti judul, artis, album, artwork, lirik, durasi, dan metadata lain jika tersedia.
- **Playlist:** membuat, melihat, dan mengelola playlist.
- **Shared Music Activity:** Sakha dan Aya dapat mengetahui musik yang sedang diputar satu sama lain.
- **Playlist Visibility:** Sakha dan Aya dapat melihat playlist yang dimiliki satu sama lain.

Sumber katalog musik, mekanisme pencarian, format file, penyimpanan, sinkronisasi aktivitas, dukungan lirik, dan mekanisme download belum ditentukan.

Implementasi harus memperhatikan lisensi dan hak distribusi konten. Kemampuan mengunduh dan menyimpan musik hanya dapat diterapkan pada sumber atau konten yang memang mengizinkannya.

### 6.6 Games

Games merupakan rencana pengembangan jangka panjang berupa kumpulan permainan yang dapat dimainkan Sakha dan Aya di dalam Ours.

Permainan yang ingin dieksplorasi antara lain:
- UNO.
- Ludo.
- Ular Tangga.
- Permainan lain yang dapat ditambahkan seiring perkembangan aplikasi.

#### Prinsip aset dan performa

Fitur Games harus dirancang agar ringan dan tidak membebani perangkat.

Prinsip yang direncanakan:
- Mengutamakan SVG untuk aset vektor seperti ikon, kartu, bidak, dan ilustrasi sederhana.
- Menggunakan WebP atau format raster terkompresi untuk gambar yang membutuhkan detail visual.
- Mempertimbangkan rendering langsung melalui Jetpack Compose Canvas untuk elemen yang dapat digambar secara dinamis.
- Menggunakan sprite sheet hanya ketika sesuai dengan kebutuhan animasi.
- Menghindari aset beresolusi besar yang tidak diperlukan.
- Mengutamakan animasi yang efisien.
- Memperhatikan penggunaan CPU, RAM, baterai, jaringan, dan penyimpanan.

Format aset tidak harus terbatas pada SVG dan WebP. Pemilihan format dilakukan berdasarkan kebutuhan visual, ukuran file, kualitas, dukungan platform, dan biaya rendering.

#### Mekanisme permainan

Aspek yang perlu dirancang:
- Permainan multiplayer antara Sakha dan Aya.
- Sinkronisasi status permainan secara realtime.
- Sistem giliran pemain.
- Penanganan koneksi terputus.
- Pemulihan sesi permainan jika diperlukan.
- Penyimpanan progres atau riwayat permainan jika dibutuhkan.

Teknologi multiplayer, aturan tiap permainan, dan detail implementasi belum ditentukan.

## 7. Status Koneksi dan Realtime

WebSocket atau Socket.IO direncanakan untuk menangani status koneksi aplikasi ke server dan kebutuhan event realtime.

HTTP API tetap digunakan untuk operasi umum, seperti:
- Login dan validasi akses.
- Pengambilan data Home.
- Membaca arsip percakapan.
- Mengelola kenangan.
- Mengirim dan menerima permintaan lokasi.
- Menyimpan hasil pelacakan.
- Pengaturan aplikasi.

Koneksi WebSocket berbeda dari proses pelacakan lokasi. Status koneksi hanya menunjukkan kapan aplikasi terakhir berhasil terhubung ke server, bukan bukti bahwa pengguna sedang aktif memegang perangkat.

Android dapat membatasi aktivitas jaringan di latar belakang. Karena itu, koneksi realtime dapat terputus dan perlu memiliki mekanisme reconnect yang sesuai. Detail event, heartbeat, dan strategi reconnect belum ditentukan.

## 8. Sistem Pembaruan Aplikasi

Ours direncanakan didistribusikan sebagai APK privat dengan mekanisme pemeriksaan pembaruan sendiri.

Gambaran alur:
1. Aplikasi memeriksa informasi versi terbaru ketika dibuka.
2. Jika tersedia versi lebih baru, aplikasi menampilkan informasi pembaruan.
3. Pengguna dapat menekan tombol “Perbarui”.
4. Aplikasi mengunduh APK pembaruan.
5. Aplikasi membuka Android Package Installer.
6. Pengguna mengonfirmasi pemasangan melalui installer Android.

Pembaruan tidak dilakukan secara diam-diam. Proses tetap mengikuti konfirmasi dan pengaturan keamanan Android, termasuk izin instalasi dari sumber terkait jika diperlukan.

Semua versi aplikasi harus menggunakan signing key yang sama agar pembaruan dapat dipasang sebagai update aplikasi yang sama. Signing key perlu disimpan dan dicadangkan dengan aman.

Host pembaruan, format manifest, skema versioning, dan detail implementasi belum ditentukan.

## 9. Personalisasi dan Design Direction

Arah visual Ours adalah hangat, personal, sederhana, dan ringan.

Prinsip visual:
- Warm ivory dan soft cream sebagai dasar warna.
- Teks dengan warna gelap yang nyaman dibaca.
- Permukaan dan sudut komponen yang membulat secara wajar.
- Tipografi yang lembut dan mudah dibaca.
- Animasi halus dan tidak berlebihan.
- Menghindari tampilan dashboard SaaS yang kaku.

Pengguna direncanakan dapat memilih warna aksen masing-masing.

Pilihan preset yang dipertimbangkan:
- Warm Ivory.
- Soft Cream.
- Navy Pastel.
- Navy.
- Pink.
- Pink Pastel.
- Custom.

Pilihan Custom dapat menggunakan HEX atau color picker. Penyimpanan preferensi pada tahap awal direncanakan secara lokal; sinkronisasi preferensi antarpengguna atau perangkat belum ditentukan.

Logo Ours direncanakan tersedia sebagai aset SVG/vector yang dibundel di APK sehingga tetap dapat digunakan secara offline. Sistem ikon dan logo final belum ditentukan.

## 10. Arsitektur Penyimpanan dan Keamanan

### 10.1 Penyimpanan

- PostgreSQL digunakan untuk data terstruktur, metadata, relasi, dan informasi operasional.
- MinIO digunakan untuk penyimpanan objek seperti foto, media percakapan, dan file lain.
- Referensi objek dan metadata media disimpan di PostgreSQL.

### 10.2 Keamanan

Prinsip keamanan yang direncanakan:
- Seluruh komunikasi backend menggunakan HTTPS.
- Backend melakukan autentikasi dan otorisasi pada setiap endpoint sesuai kebutuhan.
- Akses data dibatasi berdasarkan identitas, peran, perangkat, dan kepemilikan resource.
- Token autentikasi perangkat dipisahkan dari identitas Google.
- Media privat tidak dibuka melalui URL publik tanpa kontrol akses.
- Akses media dapat menggunakan mekanisme akses terkontrol atau signed URL yang sesuai.
- Arsip percakapan, foto, dan data lokasi diperlakukan sebagai data privat.
- Akses lokasi mengikuti izin dan kontrol privasi Android.

Detail implementasi token, manajemen sesi, enkripsi data, kebijakan retensi, dan mekanisme akses media masih perlu dirancang lebih lanjut.

## 11. Ruang Lingkup Ours v0.1

Versi awal Ours dibatasi pada fondasi aplikasi dan autentikasi. Fitur lanjutan tidak menjadi persyaratan rilis v0.1.

Ruang lingkup v0.1:

1. Google Login.
2. Validasi Google Account melalui allowlist.
3. Registrasi perangkat.
4. Pemilihan peran Sakha atau Aya.
5. Home dummy dengan sapaan sederhana “Selamat Datang”.
6. Pemeriksaan pembaruan aplikasi.

Fitur Our Chats, Our Memories, Signals, Whereabouts, Music, Games, personalisasi tema, dan status realtime dikembangkan pada tahap berikutnya setelah fondasi aplikasi siap.

## 12. Arah Pengembangan

Ours tidak dibatasi pada fitur yang tercantum dalam ruang lingkup awal. Pengembangan dapat bertambah mengikuti kebutuhan Sakha dan Aya, hasil evaluasi, serta kemungkinan teknis.

Untuk menjaga kejelasan dokumentasi, setiap fitur atau gagasan dapat diberi status:

| Status | Keterangan |
|---|---|
| Proposed | Ide atau usulan yang sedang dipertimbangkan. |
| Exploring | Sedang dieksplorasi dari sisi kebutuhan atau teknis. |
| Planned | Telah direncanakan untuk dikembangkan, tetapi belum dikerjakan. |
| In Development | Sedang diimplementasikan. |
| Implemented | Sudah diimplementasikan. |
| Deferred | Ditunda untuk waktu yang belum ditentukan. |
| Cancelled | Tidak dilanjutkan. |

Status fitur perlu diperbarui seiring perubahan keputusan proyek. Keberadaan fitur dalam dokumen overview tidak otomatis berarti fitur tersebut sudah tersedia atau termasuk dalam versi v0.1.

## 13. Dokumentasi Teknis

Dokumen ini menjadi gambaran umum proyek. Pembahasan teknis yang lebih rinci dapat dipisahkan ke dokumen berikut ketika kebutuhan dan desainnya sudah cukup matang:

- `architecture/OURS-ARCHITECTURE.md` — arsitektur aplikasi dan backend.
- `features/OURS-CHATS.md` — format arsip, parser, normalisasi, dan proses impor.
- `features/OURS-MEMORIES.md` — pengelolaan momen dan media.
- `features/OURS-SIGNALS.md` — mekanisme sinyal dan notifikasi.
- `features/OURS-WHEREABOUTS.md` — permintaan lokasi, peta, dan riwayat.
- `features/OURS-MUSIC.md` — pemutar musik, katalog, metadata, download, dan playlist.
- `features/OURS-GAMES.md` — permainan, aset, rendering, dan multiplayer.
- `technical/OURS-DATA-MODEL.md` — rancangan struktur data.
- `technical/OURS-API.md` — rancangan endpoint API.
- `technical/OURS-SECURITY.md` — autentikasi, otorisasi, sesi, dan perlindungan data.

Dokumen tambahan dibuat ketika diperlukan. Tidak semua dokumen harus tersedia sejak tahap awal.

---

## Catatan Pemeliharaan Dokumen

`OURS-PROJECT-OVERVIEW.md` merupakan dokumen gambaran umum yang dapat diperbarui ketika keputusan produk berubah atau arah pengembangan bertambah.

Perubahan pada dokumen ini sebaiknya mencerminkan keputusan yang benar-benar telah dibahas. Hal yang belum diputuskan tetap ditandai sebagai belum ditentukan dan tidak diasumsikan sebagai keputusan final.
