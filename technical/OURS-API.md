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

Cakupan dokumentasi meliputi:

- Autentikasi Google.
- Registrasi dan pengelolaan perangkat.
- Device identity dan fingerprint.
- Android Keystore dan device binding.
- Session dan role.
- Informasi utama aplikasi.
- Import dan input salinan arsip WhatsApp melalui Our Chats.
- Signals.
- Whereabouts.
- Upload dan akses media.
- Informasi pembaruan aplikasi Android.

Dokumen ini berfokus pada perilaku API yang terlihat oleh klien, bukan detail implementasi internal backend.

### 1.1 Status Dokumentasi

Dokumen ini berstatus **Active** dan menjadi acuan kontrak API Ours v1.

Detail teknis yang belum memiliki spesifikasi implementasi lengkap akan diselesaikan ketika pengembangan aplikasi dan backend berlangsung. Hal tersebut tidak membatalkan keputusan arsitektur dan perilaku produk yang telah ditetapkan dalam dokumen ini.

## 2. API Fundamentals

### 2.1 Base URL dan Base Path

**Confirmed:** Seluruh endpoint Ours wajib menggunakan domain dan base path berikut:

`https://api.skaya.id/api/v1/ours/`

Tidak ada endpoint Ours yang dikecualikan dari ketentuan ini.

Contoh:

`https://api.skaya.id/api/v1/ours/auth/google`

`https://api.skaya.id/api/v1/ours/home`

`https://api.skaya.id/api/v1/ours/app/updates/android`

Ketentuan ini berlaku untuk seluruh kelompok endpoint, termasuk authentication, devices, sessions, chats, signals, whereabouts, media, dan app updates.

Tidak diperbolehkan menggunakan domain API lain atau menghilangkan prefix `/api/v1/ours/` pada endpoint Ours.

### 2.2 Versioning

**Confirmed:** Ours menggunakan URL-based versioning.

Versi API ditempatkan setelah `/api/` dan sebelum namespace Ours.

Contoh:

- `https://api.skaya.id/api/v1/ours/...`
- `https://api.skaya.id/api/v2/ours/...` apabila suatu saat diperlukan versi baru.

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

Upload file menggunakan `multipart/form-data`.

Input salinan chat dapat menggunakan JSON dengan konten teks sebagai payload.

### 2.5 Character Encoding

Seluruh data JSON dan teks menggunakan UTF-8.

### 2.6 Backend Architecture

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

Masa berlaku absolut dan idle timeout dapat ditentukan pada tahap implementasi.

### 3.4 Authentication Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `https://api.skaya.id/api/v1/ours/auth/google` | Memulai autentikasi menggunakan Google ID token. |
| POST | `https://api.skaya.id/api/v1/ours/auth/refresh` | Memperbarui access token menggunakan refresh token. |

#### Google Authentication

`POST https://api.skaya.id/api/v1/ours/auth/google`

**Request:**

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

Backend memvalidasi Google ID token, allowlist, identitas instalasi, dan status perangkat sebelum menerbitkan session.

Apabila perangkat belum terdaftar, backend memeriksa batas perangkat dan melakukan proses registrasi.

**Response:**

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

#### Refresh Request

`POST https://api.skaya.id/api/v1/ours/auth/refresh`

**Request:**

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

Metadata tersebut digunakan untuk:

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

#### 4.3.1 Key Configuration

Key untuk device binding harus dirancang agar tidak bergantung pada autentikasi biometrik atau autentikasi layar kunci setiap kali digunakan.

Ketentuan:

- Jangan mewajibkan biometrik untuk setiap operasi private key.
- Jangan mewajibkan autentikasi layar kunci untuk setiap operasi private key apabila tidak diperlukan.
- Hindari konfigurasi key yang menyebabkan perubahan enrollment biometrik secara otomatis menginvalidasi key.
- Jangan mengikat identitas instalasi pada data biometrik tertentu.
- Perubahan PIN, password, pattern, atau konfigurasi keamanan layar kunci tidak boleh menjadi alasan invalidasi dalam konfigurasi key yang dipilih, selama platform mengizinkan konfigurasi tersebut.
- Aplikasi harus mendeteksi apabila key tidak tersedia atau tidak dapat digunakan.
- Aplikasi tidak boleh menganggap key baru sebagai identitas instalasi lama tanpa proses verifikasi backend.

