# OURS API Documentation

> **Status:** Draft  
> **API Version:** v1  
> **Base Path:** `/api/v1`  
> **Protocol:** HTTPS  
> **Architecture:** REST API + JSON  
> **Backend:** Node.js + Fastify

## 1. Tujuan dan Ruang Lingkup

Dokumen ini mendefinisikan kontrak komunikasi antara aplikasi Ours dan backend API.

Cakupan dokumentasi meliputi:

- Autentikasi Google.
- Registrasi dan pengelolaan perangkat.
- Session dan role.
- Informasi utama aplikasi.
- Import arsip WhatsApp.
- Signals.
- Whereabouts.
- Akses media.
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

Semua endpoint REST menggunakan prefix:

`/api/v1`

Contoh:

`https://api.ours.example/api/v1/devices`

Domain di atas hanya contoh. Domain produksi belum ditetapkan dalam dokumen ini.

### 2.2 Versioning

**Confirmed:** URL-based versioning.

Versi API ditempatkan di awal path:

- `/api/v1/...`
- `/api/v2/...` apabila suatu saat diperlukan versi baru.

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

Upload file dapat menggunakan mekanisme khusus dan tidak harus menggunakan JSON sebagai payload file.

### 2.5 Character Encoding

Seluruh data JSON menggunakan UTF-8.

## 3. Authentication

### 3.1 Authentication Mechanism

Ours menggunakan Google Sign-In sebagai metode autentikasi awal.

Google ID token hanya digunakan sebagai bukti autentikasi awal. Token tersebut bukan access token untuk mengakses endpoint Ours.

Backend bertanggung jawab untuk:

1. Memvalidasi Google ID token.
2. Memastikan token diterbitkan oleh Google.
3. Memeriksa audience dan masa berlaku token.
4. Mengambil identitas Google berdasarkan `sub`.
5. Memeriksa apakah identitas tersebut termasuk dalam allowlist Ours.
6. Melanjutkan proses autentikasi apabila seluruh pemeriksaan berhasil.

Akun Google lain yang tidak diizinkan harus ditolak.

### 3.2 Access Token

Access token menggunakan JWT.

Ketentuan:

- Digunakan untuk mengakses endpoint terproteksi.
- Masa berlaku sekitar 15 menit.
- Dikirim melalui HTTP Authorization header.
- Tidak boleh dikirim melalui URL atau query parameter.

Contoh:

`Authorization: Bearer <access_token>`

### 3.3 Refresh Token

Refresh token menggunakan token opaque yang dihasilkan secara acak.

Ketentuan:

- Masa berlaku awal 12 bulan.
- Backend hanya menyimpan hash token.
- Token dirotasi setiap refresh berhasil.
- Token lama tidak dapat digunakan kembali.
- Reuse token memicu penanganan keamanan terhadap token family atau session terkait.

Masa berlaku absolut dan idle timeout masih TBD.

### 3.4 Authentication Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/auth/google` | Memulai autentikasi menggunakan Google ID token. |
| POST | `/auth/refresh` | Memperbarui access token menggunakan refresh token. |

**Proposed request — Google authentication**

`POST /api/v1/auth/google`

    {
      "id_token": "<google_id_token>",
      "device": {
        "installation_id": "<installation_id>",
        "label": "<device_label>",
        "model": "<device_model>",
        "platform": "android",
        "app_version": "<app_version>"
      }
    }

Struktur tersebut merupakan rancangan awal. Detail registrasi perangkat dan metadata yang wajib dikirim masih perlu disepakati.

**Proposed response**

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
        "available_roles": [
          "sakha",
          "aya"
        ]
      }
    }

Respons di atas adalah rancangan, bukan kontrak final. Khususnya, keputusan apakah autentikasi Google langsung melakukan registrasi perangkat atau menggunakan tahap terpisah masih perlu ditetapkan.

**Proposed request — Refresh**

`POST /api/v1/auth/refresh`

    {
      "refresh_token": "<refresh_token>"
    }

Refresh yang berhasil mengembalikan access token baru dan refresh token hasil rotasi.

## 4. Device Management

### 4.1 Device Model

Setiap perangkat terdaftar memiliki satu `device_id` dan satu `owner_role` tetap.

Nilai `owner_role`:

- `sakha`
- `aya`

`owner_role` tidak berubah ketika pengguna berganti active role.

Setiap perangkat mendapatkan akses ke kedua role, tetapi penentuan target perangkat untuk Whereabouts dan routing Signals menggunakan `owner_role`.

