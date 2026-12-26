# OURS API Documentation

> **Status:** Active  
> **API Version:** v1  
> **Base URL:** `https://api.skaya.id`  
> **Base Path:** `/api/v1/ours/`  
> **Protocol:** HTTPS  
> **Architecture:** REST API + JSON  
> **Backend:** Node.js + Fastify

## 1. Tujuan dan Ruang Lingkup

Dokumen ini mendefinisikan kontrak komunikasi antara aplikasi Ours dan backend API.

Cakupan dokumentasi:

- Autentikasi Google.
- Registrasi dan pengelolaan perangkat.
- Device identity dan fingerprint.
- Android Keystore dan device binding.
- Session dan role.
- Informasi utama aplikasi.
- Notification Center dan push notification.
- Import dan input salinan arsip WhatsApp melalui Our Chats.
- Signals.
- Whereabouts.
- Upload dan akses media.
- Informasi pembaruan aplikasi Android.

Dokumen ini berfokus pada perilaku API yang terlihat oleh klien, bukan detail implementasi internal backend.

### 1.1 Status Dokumentasi

Dokumen ini berstatus **Active** dan menjadi acuan kontrak API Ours v1.

Detail teknis yang belum memiliki spesifikasi implementasi lengkap akan diselesaikan ketika pengembangan aplikasi dan backend berlangsung. Hal tersebut tidak membatalkan keputusan arsitektur dan perilaku produk yang telah ditetapkan.

## 2. API Fundamentals

### 2.1 Base URL dan Base Path

**Confirmed:** Seluruh endpoint Ours wajib menggunakan:

`https://api.skaya.id/api/v1/ours/`

Contoh:

- `https://api.skaya.id/api/v1/ours/auth/google`
- `https://api.skaya.id/api/v1/ours/home`
- `https://api.skaya.id/api/v1/ours/notifications`
- `https://api.skaya.id/api/v1/ours/signals`

Tidak ada endpoint Ours yang dikecualikan dari ketentuan ini.

### 2.2 Versioning

Ours menggunakan URL-based versioning.

Contoh:

- `/api/v1/ours/...`
- `/api/v2/ours/...` apabila suatu saat diperlukan versi baru.

Perubahan yang tidak kompatibel dengan klien lama harus dipertimbangkan sebagai perubahan versi API.

Penambahan field opsional atau endpoint baru yang tidak merusak kompatibilitas tidak otomatis membutuhkan versi baru.

### 2.3 HTTP Methods

| Method | Penggunaan |
|---|---|
| GET | Mengambil resource atau informasi. |
| POST | Membuat resource atau menjalankan operasi. |
| PUT | Mengganti representasi resource secara keseluruhan. |
| PATCH | Memperbarui sebagian resource. |
| DELETE | Menghapus resource apabila operasi tersebut memang diizinkan. |

### 2.4 Content Type

Request dan response JSON menggunakan:

`Content-Type: application/json`

Upload file menggunakan `multipart/form-data`.

Input salinan chat menggunakan JSON dengan konten teks sebagai payload.

### 2.5 Character Encoding

Seluruh data JSON dan teks menggunakan UTF-8.

### 2.6 Backend Architecture

| Komponen | Teknologi | Fungsi |
|---|---|---|
| API Backend | Node.js + Fastify | HTTP API dan business logic. |
| Database | PostgreSQL | Data terstruktur dan sumber kebenaran. |
| Object Storage | MinIO | Media dan file privat. |
| Push Notification | Firebase Cloud Messaging | Pemberitahuan kepada perangkat. |
| Realtime Connection | WebSocket / Socket.IO | Connection status, signaling, dan realtime events. |
| Background Worker | Node.js worker | Expiry, retry, dan pekerjaan terjadwal. |

REST API menjadi jalur utama operasi data. WebSocket/Socket.IO digunakan untuk kebutuhan realtime tertentu, bukan sebagai jalur utama pengiriman lokasi Whereabouts.

## 3. Authentication

### 3.1 Authentication Mechanism

Ours menggunakan Google Sign-In sebagai metode autentikasi awal.

Google ID token hanya digunakan sebagai bukti autentikasi awal, bukan sebagai access token untuk endpoint Ours.

Backend bertanggung jawab untuk:

1. Memvalidasi Google ID token.
2. Memastikan token diterbitkan oleh Google.
3. Memeriksa audience dan masa berlaku token.
4. Mengambil identitas Google berdasarkan `sub`.
5. Memeriksa apakah identitas tersebut termasuk dalam allowlist Ours.
6. Melanjutkan autentikasi apabila seluruh pemeriksaan berhasil.

Akun Google lain yang tidak diizinkan harus ditolak.

Satu akun Google dapat mengakses role Sakha maupun Aya. Identitas Google tidak menentukan role aktif maupun `owner_role` perangkat.

### 3.2 Access Token

Access token menggunakan JWT.

Ketentuan:

- Digunakan untuk mengakses endpoint terproteksi.
- Masa berlaku sekitar 15 menit.
- Dikirim melalui HTTP Authorization header.
- Tidak boleh dikirim melalui URL atau query parameter.
- Backend tetap memeriksa status session dan perangkat.

Contoh:

`Authorization: Bearer <access_token>`

### 3.3 Refresh Token

Refresh token menggunakan opaque token acak.

Ketentuan:

- Masa berlaku awal 12 bulan.
- Backend hanya menyimpan hash token.
- Token dirotasi setiap refresh berhasil.
- Token lama tidak dapat digunakan kembali.
- Reuse token memicu penanganan keamanan terhadap token family atau session terkait.
- Refresh token terikat pada session dan perangkat yang menerimanya.

Masa berlaku absolut dan idle timeout dapat ditentukan pada tahap implementasi.

### 3.4 Authentication Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/auth/google` | Autentikasi Google dan registrasi/pengenalan perangkat. |
| POST | `/auth/refresh` | Memperbarui token. |

#### Google Authentication

`POST /api/v1/ours/auth/google`

**Request:**

```json
{
  "id_token": "<google_id_token>",
  "device": {
    "installation_id": "<installation_id>",
    "label": "<device_label>",
    "platform": "android",
    "app_version": "<app_version>",
    "fingerprint": {
      "manufacturer": "<manufacturer>",
      "brand": "<brand>",
      "model": "<model>",
      "device": "<device>",
      "product": "<product>"
    },
    "key": {
      "algorithm": "<key_algorithm>",
      "public_key": "<public_key>"
    }
  }
}
```

Keterangan:

- `installation_id` merupakan identitas unik instalasi.
- `label` merupakan nama tampilan perangkat.
- `fingerprint` berisi karakteristik perangkat Android.
- `public_key` merupakan public key yang dihasilkan melalui Android Keystore.
- Private key tidak pernah dikirim ke backend.

Backend memvalidasi Google ID token, allowlist, identitas instalasi, dan status perangkat.

Apabila perangkat belum terdaftar, backend memeriksa batas perangkat dan menjalankan proses registrasi sesuai kebijakan.

**Response:**

```json
{
  "data": {
    "access_token": "<ours_access_token>",
    "refresh_token": "<ours_refresh_token>",
    "token_type": "Bearer",
    "expires_in": 900,
    "device": {
      "device_id": "<device_id>",
      "owner_role": "sakha"
    },
    "active_role": "sakha",
    "available_roles": [
      "sakha",
      "aya"
    ]
  }
}
```

#### Refresh Request

`POST /api/v1/ours/auth/refresh`

```json
{
  "refresh_token": "<refresh_token>"
}
```

Refresh yang berhasil mengembalikan access token baru dan refresh token hasil rotasi.

## 4. Device Identity and Management

### 4.1 Device Identity

Setiap perangkat terdaftar memiliki `device_id` yang diterbitkan backend.

Setiap instalasi aplikasi memiliki `installation_id` yang dibuat secara acak oleh aplikasi.

| Identitas | Penerbit | Fungsi |
|---|---|---|
| `installation_id` | Aplikasi Android | Mengidentifikasi instalasi aplikasi. |
| `device_id` | Backend Ours | Mengidentifikasi record perangkat. |

`installation_id` bukan pengganti `device_id`.

### 4.2 Device Fingerprint

Ours menggunakan gabungan metadata perangkat sebagai fingerprint tambahan.

| Field | Sumber | Fungsi |
|---|---|---|
| `manufacturer` | Android Build | Informasi produsen. |
| `brand` | Android Build | Informasi merek. |
| `model` | Android Build | Informasi model. |
| `device` | Android Build | Kode internal perangkat. |
| `product` | Android Build | Kode produk perangkat. |

Fingerprint digunakan untuk identifikasi dan audit, bukan sebagai bukti autentikasi tunggal.

Tidak digunakan sebagai persyaratan identitas perangkat:

- `ANDROID_ID`
- Nomor seri perangkat
- IMEI
- Identifier hardware terbatas lainnya

### 4.3 Cryptographic Device Binding

Ours menggunakan Android Keystore sebagai lapisan pengamanan identitas instalasi.

Ketentuan:

1. Aplikasi membuat pasangan public/private key melalui Android Keystore.
2. Private key tetap berada di perangkat.
3. Public key dikirim kepada backend.
4. Backend menghubungkan public key dengan perangkat.
5. Backend dapat menggunakan challenge-response untuk memverifikasi kepemilikan private key.

Key tidak boleh mewajibkan autentikasi biometrik atau layar kunci setiap kali digunakan apabila tidak diperlukan.

Perubahan konfigurasi layar kunci atau biometrik harus diuji terhadap konfigurasi Keystore yang dipilih. Sistem tidak boleh menjanjikan key tetap tersedia setelah uninstall karena Android dapat menghapus key terkait aplikasi.

Jika key hilang atau tidak dapat digunakan:

- Aplikasi mendeteksi kondisi tersebut.
- Aplikasi tidak otomatis menganggap instalasi baru sebagai perangkat baru.
- Pemulihan harus melalui verifikasi backend.
- Public key lama dinonaktifkan setelah penggantian berhasil.
- Fingerprint saja tidak cukup untuk memberikan kembali identitas perangkat.

### 4.4 Device Ownership

Setiap perangkat memiliki satu `owner_role` tetap:

- `sakha`
- `aya`

`owner_role` ditentukan ketika perangkat didaftarkan atau melalui administrasi server.

`owner_role` tidak berubah ketika perangkat berganti active role.

Setiap perangkat otomatis memperoleh akses ke kedua role, tetapi routing fitur yang membutuhkan perangkat target menggunakan `owner_role`.

### 4.5 Device Limits

Ketentuan perangkat:

- Maksimal empat perangkat unik aktif secara keseluruhan.
- Maksimal dua perangkat aktif untuk setiap `owner_role`.
- Satu perangkat dihitung satu kali meskipun memiliki dua role session.
- Perangkat revoked tidak menggunakan slot perangkat aktif.
- Record perangkat revoked tetap disimpan untuk audit.