Konfigurasi tersebut mengurangi risiko invalidasi yang disebabkan oleh kebijakan autentikasi key. Namun, Android Keystore tetap memiliki kondisi sistem tertentu yang dapat membuat key tidak tersedia atau tidak valid.

#### 4.3.2 Uninstall and Key Persistence

Key Android Keystore terikat dengan identitas aplikasi pada perangkat. Uninstall aplikasi dapat menghapus key yang terkait dengan aplikasi tersebut.

Karena itu, sistem tidak boleh menjanjikan bahwa private key akan tetap tersedia setelah uninstall.

Ketika aplikasi dipasang ulang:

1. Aplikasi memeriksa keberadaan key yang sebelumnya digunakan.
2. Jika key tidak tersedia, aplikasi membuat pasangan key baru.
3. Aplikasi tidak langsung menganggapnya sebagai perangkat baru.
4. Aplikasi menjalankan proses pemulihan identitas instalasi.
5. Backend memeriksa record perangkat dan status registrasi sebelumnya.
6. Backend memverifikasi pemulihan sebelum menghubungkan public key baru dengan perangkat yang sudah terdaftar.

Pembuatan key baru tidak otomatis memberikan slot perangkat baru.

#### 4.3.3 Key Recovery

Apabila key hilang, rusak, atau tidak dapat digunakan:

- Aplikasi harus mendeteksi kondisi tersebut.
- Backend harus mempertahankan record perangkat sebelumnya.
- Pemulihan harus melalui proses verifikasi yang diizinkan backend.
- Public key lama dinonaktifkan setelah penggantian berhasil.
- Public key baru dihubungkan dengan instalasi dan perangkat yang sudah diverifikasi.
- Jika pemulihan tidak dapat diverifikasi, backend tidak boleh memberikan akses berdasarkan fingerprint saja.

Prosedur verifikasi pemulihan dan mekanisme challenge-response ditetapkan pada implementasi keamanan.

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

Registrasi awal perangkat mengikuti alur berikut:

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
- Key Android Keystore yang lama mungkin tidak lagi tersedia.
- Aplikasi dapat membuat key baru setelah proses pemulihan dimulai.
- Perangkat yang kehilangan identitas instalasi tidak otomatis memperoleh slot baru.

### 4.9 Device Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `https://api.skaya.id/api/v1/ours/devices` | Mengambil daftar perangkat terdaftar. |
| GET | `https://api.skaya.id/api/v1/ours/devices/current` | Mengambil informasi perangkat saat ini. |
| GET | `https://api.skaya.id/api/v1/ours/devices/{device_id}` | Mengambil detail perangkat. |
| PATCH | `https://api.skaya.id/api/v1/ours/devices/{device_id}/labels` | Memperbarui label perangkat untuk role aktif. |

Registrasi perangkat dilakukan melalui proses autentikasi awal.

### 4.10 Device Revocation

Revocation merupakan tindakan administratif di sisi server.

Ketika perangkat direvoke:

- Kedua role session dinonaktifkan.
- Access token perangkat harus ditolak segera, meskipun JWT belum kedaluwarsa.
- Refresh token tidak dapat digunakan lagi.
- Slot perangkat aktif dibebaskan.
- Catatan perangkat tetap disimpan untuk kebutuhan audit.

Backend wajib memeriksa status perangkat dan session pada setiap endpoint terproteksi atau menggunakan mekanisme ekuivalen yang menjamin pencabutan akses segera.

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

### 5.4 Session Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `https://api.skaya.id/api/v1/ours/sessions/current` | Mengambil informasi session aktif. |
| GET | `https://api.skaya.id/api/v1/ours/sessions` | Mengambil session yang relevan dengan perangkat. |
| POST | `https://api.skaya.id/api/v1/ours/sessions/switch-role` | Mengaktifkan role session yang dituju. |

**Switch role request:**

`POST https://api.skaya.id/api/v1/ours/sessions/switch-role`

    {
      "role": "aya"
    }

Backend harus memastikan bahwa perangkat memiliki akses ke role tersebut dan session yang sesuai masih valid.

Respons pergantian role memberikan access token yang sesuai dengan role tujuan.

### 5.5 Session Lifecycle

Pergantian role merupakan mekanisme perpindahan konteks penggunaan aplikasi.

Kedua role session tetap independen dan tidak saling menghapus atau menggantikan.

