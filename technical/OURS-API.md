# OURS API Documentation

> **Status:** Draft  
> **API Version:** v1  
> **Base URL:** `https://api.skaya.id`  
> **Base Path:** `/api/v1/ours`  
> **Protocol:** HTTPS  
> **Architecture:** REST API + JSON  
> **Backend:** Node.js + Fastify

## 1. Tujuan dan Ruang Lingkup

Dokumen ini mendefinisikan kontrak komunikasi antara aplikasi Ours dan backend API.

Cakupan dokumentasi meliputi:

- Autentikasi Google.
- Registrasi dan pengelolaan perangkat.
- Device identity dan fingerprint.
- Session dan role.
- Informasi utama aplikasi.
- Import arsip WhatsApp melalui Our Chats.
- Signals.
- Whereabouts.
- Upload dan akses media.
- Informasi pembaruan aplikasi Android.

Dokumen ini berfokus pada perilaku API yang terlihat oleh klien, bukan detail implementasi internal backend.

### 1.1 Status Keputusan

Setiap bagian menggunakan penanda berikut:

| Status | Arti |
|---|---|
| Confirmed | Keputusan telah disepakati. |
| Proposed | Rancangan yang diajukan untuk ditinjau. |
| TBD | Belum diputuskan. |

## 2. API Fundamentals

### 2.1 Base URL

**Confirmed:** Semua endpoint REST Ours menggunakan base URL:

`https://api.skaya.id/api/v1/ours`

Contoh endpoint:

`https://api.skaya.id/api/v1/ours/devices`

Seluruh endpoint pada dokumen ini dituliskan menggunakan path relatif terhadap base path tersebut.

### 2.2 Versioning

**Confirmed:** Ours menggunakan URL-based versioning.

Versi API ditempatkan setelah `/api/`:

- `/api/v1/ours/...`
- `/api/v2/ours/...` apabila suatu saat diperlukan versi baru.

Perubahan yang tidak kompatibel dengan klien lama harus dipertimbangkan sebagai perubahan versi API.

Penambahan field opsional atau endpoint baru yang tidak merusak kompatibilitas tidak otomatis membutuhkan versi baru.

### 2.3 HTTP Methods

| Method | Penggunaan |
|---|---|
| GET | Mengambil resource atau informasi. |
| POST | Membuat resource atau menjalankan suatu operasi. |
| PUT | Mengganti representasi resource secara keseluruhan. |
| PATCH | Memperbarui sebagian resource. |
| DELETE | Menghapus resource apabila operasi tersebut memang diizinkan. |

### 2.4 Content Type

Request dan response JSON menggunakan:

`Content-Type: application/json`

Untuk request yang tidak memiliki body, header tersebut tidak wajib.

Upload file dapat menggunakan `multipart/form-data` atau mekanisme binary sesuai kebutuhan endpoint.

### 2.5 Character Encoding

Seluruh data JSON menggunakan UTF-8.

### 2.6 Backend Architecture

Komponen utama yang digunakan:

| Komponen | Teknologi | Fungsi |
|---|---|---|
| API Backend | Node.js + Fastify | Menangani HTTP API dan business logic. |
| Database | PostgreSQL | Menyimpan data terstruktur. |
| Object Storage | MinIO | Menyimpan media dan file secara privat. |
| Push Notification | Firebase Cloud Messaging | Mengirim notifikasi kepada perangkat. |
| Realtime Connection | WebSocket / Socket.IO | Connection status, signaling, dan realtime events. |

REST API menjadi jalur utama operasi data. WebSocket/Socket.IO digunakan untuk kebutuhan realtime tertentu, bukan sebagai jalur utama pengiriman lokasi Whereabouts.

## 3. Authentication

### 3.1 Authentication Mechanism

**Confirmed:** Ours menggunakan Google Sign-In sebagai metode autentikasi awal.

Google ID token hanya digunakan sebagai bukti autentikasi awal. Token tersebut bukan access token untuk mengakses endpoint Ours.

Backend bertanggung jawab untuk:

1. Memvalidasi Google ID token.
2. Memastikan token diterbitkan oleh Google.
3. Memeriksa audience dan masa berlaku token.
4. Mengambil identitas Google berdasarkan `sub`.
5. Memeriksa apakah identitas tersebut termasuk dalam allowlist Ours.
6. Melanjutkan proses autentikasi apabila seluruh pemeriksaan berhasil.

Akun Google lain yang tidak diizinkan harus ditolak.

Satu akun Google dapat digunakan untuk mengakses role Sakha maupun Aya. Identitas Google tidak menentukan role aktif maupun `owner_role` perangkat.

### 3.2 Access Token

**Confirmed:** Access token menggunakan JWT.

Ketentuan:

- Digunakan untuk mengakses endpoint terproteksi.
- Masa berlaku sekitar 15 menit.
- Dikirim melalui HTTP Authorization header.
- Tidak boleh dikirim melalui URL atau query parameter.
- Backend tetap memeriksa status session dan perangkat untuk memastikan token masih berlaku secara operasional.

Contoh:

`Authorization: Bearer <access_token>`

### 3.3 Refresh Token

**Confirmed:** Refresh token menggunakan token opaque yang dihasilkan secara acak.

Ketentuan:

- Masa berlaku awal 12 bulan.
- Backend hanya menyimpan hash token.
- Token dirotasi setiap refresh berhasil.
- Token lama tidak dapat digunakan kembali.
- Reuse token memicu penanganan keamanan terhadap token family atau session terkait.
- Refresh token terikat pada session dan perangkat yang menerimanya.

Masa berlaku absolut dan idle timeout masih TBD.

### 3.4 Authentication Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/auth/google` | Memulai autentikasi menggunakan Google ID token. |
| POST | `/auth/refresh` | Memperbarui access token menggunakan refresh token. |

#### Google Authentication

`POST /auth/google`

**Proposed request:**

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

Keterangan:

- `installation_id` merupakan identitas unik instalasi aplikasi.
- `label` merupakan nama tampilan perangkat yang dapat diatur sesuai role.
- `fingerprint` berisi karakteristik perangkat Android.
- `public_key` merupakan public key yang dihasilkan melalui Android Keystore.
- Private key tidak pernah dikirim ke backend.

Detail algoritma, format public key, dan mekanisme challenge-response perlu ditetapkan dalam implementasi keamanan.

**Proposed response:**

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

Respons di atas merupakan rancangan awal. Backend menentukan apakah instalasi merupakan perangkat baru atau instalasi yang sudah terdaftar.

Apabila perangkat belum terdaftar, backend harus memeriksa batas perangkat dan proses registrasi sebelum menerbitkan session.

### 3.5 Refresh Request

`POST /auth/refresh`

**Proposed request:**

    {
      "refresh_token": "<refresh_token>"
    }

Refresh yang berhasil mengembalikan access token baru dan refresh token hasil rotasi.

## 4. Device Identity and Management

### 4.1 Device Identity

Setiap perangkat terdaftar memiliki satu `device_id` yang diterbitkan backend.

Setiap instalasi aplikasi memiliki `installation_id` yang dibuat secara acak oleh aplikasi.

Kedua identitas tersebut memiliki fungsi berbeda:

| Identitas | Penerbit | Fungsi |
|---|---|---|
| `installation_id` | Aplikasi Android | Mengidentifikasi instalasi aplikasi. |
| `device_id` | Backend Ours | Mengidentifikasi record perangkat terdaftar. |

`installation_id` bukan pengganti `device_id`. Backend menggunakan keduanya untuk menghubungkan instalasi aplikasi dengan record perangkat yang terdaftar.

### 4.2 Device Fingerprint

**Confirmed:** Ours menggunakan gabungan metadata perangkat sebagai fingerprint tambahan.

Field fingerprint:

| Field | Sumber | Fungsi |
|---|---|---|
| `manufacturer` | Android Build | Informasi produsen perangkat. |
| `brand` | Android Build | Informasi merek perangkat. |
| `model` | Android Build | Informasi model perangkat. |
| `device` | Android Build | Kode internal perangkat Android. |
| `product` | Android Build | Kode produk perangkat Android. |

Contoh representasi:

    {
      "installation_id": "<installation_id>",
      "fingerprint": {
        "manufacturer": "Infinix",
        "brand": "Infinix",
        "model": "GT 20 Pro",
        "device": "X6871",
        "product": "X6871"
      }
    }

Metadata tersebut digunakan sebagai atribut pendukung untuk:

- Mengenali karakteristik perangkat.
- Membantu membedakan perangkat dalam daftar perangkat.
- Memeriksa konsistensi informasi perangkat.
- Membantu proses pemeriksaan keamanan dan audit.

Fingerprint bukan bukti autentikasi tunggal karena sebagian atribut dapat sama pada banyak perangkat dan tidak selalu bersifat unik.

**Tidak digunakan:** `ANDROID_ID`, nomor seri perangkat, IMEI, maupun identifier hardware terbatas lainnya sebagai persyaratan identitas perangkat.

### 4.3 Cryptographic Device Binding

**Confirmed:** Ours menggunakan Android Keystore sebagai lapisan pengamanan identitas instalasi.

Pada proses registrasi:

1. Aplikasi membuat pasangan public/private key melalui Android Keystore.
2. Private key tetap tersimpan di perangkat dan tidak dikirim ke backend.
3. Public key dikirim kepada backend.
4. Backend menyimpan public key yang terhubung dengan instalasi dan perangkat terdaftar.
5. Backend dapat menggunakan mekanisme challenge-response untuk memverifikasi kepemilikan private key.

Tujuannya adalah memberikan bukti kriptografis bahwa request berasal dari instalasi yang memiliki private key terkait.

Detail algoritma, format key, rotasi key, challenge-response, serta penanganan key yang hilang masih perlu ditetapkan pada implementasi keamanan.

### 4.4 Device Label

Device label merupakan nama tampilan yang dapat diatur secara independen oleh masing-masing role.

Contoh:

- Sakha memberikan label `Saka`.
- Aya memberikan label `HP Aya`.

Label tidak digunakan sebagai identitas perangkat maupun bukti autentikasi.

Metadata model perangkat tetap menjadi informasi karakteristik perangkat yang dikirim oleh aplikasi.

### 4.5 Primary Owner

Setiap perangkat memiliki satu `owner_role` tetap:

- `sakha`
- `aya`

