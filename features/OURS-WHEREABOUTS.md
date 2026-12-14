# OURS — Whereabouts

> **Status:** Planned — spesifikasi perilaku awal
> **Platform awal:** Android — Kotlin + Jetpack Compose
> **Backend:** Node.js + Fastify, PostgreSQL, FCM

## 1. Tujuan

Whereabouts memungkinkan Sakha dan Aya memulai sesi pelacakan lokasi perangkat milik role yang dituju secara on-demand. Setelah dimulai secara eksplisit, lokasi diperbarui selama sesi aktif melalui perubahan jarak dan pembaruan berkala setiap 3–5 detik. Fitur tidak boleh berjalan diam-diam atau berlanjut setelah sesi dihentikan.

## 2. Prinsip kepemilikan perangkat

- Setiap perangkat terdaftar memiliki satu `owner_role` tetap: `sakha` atau `aya`.
- Perangkat tetap boleh menggunakan kedua role aplikasi.
- Role yang sedang aktif bukan penentu pemilik perangkat dan bukan penentu target lokasi.
- Target ditentukan dari `owner_role` perangkat.
- Manufacturer dan model HP hanya informasi yang ditampilkan kepada pengguna. `installation_id` adalah identifier instalasi yang digunakan backend.

## 3. Pemilihan target

1. Peminta memilih role yang ingin dilacak.
2. Backend mencari perangkat dengan `owner_role` sesuai role tujuan dan status perangkat masih aktif.
3. Jika hanya ada satu perangkat aktif, perangkat tersebut dipilih otomatis.
4. Jika ada beberapa perangkat aktif, aplikasi menampilkan pemilih perangkat. Informasi tampilan mencakup nama perangkat/model dan pembeda yang cukup, misalnya label perangkat atau waktu registrasi.
5. Permintaan lokasi dibuat untuk satu perangkat terpilih, bukan broadcast ke seluruh perangkat.

Perangkat revoked tidak boleh muncul sebagai target. Revoke harus menonaktifkan kedua sesi role dan membuat request berikutnya ditolak.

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

Masa berlaku 5 menit berlaku untuk permintaan awal yang belum memperoleh respons, bukan batas durasi sesi yang sudah berhasil dimulai. Sesi aktif dapat berjalan selama halaman pelacakan tetap aktif dan perangkat target masih dapat menjalankannya.

Jika perangkat offline, tidak memiliki izin, atau tidak dapat memperoleh lokasi sebelum request awal kedaluwarsa, aplikasi menampilkan status yang sesuai. IP-based location, jika kelak digunakan, harus diberi label perkiraan dengan akurasi rendah dan tidak boleh disamakan dengan GPS.

## 5. Lokasi terbaru dan riwayat tersimpan

### Lokasi terbaru

- Satu record terbaru disimpan per perangkat.
- Setiap pembaruan lokasi selama sesi aktif menggantikan nilai terbaru sebelumnya.
- Pembaruan dikirim berdasarkan perubahan jarak dan interval berkala 3–5 detik selama kondisi perangkat memungkinkan.
- Lokasi terbaru bukan riwayat perjalanan dan tidak otomatis menjadi riwayat permanen.

### Riwayat tersimpan

- Riwayat hanya dibuat ketika role peminta secara eksplisit memilih **Simpan pelacakan**.
- Sakha hanya dapat melihat riwayat yang disimpan oleh Sakha; Aya hanya dapat melihat riwayat yang disimpan oleh Aya.
- Riwayat disimpan di server dalam PostgreSQL, bukan hanya di perangkat lokal.
- Tidak ada retensi otomatis yang ditetapkan.
- Aksi hapus dari aplikasi mengubah status menjadi `hidden` (soft hide), bukan menghapus data fisik.
- Data `hidden` dapat dipulihkan melalui aplikasi/server sesuai otorisasi.
- Backend wajib memeriksa `saved_by_role` pada setiap operasi baca, hide, dan restore.

## 6. Privasi dan keamanan

- Pelacakan hanya berjalan setelah dimulai secara eksplisit oleh pengguna dan berhenti ketika sesi dihentikan.
- Perangkat target dapat berada di background atau layar terkunci selama izin dan batasan Android memungkinkan; perangkat mati, kehabisan baterai, force-stop, pembatasan produsen, atau jaringan terputus dapat menghambat pembaruan.
- Permission lokasi foreground/background dan notifikasi harus diminta secara bertahap, dijelaskan tujuannya, dan dihormati.
- Jika foreground service lokasi digunakan, tampilkan notifikasi sistem yang diwajibkan Android; jangan melakukan pelacakan tersembunyi.
- Tidak mengirim koordinat presisi ke log umum.
- Hasil lokasi hanya dikembalikan kepada peminta yang berhak.
- Perangkat target harus memvalidasi request dari backend.
- Akses ke riwayat tidak boleh ditentukan hanya dari penyembunyian UI; backend menjadi enforcement point.

## 7. Status konseptual

Status request yang dapat digunakan: `pending`, `fulfilled`, `unavailable`, `expired`, `failed`, dan `cancelled`.

Penyebab kegagalan dapat mencakup perangkat offline, permission ditolak, lokasi tidak tersedia, token push tidak valid, request kedaluwarsa, atau perangkat revoked.

## 8. Keputusan dan hal yang masih ditetapkan

Keputusan yang telah disepakati:
- Request lokasi awal kedaluwarsa setelah 5 menit jika belum memperoleh respons.
- Sesi pelacakan berlangsung selama halaman pelacakan pada perangkat peminta tetap aktif dan dihentikan ketika pengguna menghentikannya atau meninggalkan halaman.
- Selama sesi aktif, lokasi diperbarui berdasarkan perubahan jarak dan secara berkala setiap 3–5 detik.
- Lokasi terbaru ditimpa pada `latest_locations`; riwayat permanen hanya dibuat melalui tindakan simpan yang eksplisit dan memerlukan konfirmasi serta nama lokasi.
- Lokasi tersimpan dapat dibuka di Google Maps menggunakan koordinat.

Hal yang masih perlu dirinci sebelum implementasi:
- Ambang perubahan jarak, prioritas antara pembaruan berbasis jarak dan interval berkala, serta penanganan jitter GPS.
- Mekanisme penghentian sesi, heartbeat, dan grace period ketika koneksi peminta terputus atau halaman ditutup mendadak.
- Detail izin Android, deklarasi foreground service, serta kompatibilitas dengan batasan background dari versi Android dan produsen perangkat.
- Detail UI peta, provider peta, dan kebijakan cache tile. MapLibre Native + MapTiler Cloud merupakan kandidat awal yang direkomendasikan, belum keputusan final.
- Prosedur backup, pemulihan, dan penghapusan administratif permanen.
- Validasi lokasi palsu/device attestation tidak menjadi prioritas awal; indikator mock location dapat dipertimbangkan tanpa menjadikannya penghalang utama.