Status session dan perangkat tetap menjadi dasar validasi seluruh request terproteksi.

## 6. Home and Application Data

### 6.1 Home Endpoint

**Endpoint:**

`GET https://api.skaya.id/api/v1/ours/home`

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

## 7. Our Chats

### 7.1 Overview

Our Chats menyimpan arsip percakapan WhatsApp yang diimpor, bukan menyediakan layanan realtime messaging.

Sumber data yang didukung:

1. Import arsip WhatsApp dalam format TXT.
2. Input salinan chat yang ditempelkan langsung oleh pengguna.

Ketentuan:

- Parsing dilakukan di backend.
- Setiap pesan individual disimpan sebagai satu record PostgreSQL.
- Media disimpan di object storage MinIO.
- Proses import harus idempotent.
- Import awal berfokus pada pesan teks dan placeholder untuk attachment yang belum didukung.
- Pengirim pesan harus dipetakan ke username WhatsApp milik Aya atau Sakha sebelum data dikirim.

### 7.2 Import Limits

| Jenis | Batas |
|---|---:|
| Arsip TXT | 10 MB |
| Attachment/media individual | 50 MB |

Attachment merupakan file yang berkaitan dengan pesan, misalnya gambar, video, audio, dokumen, dan jenis media lain yang didukung.

### 7.3 Chats Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `https://api.skaya.id/api/v1/ours/chats` | Mengambil daftar percakapan. |
| GET | `https://api.skaya.id/api/v1/ours/chats/{chat_id}` | Mengambil detail percakapan. |
| GET | `https://api.skaya.id/api/v1/ours/chats/{chat_id}/messages` | Mengambil pesan dalam percakapan. |
| POST | `https://api.skaya.id/api/v1/ours/chats/imports` | Mengirim arsip atau salinan chat untuk diproses. |
| GET | `https://api.skaya.id/api/v1/ours/chats/imports/{import_id}` | Mengambil status import. |

### 7.4 Sender Username Mapping

**Confirmed:** Sebelum mengirim arsip atau salinan chat, pengguna wajib mengisi pemetaan username WhatsApp.

Field yang diperlukan:

| Field | Keterangan |
|---|---|
| `aya_username` | Username atau nama pengirim WhatsApp yang mewakili Aya di dalam arsip. |
| `sakha_username` | Username atau nama pengirim WhatsApp yang mewakili Sakha di dalam arsip. |

Kedua field wajib diisi sebelum proses import dikirim.

Contoh:

    {
      "aya_username": "Aya",
      "sakha_username": "Saka"
    }

Backend menggunakan pemetaan tersebut untuk mengenali pengirim setiap pesan.

Ketentuan:

- Nilai harus sesuai dengan nama atau identitas pengirim yang muncul pada arsip.
- Pemetaan harus dilakukan secara eksplisit oleh pengguna.
- Backend tidak boleh menebak identitas pengirim hanya berdasarkan urutan pesan.
- Pesan dari pengirim yang tidak cocok dengan pemetaan harus ditandai sebagai pengirim yang belum dikenali atau diproses sesuai kebijakan validasi import.
- Pemetaan username merupakan metadata import dan tidak otomatis menjadi identitas akun Ours.

### 7.5 Import Source Types

Endpoint import mendukung dua jenis sumber:

| `source_type` | Keterangan |
|---|---|
| `file` | Arsip WhatsApp TXT yang diunggah. |
| `text` | Salinan chat yang ditempelkan langsung oleh pengguna. |

Keduanya menggunakan proses parsing backend yang sama agar struktur hasil import konsisten.

### 7.6 Import TXT Request

**Endpoint:**

`POST https://api.skaya.id/api/v1/ours/chats/imports`

Request menggunakan `multipart/form-data`.

Contoh field:

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `source_type` | String | Ya | Nilai `file`. |
| `file` | File | Ya | Arsip TXT WhatsApp. |
| `aya_username` | String | Ya | Identitas pengirim Aya pada arsip. |
| `sakha_username` | String | Ya | Identitas pengirim Sakha pada arsip. |
| `conversation_name` | String | Tidak | Nama percakapan jika tersedia. |
| `metadata` | JSON | Tidak | Metadata tambahan. |

Batas ukuran arsip adalah 10 MB.

### 7.7 Pasted Chat Request

**Endpoint:**

