# OURS — Whereabouts

> **Status:** Planned — spesifikasi perilaku awal
> **Platform awal:** Android — Kotlin + Jetpack Compose
> **Backend:** Node.js + Fastify, PostgreSQL, FCM

## 1. Tujuan

**Jejak** merupakan nama tampilan fitur Whereabouts di dalam aplikasi Ours. Identifier internal fitur tetap menggunakan `whereabouts`.

Jejak memungkinkan Sakha dan Aya memulai sesi pelacakan lokasi perangkat pasangan secara **on-demand**. Pelacakan hanya berlangsung setelah dimulai secara eksplisit dan selama sesi masih aktif.

Selama sesi berlangsung, lokasi diperbarui berdasarkan perubahan jarak yang memenuhi ambang tertentu dan secara berkala setiap **3–5 detik**, selama izin, kondisi perangkat, dan jaringan memungkinkan.

Jejak bukan fitur pelacakan tersembunyi. Pengguna harus dapat mengetahui kapan sesi pelacakan dimulai, sedang berlangsung, dan dihentikan.

## 2. Prinsip kepemilikan perangkat

- Setiap perangkat terdaftar memiliki satu `owner_role` tetap: `sakha` atau `aya`.
- Perangkat tetap boleh menggunakan kedua role aplikasi.
- Role yang sedang aktif bukan penentu pemilik perangkat dan bukan penentu target lokasi.
- Target ditentukan dari `owner_role` perangkat.
- Manufacturer dan model HP hanya informasi yang ditampilkan kepada pengguna. `installation_id` adalah identifier instalasi yang digunakan backend.

## 3. Pemilihan target

Pengguna memilih role pasangan yang ingin dilacak. Backend kemudian mencari perangkat terdaftar dengan `owner_role` sesuai role tujuan dan status perangkat masih aktif.

Ketentuan pemilihan:

1. Pengguna memilih role tujuan yang ingin dilacak.
2. Backend mengambil daftar perangkat aktif dengan `owner_role` sesuai role tujuan.
3. Jika hanya terdapat satu perangkat aktif, perangkat tersebut dapat dipilih secara otomatis.
4. Jika terdapat beberapa perangkat aktif, aplikasi menampilkan pemilih perangkat agar pengguna dapat menentukan perangkat target.
5. Informasi perangkat yang ditampilkan dapat mencakup nama perangkat, manufacturer, model, label perangkat, dan informasi pembeda lain yang relevan.
6. Request lokasi hanya ditujukan kepada satu perangkat yang dipilih.

Perangkat dengan status revoked tidak boleh ditampilkan sebagai target.

Pemilihan perangkat Whereabouts tidak menggunakan aturan primary device milik Signals. Pengguna dapat memilih perangkat target secara eksplisit apabila terdapat beberapa perangkat yang tersedia.

Backend tetap menjadi pihak yang memvalidasi kepemilikan perangkat, status registrasi, dan hak akses sebelum request dibuat.

## 4. Alur permintaan

1. Pengguna membuka halaman Whereabouts dan memulai pelacakan untuk satu perangkat target.
2. Backend membuat `location_request` dengan target device yang jelas dan masa berlaku **5 menit** untuk memperoleh respons awal.
3. Backend mengirim pemicu melalui FCM ke perangkat target.
4. Perangkat memeriksa status sesi, status perangkat, izin lokasi Android, dan ketersediaan lokasi.
5. Jika diizinkan dan kondisi Android memungkinkan, perangkat memulai layanan lokasi yang sesuai untuk sesi pelacakan, termasuk foreground service bertipe `location` bila diperlukan. Pengguna harus memperoleh pemberitahuan sistem yang transparan.
6. Perangkat mengambil lokasi menggunakan Fused Location Provider atau mekanisme Android yang sesuai.
7. Selama sesi aktif, perangkat mengirim pembaruan ketika terjadi perubahan jarak yang memenuhi ambang tertentu **dan** secara berkala setiap **3–5 detik**.
8. Backend memperbarui `latest_locations` untuk perangkat tersebut dan meneruskan pembaruan kepada peminta yang berwenang agar marker peta ikut bergerak.
9. Sesi berakhir ketika peminta menghentikan pelacakan atau meninggalkan halaman pelacakan. Penghentian harus diberitahukan kepada perangkat target dan layanan lokasi dihentikan.

Setiap sesi pelacakan harus memiliki identitas sesi yang dapat digunakan untuk menghubungkan request awal, pembaruan lokasi, dan proses penghentian sesi.

Pembaruan lokasi harus dikaitkan dengan sesi yang valid. Backend harus menolak pembaruan yang berasal dari sesi yang telah dihentikan, kedaluwarsa, atau tidak lagi memiliki otorisasi.

Penghentian sesi harus menghentikan pengiriman pembaruan lokasi berikutnya dan memerintahkan perangkat target menghentikan layanan lokasi yang digunakan untuk sesi tersebut.