### 4.6 Primary Device

Setiap `owner_role` memiliki tepat satu primary device aktif setelah konfigurasi primary ditetapkan.

Ketentuan:

- Primary device ditandai melalui `is_primary = true`.
- Penetapan dan penggantian primary dilakukan melalui administrasi server atau website administratif Ours.
- Aplikasi Android tidak menyediakan pemilihan primary device secara bebas.
- Perangkat secondary tetap dapat mengakses Ours dan Notification Center.
- Perangkat secondary tidak menjadi target push Signals.
- Backend wajib menjaga agar satu role tidak memiliki lebih dari satu primary device aktif.

Jika primary device tidak tersedia atau dicabut, backend tidak boleh otomatis memilih secondary device sebagai primary tanpa tindakan administratif.

### 4.7 Device Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/devices` | Mengambil daftar perangkat. |
| GET | `/devices/current` | Mengambil informasi perangkat saat ini. |
| GET | `/devices/{device_id}` | Mengambil detail perangkat. |
| PATCH | `/devices/{device_id}/labels` | Memperbarui label perangkat untuk role aktif. |

Registrasi perangkat dilakukan melalui autentikasi awal.

Penetapan primary device dan perubahan status perangkat merupakan operasi administratif dan tidak termasuk endpoint aplikasi Android biasa.

### 4.8 Device Revocation

Revocation merupakan tindakan administratif di sisi server.

Ketika perangkat direvoke:

- Kedua role session dinonaktifkan.
- Access token perangkat harus ditolak segera meskipun JWT belum kedaluwarsa.
- Refresh token tidak dapat digunakan lagi.
- Slot perangkat aktif dibebaskan.
- Record perangkat tetap disimpan untuk audit.
- Jika perangkat tersebut primary, status primary harus ditangani melalui administrasi server.

Backend wajib memeriksa status perangkat dan session pada endpoint terproteksi atau menggunakan mekanisme ekuivalen yang menjamin pencabutan akses segera.

## 5. Sessions and Roles

### 5.1 Available Roles

Ours memiliki dua role:

- `sakha`
- `aya`

Kedua role tersedia pada setiap perangkat yang terdaftar.

### 5.2 Independent Role Sessions

Setiap perangkat dapat memiliki session terpisah untuk Sakha dan Aya.

Setiap session terikat pada kombinasi:

`device_id + role`

Ketentuan:

- Session Sakha dan Aya berdiri secara independen.
- Pergantian role mengaktifkan session sesuai role tujuan.
- Pergantian role tidak membatalkan session role lainnya.
- Setiap role session memiliki token dan status session masing-masing.
- `owner_role` perangkat tidak berubah.

### 5.3 Role Switching

Contoh: perangkat milik Aya memiliki `owner_role = aya`, session Aya, dan session Sakha.

Ketika berpindah dari role Aya ke Sakha:

1. Aplikasi meminta pergantian role.
2. Backend mengenali perangkat yang sama.
3. Backend memeriksa session Sakha pada perangkat tersebut.
4. Backend mengaktifkan session Sakha.
5. Backend menerbitkan access token untuk role Sakha.
6. Aplikasi menggunakan session Sakha tanpa mengubah `owner_role`.

### 5.4 Session Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/sessions/current` | Mengambil session aktif. |
| GET | `/sessions` | Mengambil session yang relevan dengan perangkat. |
| POST | `/sessions/switch-role` | Mengaktifkan role session tujuan. |

**Switch role request:**

`POST /api/v1/ours/sessions/switch-role`

```json
{
  "role": "aya"
}
```

Respons memberikan access token untuk role tujuan.

Backend memastikan perangkat memiliki akses ke role tersebut dan session yang sesuai masih valid.

**Response:**

```json
{
  "data": {
    "access_token": "<ours_access_token>",
    "token_type": "Bearer",
    "expires_in": 900,
    "active_role": "aya"
  }
}
```

Ketentuan:
- Backend menerbitkan access token baru yang terikat pada role tujuan.
- Refresh token role tujuan tetap menggunakan token yang sudah
  tersimpan pada perangkat.
- Pergantian role tidak merotasi atau mengganti refresh token.
- Refresh token role sebelumnya tetap dipertahankan selama session
  masih valid.
- Aplikasi menggunakan kredensial berdasarkan role yang aktif.

### 5.5 Session Lifecycle

Pergantian role merupakan perpindahan konteks penggunaan aplikasi. Kedua role session tetap independen dan tidak saling menghapus.

Status session dan perangkat menjadi dasar validasi seluruh request terproteksi.

Preferensi aplikasi mengikuti role yang terikat pada session aktif.

Ketika pengguna berpindah role:

- Aplikasi menggunakan session role tujuan.
- Aplikasi mengambil preferensi yang dimiliki role tujuan melalui endpoint preferensi.
- Preferensi role sebelumnya tidak dihapus atau ditimpa.
- Perubahan preferensi hanya berlaku untuk role yang terikat pada session saat request dilakukan.

Pergantian role tidak secara otomatis mengubah preferensi di backend. Aplikasi hanya memuat konfigurasi preferensi milik role tujuan.

## 6. Home and Application Data

### 6.1 Home Endpoint

`GET /api/v1/ours/home`

Endpoint mengambil data awal halaman utama dalam satu request.

Contoh kelompok informasi:

- Informasi role aktif.
- Informasi perangkat saat ini.
- Ringkasan Signals.
- Status atau ringkasan Whereabouts.
- Ringkasan notifikasi.
- Informasi aplikasi yang relevan.

Contoh struktur ringkasan notifikasi:

```json
{
  "notifications": {
    "unread_count": 3,
    "latest_created_at": "<ISO-8601 timestamp>"
  }
}
```

`unread_count` dihitung untuk role aktif yang sedang digunakan.

Data yang terlalu dinamis atau membutuhkan pembaruan realtime tidak harus dimasukkan ke endpoint Home.

### 6.2 First Login Preparation

Setelah autentikasi dan registrasi perangkat berhasil, aplikasi:

- Memeriksa session aktif.
- Menginisialisasi kebutuhan aplikasi.
- Mengambil data Home.
- Menginisialisasi koneksi realtime jika diperlukan.
- Menyiapkan komponen aplikasi yang dibutuhkan.
- Mengambil preferensi aplikasi untuk role yang sedang aktif.
- Menerapkan Appearance dan Color Theme berdasarkan preferensi yang diterima atau salinan lokal yang tersedia.

Aplikasi dapat menampilkan splash/loading screen selama proses berlangsung.

### 6.3 Role Preferences

Preferensi aplikasi disimpan secara independen untuk setiap role dan disinkronkan melalui backend Ours.

Endpoint:

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/preferences/current` | Mengambil preferensi role pada session aktif. |
| PUT | `/preferences/current` | Memperbarui seluruh preferensi role pada session aktif. |

`current` mengacu pada role yang terikat pada access token, bukan role yang dikirim melalui request body.

#### Get Current Preferences

**Request:**

`GET /api/v1/ours/preferences/current`

Backend menentukan akun, perangkat, dan role berdasarkan session yang telah divalidasi.

**Contoh response:**

```json
{
  "data": {
    "appearance": "system",
    "color_theme": "skaya_blue",
    "version": 2,
    "updated_at": "<ISO-8601 timestamp>"
  }
}
```

Keterangan:

| Field | Keterangan |
|---|---|
| `appearance` | Mode tampilan: `light`, `dark`, atau `system`. |
| `color_theme` | Tema warna: `skaya_blue` atau `pink`. |
| `version` | Nomor revisi preferensi dari backend. |
| `updated_at` | Waktu perubahan terakhir berdasarkan server. |

Jika role belum memiliki record preferensi, backend mengembalikan nilai default produk dengan `version: 0`. Nilai tersebut belum dianggap sebagai perubahan yang tersimpan.

#### Update Current Preferences

**Request:**

`PUT /api/v1/ours/preferences/current`

```json
{
  "appearance": "dark",
  "color_theme": "pink",
  "expected_version": 2
}
```

Ketentuan:

- Request memperbarui seluruh konfigurasi Appearance dan Color Theme.
- Kedua field preferensi wajib dikirim.
- `expected_version` wajib dikirim sebagai dasar pemeriksaan konflik.
- Backend menentukan akun dan role dari session aktif.
- Klien tidak boleh mengirim `google_account_id`, `role`, atau `updated_by_device_id` sebagai identitas pemilik perubahan.
- Backend memvalidasi seluruh nilai sebelum menyimpan.
- Backend memastikan perangkat dan session masih aktif.
- Backend hanya menerima perubahan jika `expected_version` sama dengan versi terbaru.
- Jika pembaruan berhasil, backend menaikkan `version` dan memperbarui `updated_at`.
- Operasi penyimpanan dan peningkatan versi harus dilakukan secara atomik.

**Contoh response berhasil:**

```json
{
  "data": {
    "appearance": "dark",
    "color_theme": "pink",
    "version": 3,
    "updated_at": "<ISO-8601 timestamp>"
  }
}
```

#### Version Conflict

Jika `expected_version` tidak sama dengan versi terbaru di backend, backend menolak perubahan dan mengembalikan `409 Conflict`.

**Contoh response:**

```json
{
  "error": {
    "code": "PREFERENCES_VERSION_CONFLICT",
    "message": "Preferensi telah diperbarui dari perangkat lain.",
    "details": {
      "current_preferences": {
        "appearance": "light",
        "color_theme": "skaya_blue",
        "version": 3,
        "updated_at": "<ISO-8601 timestamp>"
      }
    },
    "request_id": "<request_id>"
  }
}
```

Ketentuan konflik:

- Backend tidak boleh menimpa preferensi terbaru dengan perubahan dari versi lama.
- Aplikasi harus menggunakan data terbaru yang diberikan backend sebagai dasar sinkronisasi berikutnya.
- Aplikasi tidak boleh melakukan retry otomatis menggunakan versi baru tanpa terlebih dahulu menyelesaikan konflik.
- Strategi resolusi konflik di sisi aplikasi ditentukan pada dokumentasi Android.

#### Offline Changes and Synchronization

Aplikasi Android dapat menerima perubahan preferensi ketika perangkat offline.

Ketentuannya:

- Aplikasi menyimpan perubahan secara lokal.
- Aplikasi menerapkan perubahan secara langsung pada UI.
- Perubahan lokal yang belum dikirim harus ditandai sebagai pending synchronization.
- Ketika koneksi kembali tersedia, aplikasi mengirim perubahan ke endpoint preferensi.
- Request sinkronisasi menggunakan `expected_version` terakhir yang diketahui aplikasi.
- Jika backend menerima perubahan, aplikasi memperbarui versi dan timestamp lokal.
- Jika backend mengembalikan konflik, aplikasi menjalankan penanganan konflik sesuai kebijakan sinkronisasi Android.
- Aplikasi tidak boleh menganggap perubahan lokal telah tersimpan di backend sebelum menerima respons berhasil.

Backend tetap menjadi sumber kebenaran untuk sinkronisasi antarperangkat. Penyimpanan lokal digunakan untuk akses cepat dan mendukung penggunaan offline.

Aturan penanganan konflik:

- Backend tetap menjadi sumber kebenaran versi preferensi.
- Ketika terjadi konflik versi, Android harus mengambil konfigurasi terbaru dari backend.
- Perubahan lokal yang belum tersinkronisasi harus tetap dapat diidentifikasi dan tidak boleh hilang secara diam-diam.
- Android tidak boleh mengulang request menggunakan versi terbaru tanpa terlebih dahulu menangani konflik.
- Pengguna harus dapat mempertahankan konfigurasi terbaru dari backend atau menerapkan kembali perubahan lokal yang masih diinginkan.
- Jika perubahan lokal diterapkan kembali, request harus menggunakan `expected_version` terbaru yang telah diperoleh dari backend.
- Setelah backend menerima perubahan, Android memperbarui cache dan status sinkronisasi berdasarkan respons server.

## 7. Notification Center

### 7.1 Overview

Notification Center merupakan sistem notifikasi terpusat Ours yang digunakan oleh Signals dan fitur lain.

Notification Center memiliki dua bagian:

1. **In-app notification:** record notifikasi yang disimpan di PostgreSQL dan ditampilkan melalui aplikasi.
2. **Push notification:** pemberitahuan yang dikirim melalui Firebase Cloud Messaging.

PostgreSQL merupakan sumber kebenaran Notification Center. FCM hanya menjadi kanal pemberitahuan.

Ketentuan:

- Setiap notifikasi ditujukan kepada satu role.
- Notification Center Sakha hanya menampilkan notifikasi Sakha.
- Notification Center Aya hanya menampilkan notifikasi Aya.
- Notifikasi yang sudah dibaca tetap disimpan sebagai riwayat.
- Pengguna tidak dapat menghapus notifikasi.
- Tidak tersedia fitur archive manual.
- Tidak ada penghapusan otomatis berdasarkan umur notifikasi.
- Penghapusan permanen, apabila suatu saat diperlukan, merupakan tindakan administratif.

### 7.2 Notification Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/notifications` | Mengambil daftar notifikasi role aktif. |
| GET | `/notifications/unread-count` | Mengambil jumlah notifikasi belum dibaca. |
| GET | `/notifications/{notification_id}` | Mengambil detail notifikasi. |
| PATCH | `/notifications/{notification_id}/read` | Menandai satu notifikasi telah dibaca. |
| POST | `/notifications/read-all` | Menandai seluruh notifikasi role aktif telah dibaca. |