`POST https://api.skaya.id/api/v1/ours/chats/imports`

Request menggunakan `application/json`.

Contoh:

    {
      "source_type": "text",
      "chat_text": "12/12/2026, 10:00 - Saka: Halo Aya\n12/12/2026, 10:01 - Aya: Halo!",
      "aya_username": "Aya",
      "sakha_username": "Saka",
      "conversation_name": "WhatsApp Chat"
    }

`chat_text` berisi salinan percakapan yang ditempelkan pengguna.

Kedua username wajib diberikan agar backend dapat memetakan pengirim dengan benar.

### 7.8 Server-side Parsing

**Confirmed:** Seluruh proses parsing dilakukan di server, bukan di aplikasi Android.

Alur:

1. Pengguna memilih import file atau input salinan chat.
2. Pengguna mengisi `aya_username` dan `sakha_username`.
3. Aplikasi mengirim sumber chat dan pemetaan username ke backend.
4. Backend memvalidasi format, ukuran, dan metadata.
5. Backend memecah isi percakapan menjadi pesan individual.
6. Backend mengidentifikasi pengirim setiap pesan.
7. Backend memetakan pengirim kepada role Aya atau Sakha.
8. Backend melakukan normalisasi timestamp, konten, dan metadata pesan.
9. Backend memeriksa duplikasi.
10. Backend menyimpan setiap pesan individual sebagai satu record PostgreSQL.
11. Backend menyimpan attachment yang didukung ke MinIO.
12. Backend menyediakan status dan hasil import kepada aplikasi.

Aplikasi Android tidak bertanggung jawab memecah arsip menjadi record pesan.

### 7.9 Message Record Structure

Setiap pesan individual disimpan sebagai record tersendiri.

Contoh representasi konseptual:

    {
      "message_id": "<message_id>",
      "chat_id": "<chat_id>",
      "sender_role": "sakha",
      "sender_username": "Saka",
      "content": "Halo Aya",
      "message_type": "text",
      "sent_at": "2026-12-12T10:00:00+07:00",
      "is_starred": false,
      "metadata": {}
    }

Satu baris pesan dalam arsip yang berhasil diparsing menjadi satu record pesan.

Record pesan menjadi dasar untuk fitur lanjutan, termasuk:

- Membintangi pesan.
- Mengambil pesan yang dibintangi.
- Pencarian pesan.
- Filter berdasarkan pengirim.
- Pengelompokan pesan berdasarkan percakapan.
- Penambahan metadata pesan.

### 7.10 Duplicate Detection

Proses import menggunakan pemeriksaan duplikasi pada tingkat arsip dan pesan.

Strategi:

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

### 7.11 Import Status

Status import:

| Status | Keterangan |
|---|---|
| `queued` | Menunggu diproses. |
| `processing` | Sedang diproses. |
| `completed` | Seluruh proses berhasil. |
| `completed_with_errors` | Proses selesai dengan sebagian item gagal atau dilewati. |
| `failed` | Proses gagal secara keseluruhan. |

### 7.12 Import Result

Contoh response awal:

    {
      "data": {
        "import_id": "<import_id>",
        "status": "queued"
      }
    }

Status import dapat diperiksa melalui:

`GET https://api.skaya.id/api/v1/ours/chats/imports/{import_id}`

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

### 7.13 Message Pagination

Tampilan awal mengambil 50 pesan terbaru.

Ketika pengguna menggulir ke atas dan mendekati sekitar setengah area data yang sudah dimuat, aplikasi mengambil 50 pesan yang lebih lama.

Ketentuan:

- Pengambilan berikutnya menggunakan cursor pagination.
- Pesan yang lebih lama dimuat secara bertahap.
- Posisi scroll pengguna harus dipertahankan agar tampilan tidak meloncat.
- Data yang sudah dimuat tidak perlu diminta ulang selama masih tersedia di cache aplikasi.
- API menyediakan urutan data yang konsisten agar klien dapat menampilkan percakapan secara kronologis.

**Request:**

`GET https://api.skaya.id/api/v1/ours/chats/{chat_id}/messages?limit=50&before=<cursor>`

### 7.14 Starred Messages

Struktur penyimpanan pesan harus mendukung fitur membintangi pesan.

Setiap record pesan memiliki status:

`is_starred`

Nilai awal:

`false`

