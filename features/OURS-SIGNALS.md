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

`owner_role` merupakan identitas kepemilikan perangkat yang ditetapkan ketika perangkat didaftarkan dan tidak berubah ketika pengguna berpindah active role.

Setiap perangkat terdaftar dapat menggunakan role Sakha maupun Aya melalui sesi role masing-masing selama perangkat dan sesi tersebut masih memiliki otorisasi.

Penentuan perangkat utama Signals tetap mengikuti `owner_role`, bukan role yang sedang digunakan pada perangkat ketika Signals dibuat atau diterima.

Dengan demikian:
- Perangkat dengan `owner_role = sakha` menjadi kandidat primary device untuk Signals yang ditujukan kepada Sakha.
- Perangkat dengan `owner_role = aya` menjadi kandidat primary device untuk Signals yang ditujukan kepada Aya.
- Pergantian active role tidak mengubah status primary device.
- Sesi role yang digunakan untuk mengakses Signals tetap harus divalidasi oleh backend.

### 2.1 Perangkat Utama

Setiap role memiliki satu perangkat utama yang ditetapkan melalui pengelolaan perangkat di sisi server atau website administratif Ours.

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

Perangkat utama hanya menentukan tujuan pengiriman push notification Signals. Status primary tidak membatasi perangkat lain yang memiliki otorisasi untuk membaca atau berinteraksi dengan Signals.

Contohnya, jika HP Aya merupakan primary device untuk role Aya, sementara HP tambahan Aya juga memiliki sesi role Aya yang valid:
- Push notification Signals hanya diarahkan ke HP Aya.
- Signals tetap dapat dibuka melalui HP tambahan Aya.
- Jika Signals ditandai sebagai `seen` melalui HP tambahan Aya, status tersebut berlaku untuk Signals yang sama dan tersinkronisasi pada perangkat lainnya.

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
9. Backend menjadwalkan pekerjaan pengiriman push notification melalui FCM.
10. Worker memproses pengiriman FCM dan mencatat hasil setiap percobaan.

Pembuatan Signals, delivery record, dan notifikasi internal harus dikelola secara konsisten menggunakan transaksi database atau mekanisme transactional outbox.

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

### 4.2 Mekanisme Expiry Worker

Proses expiry ditangani oleh background worker yang terpisah dari proses HTTP API.

Worker bertanggung jawab untuk:

1. Mencari Signals yang telah melewati `expires_at` tetapi belum berstatus `expired`.
2. Mengunci atau mengklaim pekerjaan agar tidak diproses bersamaan oleh beberapa worker.
3. Memperbarui status Signals menjadi `expired`.
4. Membuat notifikasi `signal_expired` untuk role pengirim dan penerima.
5. Memastikan perubahan status dan pembuatan notifikasi dilakukan secara konsisten.
6. Menyelesaikan pekerjaan setelah seluruh operasi berhasil.

Rekomendasi implementasi:

- Gunakan PostgreSQL sebagai sumber data dan penyimpanan pekerjaan.
- Gunakan kolom `expires_at` sebagai dasar pencarian pekerjaan yang sudah jatuh tempo.
- Gunakan transaksi database dan mekanisme penguncian seperti `FOR UPDATE SKIP LOCKED` untuk mencegah worker memproses pekerjaan yang sama secara bersamaan.
- Gunakan unique constraint atau idempotency key untuk mencegah notifikasi kedaluwarsa duplikat.
- Worker dapat menggunakan polling berkala terhadap pekerjaan yang sudah jatuh tempo.

Tidak diperlukan Redis hanya untuk kebutuhan expiry dan retry awal. Infrastruktur tambahan dapat dipertimbangkan jika beban pekerjaan Ours berkembang.

Kegagalan worker tidak boleh menyebabkan Signals kehilangan status kedaluwarsanya secara permanen. Pekerjaan harus dapat diproses kembali dengan aman.

## 5. Status Pengiriman dan Dilihat

Status pengiriman dan status Signals merupakan dua hal yang berbeda.

### 5.1 Status Delivery

Status delivery dicatat pada tingkat pengiriman ke perangkat utama:

| Status | Keterangan |
|---|---|
| `pending` | Delivery dibuat dan belum berhasil diselesaikan. |
| `accepted` | FCM menerima permintaan pengiriman. |
| `failed` | Pengiriman gagal dan tidak dapat dilanjutkan atau seluruh percobaan telah dihentikan. |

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

Validasi dilakukan berdasarkan identitas role pada sesi yang telah diautentikasi oleh backend, bukan hanya berdasarkan `target_role` yang dikirim oleh klien.

Perangkat yang digunakan tidak harus merupakan primary device. Namun, perangkat dan sesi role tersebut tetap harus terdaftar, aktif, dan memiliki otorisasi.

Operasi penandaan `seen` harus idempotent. Permintaan berulang untuk Signals yang sudah berstatus `seen` tidak boleh menghasilkan perubahan status atau efek samping tambahan.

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
- Worker harus memastikan pekerjaan retry tidak diproses secara bersamaan oleh beberapa worker.

FCM TTL harus disesuaikan dengan sisa masa aktif Signals. Push yang sudah melewati waktu kedaluwarsa tidak boleh tetap dikirim sebagai sinyal aktif.

### 6.1 Retry Worker

Retry dikelola oleh background worker dengan jadwal yang disimpan di PostgreSQL.

Informasi penjadwalan minimal meliputi:

- `attempt_count`: jumlah percobaan yang telah dilakukan.
- `last_attempt_at`: waktu percobaan terakhir.
- `next_attempt_at`: waktu percobaan berikutnya.
- `last_error_code`: kode error terakhir.
- `last_error_message`: informasi error yang aman untuk dicatat.

Worker mencari delivery berstatus `pending` yang sudah mencapai `next_attempt_at`.

Setiap percobaan harus memperbarui informasi delivery yang sama. Jika percobaan berhasil, status menjadi `accepted`. Jika error permanen atau batas percobaan tercapai, status menjadi `failed`.

Jika Signals sudah kedaluwarsa sebelum retry dijalankan, worker harus menghentikan pengiriman.

## 7. Notification Center

Notification Center merupakan sistem notifikasi terpusat Ours yang berfungsi sebagai tempat menerima, membaca, dan menyimpan riwayat notifikasi.

Notification Center tidak hanya digunakan oleh Signals. Seluruh fitur Ours dapat menggunakan sistem yang sama ketika membutuhkan pemberitahuan kepada pengguna.

### 7.1 Antarmuka

Halaman Home memiliki ikon notifikasi sebagai akses menuju Notification Center.

Elemen yang direncanakan:

- Ikon lonceng pada halaman utama.
- Badge angka dengan bentuk rounded untuk menunjukkan jumlah notifikasi yang belum dibaca.
- Animasi lonceng seperti sedang berbunyi sebagai penanda notifikasi baru.
- Animasi shared-element transition ketika pengguna membuka Notification Center.
- Animasi listing yang smooth ketika daftar notifikasi ditampilkan.
- Penanda visual untuk notifikasi yang belum dibaca dan sudah dibaca.
- Detail notifikasi.
- Navigasi menuju resource atau fitur terkait apabila tersedia.

Animasi lonceng hanya perlu dijalankan ketika terdapat notifikasi baru agar tidak mengganggu pengguna. Animasi dapat berhenti setelah pengguna membuka Notification Center.

Ketika ikon notifikasi diklik, transisi shared element menghubungkan ikon pada halaman Home dengan elemen terkait di halaman Notification Center.

Daftar notifikasi ditampilkan menggunakan animasi listing yang halus. Implementasi dapat menggunakan animasi staggered agar setiap item muncul secara berurutan tanpa membuat perpindahan terasa berat.

### 7.2 Cakupan Notifikasi

Notifikasi disimpan berdasarkan role penerima, bukan hanya berdasarkan perangkat.

Artinya:

- Notification Center Sakha menampilkan notifikasi milik role Sakha.
- Notification Center Aya menampilkan notifikasi milik role Aya.
- Notifikasi dapat diakses dari perangkat mana pun yang memiliki sesi role terkait.
- Membaca notifikasi pada satu perangkat akan memperbarui status baca pada perangkat lain.

Notification Center mengikuti role aktif pengguna. Ketika pengguna berpindah role, daftar notifikasi yang ditampilkan juga mengikuti role tersebut.

### 7.3 Badge dan Jumlah Belum Dibaca