### 4.2 Device Limits

Ketentuan perangkat:

- Maksimal empat perangkat unik terdaftar secara global.
- Maksimal dua perangkat yang dihitung untuk masing-masing role.
- Satu perangkat dihitung satu kali, meskipun memiliki dua role session.
- Perangkat yang direvoke tidak lagi menggunakan slot perangkat aktif.

### 4.3 Proposed Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/devices` | Mengambil daftar perangkat yang terdaftar. |
| GET | `/devices/current` | Mengambil informasi perangkat saat ini. |
| GET | `/devices/{device_id}` | Mengambil detail perangkat. |

Operasi registrasi perangkat dapat dilakukan melalui autentikasi awal atau endpoint terpisah. Keputusan final masih TBD.

### 4.4 Device Revocation

Revocation merupakan tindakan administratif di sisi server.

Ketika perangkat direvoke:

- Kedua role session dinonaktifkan.
- Access token perangkat harus ditolak segera, meskipun JWT belum kedaluwarsa.
- Refresh token tidak dapat digunakan lagi.
- Slot perangkat aktif dibebaskan.
- Catatan perangkat tetap disimpan untuk kebutuhan audit.

Revocation tidak sama dengan logout biasa.

Endpoint administratif untuk revocation belum ditetapkan dalam kontrak aplikasi Android.

## 5. Sessions and Roles

### 5.1 Independent Role Sessions

Satu perangkat dapat memiliki session terpisah untuk:

- `sakha`
- `aya`

Setiap session terikat pada kombinasi `device_id` dan `role`.

Pergantian role mengaktifkan session yang sesuai selama session tersebut masih valid.

Klien tidak boleh mengubah role dari session yang sedang aktif hanya dengan mengirimkan parameter role yang berbeda.

### 5.2 Proposed Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/sessions/current` | Mengambil informasi session aktif. |
| GET | `/sessions` | Mengambil session yang relevan dengan perangkat. |
| POST | `/sessions/switch-role` | Mengaktifkan role session yang dituju. |

**Proposed request — Switch role**

`POST /api/v1/sessions/switch-role`

    {
      "role": "aya"
    }

Backend harus memastikan bahwa perangkat memang memiliki akses ke role tersebut dan session yang sesuai masih valid.

**TBD:** Mekanisme aktivasi session, bentuk respons, serta apakah operasi pergantian role memerlukan penerbitan access token baru.

Tidak ditetapkan endpoint logout reguler pada draft ini karena perilaku logout pada UX Ours belum diselaraskan sepenuhnya dengan kebijakan session yang sudah ada.

## 6. Home and Application Data

### 6.1 Overview Endpoint

**Proposed:**

`GET /api/v1/home`

Endpoint ini dapat digunakan untuk mengambil data awal halaman utama dalam satu request.

Contoh kelompok informasi:

- Informasi role aktif.
- Informasi perangkat saat ini.
- Ringkasan Signals.
- Status atau ringkasan Whereabouts.
- Informasi aplikasi yang relevan.

**TBD:** Field dan struktur respons final. Data yang terlalu dinamis atau membutuhkan pembaruan realtime tidak harus dimasukkan ke endpoint ini.

## 7. Our Chats

### 7.1 Overview

Our Chats menyimpan arsip percakapan WhatsApp yang diimpor, bukan menyediakan layanan realtime messaging.

Ketentuan:

- Pesan individual disimpan sebagai record PostgreSQL.
- Media disimpan di object storage.
- Proses import harus idempotent.
- Import awal berfokus pada pesan teks dan placeholder untuk attachment yang belum didukung.

### 7.2 Proposed Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/chats` | Mengambil daftar percakapan. |
| GET | `/chats/{chat_id}` | Mengambil detail percakapan. |
| GET | `/chats/{chat_id}/messages` | Mengambil pesan dalam percakapan. |
| POST | `/chats/imports` | Membuat proses import arsip. |
| GET | `/chats/imports/{import_id}` | Mengambil status import. |

### 7.3 Import Contract

Rancangan alur:

1. Klien memulai proses import.
2. Backend membuat identitas import.
3. Klien mengirim arsip sesuai mekanisme upload yang disepakati.
4. Backend memproses dan memvalidasi arsip.
5. Backend menyimpan pesan dan metadata.
6. Backend memastikan import tidak menghasilkan duplikasi.
7. Klien dapat memeriksa status proses import.

**TBD:**

