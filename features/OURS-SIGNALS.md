# OURS — Signals

> **Status:** Planned — spesifikasi perilaku awal
> **Platform awal:** Android — Kotlin + Jetpack Compose
> **Backend:** Node.js + Fastify, PostgreSQL, FCM

## 1. Tujuan

Signals adalah mekanisme untuk mengirim sinyal/notifikasi sederhana dari satu role ke role lainnya. Signals bukan chat dan tidak menyediakan percakapan dua arah.

Teks notifikasi utama bersifat netral: **“Ada sinyal baru.”**

## 2. Target role dan perangkat

- Setiap sinyal memiliki `created_by_role` dan `target_role`.
- Sinyal dikirim ke seluruh perangkat berstatus aktif yang memiliki `owner_role` sama dengan `target_role`.
- Routing tidak bergantung pada role yang sedang aktif pada perangkat.
- Perangkat revoked dikecualikan.
- Status perangkat aktif berarti perangkat masih terdaftar aktif di server, bukan berarti aplikasi sedang foreground atau WebSocket sedang tersambung.
- Satu perangkat hanya memiliki satu pemilik utama, walaupun perangkat dapat membuka kedua role.

## 3. Alur pengiriman

1. Pengguna membuat sinyal dan menentukan role tujuan.
2. Backend memvalidasi sesi dan otorisasi pembuat.
3. Backend mencari seluruh perangkat aktif dengan `owner_role` yang cocok.
4. Backend membuat satu delivery record untuk setiap perangkat target.
5. Backend mencoba mengirim FCM ke setiap perangkat yang memiliki token valid.
6. Kegagalan pada satu perangkat tidak boleh menghentikan pengiriman ke perangkat lain.
7. Hasil percobaan dicatat per perangkat agar retry dan observabilitas dapat dilakukan.

Jika tidak ada perangkat aktif untuk role tujuan, backend mencatat hasil sesuai status sinyal dan mengembalikan respons yang jelas kepada peminta.

## 4. Status pengiriman dan dilihat

Status perlu dibedakan pada tingkat perangkat:
- `pending`: delivery dibuat, belum dicoba.
- `accepted`: provider push menerima permintaan pengiriman.
- `failed`: percobaan gagal; dapat dicoba ulang sesuai kebijakan.
- `seen`: aplikasi pada perangkat melaporkan bahwa sinyal telah dilihat.

FCM accepted bukan bukti bahwa notifikasi tampil atau dibaca pengguna. Status `seen` dicatat per perangkat. Status agregat sinyal dapat dihitung dari delivery record, bukan menjadi satu timestamp global yang menghilangkan detail perangkat.

## 5. Model data konseptual

### `signals`

Mewakili satu sinyal: `id`, `created_by_role`, `target_role`, `created_at`, `status`, `expires_at`.

### `signal_deliveries`

Mewakili pengiriman sinyal ke satu perangkat: `id`, `signal_id`, `device_id`, `fcm_token_id` (nullable), `delivery_status`, `attempted_at`, `accepted_at`, `last_error_code`, `seen_at`.

Satu kombinasi `signal_id + device_id` hanya boleh memiliki satu delivery record aktif/logis untuk mencegah pengiriman duplikat akibat retry proses pembuatan.

## 6. Privasi dan keamanan

- Payload push harus netral dan tidak mengungkap informasi privat.
- Backend memvalidasi pembuat sinyal dan role tujuan.
- Backend tidak mempercayai role aktif yang dikirim client sebagai bukti pemilik perangkat target.
- Perangkat revoked tidak boleh menerima delivery baru.
- Token FCM tidak boleh dicatat dalam log plaintext.

## 7. Belum ditetapkan

- Apakah sinyal memiliki masa berlaku/expiry dan berapa lama.
- Kebijakan retry, backoff, dan batas percobaan FCM.
- Perilaku UI jika target role tidak memiliki perangkat aktif.
- Apakah sinyal yang sudah dilihat pada satu perangkat dianggap telah dilihat secara agregat oleh role, atau tetap ditampilkan belum dilihat pada perangkat lain.
- Apakah sinyal dapat diarsipkan atau hanya memiliki status aktif/dilihat.
