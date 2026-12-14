# OURS — Data Model

> **Status:** Draft konseptual  
> **Database utama:** PostgreSQL  
> **Object storage:** MinIO  
> **Dokumen ini:** Rancangan entitas, relasi, dan aturan integritas; belum merupakan migration SQL final.

## 1. Tujuan

Dokumen ini menjadi acuan awal untuk merancang penyimpanan data Ours. Fokusnya adalah memisahkan identitas akun, perangkat, sesi role, data fitur, dan media agar aturan keamanan serta perilaku aplikasi dapat diterapkan secara konsisten.

Rancangan harus mengikuti keputusan produk yang telah disepakati:

- Ours menggunakan satu Google Account bersama yang diverifikasi melalui backend dan allowlist.
- Pengguna dapat memilih role aktif Sakha atau Aya. Role aktif bukan bukti identitas fisik orang yang sedang memegang perangkat.
- Maksimal empat perangkat unik aktif secara keseluruhan.
- Setiap perangkat yang terdaftar dapat mengakses kedua role.
- Setiap perangkat memiliki satu pemilik utama tetap (`sakha` atau `aya`); pemilik utama menentukan target perangkat untuk Whereabouts dan routing Signals, bukan role yang sedang aktif.
- Setiap perangkat dapat memiliki sesi Sakha dan Aya yang terpisah.
- Tidak ada alur logout pengguna pada penggunaan normal; aplikasi mempertahankan sesi secara otomatis selama sesi masih valid.
- Revoke adalah pencabutan administratif dari server, berbeda dari logout. Revoke menonaktifkan seluruh sesi kedua role pada perangkat dan membebaskan slot kuota, sementara record perangkat dipertahankan untuk audit.
- Our Chats adalah arsip impor yang dibaca, bukan sistem chat baru.
- Impor awal menggunakan ekspor WhatsApp TXT dengan media; pemrosesan awal berfokus pada pesan teks dan placeholder lampiran yang belum didukung.
- Whereabouts bersifat on-demand; riwayat permanen hanya disimpan melalui tindakan eksplisit “Simpan pelacakan” dan hanya dapat dilihat oleh role penyimpan.

## 2. Prinsip Pemodelan

1. Gunakan UUID sebagai primary key internal untuk entitas utama.
2. Simpan waktu operasional sebagai `timestamptz` dan gunakan UTC pada backend.
3. Terapkan foreign key, unique constraint, check constraint, dan transaksi untuk menjaga integritas.
4. Jangan menyimpan file media besar sebagai `bytea` di PostgreSQL. Simpan objek di MinIO dan metadata di PostgreSQL.
5. Jangan menggunakan email sebagai identitas utama akun Google; gunakan nilai `sub` yang sudah diverifikasi.
6. Jangan menyamakan akun Google, role aktif, perangkat, dan sesi.
7. Hitung kuota berdasarkan perangkat unik, bukan jumlah sesi role.
8. Pisahkan lokasi terkini dari riwayat lokasi yang disimpan secara eksplisit.
9. Backend adalah sumber kebenaran untuk otorisasi dan data bersama; cache Android bukan sumber kebenaran.

## 3. Identitas dan Akses

### 3.1 `google_accounts`

Mewakili akun Google yang diizinkan mengakses Ours.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `google_sub` | Subject identifier dari Google; unik dan wajib |
| `email` | Email terverifikasi untuk informasi/operasional |
| `display_name` | Nama tampilan opsional |
| `status` | `active` atau `disabled` |
| `created_at` | Waktu pembuatan record |
| `updated_at` | Waktu perubahan terakhir |

Aturan:
- `google_sub` wajib unik.
- Backend memverifikasi Google ID token sebelum menggunakan klaim `sub`.
- ID token Google mentah tidak disimpan sebagai kredensial sesi Ours.
- Akun yang tidak ada dalam allowlist menerima pesan netral: **“Akun Google tidak terdaftar.”**

### 3.2 `devices`