Tidak tersedia endpoint untuk menghapus notifikasi atau melakukan archive manual.

### 7.3 Notification List

**Request:**

`GET /api/v1/ours/notifications?limit=20&before=<cursor>`

Parameter:

| Parameter | Wajib | Keterangan |
|---|---|---|
| `limit` | Tidak | Jumlah data yang diminta. |
| `before` | Tidak | Cursor untuk mengambil data yang lebih lama. |
| `unread_only` | Tidak | Jika `true`, hanya mengembalikan notifikasi belum dibaca. |
| `type` | Tidak | Filter berdasarkan jenis notifikasi yang didukung. |

Ketentuan:

- Default sorting menggunakan `created_at DESC`.
- Pagination menggunakan cursor.
- `recipient_role` ditentukan dari session terautentikasi, bukan dari parameter bebas klien.
- Notifikasi read dan unread tetap dapat ditampilkan.
- Filter tidak boleh memungkinkan akses ke notifikasi milik role lain.

**Contoh response:**

```json
{
  "data": [
    {
      "id": "<notification_id>",
      "type": "signal_received",
      "title": "Sinyal baru",
      "body": "Aya mengirimkan sinyal kepadamu.",
      "reference": {
        "type": "signal",
        "id": "<signal_id>"
      },
      "is_read": false,
      "created_at": "<ISO-8601 timestamp>"
    },
    {
      "id": "<notification_id>",
      "type": "special_date_reminder",
      "title": "Tanggal spesial",
      "body": "Hari ini adalah tanggal spesial kalian.",
      "reference": null,
      "is_read": true,
      "created_at": "<ISO-8601 timestamp>"
    }
  ],
  "meta": {
    "unread_count": 2,
    "next_cursor": "<next_cursor>",
    "has_more": true
  }
}
```

Field `reference` bersifat nullable. Apabila tersedia, aplikasi dapat menggunakannya untuk membuka halaman resource terkait setelah melakukan validasi akses.

### 7.4 Unread Count

**Request:**

`GET /api/v1/ours/notifications/unread-count`

**Response:**

```json
{
  "data": {
    "unread_count": 3
  }
}
```

Ketentuan:

- Jumlah dihitung berdasarkan `recipient_role` session aktif.
- Hanya notifikasi dengan `read_at = NULL` yang dihitung.
- Notifikasi yang telah dibaca tidak dihitung.
- Notifikasi yang kedaluwarsa tetap dihitung jika belum dibaca.
- Jumlah berasal dari data server, bukan sekadar penghitung lokal aplikasi.

Endpoint Home juga dapat menyertakan `unread_count` untuk mengurangi request awal.

### 7.5 Notification Detail

**Request:**

`GET /api/v1/ours/notifications/{notification_id}`

Mengambil detail notifikasi yang dimiliki role aktif.

Backend harus memeriksa `recipient_role`. Notifikasi yang tidak dimiliki role aktif tidak boleh diakses.

**Response:**

```json
{
  "data": {
    "id": "<notification_id>",
    "type": "signal_expired",
    "title": "Sinyal telah kedaluwarsa",
    "body": "Sinyal dari Sakha telah kedaluwarsa.",
    "reference": {
      "type": "signal",
      "id": "<signal_id>"
    },
    "is_read": false,
    "created_at": "<ISO-8601 timestamp>"
  }
}
```

### 7.6 Mark as Read

**Request:**

`PATCH /api/v1/ours/notifications/{notification_id}/read`

Request body tidak memerlukan `recipient_role` karena role ditentukan melalui session.

**Response:**

```json
{
  "data": {
    "id": "<notification_id>",
    "is_read": true,
    "read_at": "<ISO-8601 timestamp>",
    "unread_count": 2
  }
}
```

Ketentuan:

- Hanya role pemilik notifikasi yang dapat menandainya sebagai dibaca.
- Operasi harus idempotent.
- Jika notifikasi sudah dibaca, request tetap dapat mengembalikan status berhasil.
- `read_at` tidak perlu diubah kembali apabila notifikasi telah dibaca sebelumnya.
- Status baca berlaku pada tingkat role, bukan per perangkat.
- Perangkat lain yang menggunakan role sama harus melihat status baca terbaru ketika melakukan sinkronisasi.

### 7.7 Mark All as Read

**Request:**

`POST /api/v1/ours/notifications/read-all`

Backend menandai seluruh notifikasi belum dibaca milik role aktif sebagai telah dibaca.

**Response:**

```json
{
  "data": {
    "updated_count": 3,
    "unread_count": 0
  }
}
```

Ketentuan:

- Hanya notifikasi milik role aktif yang diperbarui.
- Notifikasi tetap disimpan sebagai riwayat.
- Operasi harus aman apabila dipanggil lebih dari satu kali.

### 7.8 Notification Types

Jenis notifikasi menggunakan identifier yang konsisten.

Jenis awal:

| Type | Sumber | Keterangan |
|---|---|---|
| `signal_received` | Signals | Ada sinyal baru dari role lain. |
| `signal_expired` | Signals | Signals telah kedaluwarsa. |
| `special_date_reminder` | Reminder | Pengingat tanggal spesial. |
| `system_notice` | System | Pemberitahuan sistem. |

Jenis notifikasi baru dapat ditambahkan sesuai perkembangan fitur Ours tanpa mengubah struktur dasar Notification Center.

### 7.9 Push Notification Registration

FCM token harus didaftarkan atau diperbarui pada backend.

Endpoint:

`PUT /api/v1/ours/devices/current/push-token`

**Request:**

```json
{
  "token": "<fcm_registration_token>",
  "platform": "android"
}
```

**Response:**

```json
{
  "data": {
    "registered": true
  }
}
```

Ketentuan:

- Token terikat pada perangkat yang sedang terautentikasi.
- Token FCM dapat berubah dan harus diperbarui ketika aplikasi menerima token baru.
- Backend menonaktifkan token yang dinyatakan invalid oleh FCM.
- Token tidak boleh ditampilkan ke pengguna.
- Token tidak boleh dicatat pada log umum.
- Perangkat revoked tidak boleh mendaftarkan atau menggunakan token untuk pengiriman berikutnya.
- Registrasi token harus menggunakan identitas perangkat dari session yang terautentikasi, bukan `device_id` yang dikirim bebas oleh klien.
- Jika token baru berbeda dari token aktif sebelumnya, backend menonaktifkan token lama dan mengaktifkan token baru secara atomik.
- Jika token sama dengan token aktif yang sudah terdaftar pada perangkat tersebut, backend memperlakukan request sebagai pembaruan idempotent.
- Satu perangkat hanya boleh memiliki satu token FCM aktif.
- Token FCM yang sama tidak boleh didaftarkan sebagai token aktif pada perangkat berbeda.
- Registrasi token pada perangkat revoked harus ditolak.
- Backend harus memvalidasi status perangkat dan session sebelum memperbarui token.

### 7.10 Push Notification Delivery

Alur umum:

1. Fitur menghasilkan event.
2. Backend memvalidasi event dan role penerima.
3. Backend membuat record `notifications`.
4. Backend membuat pekerjaan pengiriman push sesuai kebijakan fitur.
5. Worker mengirim push melalui FCM.
6. Backend mencatat hasil delivery.
7. Jika terjadi error sementara, worker menjadwalkan retry sesuai kebijakan fitur.

Ketentuan:

- Kegagalan FCM tidak menghapus notifikasi internal.
- Push bukan bukti bahwa notifikasi telah ditampilkan atau dibaca.
- Setiap fitur dapat memiliki kebijakan target perangkat sendiri.
- Kebijakan primary device Signals tidak otomatis berlaku untuk semua fitur.
- Notifikasi tanggal spesial dan fitur mendatang dapat menggunakan Notification Center yang sama.
- Pengiriman push harus mendukung idempotency.
- Sebelum setiap percobaan pengiriman, worker harus memvalidasi kembali status perangkat dan token FCM yang menjadi target.
- Worker hanya boleh mengirim menggunakan token aktif milik perangkat aktif.
- Token yang sudah dinonaktifkan tidak boleh digunakan untuk retry.
- Jika FCM mengembalikan error permanen yang menunjukkan token tidak valid atau tidak terdaftar, backend menonaktifkan token terkait.
- Worker harus menghentikan delivery apabila perangkat atau token tidak lagi memenuhi syarat pengiriman.
- Request FCM yang sudah berjalan ketika perangkat direvoke tidak dapat ditarik kembali. Namun, tidak boleh ada percobaan pengiriman baru setelah pencabutan terdeteksi.