`owner_role` ditentukan ketika perangkat didaftarkan atau melalui pengelolaan administratif di sisi backend.

`owner_role` tidak berubah ketika perangkat berganti active role.

Setiap perangkat otomatis memperoleh akses ke kedua role, tetapi penentuan target perangkat untuk Whereabouts dan routing Signals menggunakan `owner_role`.

### 4.6 Device Limits

Ketentuan perangkat:

- Maksimal empat perangkat unik terdaftar secara global.
- Maksimal dua perangkat yang dihitung untuk masing-masing `owner_role`.
- Satu perangkat dihitung satu kali, meskipun memiliki dua role session.
- Perangkat yang direvoke tidak lagi menggunakan slot perangkat aktif.
- Perangkat yang memiliki dua role session tetap dihitung sebagai satu perangkat.

### 4.7 First Login and Registration Flow

**Confirmed:** Registrasi awal perangkat mengikuti alur berikut:

1. Aplikasi membuat `installation_id` secara acak.
2. Aplikasi membuat pasangan key melalui Android Keystore.
3. Pengguna melakukan Google Sign-In.
4. Aplikasi membaca metadata perangkat Android.
5. Aplikasi mengirim Google ID token, installation ID, fingerprint, dan public key kepada backend.
6. Backend memvalidasi Google ID token dan allowlist.
7. Backend memeriksa apakah instalasi sudah terdaftar.
8. Backend melakukan registrasi atau pengenalan perangkat sesuai hasil pemeriksaan.
9. Backend menentukan `device_id` dan `owner_role` sesuai kebijakan registrasi.
10. Backend menerbitkan session dan token yang diperlukan.
11. Aplikasi menampilkan splash/loading screen untuk persiapan aplikasi dan sistem.
12. Aplikasi mengambil data Home yang diperlukan.

Alur ini berlaku untuk Sakha maupun Aya.

### 4.8 Reinstallation and Device Recovery

`installation_id` disimpan pada penyimpanan aplikasi. Uninstall dapat menyebabkan data tersebut hilang.

Jika aplikasi dipasang ulang:

- Aplikasi dapat menghasilkan `installation_id` baru.
- Backend tidak boleh langsung menganggap instalasi baru sebagai perangkat fisik baru tanpa pemeriksaan.
- Proses pemulihan harus memeriksa informasi perangkat, status registrasi sebelumnya, dan bukti kepemilikan yang tersedia.
- Perangkat yang kehilangan identitas instalasi tidak otomatis memperoleh slot baru.
- Prosedur recovery dan verifikasi akhir masih TBD.

### 4.9 Device Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/devices` | Mengambil daftar perangkat terdaftar. |
| GET | `/devices/current` | Mengambil informasi perangkat saat ini. |
| GET | `/devices/{device_id}` | Mengambil detail perangkat. |
| PATCH | `/devices/{device_id}/labels` | Memperbarui label perangkat untuk role aktif. |

Endpoint registrasi perangkat dapat menggunakan proses autentikasi awal atau endpoint terpisah. Pemisahan endpoint masih TBD.

### 4.10 Device Revocation

Revocation merupakan tindakan administratif di sisi server dan berbeda dari logout biasa.

Ketika perangkat direvoke:

- Kedua role session dinonaktifkan.
- Access token perangkat harus ditolak segera, meskipun JWT belum kedaluwarsa.
- Refresh token tidak dapat digunakan lagi.
- Slot perangkat aktif dibebaskan.
- Catatan perangkat tetap disimpan untuk kebutuhan audit.

Backend wajib memeriksa status perangkat dan session pada setiap endpoint terproteksi atau menggunakan mekanisme ekuivalen yang menjamin pencabutan akses segera.

Endpoint administratif untuk revocation belum ditetapkan sebagai bagian dari kontrak aplikasi Android.

## 5. Sessions and Roles

### 5.1 Available Roles

Ours memiliki dua role:

- `sakha`
- `aya`

Kedua role tersedia pada setiap perangkat yang terdaftar.

### 5.2 Independent Role Sessions

**Confirmed:** Setiap perangkat dapat memiliki session terpisah untuk Sakha dan Aya.

Setiap session terikat pada kombinasi:

`device_id + role`

Ketentuan:

- Session Sakha dan Aya berdiri secara independen.
- Pergantian role mengaktifkan session sesuai role tujuan.
- Pergantian role tidak mengganti atau membatalkan session role lainnya.
- Setiap role session memiliki token dan status session masing-masing.
- Perangkat tetap memiliki satu `owner_role` yang tidak berubah.

### 5.3 Role Switching

Contoh:

Perangkat milik Aya memiliki:

- `owner_role = aya`
- Session Aya.
- Session Sakha.

Ketika Aya sedang menggunakan role Aya dan berpindah ke role Sakha:

1. Aplikasi meminta pergantian role kepada backend.
2. Backend mengenali perangkat yang sama melalui identitas instalasi dan data perangkat.
3. Backend memeriksa apakah session Sakha pada perangkat tersebut tersedia dan valid.
4. Backend mengaktifkan session Sakha.
5. Backend menerbitkan access token untuk role Sakha.
6. Aplikasi menggunakan session Sakha tanpa mengganti `owner_role` perangkat.