Mewakili satu instalasi aplikasi Ours yang telah didaftarkan.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `google_account_id` | FK ke `google_accounts.id` |
| `installation_id` | Identifier acak untuk instalasi; unik dalam lingkup akun |
| `device_name` | Label perangkat yang dapat ditampilkan |
| `manufacturer` | Produsen perangkat, misalnya Infinix atau Samsung |
| `model_name` | Model perangkat untuk tampilan dan identifikasi manusia; bukan identifier utama |
| `owner_role` | Pemilik utama tetap: `sakha` atau `aya` |
| `platform` | Platform, untuk tahap awal `android` |
| `app_version` | Versi aplikasi terakhir yang dilaporkan |
| `status` | `active` atau `revoked` |
| `registered_at` | Waktu perangkat didaftarkan |
| `last_seen_at` | Waktu terakhir perangkat terlihat oleh backend |
| `revoked_at` | Waktu pencabutan, nullable |

Aturan:
- Maksimal **empat perangkat aktif** untuk satu akun Ours.
- Setiap perangkat otomatis dapat membuat sesi untuk role Sakha dan Aya.
- Dua sesi role pada satu perangkat tetap dihitung sebagai satu perangkat.
- `owner_role` ditetapkan ketika perangkat didaftarkan dan menjadi pemetaan perangkat fisik ke role pemilik.
- Pemilik utama tidak berubah hanya karena pengguna berpindah role. Perubahan pemilik, jika diperlukan, dilakukan melalui administrasi server.
- Model dan produsen HP hanya metadata tampilan; `installation_id` tetap menjadi identifier instalasi.
- Pengecekan kuota harus atomik agar dua proses registrasi bersamaan tidak melampaui batas.
- Revoke dilakukan oleh developer/administrator melalui server, bukan akibat menutup aplikasi atau berpindah role.
- Perangkat revoked langsung tidak dihitung dalam kuota aktif sehingga slot tersedia kembali. Record perangkat tetap disimpan sebagai audit trail.
- Revoke menonaktifkan kedua sesi role, menolak refresh token, dan membuat backend menolak access token berikutnya meskipun JWT belum mencapai `exp`.

**Catatan keamanan:** `installation_id` membantu mengenali instalasi, tetapi bukan bukti kuat bahwa perangkat tidak dapat dipalsukan. Device attestation atau key binding dapat dievaluasi kemudian; jangan menganggapnya sudah diterapkan.

### 3.3 `role_sessions`

Satu record mewakili satu sesi untuk satu kombinasi perangkat dan role.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `device_id` | FK ke `devices.id` |
| `role` | `sakha` atau `aya` |
| `status` | `active`, `revoked`, atau `expired` |
| `refresh_token_hash` | Hash refresh token, bukan token mentah |
| `token_family_id` | Identifier untuk mengelola rotasi/reuse detection bila dipakai |
| `created_at` | Waktu sesi dibuat |
| `last_used_at` | Waktu terakhir digunakan |
| `expires_at` | Waktu kedaluwarsa |
| `revoked_at` | Waktu pencabutan, nullable |

Aturan:
- Sesi Sakha dan Aya disimpan dan divalidasi secara independen.
- Sesi Sakha dan Aya terpisah dan masing-masing terikat pada `device_id` serta `role`.
- Penggunaan normal tidak menyediakan tombol atau alur logout. Aplikasi melanjutkan sesi secara otomatis selama sesi perangkat masih valid.
- Revoke perangkat mencabut semua sesi role pada perangkat.
- Backend harus memeriksa status perangkat/sesi pada request terlindungi agar JWT dari perangkat revoked langsung ditolak.
- Role tidak boleh diubah hanya dengan mengirim nilai role berbeda pada request yang sudah terautentikasi.

Rancangan awal mengasumsikan paling banyak satu sesi aktif untuk setiap kombinasi `device_id + role`. Jika nantinya satu instalasi perlu beberapa sesi paralel untuk role yang sama, constraint ini harus ditinjau ulang.

Keputusan/rekomendasi token yang diterima untuk rancangan:
- Access token menggunakan JWT dengan masa berlaku sekitar 15 menit.
- Refresh token menggunakan opaque token acak dengan masa berlaku awal 12 bulan.
- Refresh token dirotasi setiap kali refresh berhasil; token lama langsung tidak berlaku.
- Refresh token disimpan sebagai hash di database.
- Masa berlaku refresh token dapat diperpanjang melalui sliding expiration selama sesi masih memenuhi kebijakan server. Batas absolut, idle timeout, dan kebijakan reuse detection perlu ditetapkan pada dokumen keamanan sebelum implementasi.
- Tidak ada logout pengguna untuk penggunaan normal. Pencabutan akses dilakukan melalui revoke administratif atau kebijakan kedaluwarsa sesi.