Masa berlaku 5 menit berlaku untuk permintaan awal yang belum memperoleh respons, bukan batas durasi sesi yang sudah berhasil dimulai. Sesi aktif dapat berjalan selama halaman pelacakan tetap aktif dan perangkat target masih dapat menjalankannya.

Jika perangkat offline, tidak memiliki izin, atau tidak dapat memperoleh lokasi sebelum request awal kedaluwarsa, aplikasi menampilkan status yang sesuai.

IP-based location tidak digunakan sebagai sumber koordinat perangkat maupun fallback lokasi. Jika lokasi perangkat tidak tersedia atau tidak dapat divalidasi, sistem harus menampilkan status lokasi tidak tersedia atau menunggu pembaruan berikutnya.

## 5. Lokasi terbaru dan riwayat tersimpan

### Lokasi terbaru

- Satu record terbaru disimpan per perangkat.
- Setiap pembaruan lokasi selama sesi aktif menggantikan nilai terbaru sebelumnya.
- Pembaruan dikirim berdasarkan perubahan jarak dan interval berkala 3–5 detik selama kondisi perangkat memungkinkan.
- Lokasi terbaru bukan riwayat perjalanan dan tidak otomatis menjadi riwayat permanen.

Lokasi terbaru hanya merepresentasikan posisi terakhir yang berhasil diterima backend selama sesi pelacakan. Data ini dapat diperbarui atau ditimpa oleh pembaruan berikutnya dan tidak otomatis menjadi riwayat permanen.

Ketika sesi berakhir, lokasi terakhir tetap dapat tersedia sebagai informasi lokasi terbaru sesuai kebijakan penyimpanan sistem, tetapi tidak dianggap sebagai riwayat pelacakan yang disimpan secara eksplisit.

### Riwayat tersimpan

Riwayat lokasi hanya dibuat ketika pengguna secara eksplisit memilih tindakan **Simpan lokasi** selama sesi pelacakan masih aktif.

Alur penyimpanan:

1. Peminta menekan tombol **Simpan lokasi** pada halaman Jejak.
2. Aplikasi menampilkan popup untuk memasukkan nama lokasi.
3. Setelah pengguna mengonfirmasi, backend mengambil satu titik lokasi terbaru yang telah diterima dan divalidasi dari sesi pelacakan aktif.
4. Backend menyimpan snapshot lokasi tersebut ke PostgreSQL.
5. Lokasi yang tersimpan dapat dilihat kembali melalui aplikasi oleh role yang melakukan penyimpanan.

Ketentuan:

- Satu tindakan penyimpanan menghasilkan satu snapshot koordinat, yaitu satu pasangan latitude dan longitude.
- Snapshot bukan seluruh rute perjalanan dan bukan kumpulan titik koordinat selama sesi berlangsung.
- Informasi yang disimpan mencakup nama lokasi, latitude, longitude, waktu pengambilan koordinat, akurasi dan sumber lokasi jika tersedia, serta referensi sesi pelacakan.
- Backend menentukan koordinat berdasarkan data lokasi terbaru yang valid dari sesi terkait, bukan mempercayai koordinat sembarang dari client.
- Jika tidak tersedia koordinat terbaru yang memenuhi persyaratan validitas, penyimpanan harus ditolak atau ditunda dan pengguna diberi informasi yang sesuai.
- Riwayat disimpan di server dalam PostgreSQL, bukan hanya pada penyimpanan lokal perangkat.
- Sakha hanya dapat mengakses riwayat yang disimpan oleh Sakha.
- Aya hanya dapat mengakses riwayat yang disimpan oleh Aya.
- Tidak ada retensi otomatis yang ditetapkan.
- Aksi sembunyikan dari aplikasi mengubah status menjadi `hidden` (soft hide), bukan menghapus data fisik.
- Data `hidden` dapat dipulihkan melalui aplikasi/server sesuai otorisasi.
- Backend wajib memeriksa `saved_by_role` pada setiap operasi baca, hide, dan restore.
- Lokasi tersimpan dapat dibuka menggunakan Google Maps berdasarkan koordinat yang tersimpan.

Penyimpanan riwayat tidak boleh terjadi secara otomatis ketika sesi pelacakan selesai.

## 6. Privasi dan keamanan

- Pelacakan hanya berjalan setelah dimulai secara eksplisit oleh pengguna dan berhenti ketika sesi dihentikan.
- Perangkat target dapat berada di background atau layar terkunci selama izin dan batasan Android memungkinkan; perangkat mati, kehabisan baterai, force-stop, pembatasan produsen, atau jaringan terputus dapat menghambat pembaruan.
- Permission lokasi foreground/background dan notifikasi harus diminta secara bertahap, dijelaskan tujuannya, dan dihormati.
- Jika foreground service lokasi digunakan, tampilkan notifikasi sistem yang diwajibkan Android; jangan melakukan pelacakan tersembunyi.
- Tidak mengirim koordinat presisi ke log umum.
- Hasil lokasi hanya dikembalikan kepada peminta yang berhak.
- Perangkat target harus memvalidasi request dari backend.
- Akses ke riwayat tidak boleh ditentukan hanya dari penyembunyian UI; backend menjadi enforcement point.