Badge pada ikon notifikasi menampilkan jumlah notifikasi dengan `read_at IS NULL` untuk role aktif.

Ketentuan:

- Jumlah badge dihitung berdasarkan data server.
- Notifikasi baru akan meningkatkan jumlah badge.
- Ketika notifikasi dibaca, jumlah badge diperbarui.
- Perubahan jumlah harus tersinkronisasi antarperangkat yang menggunakan role sama.
- Notifikasi yang sudah dibaca tetap tersimpan dan tidak lagi dihitung dalam badge.
- Notifikasi yang sudah kedaluwarsa tetap mengikuti status baca masing-masing dan tidak otomatis dihapus dari daftar.

### 7.4 Jenis Notifikasi Signals

| Jenis | Penerima | Keterangan |
|---|---|---|
| `signal_received` | `target_role` | Memberitahukan bahwa role menerima Signals baru. |
| `signal_expired` | `created_by_role` dan `target_role` | Memberitahukan bahwa Signals telah kedaluwarsa. |

Notifikasi Signals memiliki referensi ke record Signals sehingga pengguna dapat membuka informasi terkait selama resource tersebut masih dapat diakses.

### 7.5 Push Notification Lintas Fitur

Push notification tidak terbatas pada Signals.

Fitur Ours lainnya dapat menghasilkan notifikasi dan mengirimkannya melalui FCM apabila membutuhkan pemberitahuan kepada pengguna.

Contoh:

| Sumber | Contoh |
|---|---|
| Signals | Ada sinyal baru. |
| Pengingat | Pengingat tanggal spesial setiap tanggal 15. |
| Fitur mendatang | Pemberitahuan aktivitas atau perubahan pada fitur terkait. |

Alur umum:

1. Fitur menghasilkan suatu event.
2. Backend memvalidasi event dan menentukan role penerima.
3. Backend membuat record notifikasi di PostgreSQL.
4. Backend menjadwalkan atau memproses pengiriman push notification melalui FCM.
5. Worker mengirimkan push notification ke perangkat yang ditentukan oleh kebijakan fitur.
6. Hasil pengiriman dicatat untuk kebutuhan observabilitas dan retry jika diperlukan.

Setiap fitur dapat memiliki aturan penerima dan target perangkat yang berbeda. Kebijakan primary device khusus Signals tidak otomatis berlaku untuk semua fitur.

Notification Center tetap menjadi sumber kebenaran. Kegagalan push notification tidak boleh menghapus atau membatalkan notifikasi yang sudah tersimpan di database.

**Pengecualian delivery Signals:**

- Notifikasi yang berasal dari Signals tetap menggunakan Notification Center sebagai penyimpanan notifikasi internal.
- Pengiriman push `signal_received` dan `signal_expired` tidak menggunakan `notification_deliveries`.
- Delivery push Signals dicatat dan diproses secara khusus melalui `signal_deliveries`.
- Delivery generik untuk fitur selain Signals menggunakan `notification_deliveries`.
- Pemisahan ini hanya berlaku pada mekanisme delivery. Kedua jenis notifikasi tetap mengikuti struktur dan aturan Notification Center.

### 7.6 Arsip dan Retensi Notifikasi

Notifikasi yang sudah dibaca tetap disimpan sebagai riwayat.

Ketentuan:

- Pengguna tidak dapat menghapus satu notifikasi.
- Pengguna tidak dapat menghapus seluruh notifikasi.
- Tidak tersedia fitur archive manual.
- Membaca notifikasi tidak menghapus record.
- Notifikasi kedaluwarsa tetap tersedia sebagai arsip.
- Tidak ada penghapusan otomatis berdasarkan umur notifikasi.
- Notifikasi tetap disimpan selama data Ours dipertahankan.
- Pembersihan atau penghapusan permanen, apabila suatu saat diperlukan untuk pemeliharaan database, merupakan tindakan administratif dan bukan fitur pengguna.

Penghapusan notifikasi tidak boleh menjadi konsekuensi dari perubahan status baca maupun kedaluwarsa resource terkait.

### 7.7 Model Data Konseptual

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
| `idempotency_key` | Kunci untuk mencegah pembuatan notifikasi duplikat |
| `read_at` | Waktu notifikasi dibaca, nullable |
| `created_at` | Waktu notifikasi dibuat |