### 3.4 `fcm_device_tokens`

Token FCM dipisahkan dari tabel perangkat agar token dapat diperbarui tanpa mengubah identitas perangkat.

Kolom konseptual: `id`, `device_id`, `token`, `status`, `created_at`, `updated_at`, `last_success_at`.

Token FCM adalah data sensitif operasional. Jangan tampilkan ke UI atau tulis ke log umum. Token lama perlu dinonaktifkan ketika FCM memberikan indikasi token tidak valid.

## 4. Media dan Object Storage

### 4.1 `media_objects`

Menyimpan metadata objek yang file fisiknya berada di MinIO.

Kolom konseptual:
- `id` — UUID.
- `bucket` — nama bucket privat.
- `object_key` — key internal objek.
- `original_filename` — opsional, disanitasi.
- `content_type` — MIME type yang sudah divalidasi.
- `size_bytes` — ukuran objek.
- `checksum` — checksum untuk integritas.
- `uploaded_by_device_id` — perangkat pengunggah, nullable jika sumber lain.
- `status` — `pending`, `ready`, atau `deleted`.
- `created_at`, `updated_at`.

Aturan:
- `object_key` bukan URL publik.
- Bucket MinIO bersifat privat.
- Backend memeriksa otorisasi sebelum memberi akses baca atau URL sementara.
- Proses upload perlu menangani metadata yang tercipta tetapi upload gagal, serta objek yang berhasil diunggah tetapi metadata gagal disimpan.
- Sediakan cleanup/reconciliation untuk objek yatim.

## 5. Our Chats

Our Chats menyimpan arsip hasil impor. Tidak ada tabel pesan untuk percakapan realtime baru.

### 5.1 `chat_imports`

Mewakili satu batch/proses impor.

Kolom konseptual: `id`, `source_label`, `source_fingerprint`, `status`, `started_at`, `completed_at`, `created_by_device_id`, `summary_json`, `created_at`.

Status awal yang mungkin: `queued`, `processing`, `completed`, `partial`, `failed`.

### 5.2 `conversations`

Mewakili percakapan yang ditemukan di dalam arsip.

Kolom konseptual: `id`, `external_conversation_key`, `title`, `source_type`, `created_at`, `updated_at`.

### 5.3 `chat_messages`

Setiap pesan disimpan sebagai satu record.

Kolom konseptual:
- `id`.
- `conversation_id` — FK ke `conversations`.
- `import_id` — FK ke `chat_imports` yang pertama kali memasukkan pesan.
- `source_message_key` — identifier sumber jika tersedia.
- `sender_label`.
- `message_type`.
- `content_text` — nullable untuk pesan non-teks.
- `sent_at` — waktu pesan dari sumber.
- `dedupe_fingerprint` — fingerprint deterministik pesan.
- `source_occurrence` — pembeda jika beberapa pesan memiliki timestamp, pengirim, dan isi yang identik.
- `created_at`.

### 5.4 `chat_message_attachments`

Relasi satu-ke-banyak antara pesan dan lampiran, agar satu pesan dapat memiliki lebih dari satu media.

Kolom konseptual: `id`, `message_id`, `media_id` (nullable ketika file belum diimpor), `original_filename`, `attachment_type`, `mime_type`, `import_status`, `display_placeholder`, `created_at`.

Aturan impor:
- Sumber pertama adalah ekspor WhatsApp TXT dengan media. Path sumber lokal yang disiapkan pengguna: `D:\skaya\arsip-chat\arsip-chat-masa-pkl.txt`.
- Tahap awal mengimpor pesan teks dan metadata/placeholder lampiran. Stiker animasi, GIF, video, dan audio dapat ditunda; parser tetap mempertahankan referensi lampirannya jika tersedia.
- Stiker gambar statis/WebP dan gambar umum dapat ditambahkan pada tahap media berikutnya.
- Pesan multi-baris harus diparse sebagai satu pesan sampai ditemukan awalan timestamp/pengirim berikutnya.
- Pesan sistem WhatsApp harus dikenali dan dapat dipisahkan dari pesan pengguna.
- Setiap batch berisi maksimal 25 pesan, diproses terkontrol. Batch yang gagal dapat dicoba ulang.
- Impor harus idempotent: mengulang batch tidak membuat duplikat.