### 6.1 Transparansi status pelacakan

Antarmuka Jejak harus memberikan informasi yang jelas mengenai status aktivitas lokasi.

Pengguna perlu dapat membedakan:

- Request lokasi sedang dikirim.
- Perangkat target sedang memproses request.
- Sesi pelacakan sedang aktif.
- Lokasi sedang diperbarui.
- Pembaruan lokasi terhenti atau perangkat tidak tersedia.
- Sesi pelacakan telah dihentikan.

Informasi status harus mencerminkan kondisi yang diketahui sistem dan tidak boleh menampilkan perangkat seolah-olah sedang mengirim lokasi ketika pembaruan sudah terhenti.

Ketika sesi dihentikan, aplikasi harus memberikan feedback bahwa pelacakan telah berakhir.

Notifikasi foreground service pada perangkat target harus menjelaskan aktivitas lokasi yang sedang berlangsung sesuai ketentuan Android.

### 6.2 Kondisi Offline dan Lokasi Stale

Ketentuan:

- Aplikasi tidak boleh menampilkan koordinat lama sebagai lokasi terkini yang sedang diperbarui.
- Jika perangkat target tidak dapat mengirim update lokasi karena jaringan terputus, status lokasi harus dapat dibedakan dari kondisi tracking aktif dengan update normal.
- Timestamp pengambilan dan penerimaan lokasi harus digunakan untuk membantu menentukan kesegaran data.
- Data lokasi lama yang belum berhasil dikirim tidak boleh diperlakukan sebagai update lokasi baru hanya karena koneksi kembali tersedia.
- Update yang tertunda harus tetap mengikuti validasi sequence number dan status tracking session di backend.
- Jika sesi tracking sudah tidak valid atau dihentikan, aplikasi tidak boleh melanjutkan pengiriman update lokasi untuk sesi tersebut.
- Aplikasi harus memberikan informasi yang jelas ketika lokasi tidak tersedia atau belum diperbarui.

## 7. Status konseptual

Status request yang dapat digunakan: `pending`, `fulfilled`, `unavailable`, `expired`, `failed`, dan `cancelled`.

Penyebab kegagalan dapat mencakup perangkat offline, permission ditolak, lokasi tidak tersedia, token push tidak valid, request kedaluwarsa, atau perangkat revoked.

## 8. Keputusan dan hal yang masih ditetapkan

Keputusan yang telah disepakati:
- Request lokasi awal kedaluwarsa setelah 5 menit jika belum memperoleh respons.
- Sesi pelacakan berlangsung selama halaman pelacakan pada perangkat peminta tetap aktif dan dihentikan ketika pengguna menghentikannya atau meninggalkan halaman.
- Selama sesi aktif, lokasi diperbarui berdasarkan perubahan jarak dan secara berkala setiap 3–5 detik.
- Lokasi tersimpan dapat dibuka di Google Maps menggunakan koordinat.
- Nama tampilan fitur adalah **Jejak**, sedangkan identifier internal tetap `whereabouts`.
- Pengguna dapat memilih perangkat target ketika role tujuan memiliki lebih dari satu perangkat aktif.
- Pemilihan perangkat target Jejak berbeda dari mekanisme primary device yang digunakan Signals.
- Lokasi terbaru ditimpa pada `latest_locations`; riwayat permanen hanya dibuat melalui tindakan eksplisit "Simpan lokasi" selama sesi aktif, dengan konfirmasi dan nama lokasi. Setiap penyimpanan menghasilkan satu snapshot koordinat terbaru yang telah divalidasi dan disimpan di server.
- Batas maksimal usia koordinat terbaru yang masih dianggap valid untuk tindakan "Simpan lokasi".
- Lokasi tersimpan dapat dibuka melalui Google Maps menggunakan koordinat.
- Setiap sesi pelacakan harus memiliki identitas sesi untuk menghubungkan request, pembaruan lokasi, dan penghentian sesi.

Hal yang masih perlu dirinci sebelum implementasi:
- Ambang perubahan jarak, prioritas antara pembaruan berbasis jarak dan interval berkala, serta penanganan jitter GPS.
- Mekanisme penghentian sesi, heartbeat, dan grace period ketika koneksi peminta terputus atau halaman ditutup mendadak.
- Detail izin Android, deklarasi foreground service, serta kompatibilitas dengan batasan background dari versi Android dan produsen perangkat.
- Detail UI peta, provider peta, dan kebijakan cache tile. MapLibre Native + MapTiler Cloud merupakan kandidat awal yang direkomendasikan, belum keputusan final.
- Prosedur backup, pemulihan, dan penghapusan administratif permanen.
- Validasi lokasi palsu/device attestation tidak menjadi prioritas awal; indikator mock location dapat dipertimbangkan tanpa menjadikannya penghalang utama.