**Pemisahan mekanisme delivery:**

- `notification_deliveries` digunakan untuk mencatat dan menjalankan pengiriman push notification generik lintas fitur selain Signals.
- Pengiriman push Signals secara khusus menggunakan `signal_deliveries`.
- Notifikasi `signal_received` dan `signal_expired` tetap dibuat dan disimpan dalam Notification Center melalui tabel `notifications`.
- Pembuatan notifikasi Signals tidak boleh menghasilkan record delivery pada `notification_deliveries`.
- Setiap pengiriman push harus diproses melalui tepat satu mekanisme delivery sesuai domain fiturnya.
- Kedua mekanisme dapat menggunakan infrastruktur FCM dan background worker yang sama, tetapi masing-masing harus mempertahankan record, kebijakan retry, dan lifecycle delivery sendiri.

### 7.11 Realtime Synchronization

Perubahan Notification Center dapat disinkronkan menggunakan mekanisme realtime Ours apabila koneksi tersedia.

Contoh event:

- `notification.created`
- `notification.read`
- `notification.unread_count.updated`

Contoh payload event:

```json
{
  "event": "notification.created",
  "data": {
    "notification_id": "<notification_id>",
    "type": "signal_received",
    "recipient_role": "aya",
    "created_at": "<ISO-8601 timestamp>"
  }
}
```

Ketentuan:

- Event realtime hanya dikirim kepada koneksi yang terautentikasi untuk role penerima.
- Event tidak menggantikan record Notification Center.
- Jika koneksi realtime terputus, aplikasi mengambil ulang data melalui REST API.
- Aplikasi tidak boleh menganggap event realtime sebagai satu-satunya sumber kebenaran.
- Event tidak boleh memuat isi resource privat yang tidak diperlukan.

### 7.12 UI Responsibilities

API hanya menyediakan data, status, dan event yang diperlukan aplikasi.

Perilaku UI berikut merupakan tanggung jawab Android:

- Ikon notifikasi berbentuk lonceng.
- Badge angka rounded pada ikon Home.
- Animasi lonceng seperti berbunyi ketika notifikasi baru diterima.
- Shared-element transition dari ikon notifikasi ke halaman Notification Center.
- Animasi listing yang smooth ketika daftar notifikasi ditampilkan.
- Penanda visual untuk status unread dan read.
- Pembaruan badge setelah notifikasi dibaca.
- Navigasi ke resource terkait apabila `reference` tersedia.

Animasi tidak dijalankan oleh backend dan tidak menjadi bagian dari payload API.

## 8. Our Chats

### 8.1 Overview

Our Chats menyimpan arsip percakapan WhatsApp yang diimpor, bukan menyediakan layanan realtime messaging.

Sumber data:

1. Import arsip WhatsApp format TXT.
2. Input salinan chat yang ditempel langsung oleh pengguna.

Ketentuan:

- Parsing dilakukan di backend.
- Setiap pesan individual disimpan sebagai satu record PostgreSQL.
- Media disimpan di MinIO.
- Proses import harus idempotent.
- Pengirim pesan harus dipetakan ke username WhatsApp Aya atau Sakha sebelum import dikirim.

### 8.2 Import Limits

| Jenis | Batas |
|---|---:|
| Arsip TXT | 10 MB |
| Attachment/media individual | 50 MB |

### 8.3 Chats Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/chats` | Mengambil daftar percakapan. |
| GET | `/chats/{chat_id}` | Mengambil detail percakapan. |
| GET | `/chats/{chat_id}/messages` | Mengambil pesan. |
| POST | `/chats/imports` | Mengirim arsip atau salinan chat. |
| GET | `/chats/imports/{import_id}` | Mengambil status import. |

### 8.4 Sender Username Mapping

Sebelum mengirim arsip atau salinan chat, pengguna wajib mengisi:

| Field | Keterangan |
|---|---|
| `aya_username` | Nama pengirim WhatsApp yang mewakili Aya. |
| `sakha_username` | Nama pengirim WhatsApp yang mewakili Sakha. |

Contoh:

```json
{
  "aya_username": "Aya",
  "sakha_username": "Saka"
}
```

Ketentuan:

- Kedua field wajib diisi.
- Nilai harus sesuai nama pengirim pada arsip.
- Pemetaan harus eksplisit.
- Backend tidak boleh menebak identitas pengirim berdasarkan urutan pesan.
- Pengirim yang tidak cocok dengan pemetaan tidak boleh otomatis dianggap sebagai Aya atau Sakha.
- Pemetaan username merupakan metadata import, bukan identitas akun Ours.

### 8.5 Import Source Types

| `source_type` | Keterangan |
|---|---|
| `file` | Arsip WhatsApp TXT. |
| `text` | Salinan chat yang ditempelkan pengguna. |

Keduanya menggunakan proses parsing backend yang sama.

### 8.6 Import TXT Request

`POST /api/v1/ours/chats/imports`

Request menggunakan `multipart/form-data`.

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `source_type` | String | Ya | `file`. |
| `file` | File | Ya | Arsip TXT. |
| `aya_username` | String | Ya | Identitas pengirim Aya. |
| `sakha_username` | String | Ya | Identitas pengirim Sakha. |
| `conversation_name` | String | Tidak | Nama percakapan. |
| `metadata` | JSON | Tidak | Metadata tambahan. |

### 8.7 Pasted Chat Request

`POST /api/v1/ours/chats/imports`

Request menggunakan JSON.

```json
{
  "source_type": "text",
  "chat_text": "12/12/2026, 10:00 - Saka: Halo Aya\n12/12/2026, 10:01 - Aya: Halo!",
  "aya_username": "Aya",
  "sakha_username": "Saka",
  "conversation_name": "WhatsApp Chat"
}
```

### 8.8 Server-side Parsing

Alur penerimaan import:

1. Pengguna memilih import file atau input teks.
2. Pengguna mengisi kedua username.
3. Aplikasi mengirim sumber dan pemetaan username.
4. Backend memvalidasi format, ukuran, dan metadata sumber.
5. Backend menyimpan sumber import secara durable agar tetap tersedia setelah request selesai.
6. Backend membuat record import dengan status `queued`.
7. Backend mengembalikan `import_id` dan status awal kepada aplikasi.

Alur pemrosesan asynchronous:

1. Worker mengambil pekerjaan import yang memenuhi syarat melalui mekanisme claim dan lease.
2. Worker membaca sumber import yang telah disimpan secara durable.
3. Worker memecah percakapan menjadi pesan individual.
4. Worker mengidentifikasi pengirim.
5. Worker memetakan pengirim kepada role.
6. Worker menormalisasi timestamp, konten, dan metadata.
7. Worker memeriksa duplikasi.
8. Worker menyimpan pesan secara bertahap menggunakan batch.
9. Worker menyimpan attachment yang didukung ke MinIO.
10. Worker memperbarui checkpoint dan ringkasan hasil setiap batch.
11. Worker menetapkan status akhir import setelah seluruh pemrosesan selesai.

Mekanisme penyimpanan durable untuk sumber import dan lifecycle penyimpanannya masih perlu ditetapkan. Worker tidak boleh bergantung pada request body atau temporary file yang hanya tersedia selama request HTTP berlangsung.

### 8.9 Message Record

Contoh representasi:

```json
{
  "message_id": "<message_id>",
  "chat_id": "<chat_id>",
  "sender_role": "sakha",
  "sender_username": "Saka",
  "content": "Halo Aya",
  "message_type": "text",
  "sent_at": "2026-12-12T10:00:00+07:00",
  "metadata": {}
}
```

Satu pesan yang berhasil diparsing menjadi satu record tersendiri.

Status Starred Messages tidak menjadi bagian dari data sumber pesan hasil import. Informasi tersebut dikelola sebagai metadata terpisah oleh Ours dan tidak boleh mengubah isi, pengirim, atau timestamp pesan asli.

### 8.10 Duplicate Detection

Proses import menggunakan pemeriksaan duplikasi pada tingkat arsip dan pesan.

Strategi:

- SHA-256 untuk mengenali arsip identik.
- Identitas pesan deterministik untuk mengenali pesan yang sudah pernah diimpor.
- Unique constraint untuk mencegah duplikasi akibat request berulang.

Hash arsip saja tidak cukup untuk menjamin deduplikasi karena dua file export dapat berbeda secara biner meskipun berisi pesan yang sama.

### 8.11 Import Status

| Status | Keterangan |
|---|---|
| `queued` | Menunggu diproses. |
| `processing` | Sedang diproses. |
| `completed` | Seluruh proses berhasil. |
| `completed_with_errors` | Selesai dengan sebagian item gagal atau dilewati. |
| `failed` | Gagal secara keseluruhan. |

### 8.12 Import Result

Response awal:

```json
{
  "data": {
    "import_id": "<import_id>",
    "status": "queued"
  }
}
```

Status import diperiksa melalui:

`GET /api/v1/ours/chats/imports/{import_id}`

Contoh:

```json
{
  "data": {
    "import_id": "<import_id>",
    "status": "completed_with_errors",
    "summary": {
      "total": 1200,
      "inserted": 1100,
      "duplicates": 80,
      "skipped": 15,
      "failed": 5
    },
    "errors": [
      {
        "item": 15,
        "code": "UNSUPPORTED_ATTACHMENT",
        "message": "Attachment type is not supported."
      }
    ]
  }
}
```

Detail internal parser, query database, dan stack trace tidak boleh dikirim kepada klien.

### 8.13 Message Pagination

Tampilan awal mengambil 50 pesan terbaru.

Ketika pengguna menggulir ke atas dan mendekati sekitar setengah area data yang telah dimuat, aplikasi mengambil 50 pesan yang lebih lama.

Request:

`GET /api/v1/ours/chats/{chat_id}/messages?limit=50&before=<cursor>`

Ketentuan:

- Cursor pagination.
- Urutan data konsisten.
- Posisi scroll dipertahankan.
- Data yang sudah dimuat dapat digunakan dari cache selama masih valid.

Ketentuan konsistensi pagination:

- Pengurutan pesan menggunakan `message_timestamp` secara descending.
- Jika beberapa pesan memiliki `message_timestamp` yang sama, pengurutan menggunakan `id` sebagai tie-breaker yang stabil.
- Cursor harus merepresentasikan posisi terakhir berdasarkan kombinasi nilai pengurutan tersebut.
- Cursor dibuat dan divalidasi oleh backend. Client tidak boleh membentuk cursor sendiri.
- Pagination harus tetap konsisten ketika beberapa pesan memiliki timestamp identik.
- Penggabungan hasil beberapa halaman tidak boleh menghasilkan pesan duplikat atau melewatkan pesan yang seharusnya tersedia.

### 8.14 Starred Messages

Starred Messages merupakan metadata tambahan yang dikelola Ours untuk menandai pesan tertentu.

Ketentuan:

- Pengguna dapat menandai dan membatalkan tanda bintang pada pesan yang valid.
- Perubahan status tidak mengubah isi pesan asli.
- `message_timestamp`, `sender_role`, dan konten pesan tidak boleh berubah akibat operasi Starred Messages.
- Status harus tetap tersedia setelah aplikasi ditutup atau dibuka kembali.
- Status bintang tidak boleh disimpulkan dari isi teks pesan.
- Metadata sumber dari arsip WhatsApp dapat dievaluasi secara terpisah dan tidak otomatis menjadi status Starred Messages Ours.
- Kepemilikan Starred Messages bersifat role-separated.
- Starred Messages milik Sakha hanya dapat dilihat dan dikelola melalui role Sakha. Hal yang sama berlaku untuk role Aya.
- Satu pesan sumber dapat ditandai secara independen oleh kedua role.
- Metadata Starred Messages disimpan sebagai entitas terpisah dari pesan sumber, dengan konsep tabel `chat_message_stars`.

Kontrak endpoint, constraint database final, dan penanganan metadata starred dari arsip WhatsApp masih menunggu spesifikasi implementasi.

### 8.15 Realtime Messaging

Our Chats bukan layanan realtime messaging. Import arsip dan pembacaan pesan dilakukan melalui REST API.

## 9. Signals

### 9.1 Overview

Signals merupakan mekanisme pengiriman sinyal kepada role tertentu.

Routing perangkat menggunakan `owner_role` dan `is_primary`, bukan active role.

**Confirmed: hanya primary device aktif milik `target_role` yang menjadi target pengiriman Signals.**

Ketentuan:

- Setiap role memiliki satu primary device aktif.
- Perangkat secondary tidak menerima push Signals.
- Jika primary device tidak tersedia, pembuatan Signals ditolak.
- Backend tidak boleh otomatis mengalihkan pengiriman ke perangkat secondary.
- Setiap Signals memiliki masa aktif 24 jam.
- Status Signals adalah `active`, `seen`, dan `expired`.

### 9.2 Signals Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/signals` | Mengirim Signal kepada role tujuan. |
| GET | `/signals` | Mengambil daftar Signals untuk role aktif. |
| GET | `/signals/{signal_id}` | Mengambil detail Signal. |
| POST | `/signals/{signal_id}/seen` | Menandai Signal telah dilihat. |

Tidak tersedia endpoint untuk menghapus atau mengarsipkan Signals secara manual.

### 9.3 Signal Types and Payload

`type` menggunakan identifier yang ditetapkan backend. Klien hanya boleh mengirim jenis Signals yang telah didukung.

Jenis awal:

| Type | Keterangan | Payload |
|---|---|---|
| `simple` | Sinyal sederhana tanpa data tambahan. | `{}` |
| `preset` | Sinyal dengan preset yang telah disediakan aplikasi. | `preset_id` |
| `custom` | Sinyal dengan pesan pendek yang telah divalidasi. | `message` |

Struktur payload:

**Simple**

```json
{
  "type": "simple",
  "payload": {}
}
```

**Preset**

```json
{
  "type": "preset",
  "payload": {
    "preset_id": "miss_you"
  }
}
```

**Custom**

```json
{
  "type": "custom",
  "payload": {
    "message": "Aku sedang memikirkanmu."
  }
}
```

Ketentuan:

- Backend memvalidasi `type` dan struktur payload.
- `preset_id` harus berasal dari daftar preset yang diizinkan.
- `message` memiliki batas panjang dan validasi konten yang ditentukan backend.
- Payload tidak boleh berisi token, credential, atau informasi sensitif yang tidak diperlukan.
- Klien tidak dapat mengatur `created_by_role` secara bebas.
- `created_by_role` diambil dari role session terautentikasi.

Jenis dan preset tambahan dapat dikembangkan tanpa mengubah mekanisme dasar Signals.

### 9.4 Send Signal Request

`POST /api/v1/ours/signals`

Contoh:

```json
{
  "target_role": "aya",
  "type": "preset",
  "payload": {
    "preset_id": "miss_you"
  }
}
```

Backend melakukan validasi:

1. Memeriksa session dan role pengirim.
2. Memastikan `target_role` berbeda dari role pengirim.
3. Memvalidasi jenis dan payload Signals.
4. Mencari primary device aktif dengan `owner_role` yang sama dengan `target_role`.
5. Memastikan primary device memiliki token FCM aktif.
6. Jika primary device tidak tersedia, request ditolak.
7. Jika valid, backend membuat record Signals.
8. Backend membuat delivery record untuk primary device.
9. Backend membuat notifikasi `signal_received` untuk role penerima.
10. Backend menjadwalkan pengiriman push notification.

Pengecekan primary device dan pembuatan Signals harus dilakukan secara konsisten agar tidak terjadi kondisi ketika Signals dibuat tanpa target delivery yang valid.

**Contoh response:**

```json
{
  "data": {
    "signal_id": "<signal_id>",
    "created_by_role": "sakha",
    "target_role": "aya",
    "type": "preset",
    "status": "active",
    "created_at": "<ISO-8601 timestamp>",
    "expires_at": "<ISO-8601 timestamp>"
  }
}
```

### 9.5 Primary Device Routing

Backend memilih target menggunakan:

- `owner_role = target_role`
- `is_primary = true`
- `status = active`

Ketentuan:

- Hanya satu perangkat utama yang ditargetkan.
- Perangkat secondary tidak menjadi target.
- Active role perangkat tidak memengaruhi routing.
- Perangkat revoked tidak boleh menerima Signal.
- Perubahan primary device setelah Signals dibuat tidak mengubah target delivery Signals tersebut.
- Jika primary device dicabut setelah Signals dibuat, delivery yang sudah ada tidak otomatis dialihkan ke perangkat lain.

Jika tidak ada primary device aktif saat request dibuat, backend mengembalikan error:

```json
{
  "error": {
    "code": "SIGNAL_PRIMARY_DEVICE_UNAVAILABLE",
    "message": "Perangkat utama penerima tidak tersedia.",
    "details": null,
    "request_id": "<request_id>"
  }
}
```

HTTP status yang disarankan: `409 Conflict`.

Tidak ada record Signals yang dibuat pada kondisi tersebut.

### 9.6 Signal Expiry

Setiap Signals berlaku selama 24 jam sejak `created_at`.

`expires_at` dihitung oleh backend:

`expires_at = created_at + 24 hours`

Ketentuan:

- Klien tidak menentukan masa berlaku.
- Backend menjadi sumber kebenaran expiry.
- Setelah melewati `expires_at`, Signals dianggap kedaluwarsa.
- Worker memperbarui status menjadi `expired`.
- Signals yang sudah kedaluwarsa tidak dapat dilihat sebagai Signals aktif.
- Record Signals tetap dipertahankan sebagai riwayat.
- Status `expired` tidak dapat dikembalikan menjadi `active` atau `seen`.
- Operasi baca juga harus memeriksa `expires_at`, bukan hanya menunggu worker.

### 9.7 Signal Seen

**Request:**

`POST /api/v1/ours/signals/{signal_id}/seen`

Backend memastikan:

- Signal tersedia untuk role aktif.
- Role aktif merupakan `target_role`.
- Signals belum kedaluwarsa.
- Status Signals masih memungkinkan ditandai sebagai `seen`.

**Response:**

```json
{
  "data": {
    "signal_id": "<signal_id>",
    "status": "seen",
    "seen_at": "<ISO-8601 timestamp>"
  }
}
```

Ketentuan:

- Status `seen` berlaku pada tingkat role.
- Perangkat lain dengan session role penerima yang sama akan melihat status `seen`.
- Status delivery FCM tidak menentukan status `seen`.
- Jika Signals sudah melewati expiry, backend harus memperlakukannya sebagai `expired`, bukan `seen`.

Akses Signals tidak dibatasi hanya untuk primary device.

Perangkat secondary tetap dapat mengambil daftar dan detail Signals serta menandai Signals sebagai `seen`, selama perangkat memiliki session role penerima yang valid dan memenuhi pemeriksaan otorisasi backend.

Status `seen` tetap berlaku pada tingkat role dan tersinkronisasi ke seluruh perangkat yang memiliki akses ke role tersebut.

### 9.8 Signal Delivery and Retry

Setiap Signals memiliki satu delivery record untuk primary device tujuan.

Status delivery:

- `pending`
- `accepted`
- `failed`

FCM menerima permintaan pengiriman bukan bukti bahwa pengguna telah melihat notifikasi.

Batas retry adalah lima percobaan keseluruhan:

| Percobaan | Jadwal |
|---|---|
| 1 | Segera setelah Signals dibuat. |
| 2 | 30 detik setelah kegagalan sebelumnya. |
| 3 | 2 menit setelah kegagalan sebelumnya. |
| 4 | 5 menit setelah kegagalan sebelumnya. |
| 5 | 10 menit setelah kegagalan sebelumnya. |

Ketentuan:

- Percobaan awal dihitung sebagai percobaan pertama.
- Retry hanya dilakukan untuk error sementara.
- Error permanen seperti token FCM invalid tidak dicoba ulang.
- Token invalid harus dinonaktifkan.
- Retry memperbarui delivery record yang sama.
- Retry dihentikan setelah Signals kedaluwarsa.
- Satu kegagalan tidak boleh menghentikan delivery Signals lain.
- Worker harus aman terhadap proses berulang dan restart.

### 9.9 Push Notification Payload

Push notification Signals menggunakan body netral:

`Ada sinyal baru.`

Contoh payload data:

```json
{
  "schema_version": "1",
  "type": "signal_received",
  "notification_id": "<notification_id>",
  "resource_type": "signal",
  "resource_id": "<signal_id>"
}
```

Payload FCM tidak boleh membawa isi privat Signals yang tidak diperlukan.

Aplikasi mengambil detail Signals melalui API setelah melakukan autentikasi dan otorisasi.

### 9.10 Notification Center Integration

Saat Signals dibuat, backend membuat satu notifikasi `signal_received` untuk `target_role`.

Saat Signals kedaluwarsa, backend membuat dua notifikasi `signal_expired`:

1. Untuk `created_by_role`.
2. Untuk `target_role`.