### 5.5 Strategi fingerprint awal

Kandidat awal adalah SHA-256 atas representasi kanonis yang mencakup identitas percakapan/sumber, timestamp yang dinormalisasi, label pengirim yang dinormalisasi, tipe pesan, isi teks yang dinormalisasi secara konservatif, metadata/nama lampiran, dan occurrence index untuk pesan identik pada timestamp yang sama.

Timestamp saja atau isi pesan saja tidak cukup. Jangan menghapus spasi, tanda baca, kapitalisasi, atau karakter secara agresif karena perubahan tersebut dapat menggabungkan dua pesan yang sebenarnya berbeda. Simpan juga komponen sumber yang diperlukan untuk audit dan debugging.

Strategi ini masih perlu divalidasi terhadap arsip nyata, termasuk perbedaan ekspor dengan media dan tanpa media. Jika tersedia identitas pesan sumber yang stabil, prioritaskan identitas tersebut. Fingerprint konten menjadi fallback.

Aturan tambahan:
- Media berada di MinIO; PostgreSQL menyimpan referensinya.
- Hak impor dan hak baca diterapkan di backend sesuai keputusan produk.

## 6. Our Memories

### 6.1 `memories`

Mewakili satu momen yang dibuat secara manual.

Kolom konseptual:
- `id`.
- `title`.
- `note`.
- `memory_date` — tanggal momen.
- `created_by_role` — `sakha` atau `aya`, sebagai metadata konteks pembuatan, bukan bukti identitas fisik.
- `created_at`, `updated_at`.
- `status` — misalnya `active`, `archived`, `deleted`.

Informasi utama momen adalah judul, tanggal, catatan, dan satu atau lebih foto.

Gunakan tabel relasi `memory_photos` dengan kolom konseptual `id`, `memory_id`, `media_id`, `display_order`, `is_cover`, `created_at`. Satu memory dapat memiliki banyak foto; satu foto dapat ditandai sebagai cover. Foto disimpan di MinIO dan metadata/referensinya di PostgreSQL.

## 7. Signals

### 7.1 `signals`

Mewakili satu sinyal, bukan pesan percakapan.

Kolom konseptual: `id`, `created_by_role`, `target_role`, `created_at`, `status`, `delivered_at`, `seen_at`, `expires_at`.

Sinyal ditujukan ke role tertentu. Routing perangkat menggunakan `owner_role` perangkat, bukan role yang sedang aktif. Model pengiriman ketika satu role memiliki lebih dari satu perangkat aktif masih perlu diputuskan (misalnya seluruh perangkat aktif milik role tersebut atau perangkat pilihan).

Notifikasi utama: **“Ada sinyal baru.”** Payload push sebaiknya netral dan tidak mengungkap isi privat. Status `delivered` harus dibedakan dari `seen`: FCM menerima pesan bukan berarti seseorang sudah melihat notifikasi.

## 8. Whereabouts

Whereabouts memerlukan pemisahan antara permintaan lokasi, lokasi terbaru, dan riwayat yang disimpan.

### 8.1 `location_requests`

Kolom konseptual: `id`, `requested_by_role`, `target_device_id`, `status`, `requested_at`, `expires_at`, `completed_at`, `failure_code`.

Status potensial: `pending`, `fulfilled`, `unavailable`, `expired`, `failed`, `cancelled`.

### 8.2 `latest_locations`

Satu record lokasi paling baru untuk setiap perangkat target.

Kolom konseptual:
- `device_id` — unique/FK ke `devices`.
- `latitude`, `longitude`.
- `accuracy_m`.
- `source` — misalnya `fused`, `gps`, atau `ip_estimate`.
- `captured_at` — waktu perangkat mengambil lokasi.
- `received_at` — waktu backend menerima hasil.
- `location_label` — nullable.

Selama sesi Whereabouts aktif, pembaruan lokasi dikirim ketika terjadi perubahan jarak yang memenuhi ambang dan secara berkala setiap 3–5 detik selama kondisi Android/jaringan memungkinkan. Setiap hasil baru memperbarui record terbaru. Record ini bukan riwayat perjalanan. Request awal memiliki expiry 5 menit; expiry tersebut bukan batas durasi sesi yang sudah dimulai.