Perangkat tersebut tetap merupakan perangkat milik Aya untuk kebutuhan routing dan pemilihan target perangkat.

Klien tidak boleh mengubah role dari session aktif hanya dengan mengirimkan parameter role berbeda pada request biasa.

### 5.4 Session Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/sessions/current` | Mengambil informasi session aktif. |
| GET | `/sessions` | Mengambil session yang relevan dengan perangkat. |
| POST | `/sessions/switch-role` | Mengaktifkan role session yang dituju. |

**Proposed request — Switch role:**

`POST /sessions/switch-role`

    {
      "role": "aya"
    }

Backend harus memastikan bahwa perangkat memiliki akses ke role tersebut dan session yang sesuai masih valid.

Respons pergantian role harus memberikan access token yang sesuai dengan role tujuan.

### 5.5 Logout

Kebijakan logout reguler masih TBD.

Logout harus dibedakan dari device revocation. Revocation merupakan pencabutan akses administratif yang menonaktifkan kedua role session pada perangkat.

Tidak ditetapkan endpoint logout reguler pada draft ini sampai perilaku logout pada UX Ours disepakati.

## 6. Home and Application Data

### 6.1 Overview Endpoint

**Proposed:**

`GET /home`

Endpoint digunakan untuk mengambil data awal halaman utama dalam satu request.

Contoh kelompok informasi:

- Informasi role aktif.
- Informasi perangkat saat ini.
- Ringkasan Signals.
- Status atau ringkasan Whereabouts.
- Informasi aplikasi yang relevan.

Data yang terlalu dinamis atau membutuhkan pembaruan realtime tidak harus dimasukkan ke endpoint ini.

### 6.2 First Login Preparation

Setelah proses autentikasi dan registrasi perangkat berhasil, aplikasi melakukan persiapan awal.

Persiapan meliputi:

- Memeriksa session aktif.
- Menginisialisasi kebutuhan aplikasi.
- Mengambil data Home.
- Menginisialisasi koneksi realtime jika diperlukan.
- Menyiapkan komponen aplikasi yang dibutuhkan.

Aplikasi dapat menampilkan splash/loading screen selama proses tersebut berlangsung.

**TBD:** Field dan struktur response Home final.

## 7. Our Chats

### 7.1 Overview

Our Chats menyimpan arsip percakapan WhatsApp yang diimpor, bukan menyediakan layanan realtime messaging.

Ketentuan:

- Pesan individual disimpan sebagai record PostgreSQL.
- Media disimpan di object storage MinIO.
- Proses import harus idempotent.
- Import awal berfokus pada pesan teks dan placeholder untuk attachment yang belum didukung.
- Backend bertanggung jawab memproses arsip dan memisahkan pesan menjadi record individual.

### 7.2 Import Limits

| Jenis | Batas |
|---|---:|
| Arsip TXT | 10 MB |
| Attachment/media individual | 50 MB |

Attachment merupakan file yang berkaitan dengan pesan, misalnya gambar, video, audio, dokumen, dan jenis media lain yang didukung.

### 7.3 Chats Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/chats` | Mengambil daftar percakapan. |
| GET | `/chats/{chat_id}` | Mengambil detail percakapan. |
| GET | `/chats/{chat_id}/messages` | Mengambil pesan dalam percakapan. |
| POST | `/chats/imports` | Mengirim arsip dan membuat proses import. |
| GET | `/chats/imports/{import_id}` | Mengambil status import. |

### 7.4 Import Process

**Confirmed:** Upload arsip TXT dilakukan melalui backend, bukan melalui presigned URL MinIO.

Alur import:

1. Klien mengirim arsip TXT melalui endpoint import.
2. Backend memvalidasi ukuran dan format file.
3. Backend membuat identitas import.
4. Backend menghitung SHA-256 dari file arsip.
5. Backend memproses arsip dan memisahkan pesan individual.
6. Backend melakukan validasi dan normalisasi data pesan.
7. Backend memeriksa duplikasi.
8. Backend menyimpan pesan dan metadata ke PostgreSQL.
9. Backend menyimpan attachment yang didukung ke MinIO.
10. Backend menyediakan status dan hasil proses import kepada klien.

### 7.5 Import Upload Request

`POST /chats/imports`

Request menggunakan `multipart/form-data`.

Contoh field:

| Field | Tipe | Keterangan |
|---|---|---|
| `file` | File | Arsip TXT WhatsApp. |
| `conversation_name` | String | Nama percakapan jika tersedia. |
| `metadata` | JSON | Metadata tambahan apabila diperlukan. |

Batas ukuran arsip adalah 10 MB.

### 7.6 Duplicate Detection

**Confirmed:** Proses import menggunakan pemeriksaan duplikasi pada tingkat arsip dan pesan.

Strategi yang digunakan:

- SHA-256 untuk mengenali arsip yang identik.
- Identitas pesan deterministik untuk mendeteksi pesan yang sudah pernah diimpor.
- Unique constraint pada penyimpanan pesan untuk mencegah duplikasi akibat request berulang.

Hash arsip saja tidak cukup untuk menjamin deduplikasi karena dua file export dapat berbeda secara biner meskipun berisi pesan yang sama.

Identitas pesan dapat mempertimbangkan kombinasi:

- Konteks percakapan.
- Timestamp.
- Pengirim.
- Konten pesan.
- Atribut sumber lain yang relevan.

Detail algoritma pembentukan identitas pesan ditetapkan pada implementasi data model.

### 7.7 Import Status

Status import:

| Status | Keterangan |
|---|---|
| `queued` | Menunggu diproses. |
| `processing` | Sedang diproses. |
| `completed` | Seluruh proses berhasil. |
| `completed_with_errors` | Proses selesai dengan sebagian item gagal atau dilewati. |
| `failed` | Proses gagal secara keseluruhan. |

### 7.8 Import Result

**Proposed response:**

    {
      "data": {
        "import_id": "<import_id>",
        "status": "queued"
      }
    }

Status import dapat diperiksa melalui:

`GET /chats/imports/{import_id}`

Contoh hasil:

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

Detail internal parser, query database, dan stack trace tidak boleh dikirim kepada klien.

### 7.9 Message Pagination

**Confirmed:** Tampilan awal mengambil 50 pesan terbaru.

Ketika pengguna menggulir ke atas dan mendekati sekitar setengah area data yang sudah dimuat, aplikasi mengambil 50 pesan yang lebih lama.

Ketentuan:

- Pengambilan berikutnya menggunakan cursor pagination.
- Pesan yang lebih lama dimuat secara bertahap.
- Posisi scroll pengguna harus dipertahankan agar tampilan tidak meloncat.
- Data yang sudah dimuat tidak perlu diminta ulang selama masih tersedia di cache aplikasi.

**Proposed request:**

`GET /chats/{chat_id}/messages?limit=50&before=<cursor>`

API perlu menyediakan urutan data yang konsisten agar klien dapat menampilkan percakapan secara kronologis.

### 7.10 Realtime Messaging

Our Chats bukan layanan realtime messaging.

Import arsip dan pembacaan pesan dilakukan melalui REST API.

## 8. Signals

### 8.1 Overview

Signals merupakan mekanisme pengiriman sinyal kepada role tertentu.

Routing perangkat menggunakan `owner_role`, bukan active role.

Apabila terdapat beberapa perangkat aktif dengan `owner_role` yang sesuai, seluruh perangkat aktif tersebut menjadi target pengiriman.

### 8.2 Signals Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/signals` | Mengirim Signal kepada role tujuan. |
| GET | `/signals` | Mengambil daftar Signals. |
| GET | `/signals/{signal_id}` | Mengambil detail Signal. |
| POST | `/signals/{signal_id}/seen` | Menandai Signal telah dilihat. |

### 8.3 Send Signal Request

**Confirmed initial request structure:**

`POST /signals`

    {
      "target_role": "aya",
      "type": "<signal_type>",
      "payload": {}
    }

`type` dan struktur `payload` akan disesuaikan berdasarkan jenis Signal yang didukung.

Detail payload final dapat ditetapkan setelah pengujian UI aplikasi pada dua perangkat.

### 8.4 Routing

Backend menentukan target berdasarkan `target_role` dan `owner_role` perangkat.

Ketentuan:

- Semua perangkat aktif dengan `owner_role` yang sesuai menjadi target.
- Active role tidak mengubah tujuan routing.
- Perangkat yang direvoke tidak boleh menerima Signal.
- Push notification dikirim melalui FCM.

### 8.5 Push Notification

Payload push harus bersifat netral, misalnya:

`Ada sinyal baru.`

Detail isi Signal diambil melalui API setelah klien melakukan otorisasi.

### 8.6 Delivery and Seen Status

Status terkirim dan status dilihat harus dibedakan.

Penerimaan pesan oleh FCM bukan bukti bahwa pengguna telah melihat notifikasi.

Backend harus mencatat status delivery dan seen secara terpisah sesuai kemampuan sistem.

## 9. Whereabouts

### 9.1 Overview

Whereabouts menyediakan fitur permintaan dan pemantauan lokasi perangkat.

Karakteristik:

- Tracking bersifat on-demand.
- Perangkat target ditentukan berdasarkan `owner_role`.
- Jika hanya ada satu perangkat aktif untuk role target, perangkat dapat dipilih otomatis.
- Jika terdapat beberapa perangkat, peminta memilih perangkat yang diinginkan.
- GPS atau fused location menjadi sumber lokasi utama.
- IP fallback dapat digunakan sebagai estimasi berakurasi rendah ketika lokasi perangkat tidak tersedia.
- Jika target offline, backend tidak dapat memperoleh lokasi baru dari perangkat tersebut.

### 9.2 Device Selection

Pemilihan perangkat target tidak menggunakan active role.

Backend menggunakan:

- `device_id`.
- `installation_id`.
- Metadata perangkat.
- `owner_role`.
- Status perangkat dan session.

Jika terdapat beberapa perangkat dengan `owner_role` yang sama, aplikasi menampilkan informasi pembeda seperti label perangkat dan model.

Contoh:

Perangkat Aya yang sedang menggunakan role Sakha tetap memiliki `owner_role = aya`.

Karena itu, perangkat tersebut tidak otomatis menjadi target lokasi Sakha hanya karena active role-nya berubah menjadi Sakha.

### 9.3 Latest Location

Lokasi terbaru disimpan sebagai data lokasi terkini per perangkat.

