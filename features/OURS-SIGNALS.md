# OURS — Signals

> **Status:** Planned — spesifikasi perilaku awal  
> **Platform awal:** Android — Kotlin + Jetpack Compose  
> **Backend:** Node.js + Fastify, PostgreSQL, Firebase Cloud Messaging (FCM)

## 1. Tujuan

Signals adalah mekanisme untuk mengirim sinyal sederhana dari satu role ke role lainnya. Signals bukan chat dan tidak menyediakan percakapan dua arah.

Signals memiliki masa aktif selama **24 jam** sejak dibuat. Setelah masa aktif berakhir, status Signals berubah menjadi `expired` dan tidak lagi dianggap sebagai sinyal aktif.

Data Signals tidak dihapus ketika kedaluwarsa. Informasi mengenai Signals tetap dapat diakses melalui riwayat dan Notification Center.

Signals terintegrasi dengan Notification Center sebagai bagian dari sistem notifikasi terpusat Ours.

Teks push notification untuk sinyal baru bersifat netral:

> Ada sinyal baru.

Identitas pengirim dapat dilihat melalui informasi role pada detail Signals atau Notification Center.

## 2. Target Role dan Perangkat

Setiap Signals memiliki:

- `created_by_role`: role pengirim (`sakha` atau `aya`).
- `target_role`: role penerima (`sakha` atau `aya`).
- `created_at`: waktu pembuatan.
- `expires_at`: waktu kedaluwarsa.

Routing Signals menggunakan `owner_role` dan perangkat utama (`is_primary`), bukan role yang sedang aktif pada perangkat.

### 2.1 Perangkat Utama

Setiap role memiliki satu perangkat utama yang ditetapkan melalui pengelolaan perangkat di sisi server.

Ketentuan:

- Maksimal empat perangkat unik aktif secara keseluruhan.
- Maksimal dua perangkat aktif untuk masing-masing `owner_role`.
- Setiap perangkat memiliki satu `owner_role` tetap.
- Setiap role hanya memiliki satu perangkat utama aktif.
- Perangkat tambahan dapat tetap mengakses kedua role, tetapi tidak menjadi target push Signals.
- Penetapan perangkat utama tidak berubah hanya karena pengguna mengganti active role.
- Perangkat revoked tidak dapat menjadi target pengiriman.
- Penetapan atau pergantian perangkat utama dilakukan melalui administrasi server.

Contoh:

| Perangkat | `owner_role` | Status |
|---|---|---|
| HP Aya | `aya` | Primary |
| HP tambahan Aya | `aya` | Secondary |
| HP Saka | `sakha` | Primary |
| HP tambahan Saka | `sakha` | Secondary |

Jika Sakha mengirim Signals kepada Aya, push notification hanya dikirim ke HP Aya yang berstatus primary.

Notification Center tetap dapat diakses dari perangkat lain selama perangkat dan sesi role tersebut masih memiliki otorisasi.

### 2.2 Tidak Ada Perangkat Utama

Jika role tujuan tidak memiliki perangkat utama yang aktif dan terdaftar di server:

- Backend menolak pembuatan Signals.
- Record Signals tidak dibuat.
- Backend mengembalikan pesan yang jelas kepada klien.

Contoh pesan:

> Belum ada perangkat utama yang aktif untuk menerima sinyal.

Status perangkat aktif berarti perangkat masih terdaftar aktif di server. Status tersebut tidak berarti aplikasi sedang foreground atau WebSocket sedang tersambung.

## 3. Alur Pengiriman Signals

1. Pengguna membuat Signals dan menentukan role tujuan.
2. Backend memvalidasi sesi dan otorisasi pembuat.
3. Backend memastikan `target_role` valid dan berbeda dari `created_by_role`.
4. Backend mencari perangkat utama aktif dengan `owner_role` yang sesuai.
5. Jika perangkat utama tidak tersedia, backend menolak pembuatan Signals.
6. Backend membuat record Signals dengan masa aktif 24 jam.
7. Backend membuat satu record delivery untuk perangkat utama tujuan.
8. Backend membuat notifikasi `signal_received` pada Notification Center role penerima.
9. Backend mencoba mengirim push notification melalui FCM.
10. Hasil pengiriman dicatat untuk kebutuhan retry dan observabilitas.