Status tersebut dapat diperbarui melalui endpoint pesan ketika fitur membintangi pesan diimplementasikan.

Fitur dan endpoint khusus starred messages dapat ditambahkan tanpa mengubah konsep dasar satu pesan sebagai satu record.

### 7.15 Realtime Messaging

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
| POST | `https://api.skaya.id/api/v1/ours/signals` | Mengirim Signal kepada role tujuan. |
| GET | `https://api.skaya.id/api/v1/ours/signals` | Mengambil daftar Signals. |
| GET | `https://api.skaya.id/api/v1/ours/signals/{signal_id}` | Mengambil detail Signal. |
| POST | `https://api.skaya.id/api/v1/ours/signals/{signal_id}/seen` | Menandai Signal telah dilihat. |

### 8.3 Send Signal Request

**Request:**

`POST https://api.skaya.id/api/v1/ours/signals`

    {
      "target_role": "aya",
      "type": "<signal_type>",
      "payload": {}
    }

`type` dan struktur `payload` disesuaikan berdasarkan jenis Signal yang didukung.

Detail payload dapat disempurnakan setelah pengujian UI aplikasi pada dua perangkat.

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

Riwayat permanen hanya disimpan apabila pengguna secara eksplisit memilih tindakan UI:

`Simpan lokasi`

Riwayat terikat pada `saved_by_role`.

Ketentuan:

- Riwayat hanya dapat dilihat oleh role yang menyimpannya.
- Backend wajib memvalidasi hak akses role terhadap data.
- Update dan restore riwayat harus mengikuti otorisasi yang sama.
- Pembaruan lokasi biasa tidak otomatis masuk ke riwayat permanen.

### 9.5 Tracking Update Policy

Selama sesi tracking aktif:

- Perangkat mengirim update ketika terjadi perubahan jarak yang bermakna.
- Update berkala juga dikirim setiap 3–5 detik.
- Pengiriman tunduk pada batasan Android background execution, konektivitas, dan konsumsi baterai.

Interval 3–5 detik merupakan target perilaku produk, bukan jaminan bahwa setiap update pasti diterima backend pada interval tersebut.

Masa berlaku awal permintaan lokasi selama lima menit bukan batas durasi sesi tracking yang sudah berhasil dimulai.

### 9.6 Whereabouts Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `https://api.skaya.id/api/v1/ours/whereabouts/requests` | Membuat permintaan lokasi. |
| GET | `https://api.skaya.id/api/v1/ours/whereabouts/requests/{request_id}` | Mengambil status permintaan lokasi. |
| POST | `https://api.skaya.id/api/v1/ours/whereabouts/sessions` | Memulai sesi tracking. |
| GET | `https://api.skaya.id/api/v1/ours/whereabouts/sessions/{session_id}` | Mengambil status sesi tracking. |
| POST | `https://api.skaya.id/api/v1/ours/whereabouts/sessions/{session_id}/stop` | Menghentikan sesi tracking. |
| POST | `https://api.skaya.id/api/v1/ours/whereabouts/locations` | Mengirim pembaruan lokasi. |
| GET | `https://api.skaya.id/api/v1/ours/whereabouts/devices/{device_id}/latest` | Mengambil lokasi terbaru perangkat. |
| POST | `https://api.skaya.id/api/v1/ours/whereabouts/history` | Menyimpan lokasi ke riwayat secara eksplisit. |
| GET | `https://api.skaya.id/api/v1/ours/whereabouts/history` | Mengambil riwayat yang diizinkan. |

### 9.7 Location Payload

**Request:**

`POST https://api.skaya.id/api/v1/ours/whereabouts/locations`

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

Lifecycle tracking session, expiry, dan penanganan perangkat offline diselesaikan pada implementasi.

## 10. Media Access

### 10.1 Overview

Media disimpan pada private object storage MinIO.

Klien tidak boleh mengakses bucket privat secara langsung.

Seluruh akses media harus melalui backend agar backend dapat melakukan autentikasi dan otorisasi sebelum memberikan file kepada klien.

### 10.2 Media Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `https://api.skaya.id/api/v1/ours/media` | Mengunggah media. |
| GET | `https://api.skaya.id/api/v1/ours/media/{media_id}` | Mengakses atau melakukan preview media. |
| GET | `https://api.skaya.id/api/v1/ours/media/{media_id}/download` | Mengunduh media. |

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