Pembaruan lokasi tidak otomatis berarti menyimpan riwayat perjalanan.

Data lokasi terbaru dapat diperbarui selama sesi tracking aktif.

### 9.4 Location History

**Confirmed:** Riwayat permanen hanya disimpan apabila pengguna secara eksplisit memilih tindakan UI:

`Simpan lokasi`

Riwayat terikat pada `saved_by_role`.

Ketentuan:

- Riwayat hanya dapat dilihat oleh role yang menyimpannya.
- Backend wajib memvalidasi hak akses role terhadap data.
- Update dan restore riwayat harus mengikuti otorisasi yang sama.
- Pembaruan lokasi biasa tidak otomatis masuk ke riwayat permanen.

### 9.5 Tracking Update Policy

**Confirmed:** Selama sesi tracking aktif:

- Perangkat mengirim update ketika terjadi perubahan jarak yang bermakna.
- Update berkala juga dikirim setiap 3–5 detik.
- Pengiriman tunduk pada batasan Android background execution, konektivitas, dan konsumsi baterai.

Interval 3–5 detik merupakan target perilaku produk, bukan jaminan bahwa setiap update pasti diterima backend pada interval tersebut.

Masa berlaku awal permintaan lokasi selama lima menit bukan batas durasi sesi tracking yang sudah berhasil dimulai.

### 9.6 Whereabouts Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/whereabouts/requests` | Membuat permintaan lokasi. |
| GET | `/whereabouts/requests/{request_id}` | Mengambil status permintaan lokasi. |
| POST | `/whereabouts/sessions` | Memulai sesi tracking. |
| GET | `/whereabouts/sessions/{session_id}` | Mengambil status sesi tracking. |
| POST | `/whereabouts/sessions/{session_id}/stop` | Menghentikan sesi tracking. |
| POST | `/whereabouts/locations` | Mengirim pembaruan lokasi. |
| GET | `/whereabouts/devices/{device_id}/latest` | Mengambil lokasi terbaru perangkat. |
| POST | `/whereabouts/history` | Menyimpan lokasi ke riwayat secara eksplisit. |
| GET | `/whereabouts/history` | Mengambil riwayat yang diizinkan. |

### 9.7 Location Payload

**Proposed request:**

`POST /whereabouts/locations`

    {
      "session_id": "<tracking_session_id>",
      "latitude": -6.200000,
      "longitude": 106.816666,
      "accuracy": 12.5,
      "altitude": null,
      "speed": null,
      "heading": null,
      "source": "gps",
      "recorded_at": "<ISO-8601 timestamp>"
    }

Keterangan:

- `latitude` dan `longitude` merupakan koordinat lokasi.
- `accuracy` merupakan estimasi akurasi dalam meter.
- `altitude`, `speed`, dan `heading` bersifat opsional.
- `source` menunjukkan sumber lokasi, misalnya `gps`, `fused`, atau `ip`.
- `recorded_at` menunjukkan waktu pengambilan lokasi oleh perangkat.

Backend tetap mencatat waktu penerimaan data.

### 9.8 Location Validation

Backend harus:

- Memvalidasi rentang koordinat.
- Memeriksa kepemilikan session.
- Memeriksa status tracking session.
- Memeriksa status perangkat.
- Menangani update terlambat dan duplikasi.
- Memisahkan lokasi terbaru dari riwayat permanen.

Detail lifecycle tracking session, expiry, dan penanganan perangkat offline masih perlu ditetapkan.

## 10. Media Access

### 10.1 Overview

**Confirmed:** Media disimpan pada private object storage MinIO.

Klien tidak boleh mengakses bucket privat secara langsung.

Seluruh akses media harus melalui backend agar backend dapat melakukan autentikasi dan otorisasi sebelum memberikan file kepada klien.

### 10.2 Media Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/media` | Mengunggah media. |
| GET | `/media/{media_id}` | Mengakses atau melakukan preview media. |
| GET | `/media/{media_id}/download` | Mengunduh media. |

### 10.3 Upload

Upload media dilakukan melalui backend.

Batas ukuran attachment individual adalah 50 MB.

Backend harus memvalidasi:

- Ukuran file.
- Ekstensi file.
- MIME type yang diklaim klien.
- File signature atau magic bytes.
- Jenis file yang didukung.

MIME type dari klien tidak boleh menjadi satu-satunya dasar validasi.

File yang rusak, tidak didukung, atau melebihi batas ukuran harus ditolak.

Object key internal tidak boleh menggunakan nama file pengguna sebagai satu-satunya identitas penyimpanan.

### 10.4 Access and Download

**Confirmed:**

- Preview media dilakukan di dalam aplikasi Ours.
- Download media diperbolehkan.
- Media diakses melalui backend.
- MinIO tidak diekspos langsung kepada klien.
- URL resource media tidak memiliki masa kedaluwarsa bawaan.

URL resource yang stabil tidak berarti akses publik tanpa batas.

Setiap request akses atau download tetap harus melewati autentikasi dan otorisasi backend. Hak akses dapat dicabut kapan saja sesuai status session, perangkat, dan resource.

### 10.5 Media Streaming

Backend dapat melakukan streaming file dari MinIO kepada klien.

Ketentuan:

- Backend memvalidasi akses sebelum streaming.
- Response menggunakan Content-Type yang sesuai.
- Download dapat menggunakan Content-Disposition.
- Range request dapat didukung apabila diperlukan untuk media berukuran besar.
- URL internal MinIO tidak boleh dikirim sebagai URL akses langsung kepada klien.

## 11. App Updates

### 11.1 Overview

Ours menyediakan informasi pembaruan aplikasi Android melalui endpoint HTTPS.

**Confirmed:** Aplikasi menerima push notification ketika update baru tersedia.

FCM digunakan untuk memberi tahu aplikasi bahwa pembaruan tersedia. Setelah menerima notifikasi, aplikasi memanggil endpoint update untuk mengambil informasi versi terbaru.

FCM bukan sumber utama informasi versi aplikasi.

### 11.2 Update Endpoint

`GET /app/updates/android`

Endpoint dapat menyediakan informasi:

- Versi aplikasi.
- Version code.
- Version name.
- Ukuran file.
- Informasi rilis.
- URL download.
- Status apakah pembaruan wajib atau opsional.

### 11.3 Update Notification Flow

Alur pembaruan:

1. Backend menerima atau memproses rilis versi baru.
2. Backend mengirim push notification melalui FCM kepada perangkat yang relevan.
3. Aplikasi menerima notifikasi pembaruan.
4. Aplikasi memanggil `GET /app/updates/android`.
5. Backend mengembalikan informasi versi terbaru.
6. Aplikasi menampilkan informasi pembaruan kepada pengguna.

Aplikasi juga dapat memeriksa endpoint ketika startup atau pada kesempatan tertentu sebagai mekanisme fallback jika push notification tidak diterima.

### 11.4 Update Policy

Detail manifest, distribusi APK, verifikasi integritas file, dan minimum supported version belum ditetapkan dalam dokumen ini.

## 12. Standard Response Format

### 12.1 Success Response

Respons sukses menggunakan struktur:

    {
      "data": {},
      "meta": {}
    }

`data` berisi resource atau hasil operasi.

`meta` bersifat opsional dan digunakan untuk metadata seperti pagination atau informasi tambahan.

Contoh:

    {
      "data": {
        "device_id": "device_123",
        "owner_role": "sakha"
      }
    }

### 12.2 Error Response

**Proposed:**

    {
      "error": {
        "code": "RESOURCE_NOT_FOUND",
        "message": "The requested resource was not found.",
        "details": null,
        "request_id": "<request_id>"
      }
    }

Ketentuan:

- `code` merupakan kode error yang stabil untuk kebutuhan klien.
- `message` merupakan pesan yang aman ditampilkan atau diproses klien.
- `details` bersifat opsional.
- `request_id` membantu penelusuran masalah di backend.

Stack trace, query database, token, secret, dan detail internal tidak boleh dikirim kepada klien.

## 13. HTTP Status Codes

Status code yang direncanakan:

| Status | Penggunaan |
|---|---|
| 200 | Request berhasil. |
| 201 | Resource berhasil dibuat. |
| 202 | Operasi diterima dan diproses secara asynchronous. |
| 204 | Operasi berhasil tanpa response body. |
| 400 | Request tidak valid. |
| 401 | Autentikasi tidak valid atau session tidak berlaku. |
| 403 | Pengguna terautentikasi tetapi tidak memiliki izin. |
| 404 | Resource tidak ditemukan atau tidak tersedia bagi peminta. |
| 409 | Konflik resource atau operasi. |
| 413 | Payload terlalu besar. |
| 415 | Content type tidak didukung. |
| 422 | Data tidak lolos validasi semantik. |
| 429 | Batas request terlampaui. |
| 500 | Kesalahan internal server. |
| 503 | Layanan sementara tidak tersedia. |

Status code final harus mengikuti perilaku masing-masing endpoint.

## 14. Pagination, Filtering, and Sorting

Endpoint yang mengembalikan koleksi data dapat menyediakan pagination.

Rancangan awal menggunakan cursor pagination.

Contoh:

`?limit=50&cursor=<cursor>`

Untuk pengambilan pesan yang lebih lama pada Our Chats:

`?limit=50&before=<cursor>`

Contoh metadata:

    {
      "data": [],
      "meta": {
        "next_cursor": "<next_cursor>",
        "has_more": true
      }
    }

Ketentuan:

- `limit` harus memiliki batas maksimum di backend.
- Cursor harus divalidasi.
- Filter dan sorting hanya tersedia apabila didukung endpoint.
- Klien tidak boleh mengirim nama kolom database sebagai parameter sorting.
- Urutan data harus konsisten selama proses pagination.

## 15. Authorization and Security

### 15.1 General Rules

Semua endpoint terproteksi harus:

1. Memvalidasi access token.
2. Memeriksa status session.
3. Memeriksa status perangkat.
4. Memvalidasi role dan kepemilikan resource.
5. Memeriksa hak akses terhadap data.
6. Menolak akses yang tidak diizinkan.

Validasi JWT saja tidak cukup untuk memastikan perangkat masih aktif.

Status revoke harus tetap berlaku segera, termasuk terhadap access token yang belum mencapai waktu kedaluwarsa.

### 15.2 Resource-Level Authorization

Backend tidak boleh hanya mengandalkan identitas role yang dikirim klien.