Kegagalan pengiriman FCM tidak boleh menyebabkan record Signals dan notifikasi internal yang sudah berhasil dibuat hilang.

Notification Center menggunakan data server sebagai sumber kebenaran. Push notification hanya berfungsi sebagai pemberitahuan agar pengguna mengetahui adanya aktivitas baru.

## 4. Masa Aktif dan Kedaluwarsa

Setiap Signals memiliki masa aktif tetap selama **24 jam** sejak `created_at`.

`expires_at` dihitung berdasarkan waktu pembuatan:

`expires_at = created_at + 24 hours`

Ketentuan:

- Signals dengan status `active` dapat diterima dan dilihat oleh role tujuan.
- Setelah melewati `expires_at`, status Signals berubah menjadi `expired`.
- Signals berstatus `expired` tidak lagi dianggap aktif.
- Signals yang sudah kedaluwarsa tidak dapat ditandai sebagai sinyal baru atau aktif kembali.
- Record Signals tetap disimpan sebagai riwayat.
- Kedaluwarsa tidak berarti record dihapus dari database.

Backend harus memastikan pemeriksaan expiry tidak hanya bergantung pada proses terjadwal. Setiap operasi yang membaca atau mengubah status Signals harus tetap memeriksa `expires_at`.

### 4.1 Notifikasi Kedaluwarsa

Ketika Signals kedaluwarsa, backend membuat notifikasi `signal_expired` untuk kedua role:

1. Role pengirim (`created_by_role`).
2. Role penerima (`target_role`).

Isi notifikasi menyesuaikan perspektif role penerima.

Contoh jika Sakha mengirim Signals kepada Aya:

**Notification Center Sakha**

- Judul: Sinyal kedaluwarsa.
- Isi: Sinyal yang kamu kirim kepada Aya telah kedaluwarsa.

**Notification Center Aya**

- Judul: Sinyal kedaluwarsa.
- Isi: Sinyal dari Sakha telah kedaluwarsa.

Identitas pengirim dan penerima ditentukan dari data role Signals, bukan dari teks yang dikirim oleh klien.

Notifikasi kedaluwarsa hanya boleh dibuat satu kali untuk masing-masing role. Proses expiry yang dijalankan berulang tidak boleh menghasilkan notifikasi duplikat.

## 5. Status Pengiriman dan Dilihat

Status pengiriman dan status Signals merupakan dua hal yang berbeda.

### 5.1 Status Delivery

Status delivery dicatat pada tingkat pengiriman ke perangkat utama:

| Status | Keterangan |
|---|---|
| `pending` | Delivery dibuat dan belum dicoba dikirim. |
| `accepted` | FCM menerima permintaan pengiriman. |
| `failed` | Pengiriman gagal dan tidak dapat dilanjutkan atau percobaan telah dihentikan. |

FCM accepted bukan bukti bahwa notifikasi benar-benar tampil atau telah dibaca pengguna.

### 5.2 Status Signals

Status Signals:

| Status | Keterangan |
|---|---|
| `active` | Signals masih berada dalam masa aktif 24 jam. |
| `seen` | Role penerima telah melihat Signals. |
| `expired` | Masa aktif Signals telah berakhir. |

Status `seen` merupakan status pada tingkat Signals, bukan status per perangkat.

Signals dapat ditandai telah dilihat melalui sesi role penerima yang valid dari perangkat mana pun yang memiliki akses ke Ours. Push notification tetap hanya diarahkan ke perangkat utama.

Backend harus memastikan bahwa hanya role tujuan yang dapat menandai Signals sebagai `seen`.

Jika Signals sudah kedaluwarsa, operasi penandaan `seen` harus ditolak dan status tetap `expired`.

## 6. Kebijakan Retry FCM

Pengiriman FCM menggunakan retry terbatas untuk menangani kegagalan sementara.

Batas percobaan adalah **maksimal lima percobaan keseluruhan**, termasuk percobaan awal.

Jadwal awal:

| Percobaan | Jadwal |
|---|---|
| 1 | Segera setelah Signals dibuat |
| 2 | 30 detik setelah kegagalan sebelumnya |
| 3 | 2 menit setelah kegagalan sebelumnya |
| 4 | 5 menit setelah kegagalan sebelumnya |
| 5 | 10 menit setelah kegagalan sebelumnya |