Aturan:

- Setiap notifikasi harus memiliki satu `recipient_role`.
- `reference_type` dan `reference_id` digunakan untuk menghubungkan notifikasi dengan resource terkait.
- Notifikasi tidak menjadi pengganti data utama fitur.
- Isi notifikasi harus disusun atau divalidasi oleh backend.
- Pembuatan notifikasi harus idempotent untuk event yang sama.
- Untuk event expiry Signals, kombinasi resource, jenis notifikasi, dan penerima harus mencegah notifikasi duplikat.
- Tidak ada proses penghapusan otomatis notifikasi berdasarkan umur.

Notifikasi tidak harus memiliki satu tabel khusus untuk setiap fitur. Fitur baru dapat menggunakan tabel generik ini dengan jenis notifikasi dan referensi resource yang sesuai.

### 7.8 Payload FCM

Payload FCM menggunakan struktur generik agar dapat digunakan oleh berbagai fitur Ours.

Contoh payload data untuk notifikasi Signals:

```json
{
  "schema_version": "1",
  "type": "signal_received",
  "notification_id": "notification_uuid",
  "resource_type": "signal",
  "resource_id": "signal_uuid"
}
```

Ketentuan:

- `schema_version` digunakan untuk mengidentifikasi versi struktur payload.
- `type` menunjukkan jenis event notifikasi.
- `notification_id` mengidentifikasi record notifikasi di Notification Center.
- `resource_type` menunjukkan jenis resource terkait.
- `resource_id` menunjukkan ID resource terkait.
- Seluruh nilai pada FCM data payload dikirim sebagai string.
- Payload tidak boleh memuat informasi privat yang tidak diperlukan.
- Detail resource harus diambil melalui API setelah aplikasi melakukan autentikasi dan otorisasi.
- Aplikasi harus dapat menangani payload dengan versi yang belum dikenal secara aman.

Untuk Signals, body push notification tetap netral:

> Ada sinyal baru.

Payload ini berfungsi sebagai petunjuk untuk aplikasi, bukan sebagai sumber data utama.

### 7.9 Integrasi Signals dengan Aplikasi Android

Signals merupakan bagian dari pengalaman Jejak pada aplikasi Ours.

Ketentuan integrasi:
- Jejak menjadi nama tampilan fitur yang menggabungkan Whereabouts dan Signals.
- Signals tetap menjadi domain fitur tersendiri meskipun diakses melalui bagian Jejak.
- Pengguna dapat mengakses Signals melalui antarmuka Jejak tanpa menjadikan Signals sebagai item navigasi utama yang terpisah.
- Notification Center tetap menjadi pusat notifikasi seluruh fitur Ours, termasuk Signals.
- Membuka notifikasi Signals dapat mengarahkan pengguna ke resource Signals terkait apabila pengguna memiliki otorisasi.
- Aplikasi harus mengambil status terbaru Signals dari backend, bukan mengandalkan payload FCM atau status lokal sebagai sumber kebenaran.

Pergantian active role harus memperbarui data Signals yang ditampilkan sesuai role aktif. Data Signals milik role lain tidak boleh ditampilkan hanya karena perangkat yang digunakan sama.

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

Untuk versi awal, jenis Signals menggunakan tipe standar. Jenis tambahan dapat diperkenalkan kemudian melalui definisi tipe yang tervalidasi di backend.

### 8.2 `signal_deliveries`

Mencatat hasil pengiriman Signals ke perangkat utama role tujuan.

Kolom konseptual:

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `signal_id` | Referensi Signals |
| `device_id` | Perangkat utama yang menjadi target |
| `fcm_device_token_id` | Referensi token FCM, nullable |
| `delivery_status` | `pending`, `accepted`, atau `failed` |
| `attempt_count` | Jumlah percobaan pengiriman |
| `last_attempt_at` | Waktu percobaan terakhir, nullable |
| `next_attempt_at` | Jadwal percobaan berikutnya, nullable |
| `accepted_at` | Waktu FCM menerima permintaan, nullable |
| `last_error_code` | Kode error terakhir, nullable |
| `last_error_message` | Informasi error terakhir yang aman, nullable |
| `lease_owner` | Identifier worker yang sedang memproses pekerjaan, nullable |
| `lease_expires_at` | Batas waktu kepemilikan pekerjaan, nullable |
| `created_at` | Waktu record dibuat |
| `updated_at` | Waktu record diperbarui |