- Apakah upload dilakukan melalui backend atau presigned URL MinIO.
- Format request dan metadata import.
- Strategi identifikasi duplikasi.
- Format hasil import dan error per item.
- Batas ukuran arsip dan attachment.

### 7.4 Message Pagination

Endpoint pesan menggunakan pagination.

Contoh:

`GET /api/v1/chats/{chat_id}/messages?limit=50&cursor=<cursor>`

Cursor pagination menjadi rancangan awal agar pengambilan pesan dalam arsip besar lebih efisien.

Struktur cursor dan urutan pengambilan pesan masih TBD.

## 8. Signals

### 8.1 Overview

Signals merupakan mekanisme pengiriman sinyal kepada role tertentu.

Routing perangkat menggunakan `owner_role`, bukan active role.

Apabila terdapat beberapa perangkat aktif dengan `owner_role` yang sesuai, seluruh perangkat aktif tersebut menjadi target pengiriman.

### 8.2 Proposed Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/signals` | Mengirim signal kepada role tujuan. |
| GET | `/signals` | Mengambil daftar Signals. |
| GET | `/signals/{signal_id}` | Mengambil detail Signal. |
| POST | `/signals/{signal_id}/seen` | Menandai Signal telah dilihat. |

### 8.3 Proposed Request

`POST /api/v1/signals`

    {
      "target_role": "aya",
      "type": "<signal_type>",
      "payload": {}
    }

`type` dan struktur `payload` perlu ditetapkan berdasarkan jenis Signal yang didukung.

### 8.4 Delivery and Seen Status

Status terkirim dan status dilihat harus dibedakan.

Penerimaan pesan oleh FCM bukan bukti bahwa pengguna telah melihat notifikasi.

Payload push harus bersifat netral, misalnya:

`Ada sinyal baru.`

Detail isi Signal diambil melalui API setelah klien melakukan otorisasi.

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

### 9.2 Latest Location

Lokasi terbaru disimpan sebagai data lokasi terkini per perangkat.

Pembaruan lokasi tidak otomatis berarti menyimpan riwayat perjalanan.

### 9.3 Location History

Riwayat permanen hanya disimpan apabila pengguna secara eksplisit memilih `Simpan pelacakan`.

Riwayat terikat pada `saved_by_role`.

Backend wajib memvalidasi bahwa role yang mengakses, memperbarui, atau memulihkan riwayat merupakan role yang memiliki hak atas data tersebut.

### 9.4 Tracking Update Policy

Selama sesi tracking aktif:

- Perangkat mengirim update ketika terjadi perubahan jarak yang bermakna.
- Update berkala juga dikirim setiap 3–5 detik.
- Pengiriman tunduk pada batasan Android background execution, konektivitas, dan konsumsi baterai.

Interval 3–5 detik merupakan target perilaku produk, bukan jaminan bahwa setiap update pasti diterima backend pada interval tersebut.

### 9.5 Proposed Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| POST | `/whereabouts/requests` | Membuat permintaan lokasi. |
| GET | `/whereabouts/requests/{request_id}` | Mengambil status permintaan lokasi. |
| POST | `/whereabouts/sessions` | Memulai sesi tracking. |
| GET | `/whereabouts/sessions/{session_id}` | Mengambil status sesi tracking. |
| POST | `/whereabouts/sessions/{session_id}/stop` | Menghentikan sesi tracking. |
| POST | `/whereabouts/locations` | Mengirim pembaruan lokasi. |
| GET | `/whereabouts/devices/{device_id}/latest` | Mengambil lokasi terbaru perangkat. |
| POST | `/whereabouts/history` | Menyimpan riwayat tracking secara eksplisit. |
| GET | `/whereabouts/history` | Mengambil riwayat yang diizinkan. |

Semua endpoint pada bagian ini masih merupakan rancangan kontrak.

### 9.6 Location Payload

**Proposed request:**

`POST /api/v1/whereabouts/locations`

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

Nilai koordinat harus divalidasi. `recorded_at` menunjukkan waktu pengambilan lokasi oleh perangkat, sedangkan backend tetap mencatat waktu penerimaan data.

**TBD:**

- Mekanisme autentikasi dan otorisasi khusus update lokasi.
- Validasi kepemilikan session.
- Idempotency dan penanganan update terlambat.
- Mekanisme penghentian sesi ketika perangkat offline.
- Bentuk respons dan penanganan lokasi yang sudah kedaluwarsa.
- Detail penyimpanan riwayat.