### 8.3 `saved_location_history`

Riwayat permanen hanya dibuat ketika role yang sedang melakukan pelacakan memilih tindakan **“Simpan pelacakan”**.

Kolom konseptual: `id`, `location_request_id`, `device_id`, `latitude`, `longitude`, `accuracy_m`, `source`, `location_label`, `captured_at`, `saved_at`, `saved_by_role`, `visibility_status`.

Aturan:
- Sakha dapat menyimpan hasil pelacakan Aya dan hanya Sakha yang dapat melihat riwayat yang disimpannya. Aya berlaku sebaliknya.
- Jangan otomatis menyalin setiap hasil lokasi ke tabel riwayat.
- Tidak ada retensi otomatis; riwayat disimpan di server tanpa batas waktu sampai ada tindakan administratif/kebijakan penghapusan yang ditetapkan.
- Aksi hapus dari aplikasi menerapkan soft hide (`hidden`), bukan menghapus record fisik. Data dapat dipulihkan dengan mengubah status menjadi `active`.
- Backend wajib memeriksa `saved_by_role` pada setiap operasi baca, ubah visibilitas, dan pulihkan.
- IP-based location harus ditandai sebagai perkiraan berakurasi rendah.
- Jika perangkat target offline, lokasi baru tidak dapat diperoleh melalui request tersebut.
- Permission Android dan batasan background harus dihormati.
- Koordinat presisi tidak boleh masuk ke log aplikasi umum.

Rancangan menyimpan satu lokasi terbaru per perangkat. Target Whereabouts dipilih berdasarkan `owner_role`: jika hanya ada satu perangkat aktif pada role tujuan, perangkat itu dipilih otomatis; jika ada beberapa, peminta memilih satu perangkat melalui label/model dan informasi pembeda. Sesi pelacakan yang aktif dan mekanisme penghentiannya perlu dimodelkan lebih rinci saat kontrak API dan implementasi disusun.

## 9. Music — Rencana Jangka Panjang

Music belum termasuk v0.1. Entitas yang mungkin diperlukan:
- `music_tracks` untuk metadata track.
- `music_artists` dan `music_albums`.
- `playlists` dan `playlist_items`.
- `playback_states` untuk now-playing per role/perangkat.
- `music_assets` hanya untuk aset yang memang boleh disimpan secara legal.

Jangan menetapkan skema katalog atau download final sebelum sumber musik, lisensi, ketentuan API, dan model penyimpanan diputuskan.

## 10. Games — Rencana Jangka Panjang

Games belum termasuk v0.1. Daftar awal yang direncanakan:
- UNO.
- Ludo.
- Ular Tangga.
- Wordle.
- Susun Kata.

Entitas potensial: `game_sessions`, `game_participants`, `game_events` atau snapshot `game_state`, dan `game_results`.

Untuk multiplayer, server perlu menjadi otoritas state atau memvalidasi setiap transisi state. Model final bergantung pada aturan tiap permainan serta kebutuhan reconnect/resume. Aset dan animasi direncanakan menggunakan kombinasi vector (SVG yang dikonversi ke VectorDrawable bila diperlukan), Compose Canvas/Compose animation, serta WebP untuk ilustrasi raster. Hindari GIF untuk animasi gameplay yang perlu dikendalikan secara interaktif.

## 11. Relasi Konseptual

```mermaid
erDiagram
  GOOGLE_ACCOUNTS ||--o{ DEVICES : registers
  DEVICES ||--o{ ROLE_SESSIONS : owns
  DEVICES ||--o{ FCM_DEVICE_TOKENS : receives
  DEVICES ||--o| LATEST_LOCATIONS : reports
  DEVICES ||--o{ LOCATION_REQUESTS : target
  DEVICES ||--o{ SAVED_LOCATION_HISTORY : records
  CONVERSATIONS ||--o{ CHAT_MESSAGES : contains
  CHAT_IMPORTS ||--o{ CHAT_MESSAGES : imports
  MEMORIES ||--o{ MEMORY_PHOTOS : contains
  MEDIA_OBJECTS ||--o{ MEMORY_PHOTOS : referenced_by
  CHAT_MESSAGES ||--o{ CHAT_MESSAGE_ATTACHMENTS : contains
  MEDIA_OBJECTS ||--o{ CHAT_MESSAGE_ATTACHMENTS : referenced_by
  LOCATION_REQUESTS ||--o{ SAVED_LOCATION_HISTORY : saved_from
```