Aturan:

- Satu Signals hanya memiliki satu delivery record untuk perangkat utama yang ditargetkan.
- Satu kombinasi `signal_id + device_id` harus unik.
- Retry memperbarui informasi percobaan pada delivery yang sama.
- Status delivery tidak menggantikan status Signals.
- Perubahan perangkat utama setelah Signals dibuat tidak mengubah target delivery Signals yang sudah ada.
- FCM menerima permintaan pengiriman bukan bukti bahwa pengguna telah melihat Signals.
- Retry dibatasi maksimal lima percobaan keseluruhan.
- Delivery yang sudah selesai, gagal permanen, atau kedaluwarsa tidak boleh diproses ulang.

## 9. Website Administratif dan Pengelolaan Perangkat

Ours direncanakan memiliki website administratif terpisah dari aplikasi Android.

Website tersebut menjadi antarmuka pengelolaan operasional dan konfigurasi Ours.

Cakupan yang direncanakan meliputi:

- Pengelolaan database.
- Pengelolaan credentials dan konfigurasi rahasia.
- Pemantauan status server dan service Ours.
- Pengelolaan perangkat terdaftar.
- Penetapan dan pergantian perangkat utama.
- Pencabutan akses perangkat.
- Pemeriksaan notifikasi dan status delivery.
- Pemantauan pekerjaan worker dan kegagalan proses.

Penetapan primary device dilakukan melalui mekanisme administratif server, bukan oleh klien Android.

Perubahan primary device tidak boleh secara otomatis mengubah target delivery Signals yang sudah dibuat.

Website administratif harus memiliki autentikasi dan otorisasi tersendiri. Operasi administratif sensitif harus dibatasi dan dicatat untuk kebutuhan audit.

## 10. Privasi dan Keamanan

- Backend memvalidasi sesi dan otorisasi pembuat Signals.
- Backend menentukan target berdasarkan `target_role` dan perangkat utama yang ditetapkan server.
- Backend tidak mempercayai `owner_role`, status primary, atau active role yang dikirim oleh klien sebagai dasar otorisasi.
- Perangkat revoked tidak boleh menerima delivery baru.
- Pencabutan perangkat harus menghentikan seluruh sesi role yang terkait dengan perangkat tersebut.
- Perangkat revoked tidak dapat membaca Signals, menandai Signals sebagai `seen`, maupun mengakses Notification Center melalui sesi yang sudah dicabut.
- Pencabutan perangkat tidak menghapus Signals, delivery record, atau notifikasi yang telah tersimpan.
- Pencabutan perangkat tidak otomatis mengubah atau menghapus riwayat Signals yang sudah dibuat.
- Payload push harus netral dan tidak mengungkap isi privat.
- Detail Signals diambil melalui API setelah klien melakukan autentikasi dan otorisasi.
- Token FCM tidak boleh dicatat dalam log plaintext.
- Role yang tidak berhak tidak dapat membaca atau menandai Signals sebagai `seen`.
- Notification Center harus memeriksa `recipient_role` pada setiap operasi baca dan perubahan status.
- Referensi notifikasi tidak boleh menjadi jalan pintas untuk melewati otorisasi resource terkait.
- Worker harus menggunakan akses database dengan hak minimum yang diperlukan.
- Proses expiry dan retry harus aman terhadap eksekusi berulang maupun beberapa worker yang berjalan bersamaan.
- Operasi administratif harus memiliki kontrol akses dan pencatatan audit.

## 11. Belum Ditetapkan

Hal-hal berikut masih memerlukan keputusan atau perincian lebih lanjut:

- Detail desain visual final Notification Center.
- Detail jenis dan variasi Signals selain tipe standar awal.
- Kebijakan penggantian perangkat utama ketika perangkat utama dicabut atau tidak lagi aktif.
- Detail struktur tabel final dan indeks database.
- Detail implementasi website administratif.
- Detail observabilitas, monitoring, dan dashboard worker.

Keputusan yang sudah ditetapkan dalam dokumen ini tidak boleh dianggap belum diputuskan hanya karena detail implementasinya masih perlu disempurnakan.