Contoh jika Sakha mengirim Signals kepada Aya:

**Notification Center Sakha**

`Sinyal yang kamu kirim kepada Aya telah kedaluwarsa.`

**Notification Center Aya**

`Sinyal dari Sakha telah kedaluwarsa.`

Ketentuan:

- Identitas pengirim ditentukan berdasarkan `created_by_role`.
- Backend tidak boleh menebak identitas pengirim berdasarkan isi pesan.
- Kedua notifikasi harus dibuat satu kali untuk masing-masing role.
- Proses expiry harus idempotent.
- Kegagalan push expiry tidak boleh membatalkan notifikasi internal.
- Kedua notifikasi tetap menjadi riwayat Notification Center.

### 9.11 Worker Responsibilities

Worker menangani lifecycle Signals dan delivery push khusus Signals.

Tanggung jawab:

- Pemeriksaan Signals yang melewati `expires_at`.
- Perubahan status Signals menjadi `expired`.
- Pembuatan notifikasi expiry untuk kedua role.
- Pengiriman awal push Signals melalui `signal_deliveries`.
- Retry delivery Signals yang memenuhi syarat.
- Penghentian retry setelah expiry.
- Pembaruan status dan informasi percobaan pada delivery record yang sama.

Worker dapat berjalan dalam infrastruktur background worker yang digunakan fitur Ours lainnya. Namun, pemrosesan delivery Signals harus tetap menggunakan `signal_deliveries`, bukan `notification_deliveries`.

Ketentuan:

- Worker tidak boleh memproses satu event Signals melalui kedua mekanisme delivery.
- Kebijakan retry Signals mengikuti bagian `9.8 Signal Delivery and Retry`.
- Pengiriman push generik untuk fitur selain Signals mengikuti bagian `7.10 Push Notification Delivery`.
- Setiap proses harus aman terhadap eksekusi berulang, restart worker, dan beberapa worker yang berjalan bersamaan.
- Worker menggunakan waktu dan status database sebagai sumber kebenaran.

Detail implementasi worker tidak mengubah kontrak API di atas.

## 10. Whereabouts

### 10.1 Overview

Whereabouts menyediakan fitur permintaan dan pemantauan lokasi perangkat.

Karakteristik:

- Nama fitur yang ditampilkan kepada pengguna adalah **Jejak**. Identifier internal API tetap menggunakan `whereabouts`.
- Tracking bersifat on-demand dan dimulai melalui permintaan dari pengguna.
- Perangkat target ditentukan berdasarkan `owner_role`, bukan `is_primary` atau active role.
- Jika hanya ada satu perangkat aktif yang memenuhi role tujuan, perangkat dapat dipilih otomatis.
- Jika terdapat beberapa perangkat aktif yang memenuhi role tujuan, peminta harus memilih salah satunya.
- Satu sesi tracking hanya menggunakan satu perangkat target.
- GPS atau fused location menjadi sumber lokasi utama.
- Jika target offline atau tidak dapat memberikan lokasi, backend tidak boleh menganggap lokasi lama sebagai update terbaru.

### 10.2 Device Selection

Pemilihan perangkat target didasarkan pada `owner_role` yang sesuai dengan role tujuan.

Backend menggunakan:

- `device_id`
- `installation_id`
- Metadata perangkat
- `owner_role`
- Status perangkat
- Status session dan kelayakan perangkat menerima permintaan lokasi

Ketentuan:

- `owner_role` bersifat tetap dan tidak berubah ketika perangkat berganti active role.
- Perangkat yang sedang menggunakan role Sakha tetap dapat menjadi target untuk role pemilik perangkatnya, yaitu Sakha atau Aya sesuai `owner_role`.
- Perangkat revoked atau tidak aktif tidak boleh ditawarkan sebagai target.
- Jika hanya terdapat satu perangkat yang memenuhi syarat, perangkat dapat dipilih otomatis.
- Jika terdapat lebih dari satu perangkat yang memenuhi syarat, aplikasi meminta pengguna memilih perangkat.
- Informasi pembeda perangkat dapat mencakup label, manufacturer, dan model.
- Satu permintaan hanya dapat menetapkan satu perangkat target.
- Pemilihan perangkat Jejak tidak menggunakan primary device. Aturan primary device tetap berlaku secara terpisah untuk routing push Signals.

### 10.3 Latest Location

`latest_locations` menyimpan satu representasi lokasi terbaru untuk perangkat atau sesi yang bersangkutan.

Ketentuan:

- Setiap update lokasi yang valid memperbarui data lokasi terbaru.
- Data sebelumnya pada resource lokasi terbaru dapat ditimpa oleh update yang lebih baru.
- Data ini digunakan untuk menampilkan posisi terkini selama sesi tracking.
- Data ini bukan riwayat perjalanan dan bukan tempat penyimpanan lokasi yang sengaja disimpan pengguna.
- Pembaruan `latest_locations` tidak mengubah record pada `saved_location_history`.

### 10.4 Location History

Riwayat lokasi tersimpan dibuat ketika pengguna secara eksplisit memilih tindakan:

`Simpan lokasi`

Penyimpanan dilakukan ketika sesi tracking masih aktif. Aplikasi meminta pengguna memberikan nama untuk lokasi yang akan disimpan sebelum mengirim permintaan penyimpanan kepada backend.

Setiap tindakan Simpan lokasi membuat satu record baru pada `saved_location_history`.

Data yang disimpan dapat mencakup:

- Nama lokasi.
- Koordinat latitude dan longitude.
- Timestamp pengambilan lokasi.
- Accuracy.
- Source lokasi.
- Referensi tracking session.
- Role yang melakukan penyimpanan (`saved_by_role`).

Ketentuan:

- Backend mengambil satu titik lokasi terbaru yang telah divalidasi dari sesi tracking terkait.
- Klien tidak boleh mengirim koordinat bebas untuk menentukan lokasi yang disimpan.
- Setiap penyimpanan menghasilkan snapshot koordinat baru yang tidak berubah ketika `latest_locations` diperbarui.
- Pengguna dapat menyimpan banyak lokasi. Penyimpanan baru tidak menimpa record lokasi yang telah disimpan sebelumnya.
- Riwayat tidak dibuat otomatis dari update lokasi biasa.
- Setiap record terikat pada `saved_by_role`.
- Role lain tidak otomatis memperoleh akses terhadap riwayat tersebut.
- Backend memvalidasi hak akses pada setiap operasi baca, detail, hide, dan restore.
- Jika lokasi terbaru tidak tersedia, tidak valid, atau terlalu lama, backend harus menolak atau menunda penyimpanan.
- Batas usia maksimum lokasi yang dapat disimpan ditetapkan pada implementasi.
- Seluruh record disimpan di PostgreSQL.
- Pada rancangan awal, tidak ada penghapusan otomatis berdasarkan umur.
- Retensi jangka panjang dan kebijakan penghapusan permanen masih mengikuti keputusan kebijakan data Ours.
- Menyembunyikan riwayat tidak berarti menghapus data permanen dari database.
- Pengguna dapat membuka koordinat lokasi tersimpan melalui Google Maps.

### 10.5 Tracking Update Policy

Selama sesi tracking aktif:

- Perangkat mengirim update ketika terjadi perubahan jarak yang bermakna.
- Update berkala juga ditargetkan setiap 3–5 detik.
- Pengiriman tunduk pada batasan Android background execution, jaringan, dan baterai.

Interval tersebut merupakan target perilaku produk, bukan jaminan setiap update diterima backend pada interval yang sama.

Masa berlaku awal permintaan lokasi selama lima menit bukan batas durasi sesi tracking yang sudah berhasil dimulai.

### 10.6 Whereabouts Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| PATCH | `/whereabouts/history/{history_id}/hide` | Menyembunyikan riwayat dari tampilan pengguna tanpa menghapus data permanen. |
| POST | `/whereabouts/history/{history_id}/restore` | Mengembalikan riwayat yang sebelumnya disembunyikan. |
| POST | `/whereabouts/requests` | Membuat permintaan lokasi. |
| GET | `/whereabouts/requests/{request_id}` | Mengambil status permintaan. |
| POST | `/whereabouts/sessions` | Memulai sesi tracking. |
| GET | `/whereabouts/sessions/{session_id}` | Mengambil status sesi. |
| POST | `/whereabouts/sessions/{session_id}/stop` | Menghentikan sesi tracking. |
| POST | `/whereabouts/locations` | Mengirim update lokasi. |
| GET | `/whereabouts/devices/{device_id}/latest` | Mengambil lokasi terbaru. |
| POST | `/whereabouts/history` | Menyimpan lokasi ke riwayat. |
| GET | `/whereabouts/history` | Mengambil riwayat yang diizinkan. |

Ketentuan tambahan:

- `POST /whereabouts/requests` membuat permintaan lokasi dengan masa berlaku awal lima menit.
- Permintaan yang belum berhasil diterima dan dimulai oleh perangkat target setelah masa berlaku tersebut tidak dapat digunakan untuk memulai sesi.
- Setelah sesi berhasil dimulai, masa berlaku awal permintaan tidak menjadi batas durasi sesi tracking.
- `POST /whereabouts/sessions/{session_id}/stop` menghentikan sesi yang bersangkutan.
- Penghentian sesi harus tercermin pada backend dan diteruskan kepada perangkat target agar proses pengambilan lokasi dihentikan.
- Perangkat target juga wajib menghentikan proses tracking ketika mendeteksi session tidak lagi valid.

#### 10.6.1 Create Tracking Request

`POST /api/v1/ours/whereabouts/requests`

Backend menentukan role peminta dari session terautentikasi. Klien tidak boleh menentukan `requested_by_role` secara bebas.

Contoh request:

```json
{
  "target_role": "aya",
  "target_device_id": "<device_id>"
}
```

Ketentuan:
- target_role wajib menunjukkan role yang perangkatnya akan diminta memberikan lokasi.
- target_device_id digunakan ketika peminta memilih perangkat tertentu.
- Jika hanya ada satu perangkat aktif yang memenuhi syarat, backend dapat menetapkannya secara otomatis.
- Jika terdapat beberapa perangkat dan tidak ada target yang dipilih, backend harus mengembalikan daftar perangkat yang memenuhi syarat agar aplikasi dapat meminta pilihan pengguna.
- Backend tetap memvalidasi owner_role, status perangkat, dan kelayakan session sebelum membuat permintaan.
- Permintaan memiliki expires_at lima menit sejak dibuat.
Contoh response ketika permintaan berhasil dibuat:

```json
{
  "data": {
    "request_id": "<request_id>",
    "requested_by_role": "sakha",
    "target_role": "aya",
    "target_device_id": "<device_id>",
    "status": "pending",
    "created_at": "<ISO-8601 timestamp>",
    "expires_at": "<ISO-8601 timestamp>"
  }
}
```