Ketentuan:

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

Aplikasi menerima push notification ketika update baru tersedia.

FCM digunakan untuk memberi tahu aplikasi bahwa pembaruan tersedia. Setelah menerima notifikasi, aplikasi memanggil endpoint update untuk mengambil informasi versi terbaru.

FCM bukan sumber utama informasi versi aplikasi.

### 11.2 Update Endpoint

`GET https://api.skaya.id/api/v1/ours/app/updates/android`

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
4. Aplikasi memanggil `GET https://api.skaya.id/api/v1/ours/app/updates/android`.
5. Backend mengembalikan informasi versi terbaru.
6. Aplikasi menampilkan informasi pembaruan kepada pengguna.

Aplikasi juga dapat memeriksa endpoint ketika startup atau pada kesempatan tertentu sebagai mekanisme fallback jika push notification tidak diterima.

### 11.4 Update Policy

Detail manifest, distribusi APK, verifikasi integritas file, dan minimum supported version diselesaikan pada implementasi.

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

Contoh:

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

Status code yang digunakan mengikuti perilaku masing-masing endpoint.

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

## 14. Pagination, Filtering, and Sorting

Endpoint yang mengembalikan koleksi data dapat menyediakan pagination.

Rancangan awal menggunakan cursor pagination.

Contoh:

`https://api.skaya.id/api/v1/ours/chats/{chat_id}/messages?limit=50&before=<cursor>`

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
- Kehilangan key tidak boleh otomatis memberikan identitas perangkat baru.

### 15.4 Sensitive Data

- Token tidak boleh dicatat dalam log.
- Token tidak boleh disimpan dalam APK.
- Token tidak boleh dikirim melalui query string.
- FCM token diperlakukan sebagai data sensitif.
- Informasi lokasi hanya diberikan kepada role dan session yang berhak.
- Public key bukan secret, tetapi tetap harus dikaitkan dengan perangkat yang benar.
- Data fingerprint hanya digunakan sesuai kebutuhan identifikasi dan keamanan perangkat.
- Salinan arsip chat dan isi pesan harus diperlakukan sebagai data privat.

### 15.5 Rate Limiting

Rate limiting diterapkan terutama pada:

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

Batas numerik per endpoint ditetapkan pada implementasi.

## 16. WebSocket and Realtime

REST API tetap menjadi jalur utama untuk operasi data.

WebSocket/Socket.IO dapat digunakan untuk:

- Connection status.
- Realtime signaling.
- Realtime event notification.
- Informasi perubahan status yang membutuhkan pembaruan cepat.

WebSocket bukan jalur utama pengiriman data lokasi Whereabouts.

Update lokasi tetap menggunakan endpoint HTTP:

`POST https://api.skaya.id/api/v1/ours/whereabouts/locations`

Kebijakan autentikasi, event names, payload, reconnect, dan acknowledgement WebSocket didokumentasikan secara terpisah.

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
- Import dan input salinan chat.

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

## 18. Implementation Notes

Detail berikut diselesaikan pada tahap implementasi aplikasi dan backend tanpa mengubah keputusan dasar dalam dokumen ini:

| Area | Detail implementasi |
|---|---|
| Authentication | Detail validasi token Google dan allowlist. |
| Devices | Prosedur pemulihan instalasi setelah reinstall. |
| Device Binding | Algoritma key, format public key, challenge-response, dan rotasi key. |
| Sessions | Detail response dan token rotation ketika pergantian role. |
| Token | Absolute lifetime dan idle timeout refresh token. |
| Home | Field dan struktur response Home. |
| Chats | Detail parser untuk variasi format export WhatsApp. |
| Chats | Algoritma identitas pesan untuk deduplikasi. |
| Chats | Penanganan username yang tidak cocok dengan pemetaan. |
| Chats | Detail attachment dan error per item. |
| Signals | Daftar `type` dan struktur payload final. |
| Signals | Detail status delivery dan acknowledgement. |
| Whereabouts | Lifecycle tracking session, expiry, dan penanganan perangkat offline. |
| Whereabouts | Idempotency dan penanganan update lokasi terlambat. |
| Media | Daftar MIME type dan format media yang didukung. |
| Media | Detail range request dan streaming media. |
| App Updates | Struktur manifest dan verifikasi integritas APK. |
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

**End of Active Documentation — OURS API v1**