Hak akses harus ditentukan dari session yang tervalidasi dan hubungan resource di sisi server.

### 15.3 Device Identity Security

- `installation_id` bukan bukti autentikasi.
- Fingerprint bukan bukti autentikasi tunggal.
- Private key Android Keystore tidak boleh dikirim kepada backend.
- Public key digunakan untuk menghubungkan identitas kriptografis instalasi.
- Backend harus memvalidasi status perangkat dan session.
- Perangkat yang direvoke tidak boleh menggunakan token atau mengakses resource.

### 15.4 Sensitive Data

- Token tidak boleh dicatat dalam log.
- Token tidak boleh disimpan dalam APK.
- Token tidak boleh dikirim melalui query string.
- FCM token diperlakukan sebagai data sensitif.
- Informasi lokasi hanya diberikan kepada role dan session yang berhak.
- Public key bukan secret, tetapi tetap harus dikaitkan dengan perangkat yang benar.
- Data fingerprint hanya digunakan sesuai kebutuhan identifikasi dan keamanan perangkat.

### 15.5 Rate Limiting

Rate limiting harus diterapkan terutama pada:

- Google authentication.
- Refresh token.
- Registrasi perangkat.
- Pergantian role.
- Pengiriman Signals.
- Pembuatan tracking request.
- Update lokasi.
- Operasi import.
- Upload media.
- Akses media.

Batas numerik per endpoint masih TBD.

## 16. WebSocket and Realtime

REST API tetap menjadi jalur utama untuk operasi data.

WebSocket/Socket.IO dapat digunakan untuk:

- Connection status.
- Realtime signaling.
- Realtime event notification.
- Informasi perubahan status yang membutuhkan pembaruan cepat.

WebSocket bukan jalur utama pengiriman data lokasi Whereabouts.

Update lokasi tetap menggunakan endpoint HTTP:

`POST /whereabouts/locations`

Kebijakan autentikasi, event names, payload, reconnect, dan acknowledgement WebSocket akan didokumentasikan secara terpisah.

## 17. Testing Environment

### 17.1 Staging

Pengujian Ours menggunakan environment staging dengan dua perangkat fisik.

Kedua perangkat digunakan untuk menguji alur Sakha dan Aya, termasuk:

- Google authentication.
- Registrasi perangkat.
- Device identity.
- Fingerprint.
- Android Keystore.
- Role switching.
- Independent role sessions.
- Signals delivery.
- Whereabouts tracking.
- Push notification.
- Media access.

### 17.2 Production Roles

Production hanya memiliki dua role:

- `sakha`
- `aya`

Tidak ada role `test` pada production.

Jika dibutuhkan identitas pengujian tambahan, gunakan akun dan data khusus staging tanpa menambahkan role baru pada production.

### 17.3 Environment Isolation

Data staging dan production harus dipisahkan.

Perangkat yang terdaftar di staging tidak otomatis menjadi perangkat terdaftar di production.

Token, session, database, dan konfigurasi environment harus dikelola secara terpisah.

## 18. Pending Decisions

Daftar berikut memuat keputusan yang masih perlu diselesaikan sebelum kontrak API dianggap final.

| Area | Keputusan yang diperlukan |
|---|---|
| Google Auth | Detail final registrasi perangkat melalui autentikasi awal atau endpoint terpisah. |
| Devices | Prosedur recovery setelah reinstall atau kehilangan installation ID. |
| Devices | Detail algoritma dan format fingerprint untuk audit. |
| Device Binding | Algoritma key, challenge-response, dan rotasi key Android Keystore. |
| Sessions | Detail response dan token rotation ketika role switching. |
| Sessions | Kebijakan logout reguler per role. |
| Token | Absolute lifetime dan idle timeout refresh token. |
| Home | Field dan struktur response Home. |
| Chats | Detail format metadata import. |
| Chats | Detail algoritma identitas pesan untuk deduplikasi. |
| Chats | Detail format error per item dan penanganan attachment. |
| Signals | Daftar `type` dan struktur payload final. |
| Signals | Detail status delivery dan acknowledgement. |
| Whereabouts | Detail lifecycle tracking session dan expiry. |
| Whereabouts | Idempotency dan penanganan update lokasi terlambat. |
| Whereabouts | Detail mekanisme penghentian sesi ketika perangkat offline. |
| Media | Daftar MIME type dan format media yang didukung. |
| Media | Detail range request dan streaming media. |
| App Updates | Struktur manifest dan verifikasi integritas APK. |
| API | Standarisasi response envelope seluruh endpoint. |
| API | Batas rate limit dan pagination per endpoint. |
| Realtime | Event names, payload, autentikasi, dan reconnect policy. |

## 19. Related Documentation

Dokumen ini berkaitan dengan:

- `OURS-PROJECT-OVERVIEW.md`
- `architecture/OURS-ARCHITECTURE.md`
- `technical/OURS-DATA-MODEL.md`
- `technical/OURS-SECURITY.md`
- `features/OURS-WHEREABOUTS.md`

Dokumen terkait tidak otomatis berubah ketika `OURS-API.md` diperbarui. Setiap perubahan lintas dokumen harus ditinjau secara terpisah.

---

**End of Draft — OURS API v1**