Status permintaan menggunakan identifier berikut:

| Status | Keterangan |
|---|---|
| `pending` | Permintaan menunggu respons perangkat target. |
| `fulfilled` | Permintaan berhasil dipenuhi dan sesi tracking dimulai. |
| `unavailable` | Perangkat target tidak dapat memenuhi permintaan. |
| `expired` | Permintaan melewati batas waktu berlaku. |
| `failed` | Permintaan gagal diproses karena kesalahan. |
| `cancelled` | Permintaan dibatalkan sebelum berhasil dipenuhi. |

Status harus menggunakan identifier yang konsisten dengan dokumentasi Data Model.

Pemetaan respons penolakan eksplisit dari perangkat target terhadap status akhir masih perlu ditetapkan pada implementasi.

### 10.7 Location Payload

`POST /api/v1/ours/whereabouts/locations`

```json
{
  "tracking_session_id": "<tracking_session_id>",
  "sequence_number": 11,
  "latitude": -6.200000,
  "longitude": 106.816666,
  "accuracy": 12.5,
  "altitude": null,
  "speed": null,
  "heading": null,
  "source": "gps",
  "recorded_at": "<ISO-8601 timestamp>"
}
```

Ketentuan `sequence_number`:

- Setiap tracking session memiliki urutan update lokasi sendiri.
- Android menghasilkan nomor urut yang meningkat secara monoton untuk setiap update dalam sesi tersebut.
- Nomor urut harus tetap konsisten ketika aplikasi melakukan retry terhadap update yang sama.
- Backend membandingkan nomor urut dengan `last_location_sequence` pada tracking session.
- Update hanya diterima apabila nomor urut lebih besar daripada nomor terakhir yang berhasil diterima.
- Update duplikat atau terlambat tidak boleh mengubah `latest_locations`.
- Pemeriksaan nomor urut, pembaruan `last_location_sequence`, dan penyimpanan `latest_locations` harus dilakukan secara atomik.

`recorded_at` merupakan waktu pengambilan lokasi oleh perangkat. Backend tetap mencatat waktu penerimaan data.

### 10.8 Save Location History

`POST /api/v1/ours/whereabouts/history`

Endpoint digunakan untuk menyimpan satu snapshot lokasi dari sesi tracking yang sedang aktif.

Contoh request:

```json
{
  "name": "Kampung Sakha",
  "tracking_session_id": "<tracking_session_id>"
}
```

Ketentuan:
- Penyimpanan dilakukan setelah pengguna mengonfirmasi tindakan Simpan lokasi di aplikasi.
- Nama lokasi wajib diberikan.
- session_id harus mengacu pada sesi tracking aktif yang valid.
- Backend menentukan role penyimpan berdasarkan session terautentikasi dan tidak mempercayai identitas pemilik dari klien.
- Backend mengambil satu titik lokasi terbaru yang telah divalidasi dari sesi terkait.
- Klien tidak mengirim latitude dan longitude sebagai sumber kebenaran lokasi yang akan disimpan.
- Backend memeriksa validitas dan usia data lokasi sebelum menyimpan.
- Jika tidak tersedia lokasi yang memenuhi ketentuan, penyimpanan ditolak atau ditunda.
- Data yang disimpan mencakup nama, koordinat, timestamp pengambilan lokasi, accuracy dan source jika tersedia, referensi session, serta saved_by_role.
- Setiap request penyimpanan yang berhasil membuat satu record baru pada saved_location_history.
- Penyimpanan baru tidak memperbarui atau menimpa record lokasi tersimpan sebelumnya.
- Snapshot yang sudah tersimpan tidak berubah ketika latest_locations menerima pembaruan.
- Penyimpanan dilakukan pada PostgreSQL dan tidak hanya pada penyimpanan lokal perangkat.
- Batas usia maksimum lokasi yang dapat disimpan ditetapkan pada implementasi.
Backend menjadi sumber kebenaran untuk pemilihan koordinat, validasi, dan kepemilikan lokasi tersimpan.

### 10.9 Location History Access

Akses riwayat lokasi menggunakan role dari session terautentikasi.

Backend wajib:

- Mengambil daftar riwayat berdasarkan `saved_by_role` milik session aktif.
- Memeriksa `saved_by_role` sebelum mengembalikan detail riwayat.
- Menolak akses lintas role yang tidak diizinkan.
- Mempertahankan seluruh record ketika riwayat disembunyikan.
- Memvalidasi hak akses sebelum operasi hide dan restore.
- Tidak mengubah koordinat snapshot ketika `latest_locations` menerima update baru.
- Menyediakan koordinat yang diperlukan aplikasi untuk membuka lokasi melalui Google Maps.

Setiap lokasi tersimpan merupakan record independen. Pengguna dapat memiliki banyak record lokasi tanpa batasan bahwa hanya satu lokasi tersimpan yang boleh dimiliki.

Nama endpoint dan struktur response final untuk daftar, detail, hide, dan restore dapat diselesaikan pada implementasi.

### 10.10 Location Validation

Backend harus:

- Memvalidasi rentang koordinat.
- Memeriksa kepemilikan session.
- Memeriksa status tracking session.
- Memeriksa status perangkat.
- Menangani update terlambat dan duplikasi.
- Memisahkan lokasi terbaru dari riwayat permanen.

Lifecycle tracking session, expiry, dan penanganan perangkat offline diselesaikan pada implementasi.

## 11. Media Access

### 11.1 Overview

Media disimpan pada private object storage MinIO.

Klien tidak boleh mengakses bucket privat secara langsung.

Seluruh akses media harus melalui backend agar autentikasi dan otorisasi dapat diperiksa.

### 11.2 Media Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/media` | Mengunggah media. |
| GET | `/media/{media_id}` | Mengakses atau preview media. |
| GET | `/media/{media_id}/download` | Mengunduh media. |

### 11.3 Upload

Batas ukuran attachment individual adalah 50 MB.

Backend memvalidasi:

- Ukuran file.
- Ekstensi.
- MIME type.
- File signature atau magic bytes.
- Jenis file yang didukung.

MIME type dari klien tidak boleh menjadi satu-satunya dasar validasi.

Object key internal tidak boleh menggunakan nama file pengguna sebagai satu-satunya identitas penyimpanan.

### 11.4 Access and Download

Ketentuan:

- Preview media dilakukan di dalam aplikasi Ours.
- Download media diperbolehkan.
- Media diakses melalui backend.
- MinIO tidak diekspos langsung kepada klien.
- URL resource media yang stabil bukan berarti akses publik.

Setiap request tetap harus melewati autentikasi dan otorisasi backend.

### 11.5 Media Streaming

Backend dapat melakukan streaming file dari MinIO.

Ketentuan:

- Validasi akses sebelum streaming.
- Content-Type sesuai file.
- Content-Disposition untuk download jika diperlukan.
- Range request dapat didukung.
- URL internal MinIO tidak boleh dikirim sebagai URL akses langsung.

## 12. App Updates

### 12.1 Overview

Ours menyediakan informasi pembaruan aplikasi Android melalui endpoint HTTPS.

FCM dapat digunakan untuk memberi tahu aplikasi bahwa pembaruan tersedia. Endpoint update tetap menjadi sumber informasi versi terbaru.

### 12.2 Update Endpoint

`GET /api/v1/ours/app/updates/android`

Informasi yang dapat diberikan:

- Versi aplikasi.
- Version code.
- Version name.
- Ukuran file.
- Informasi rilis.
- URL download.
- Status pembaruan wajib atau opsional.

### 12.3 Update Notification Flow

1. Backend memproses rilis versi baru.
2. Backend mengirim push notification kepada perangkat yang relevan.
3. Aplikasi menerima notifikasi.
4. Aplikasi memanggil endpoint update.
5. Backend mengembalikan informasi versi terbaru.
6. Aplikasi menampilkan informasi pembaruan.

Aplikasi juga dapat memeriksa endpoint ketika startup sebagai fallback.

### 12.4 Update Policy

Detail manifest, distribusi APK, verifikasi integritas file, dan minimum supported version diselesaikan pada implementasi.

## 13. Standard Response Format

### 13.1 Success Response

Respons sukses menggunakan struktur:

```json
{
  "data": {},
  "meta": {}
}
```

`data` berisi resource atau hasil operasi.

`meta` bersifat opsional untuk pagination atau informasi tambahan.

### 13.2 Error Response

Contoh:

```json
{
  "error": {
    "code": "RESOURCE_NOT_FOUND",
    "message": "The requested resource was not found.",
    "details": null,
    "request_id": "<request_id>"
  }
}
```

Ketentuan:

- `code` merupakan kode error stabil.
- `message` merupakan pesan yang aman untuk klien.
- `details` bersifat opsional.
- `request_id` membantu penelusuran masalah.

Stack trace, query database, token, secret, dan detail internal tidak boleh dikirim kepada klien.

## 14. HTTP Status Codes

| Status | Penggunaan |
|---|---|
| 200 | Request berhasil. |
| 201 | Resource berhasil dibuat. |
| 202 | Operasi diterima dan diproses asynchronous. |
| 204 | Operasi berhasil tanpa response body. |
| 400 | Request tidak valid. |
| 401 | Autentikasi tidak valid atau session tidak berlaku. |
| 403 | Tidak memiliki izin. |
| 404 | Resource tidak ditemukan atau tidak tersedia bagi peminta. |
| 409 | Konflik resource atau operasi. |
| 413 | Payload terlalu besar. |
| 415 | Content type tidak didukung. |
| 422 | Data tidak lolos validasi semantik. |
| 429 | Batas request terlampaui. |
| 500 | Kesalahan internal server. |
| 503 | Layanan sementara tidak tersedia. |

`409 Conflict` juga digunakan ketika pembaruan preferensi menggunakan `expected_version` yang sudah tidak sesuai dengan versi terbaru di backend.

Untuk konflik tersebut, response menggunakan error code `PREFERENCES_VERSION_CONFLICT` dan menyertakan preferensi terbaru yang tersimpan di backend pada `details.current_preferences`.

## 15. Pagination, Filtering, and Sorting

Endpoint koleksi dapat menggunakan cursor pagination.

Contoh:

`GET /api/v1/ours/chats/{chat_id}/messages?limit=50&before=<cursor>`

Metadata:

```json
{
  "data": [],
  "meta": {
    "next_cursor": "<next_cursor>",
    "has_more": true
  }
}
```

Ketentuan:

- `limit` memiliki batas maksimum.
- Cursor harus divalidasi.
- Filter dan sorting hanya tersedia jika didukung endpoint.
- Klien tidak boleh mengirim nama kolom database sebagai parameter sorting.
- Urutan data harus konsisten.

Notification Center juga menggunakan cursor pagination dengan urutan terbaru terlebih dahulu.