Diagram ini menunjukkan hubungan utama secara konseptual. Constraint dan kardinalitas final harus diperiksa saat migration SQL dibuat.

## 12. Indeks dan Constraint Awal

Rekomendasi:
- Unique index pada `google_accounts.google_sub`.
- Unique constraint pada `devices.google_account_id + installation_id`.
- Index perangkat berdasarkan `owner_role + status` untuk routing Whereabouts dan Signals.
- Index perangkat berdasarkan `google_account_id + status`.
- Partial unique index untuk satu sesi aktif per `device_id + role`.
- Index sesi berdasarkan `device_id`, `role`, dan `status`.
- Index pesan berdasarkan `(conversation_id, sent_at, id)`.
- Unique fingerprint pesan dengan cakupan percakapan/sumber yang telah ditetapkan.
- Index `chat_message_attachments.message_id` dan `memory_photos.memory_id` untuk pengambilan media berelasi.
- Index memories berdasarkan `memory_date`.
- Index request lokasi berdasarkan `status + expires_at`.
- Unique constraint `latest_locations.device_id`.
- Check constraint koordinat latitude `-90..90` dan longitude `-180..180`.
- Check constraint untuk nilai status dan role yang diperbolehkan.

Operasi registrasi perangkat harus memakai transaksi/locking yang tepat. Pemeriksaan kuota yang hanya dilakukan di aplikasi Android tidak cukup.

## 13. Keputusan dan Hal yang Masih Terbuka

Keputusan yang telah ditetapkan:
- Revoke administratif dari server langsung membebaskan slot kuota, menonaktifkan kedua sesi role, menolak token, dan mempertahankan record audit.
- Access token JWT (rekomendasi 15 menit) dan refresh token opaque (masa berlaku awal 12 bulan) dengan rotasi. Sliding expiration diterapkan sesuai kebijakan server.
- Satu memory dapat memiliki banyak foto melalui `memory_photos`.
- Sumber impor awal adalah WhatsApp TXT dengan media; tahap awal memprioritaskan teks dan placeholder lampiran.
- Impor dilakukan maksimal 25 pesan per batch.
- Fingerprint awal menggunakan SHA-256 atas representasi pesan kanonis; finalisasi setelah uji arsip nyata.
- Signals ditujukan ke role dan dikirim ke seluruh perangkat aktif yang `owner_role`-nya sesuai role tujuan.
- Whereabouts menargetkan satu perangkat berdasarkan `owner_role`: pilih otomatis jika hanya ada satu perangkat aktif, atau minta peminta memilih jika ada beberapa perangkat aktif.
- Role penyimpan riwayat lokasi adalah satu-satunya role yang dapat melihat riwayat tersebut.
- Riwayat lokasi tidak memiliki retensi otomatis dan menggunakan soft hide/restore.
- Music dan Games dimodelkan lebih rinci setelah dokumen inti selesai.

Hal yang masih terbuka sebelum migration/API final:
1. Format detail ekspor WhatsApp, variasi pesan sistem, media, dan timezone harus diverifikasi dari file asli.
2. Fingerprint final dan deduplikasi lintas ekspor/batch harus diuji terhadap arsip asli, terutama pesan identik pada menit yang sama dan lampiran.
3. Batas absolut dan idle timeout refresh session serta penanganan reuse token perlu ditetapkan pada dokumen keamanan.
4. Struktur reply/quote, edit, delete, reactions, dan pesan multi-media pada arsip WhatsApp perlu dievaluasi.
5. Backup, pemulihan, dan prosedur administratif untuk data lokasi tanpa retensi otomatis perlu dirinci.
6. Model sesi pelacakan aktif, heartbeat, grace period, dan penghentian ketika koneksi peminta terputus perlu dirinci sebelum API final.

## 14. Dokumen Terkait

- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-SECURITY.md`
- `OURS-API.md`
- `OURS-ANDROID.md`
- `OURS-DEPLOYMENT.md`
- `../features/OURS-CHATS.md`
- `../features/OURS-MEMORIES.md`
- `../features/OURS-SIGNALS.md`
- `../features/OURS-WHEREABOUTS.md`