Ketentuan:

- Retry hanya dilakukan untuk kegagalan sementara yang berpotensi pulih.
- Error permanen, seperti token FCM tidak valid atau tidak terdaftar, tidak perlu dicoba ulang.
- Token yang dinyatakan tidak valid harus ditandai agar tidak terus digunakan.
- Retry dihentikan setelah Signals kedaluwarsa.
- Retry tidak boleh membuat record delivery baru untuk Signals yang sama.
- Kegagalan pengiriman tidak boleh menghentikan proses bisnis Signals.
- Hasil setiap percobaan harus dapat ditelusuri melalui informasi error dan waktu percobaan.

FCM TTL harus disesuaikan dengan sisa masa aktif Signals. Push yang sudah melewati waktu kedaluwarsa tidak boleh tetap dikirim sebagai sinyal aktif.

## 7. Notification Center

Notification Center merupakan sistem notifikasi terpusat Ours yang berfungsi sebagai tempat menerima, membaca, dan menyimpan riwayat notifikasi.

Notification Center tidak hanya digunakan oleh Signals. Fitur lain dapat menggunakan sistem yang sama ketika membutuhkan pemberitahuan kepada pengguna.

### 7.1 Antarmuka

Halaman Home memiliki ikon notifikasi sebagai akses menuju Notification Center.

Elemen yang direncanakan:

- Ikon notifikasi pada halaman utama.
- Indikator jumlah notifikasi yang belum dibaca.
- Daftar notifikasi terbaru.
- Penanda notifikasi yang belum dibaca.
- Detail notifikasi.
- Navigasi menuju resource atau fitur terkait apabila tersedia.

Notification Center mengikuti role aktif pengguna. Ketika pengguna berpindah role, daftar notifikasi yang ditampilkan juga mengikuti role tersebut.

### 7.2 Cakupan Notifikasi

Notifikasi disimpan berdasarkan role penerima, bukan hanya berdasarkan perangkat.

Artinya:

- Notification Center Sakha menampilkan notifikasi milik role Sakha.
- Notification Center Aya menampilkan notifikasi milik role Aya.
- Notifikasi dapat diakses dari perangkat mana pun yang memiliki sesi role terkait.
- Membaca notifikasi pada satu perangkat akan memperbarui status baca pada perangkat lain.

### 7.3 Jenis Notifikasi Signals

| Jenis | Penerima | Keterangan |
|---|---|---|
| `signal_received` | `target_role` | Memberitahukan bahwa role menerima Signals baru. |
| `signal_expired` | `created_by_role` dan `target_role` | Memberitahukan bahwa Signals telah kedaluwarsa. |

Notifikasi Signals memiliki referensi ke record Signals sehingga pengguna dapat membuka informasi terkait selama resource tersebut masih dapat diakses.

### 7.4 Arsip Notifikasi

Notifikasi yang sudah dibaca tetap disimpan sebagai riwayat.

Ketentuan:

- Membaca notifikasi tidak menghapus record.
- Notifikasi kedaluwarsa tetap tersedia sebagai arsip.
- Notifikasi memiliki status baca yang terpisah dari status resource terkait.
- Menghapus atau mengarsipkan tampilan notifikasi tidak boleh otomatis menghapus record Signals.
- Kebijakan retensi dan penghapusan permanen notifikasi belum ditetapkan.

### 7.5 Model Data Konseptual

Tabel `notifications` digunakan untuk menyimpan notifikasi lintas fitur.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `recipient_role` | Role penerima notifikasi |
| `type` | Jenis notifikasi, misalnya `signal_received` atau `signal_expired` |
| `title` | Judul notifikasi |
| `body` | Isi notifikasi |
| `reference_type` | Jenis resource terkait, misalnya `signal` |
| `reference_id` | ID resource terkait |
| `read_at` | Waktu notifikasi dibaca, nullable |
| `created_at` | Waktu notifikasi dibuat |

Aturan:

- Setiap notifikasi harus memiliki satu `recipient_role`.
- `reference_type` dan `reference_id` digunakan untuk menghubungkan notifikasi dengan resource terkait.
- Notifikasi tidak menjadi pengganti data utama fitur.
- Isi notifikasi harus disusun atau divalidasi oleh backend.
- Pembuatan notifikasi harus idempotent untuk event yang sama.
- Untuk event expiry Signals, kombinasi resource, jenis notifikasi, dan penerima harus mencegah notifikasi duplikat.

Notifikasi tidak harus memiliki satu tabel khusus untuk setiap fitur. Fitur baru dapat menggunakan tabel generik ini dengan jenis notifikasi dan referensi resource yang sesuai.

## 8. Model Data Konseptual Signals

### 8.1 `signals`

Mewakili satu sinyal.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `created_by_role` | Role pengirim |
| `target_role` | Role penerima |
| `type` | Jenis Signals |
| `payload` | Data tambahan dalam JSONB |
| `status` | `active`, `seen`, atau `expired` |
| `created_at` | Waktu dibuat |
| `seen_at` | Waktu dilihat, nullable |
| `expires_at` | Waktu kedaluwarsa |

Aturan:

- Signals ditujukan kepada satu role.
- `created_by_role` dan `target_role` harus berbeda.
- Masa aktif Signals adalah 24 jam.
- Status `seen` hanya dapat ditetapkan oleh role penerima.
- Status `expired` tidak dapat diubah kembali menjadi `active` atau `seen`.
- Record Signals tetap disimpan setelah kedaluwarsa.
- Payload harus divalidasi berdasarkan jenis Signals.
- Struktur payload tidak boleh sepenuhnya dipercayakan kepada klien.

### 8.2 `signal_deliveries`

Mencatat hasil pengiriman Signals ke perangkat utama role tujuan.

Kolom konseptual:

- `id`
- `signal_id`
- `device_id`
- `fcm_token_id` (nullable)
- `delivery_status`
- `attempt_count`
- `attempted_at`
- `accepted_at`
- `last_error_code`
- `created_at`
- `updated_at`

Aturan:

- Satu Signals hanya memiliki satu delivery record untuk perangkat utama yang ditargetkan.
- Satu kombinasi `signal_id + device_id` harus unik.
- Retry memperbarui informasi percobaan pada delivery yang sama.
- Status delivery tidak menggantikan status Signals.
- Perubahan perangkat utama setelah Signals dibuat tidak mengubah target delivery Signals yang sudah ada.
- FCM menerima permintaan pengiriman bukan bukti bahwa pengguna telah melihat Signals.

## 9. Privasi dan Keamanan

- Backend memvalidasi sesi dan otorisasi pembuat Signals.
- Backend menentukan target berdasarkan `target_role` dan perangkat utama yang ditetapkan server.
- Backend tidak mempercayai `owner_role`, status primary, atau active role yang dikirim oleh klien sebagai dasar otorisasi.
- Perangkat revoked tidak boleh menerima delivery baru.
- Payload push harus netral dan tidak mengungkap isi privat.
- Detail Signals diambil melalui API setelah klien melakukan autentikasi dan otorisasi.
- Token FCM tidak boleh dicatat dalam log plaintext.
- Role yang tidak berhak tidak dapat membaca atau menandai Signals sebagai `seen`.
- Notification Center harus memeriksa `recipient_role` pada setiap operasi baca dan perubahan status.
- Referensi notifikasi tidak boleh menjadi jalan pintas untuk melewati otorisasi resource terkait.

## 10. Belum Ditetapkan

Hal-hal berikut masih memerlukan keputusan lebih lanjut:

- Apakah pengguna dapat menghapus notifikasi dari tampilan Notification Center.
- Kebijakan retensi dan penghapusan permanen notifikasi.
- Detail tampilan badge dan pengelompokan notifikasi.
- Apakah notifikasi dari fitur lain memerlukan push notification atau cukup disimpan di Notification Center.
- Detail payload Signals dan variasi jenis sinyal.
- Mekanisme administratif untuk menetapkan atau mengganti perangkat utama.
- Detail implementasi proses expiry, worker, dan penjadwalan retry.

Keputusan yang sudah ditetapkan dalam dokumen ini tidak boleh dianggap belum diputuskan hanya karena detail implementasinya masih perlu disempurnakan.