## 16. Authorization and Security

### 16.1 General Rules

Semua endpoint terproteksi harus:

1. Memvalidasi access token.
2. Memeriksa status session.
3. Memeriksa status perangkat.
4. Memvalidasi role dan kepemilikan resource.
5. Memeriksa hak akses terhadap data.
6. Menolak akses yang tidak diizinkan.

Validasi JWT saja tidak cukup untuk memastikan perangkat masih aktif.

### 16.2 Resource-Level Authorization

Backend tidak boleh hanya mengandalkan identitas role yang dikirim klien.

Hak akses ditentukan dari session tervalidasi dan hubungan resource di sisi server.

**Authorization Preferensi Role**

- Endpoint preferensi menggunakan role yang terikat pada session aktif.
- Backend menentukan akun dan perangkat dari session terautentikasi.
- Klien tidak boleh menentukan atau mengganti pemilik preferensi melalui request body.
- Perangkat hanya dapat membaca dan memperbarui preferensi role yang memiliki session valid pada perangkat tersebut.
- Perubahan preferensi harus divalidasi terhadap status perangkat dan session.
- Backend harus mencegah akses silang terhadap preferensi role lain.

### 16.3 Device Identity Security

- `installation_id` bukan bukti autentikasi.
- Fingerprint bukan bukti autentikasi tunggal.
- Private key Android Keystore tidak boleh dikirim kepada backend.
- Public key digunakan untuk device binding.
- Backend memvalidasi status perangkat dan session.
- Perangkat revoked tidak boleh mengakses resource.
- Kehilangan key tidak boleh otomatis memberikan identitas perangkat baru.

### 16.4 Sensitive Data

- Token tidak boleh dicatat dalam log.
- Token tidak boleh disimpan dalam APK.
- Token tidak boleh dikirim melalui query string.
- FCM token diperlakukan sebagai data sensitif.
- Informasi lokasi hanya diberikan kepada role yang berhak.
- Salinan arsip chat dan isi pesan diperlakukan sebagai data privat.
- Isi Signals tidak boleh dikirim melalui payload FCM jika tidak diperlukan.
- Data notifikasi harus diperiksa berdasarkan `recipient_role`.

### 16.5 Rate Limiting

Rate limiting diterapkan terutama pada:

- Google authentication.
- Refresh token.
- Registrasi perangkat.
- Pergantian role.
- Pengiriman Signals.
- Operasi Notification Center.
- Registrasi FCM token.
- Pembuatan tracking request.
- Update lokasi.
- Operasi import.
- Upload media.
- Akses media.

Batas numerik per endpoint ditetapkan pada implementasi.

## 17. WebSocket and Realtime

REST API tetap menjadi jalur utama operasi data.

WebSocket/Socket.IO dapat digunakan untuk:

- Connection status.
- Realtime signaling.
- Realtime event notification.
- Perubahan status yang membutuhkan pembaruan cepat.
- Sinkronisasi Notification Center.

Contoh event Notification Center:

- `notification.created`
- `notification.read`
- `notification.unread_count.updated`

WebSocket bukan jalur utama pengiriman data lokasi Whereabouts.

Update lokasi tetap menggunakan:

`POST /api/v1/ours/whereabouts/locations`

Ketentuan:

- Koneksi realtime harus terautentikasi.
- Event hanya dikirim kepada role yang berhak.
- Event tidak menggantikan REST API sebagai sumber kebenaran.
- Klien melakukan sinkronisasi ulang melalui REST API setelah reconnect.
- Event dan payload final didokumentasikan lebih rinci pada implementasi realtime.

## 18. Testing Environment

### 18.1 Staging

Pengujian Ours menggunakan environment staging dengan dua perangkat fisik.

Pengujian meliputi:

- Google authentication.
- Registrasi perangkat.
- Device identity.
- Fingerprint.
- Android Keystore.
- Role switching.
- Independent role sessions.
- Primary device routing.
- Notification Center.
- Push notification.
- Signals expiry dan retry.
- Whereabouts tracking.
- Media access.
- Import dan input salinan chat.

### 18.2 Production Roles

Production hanya memiliki dua role:

- `sakha`
- `aya`

Tidak ada role `test` pada production.

### 18.3 Environment Isolation

Data staging dan production harus dipisahkan.

Perangkat staging tidak otomatis menjadi perangkat production.

Token, session, database, dan konfigurasi environment dikelola secara terpisah.

## 19. Implementation Notes

Detail berikut diselesaikan pada tahap implementasi tanpa mengubah keputusan dasar dokumen ini:

| Area | Detail implementasi |
|---|---|
| Authentication | Detail validasi Google token dan allowlist. |
| Devices | Prosedur pemulihan instalasi setelah reinstall. |
| Device Binding | Algoritma key, public key, challenge-response, dan rotasi. |
| Primary Device | Alur administratif untuk penetapan dan penggantian primary device. |
| Sessions | Detail response dan token rotation ketika pergantian role. |
| Preferences | Detail default Appearance dan Color Theme yang digunakan ketika role belum memiliki record preferensi. |
| Preferences | Kebijakan resolusi konflik ketika perubahan offline bertabrakan dengan perubahan dari perangkat lain. |
| Preferences | Detail sinkronisasi lokal, antrean perubahan tertunda, dan pemulihan setelah koneksi kembali tersedia. |
| Token | Absolute lifetime dan idle timeout refresh token. |
| Home | Field dan struktur response Home final. |
| Notifications | Daftar final notification types dan format metadata. |
| Notifications | Kebijakan target perangkat untuk setiap fitur. |
| Notifications | Strategi sinkronisasi unread count dan realtime event. |
| Notifications | Batas pagination dan filter. |
| Notifications | Kebijakan retry push generik lintas fitur. |
| Chats | Detail parser variasi format export WhatsApp. |
| Chats | Algoritma identitas pesan untuk deduplikasi. |
| Chats | Penanganan username yang tidak cocok. |
| Chats | Detail attachment dan error per item. |
| Signals | Daftar final jenis Signals dan preset. |
| Signals | Batas panjang custom message dan validasi payload. |
| Signals | Detail acknowledgement dan error FCM. |
| Signals | Implementasi worker expiry dan retry. |
| Whereabouts | Lifecycle tracking session, expiry, dan offline handling. |
| Whereabouts | Idempotency dan update lokasi terlambat. |
| Media | Daftar MIME type dan format media yang didukung. |
| Media | Range request dan streaming media. |
| App Updates | Struktur manifest dan verifikasi integritas APK. |
| API | Batas rate limit dan pagination per endpoint. |
| Realtime | Event names, payload, autentikasi, dan reconnect policy. |
| Chats | Kontrak endpoint dan constraint database final untuk Starred Messages yang sudah memiliki kepemilikan role-separated. |
| Whereabouts | Format response pemilihan perangkat ketika terdapat beberapa perangkat yang memenuhi syarat. |
| Whereabouts | Detail response ketika permintaan lokasi ditolak secara eksplisit oleh perangkat target. |
| Whereabouts | Detail response penyimpanan, daftar, detail, hide, dan restore riwayat lokasi. |
| Whereabouts | Kebijakan idempotency untuk pembuatan permintaan, penyimpanan riwayat, dan penghentian sesi. |
| Whereabouts | Batas usia maksimum lokasi terbaru yang dapat digunakan untuk Simpan lokasi. |
| Whereabouts | Detail response ketika penyimpanan snapshot lokasi ditolak karena data lokasi tidak valid atau terlalu lama. |



## 20. Related Documentation

Dokumen ini berkaitan dengan:

- `../OURS-PROJECT-OVERVIEW.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-DATA-MODEL.md`
- `OURS-SECURITY.md`
- `../features/OURS-WHEREABOUTS.md`
- `../features/OURS-SIGNALS.md`
- `../features/OURS-UI-UX.md`
- `../features/OURS-LIVE-CHAT.md`
- `../features/OURS-GAMES.md`
- `../features/OURS-MUSIC.md`

Dokumen terkait tidak otomatis berubah ketika `OURS-API.md` diperbarui. Setiap perubahan lintas dokumen harus ditinjau secara terpisah.


## 21. Pesan, Games, dan Music — Kontrak Pengembangan

> Status: rancangan kontrak untuk fitur di luar v0.1.
> Base path: `/api/v1/ours/`.

### 21.1 Pesan

| Method | Path | Fungsi |
|---|---|---|
| GET | `/messages` | Mengambil percakapan dengan pagination |
| POST | `/messages` | Mengirim pesan |
| POST | `/messages/read` | Memperbarui status baca role aktif |

Identitas pengirim berasal dari sesi role. Klien tidak
mengirim identitas pengirim sebagai sumber otorisasi.

Pesan dan Our Chats memiliki endpoint dan penyimpanan
terpisah. Event realtime hanya dikirim kepada peserta
yang berwenang.

### 21.2 Ajakan Games

| Method | Path | Fungsi |
|---|---|---|
| POST | `/games/invitations` | Membuat ajakan |
| GET | `/games/invitations/{id}` | Membaca status ajakan |
| POST | `/games/invitations/{id}/accept` | Menerima |
| POST | `/games/invitations/{id}/decline` | Menolak |
| POST | `/games/invitations/{id}/cancel` | Membatalkan |

Ajakan memiliki status pending, accepted, declined,
expired, atau cancelled.

Backend memvalidasi pengirim, penerima, permainan,
status, dan kedaluwarsa. Penerimaan ajakan dan
pembuatan sesi dilakukan secara atomik agar permintaan
berulang tidak membuat sesi ganda.

Notifikasi membawa referensi ajakan untuk membuka Pesan.
Status terkini selalu diverifikasi melalui backend.

### 21.3 Game Session

| Method | Path | Fungsi |
|---|---|---|
| GET | `/games/sessions/{id}` | Membaca state yang boleh diakses |
| POST | `/games/sessions/{id}/actions` | Mengirim tindakan pemain |

Backend memvalidasi peserta, aturan permainan, giliran,
dan versi state sebelum menerapkan tindakan.
Event realtime menyampaikan perubahan yang telah diterima
server. Informasi tersembunyi tidak dikirim ke lawan.

Mode komputer tidak membutuhkan ajakan kepada role lain.
Detail kontrak per permainan dan reconnect masih TBD.

### 21.4 Music Activity

| Method | Path | Fungsi |
|---|---|---|
| POST | `/music/activity` | Mengirim aktivitas pemutaran role |
| GET | `/music/activity/summary` | Mengambil ringkasan personal |

Playlist dan queue tetap lokal sesuai spesifikasi Music.
Aktivitas yang disinkronkan tidak mencakup file audio
atau path lokal perangkat.

Detail payload, idempotensi, pagination, dan event
realtime ditetapkan sebelum implementasi.

---

**End of Active Documentation — OURS API v1**