## 10. Media Access

### 10.1 Overview

Media disimpan pada object storage privat.

Klien tidak boleh mengakses bucket privat secara langsung tanpa mekanisme otorisasi.

Backend harus memvalidasi hak akses terhadap resource sebelum memberikan akses media.

### 10.2 Proposed Endpoints

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | `/media/{media_id}` | Mengambil informasi atau akses media. |

**TBD:**

- Apakah media dikirim melalui streaming backend atau presigned URL.
- Masa berlaku URL akses.
- Kebijakan download dan preview.
- Validasi MIME type dan ukuran file.
- Mekanisme upload media.

## 11. App Updates

### 11.1 Overview

Ours dapat menyediakan informasi pembaruan aplikasi Android melalui endpoint HTTPS.

### 11.2 Proposed Endpoint

`GET /api/v1/app/updates/android`

Endpoint dapat menyediakan informasi:

- Versi aplikasi.
- Version code.
- Version name.
- Ukuran file.
- Informasi rilis.
- URL download.
- Status apakah pembaruan wajib atau opsional.

**TBD:** Bentuk manifest, kebijakan distribusi APK, verifikasi integritas file, dan aturan minimum supported version.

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

Rancangan awal menggunakan cursor pagination:

`?limit=50&cursor=<cursor>`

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

## 15. Authorization and Security

### 15.1 General Rules

Semua endpoint terproteksi harus:

1. Memvalidasi access token.
2. Memeriksa status session.
3. Memeriksa status perangkat.
4. Memvalidasi role dan kepemilikan resource.
5. Menolak akses yang tidak diizinkan.

Validasi JWT saja tidak cukup untuk memastikan perangkat masih aktif. Status revoke harus tetap berlaku segera.

### 15.2 Resource-Level Authorization

Backend tidak boleh hanya mengandalkan identitas role yang dikirim klien.

Hak akses harus ditentukan dari session yang tervalidasi dan hubungan resource di sisi server.

### 15.3 Sensitive Data

- Token tidak boleh dicatat dalam log.
- Token tidak boleh disimpan dalam APK.
- Token tidak boleh dikirim melalui query string.
- FCM token diperlakukan sebagai data sensitif.
- Informasi lokasi hanya diberikan kepada role dan session yang berhak.

### 15.4 Rate Limiting

Rate limiting harus diterapkan terutama pada:

- Google authentication.
- Refresh token.
- Registrasi perangkat.
- Pengiriman Signals.
- Pembuatan tracking request.
- Update lokasi.
- Operasi import.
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

Kebijakan autentikasi, event names, payload, reconnect, dan acknowledgement WebSocket akan didokumentasikan secara terpisah.

## 17. Pending Decisions

Daftar berikut harus diselesaikan sebelum kontrak API dianggap final.

| Area | Keputusan yang diperlukan |
|---|---|
| Google Auth | Apakah autentikasi sekaligus mendaftarkan perangkat? |
| Devices | Apakah registrasi perangkat memiliki endpoint tersendiri? |
| Sessions | Apakah pergantian role menerbitkan access token baru? |
| Sessions | Bagaimana kebijakan logout per role disajikan pada API? |
| Token | Berapa batas absolute lifetime dan idle timeout refresh token? |
| Home | Field apa saja yang masuk ke response home? |
| Chats | Upload melalui backend atau presigned URL? |
| Chats | Bagaimana identifikasi import dan deduplikasi pesan? |
| Signals | Daftar `type` dan struktur payload yang didukung? |
| Whereabouts | Detail lifecycle tracking session dan expiry? |
| Whereabouts | Apakah lokasi dikirim melalui HTTP biasa atau mekanisme khusus? |
| Media | Streaming backend atau presigned URL? |
| App Updates | Struktur manifest dan verifikasi integritas APK? |
| API | Apakah semua endpoint memakai response envelope yang sama? |
| API | Batas rate limit dan pagination per endpoint? |

## 18. Related Documentation

Dokumen ini berkaitan dengan:

- `OURS-PROJECT-OVERVIEW.md`
- `architecture/OURS-ARCHITECTURE.md`
- `technical/OURS-DATA-MODEL.md`
- `technical/OURS-SECURITY.md`
- `features/OURS-WHEREABOUTS.md`

Dokumen terkait tidak otomatis berubah ketika OURS-API.md diperbarui. Setiap perubahan lintas dokumen harus ditinjau secara terpisah.

---

**End of Draft — OURS API v1**