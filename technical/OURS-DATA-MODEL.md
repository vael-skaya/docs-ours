# OURS — Data Model

> **Status:** Active — rancangan konseptual  
> **API:** Ours API v1  
> **Database utama:** PostgreSQL  
> **Object storage:** MinIO  
> **Dokumen ini:** Acuan struktur entitas, relasi, dan aturan integritas data. Belum merupakan migration SQL final.

## 1. Tujuan

Dokumen ini menjadi acuan perancangan penyimpanan data Ours. Fokusnya adalah memisahkan identitas akun, perangkat, sesi role, data fitur, dan media agar aturan keamanan serta perilaku aplikasi dapat diterapkan secara konsisten.

Rancangan mengikuti keputusan produk berikut:

- Ours menggunakan satu Google Account bersama yang diverifikasi melalui backend dan allowlist.
- Pengguna dapat memilih role aktif Sakha atau Aya. Role aktif bukan bukti identitas fisik orang yang sedang memegang perangkat.
- Maksimal empat perangkat unik aktif secara keseluruhan.
- Setiap perangkat terdaftar dapat mengakses kedua role.
- Setiap perangkat memiliki satu pemilik utama tetap (`sakha` atau `aya`).
- `owner_role` menentukan target perangkat untuk Whereabouts dan routing Signals, bukan role yang sedang aktif.
- Setiap perangkat dapat memiliki sesi Sakha dan Aya secara independen.
- Pergantian role mengaktifkan sesi role tujuan tanpa menghapus atau menonaktifkan sesi role lainnya.
- Sesi dipertahankan secara otomatis selama masih valid menurut kebijakan backend.
- Revoke merupakan pencabutan administratif dari server. Revoke menonaktifkan seluruh sesi kedua role pada perangkat dan membebaskan slot kuota, sementara record perangkat dipertahankan untuk audit.
- Our Chats merupakan arsip hasil impor, bukan sistem chat realtime.
- Pengguna wajib memberikan username WhatsApp milik Sakha dan Aya sebelum mengirim proses import.
- Setiap pesan hasil parsing disimpan sebagai satu record tersendiri.
- Whereabouts bersifat on-demand. Riwayat lokasi permanen hanya dibuat melalui tindakan eksplisit **“Simpan lokasi”** dan hanya dapat dilihat oleh role yang menyimpannya.

## 2. Prinsip Pemodelan

1. Gunakan UUID sebagai primary key internal untuk entitas utama.
2. Simpan waktu operasional sebagai `timestamptz` dan gunakan UTC pada backend.
3. Terapkan foreign key, unique constraint, check constraint, dan transaksi untuk menjaga integritas.
4. Jangan menyimpan file media besar sebagai `bytea` di PostgreSQL. Simpan objek di MinIO dan metadata di PostgreSQL.
5. Jangan menggunakan email sebagai identitas utama akun Google; gunakan nilai `sub` yang sudah diverifikasi.
6. Jangan menyamakan akun Google, role aktif, perangkat, dan sesi.
7. Hitung kuota berdasarkan perangkat unik, bukan jumlah sesi role.
8. Pisahkan lokasi terkini dari riwayat lokasi yang disimpan secara eksplisit.
9. Backend merupakan sumber kebenaran untuk otorisasi dan data bersama. Cache Android bukan sumber kebenaran.
10. Simpan token dalam bentuk hash apabila token perlu disimpan di database.
11. Data yang berasal dari klien harus divalidasi ulang oleh backend.
12. Data import harus memiliki identitas sumber dan mekanisme deduplikasi agar proses pengulangan tidak menghasilkan pesan ganda.
13. Data lokasi presisi, isi chat, token, dan informasi autentikasi diperlakukan sebagai data privat.

## 3. Identitas dan Akses

### 3.1 `google_accounts`

Mewakili akun Google yang diizinkan mengakses Ours.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `google_sub` | Subject identifier dari Google; unik dan wajib |
| `email` | Email terverifikasi untuk informasi dan operasional |
| `display_name` | Nama tampilan opsional |
| `status` | `active` atau `disabled` |
| `created_at` | Waktu pembuatan record |
| `updated_at` | Waktu perubahan terakhir |

Aturan:

- `google_sub` wajib unik.
- Backend memverifikasi Google ID token sebelum menggunakan klaim `sub`.
- ID token Google mentah tidak disimpan sebagai kredensial sesi Ours.
- Akun yang tidak ada dalam allowlist ditolak dengan pesan netral: **“Akun Google tidak terdaftar.”**
- Satu akun Google dapat memiliki beberapa perangkat terdaftar sesuai batas perangkat Ours.

### 3.2 `devices`

Mewakili satu instalasi aplikasi Ours yang telah didaftarkan.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `google_account_id` | FK ke `google_accounts.id` |
| `installation_id` | Identifier acak untuk instalasi; unik dalam lingkup akun |
| `device_name` | Nama atau label perangkat umum |
| `manufacturer` | Produsen perangkat |
| `brand` | Brand perangkat |
| `model_name` | Model perangkat |
| `device_code` | Informasi device dari Android, jika tersedia dan diperlukan |
| `owner_role` | Pemilik utama tetap: `sakha` atau `aya` |
| `platform` | Platform, untuk tahap awal `android` |
| `app_version` | Versi aplikasi terakhir yang dilaporkan |
| `status` | `active` atau `revoked` |
| `registered_at` | Waktu perangkat didaftarkan |
| `last_seen_at` | Waktu terakhir perangkat terlihat oleh backend |
| `revoked_at` | Waktu pencabutan, nullable |

Aturan:

- Maksimal **empat perangkat aktif** untuk satu akun Ours.
- Setiap perangkat otomatis dapat memiliki sesi untuk role Sakha dan Aya.
- Dua sesi role pada satu perangkat tetap dihitung sebagai satu perangkat.
- `owner_role` ditetapkan ketika perangkat didaftarkan.
- `owner_role` tidak berubah hanya karena pengguna berpindah role aktif.
- Perubahan `owner_role`, jika diperlukan, dilakukan melalui administrasi server.
- Metadata produsen dan model perangkat digunakan untuk identifikasi manusia, bukan sebagai identifier keamanan utama.
- `installation_id` merupakan identifier instalasi, bukan bukti autentikasi yang berdiri sendiri.
- Pengecekan kuota harus atomik agar dua proses registrasi bersamaan tidak melampaui batas.
- Perangkat revoked langsung tidak dihitung dalam kuota aktif sehingga slot tersedia kembali.
- Record perangkat tetap disimpan sebagai audit trail.
- Revoke menonaktifkan kedua sesi role, menolak refresh token, dan membuat backend menolak access token berikutnya meskipun JWT belum mencapai `exp`.

### 3.3 `device_role_labels`

Menyimpan label perangkat yang dapat berbeda berdasarkan role.

Satu perangkat dapat memiliki label berbeda ketika dilihat dari role Sakha dan Aya.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `device_id` | FK ke `devices.id` |
| `role` | `sakha` atau `aya` |
| `label` | Label perangkat dari perspektif role tersebut |
| `created_at` | Waktu pembuatan |
| `updated_at` | Waktu perubahan |

Aturan:

- Kombinasi `device_id + role` harus unik.
- Label Sakha dan Aya tidak harus sama.
- Label bukan identifier perangkat dan tidak digunakan sebagai dasar otorisasi.
- Label dapat diperbarui tanpa mengubah identitas atau `owner_role` perangkat.
- Jika suatu role belum memiliki label khusus, aplikasi dapat menggunakan `device_name` sebagai fallback tampilan.

Contoh:

| Perangkat | Role | Label |
|---|---|---|
| Perangkat A | Sakha | Saka |
| Perangkat A | Aya | HP Saka |
| Perangkat B | Sakha | HP Aya |
| Perangkat B | Aya | Aya |

### 3.4 `device_keys`

Menyimpan informasi public key yang digunakan untuk mengikat identitas kriptografis instalasi aplikasi dengan record perangkat.

Private key tetap berada di Android Keystore dan tidak pernah dikirim ke backend.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `device_id` | FK ke `devices.id` |
| `key_version` | Versi key pada perangkat |
| `algorithm` | Algoritma kriptografi |
| `public_key` | Public key perangkat |
| `key_fingerprint` | Fingerprint public key |
| `status` | `active`, `rotated`, atau `revoked` |
| `created_at` | Waktu key dibuat |
| `rotated_at` | Waktu key diganti, nullable |
| `revoked_at` | Waktu key dicabut, nullable |

Aturan:

- Private key tidak boleh disimpan di PostgreSQL, MinIO, log, atau dikirim melalui API.
- Backend menyimpan public key dan menggunakannya untuk memverifikasi bukti kepemilikan key.
- Satu perangkat hanya memiliki satu key aktif pada satu waktu, kecuali ketika proses rotasi membutuhkan periode transisi yang dikendalikan.
- Rotasi key harus tercatat agar backend dapat membedakan key aktif dan key lama.
- `key_fingerprint` membantu identifikasi dan audit, tetapi bukan pengganti verifikasi kriptografis.
- Kehilangan private key tidak boleh otomatis membuat perangkat baru atau mengambil alih record perangkat lama.

**Android Keystore dan pemulihan instalasi**

Konfigurasi key harus menghindari ketergantungan yang tidak diperlukan pada autentikasi biometrik atau lock screen untuk setiap operasi kriptografi.

Ketentuan desain:

- Hindari mengikat key ke biometric enrollment apabila aplikasi tidak membutuhkan perilaku tersebut.
- Hindari konfigurasi authentication-bound key jika penggunaan aplikasi tidak memerlukan autentikasi pengguna setiap kali key digunakan.
- Tangani kondisi key tidak tersedia, invalid, atau tidak dapat digunakan.
- Perubahan konfigurasi Keystore harus diuji pada perangkat Android yang menjadi target.
- Tidak ada jaminan bahwa key dapat bertahan setelah aplikasi di-uninstall. Android dapat menghapus key yang terkait dengan aplikasi ketika aplikasi dihapus.
- Jika aplikasi di-install ulang dan key lama hilang, backend harus menjalankan prosedur verifikasi pemulihan sebelum mengganti public key pada record perangkat.
- Jika pemulihan berhasil, record perangkat lama dapat dipertahankan dan slot perangkat tidak perlu bertambah.
- Jika kepemilikan tidak dapat diverifikasi, jangan otomatis menganggap instalasi baru sebagai pemilik perangkat lama.

Detail algoritma, format public key, challenge-response, dan prosedur recovery ditetapkan pada implementasi keamanan.

### 3.5 `role_sessions`

Satu record mewakili satu sesi untuk satu kombinasi perangkat dan role.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `device_id` | FK ke `devices.id` |
| `role` | `sakha` atau `aya` |
| `status` | `active`, `revoked`, atau `expired` |
| `refresh_token_hash` | Hash refresh token, bukan token mentah |
| `token_family_id` | Identifier untuk mengelola rotasi dan reuse detection |
| `created_at` | Waktu sesi dibuat |
| `last_used_at` | Waktu terakhir digunakan |
| `expires_at` | Waktu kedaluwarsa |
| `revoked_at` | Waktu pencabutan, nullable |

Aturan:

- Sesi Sakha dan Aya disimpan serta divalidasi secara independen.
- Setiap sesi terikat pada `device_id` dan `role`.
- Satu perangkat dapat memiliki satu sesi aktif untuk Sakha dan satu sesi aktif untuk Aya.
- Pergantian role mengaktifkan sesi role tujuan dan tidak menghapus sesi role sebelumnya.
- Backend memvalidasi bahwa perangkat memiliki sesi aktif untuk role yang diminta.
- Klien tidak dapat memperoleh akses role hanya dengan mengganti parameter role pada request.
- Revoke perangkat mencabut seluruh sesi role pada perangkat tersebut.
- Backend memeriksa status perangkat dan sesi pada request terlindungi agar access token dari perangkat revoked langsung ditolak.

Rancangan awal mengasumsikan paling banyak satu sesi aktif untuk setiap kombinasi `device_id + role`.

**Kebijakan token awal:**

- Access token menggunakan JWT dengan masa berlaku sekitar 15 menit.
- Refresh token menggunakan opaque token acak dengan masa berlaku awal 12 bulan.
- Refresh token dirotasi setiap kali refresh berhasil.
- Token lama langsung tidak berlaku setelah rotasi berhasil.
- Refresh token disimpan sebagai hash di database.
- Sliding expiration dapat digunakan selama sesi masih memenuhi kebijakan server.
- Batas absolut, idle timeout, dan penanganan reuse token ditetapkan pada dokumen keamanan sebelum implementasi.

### 3.6 `fcm_device_tokens`

Token FCM dipisahkan dari tabel perangkat agar token dapat diperbarui tanpa mengubah identitas perangkat.

Kolom konseptual:

- `id`
- `device_id`
- `token`
- `status`
- `created_at`
- `updated_at`
- `last_success_at`

Aturan:

- Satu perangkat dapat memiliki token FCM yang diperbarui sepanjang siklus hidup instalasi.
- Token FCM yang sudah tidak valid harus dinonaktifkan.
- Token FCM diperlakukan sebagai data sensitif operasional.
- Token tidak boleh ditampilkan ke UI atau dicatat dalam log umum.

## 4. Media dan Object Storage

### 4.1 `media_objects`

Menyimpan metadata objek yang file fisiknya berada di MinIO.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `bucket` | Nama bucket privat |
| `object_key` | Key internal objek |
| `original_filename` | Nama file asli yang sudah disanitasi |
| `content_type` | MIME type yang sudah divalidasi |
| `size_bytes` | Ukuran objek |
| `checksum` | Checksum untuk integritas |
| `uploaded_by_device_id` | Perangkat pengunggah, nullable jika sumber lain |
| `status` | `pending`, `ready`, atau `deleted` |
| `created_at` | Waktu pembuatan |
| `updated_at` | Waktu perubahan |

Aturan:

- `object_key` bukan URL publik.
- Bucket MinIO bersifat privat.
- Backend memeriksa autentikasi dan otorisasi sebelum memberikan akses baca atau download.
- URL resource media yang stabil tidak berarti akses publik.
- Proses upload harus menangani metadata yang tercipta tetapi upload gagal, serta objek yang berhasil diunggah tetapi metadata gagal disimpan.
- Sediakan cleanup dan reconciliation untuk objek yatim.
- Batas ukuran attachment individual mengikuti kontrak API, yaitu maksimal 50 MB.

### 4.2 Relasi Media

Media dapat digunakan oleh beberapa fitur melalui tabel relasi yang sesuai.

Contoh:

- `chat_message_attachments` menghubungkan media dengan pesan arsip.
- `memory_photos` menghubungkan media dengan momen pada Our Memories.

Media tidak perlu disalin secara fisik di MinIO hanya karena direferensikan oleh fitur berbeda. Penggunaan ulang objek harus tetap mengikuti aturan otorisasi setiap resource.

## 5. Our Chats

Our Chats menyimpan arsip hasil impor. Tidak ada tabel pesan untuk percakapan realtime baru.

### 5.1 `chat_imports`

Mewakili satu proses import arsip, baik melalui file WhatsApp TXT maupun teks chat yang ditempel langsung.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `created_by_device_id` | FK ke `devices.id` |
| `source_type` | `file` atau `text` |
| `source_label` | Label sumber import |
| `source_fingerprint` | SHA-256 sumber jika tersedia |
| `aya_username` | Username WhatsApp yang dipetakan sebagai Aya |
| `sakha_username` | Username WhatsApp yang dipetakan sebagai Sakha |
| `conversation_name` | Nama percakapan opsional |
| `status` | Status proses import |
| `total_messages` | Jumlah pesan yang ditemukan |
| `inserted_messages` | Jumlah pesan baru yang disimpan |
| `duplicate_messages` | Jumlah pesan duplikat |
| `skipped_messages` | Jumlah pesan yang dilewati |
| `failed_messages` | Jumlah pesan yang gagal diproses |
| `error_summary` | Ringkasan error, jika ada |
| `started_at` | Waktu proses dimulai |
| `completed_at` | Waktu proses selesai |
| `created_at` | Waktu import dibuat |

Status import:

- `queued`
- `processing`
- `completed`
- `completed_with_errors`
- `failed`

Aturan:

- `aya_username` dan `sakha_username` wajib diberikan sebelum import dikirim.
- Kedua username digunakan untuk menentukan pemetaan pengirim.
- Username harus cocok dengan identitas pengirim pada sumber yang diimpor.
- Backend tidak boleh menebak identitas pengirim yang tidak cocok.
- Jika ditemukan pengirim yang tidak dikenali, pesan terkait harus ditandai sebagai masalah parsing atau validasi.
- `source_type = file` menggunakan upload file.
- `source_type = text` menggunakan teks yang ditempel langsung.
- Kedua jenis sumber menggunakan aturan parsing dan pemetaan pengirim yang sama.
- File TXT dibatasi maksimal 10 MB sesuai kontrak API.
- Import berjalan sebagai proses asynchronous agar request upload tidak harus menunggu seluruh arsip selesai diproses.
- Hasil import menyediakan ringkasan jumlah pesan yang berhasil, duplikat, dilewati, dan gagal.

### 5.2 `chat_import_batches`

Mewakili kelompok pesan yang diproses dalam satu import.

Tabel ini memisahkan satu proses import secara keseluruhan dari batch pemrosesan internal.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `import_id` | FK ke `chat_imports.id` |
| `batch_number` | Nomor urut batch |
| `status` | `queued`, `processing`, `completed`, atau `failed` |
| `first_message_index` | Posisi pesan pertama pada sumber |
| `last_message_index` | Posisi pesan terakhir pada sumber |
| `total_messages` | Jumlah pesan dalam batch |
| `inserted_messages` | Jumlah pesan baru |
| `duplicate_messages` | Jumlah pesan duplikat |
| `failed_messages` | Jumlah pesan gagal |
| `started_at` | Waktu mulai |
| `completed_at` | Waktu selesai |
| `created_at` | Waktu batch dibuat |

Aturan:

- Satu batch berisi maksimal 25 pesan.
- Batch diproses secara terkontrol.
- Kegagalan satu batch tidak harus membatalkan seluruh proses import.
- Batch yang gagal dapat dicoba ulang tanpa membuat duplikat.
- Status akhir `chat_imports` dihitung dari hasil keseluruhan batch.
- Batas batch merupakan kebijakan pemrosesan internal dan tidak mengubah prinsip satu pesan sebagai satu record.

### 5.3 `conversations`

Mewakili percakapan yang ditemukan di dalam arsip.

Kolom konseptual:

- `id`
- `external_conversation_key`
- `title`
- `source_type`
- `created_at`
- `updated_at`

Aturan:

- Satu conversation dapat memiliki banyak pesan.
- Identitas conversation harus cukup stabil untuk mendukung import ulang dan deduplikasi.
- Jika sumber tidak menyediakan identifier conversation yang stabil, backend menggunakan identitas sumber yang telah dinormalisasi.
- Nama conversation dapat digunakan untuk tampilan, tetapi tidak menjadi satu-satunya identitas internal.

### 5.4 `chat_messages`

Setiap pesan disimpan sebagai satu record tersendiri.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `conversation_id` | FK ke `conversations.id` |
| `import_id` | FK ke import yang pertama kali memasukkan pesan |
| `sender_role` | `sakha`, `aya`, atau `system` |
| `sender_username` | Username sumber yang cocok dengan pemetaan import |
| `sender_label` | Label pengirim dari sumber |
| `source_message_key` | Identifier pesan dari sumber jika tersedia |
| `source_message_index` | Posisi pesan dalam sumber |
| `message_type` | Jenis pesan |
| `content_text` | Isi pesan teks, nullable |
| `sent_at` | Waktu pesan dari sumber |
| `dedupe_fingerprint` | Fingerprint deterministik pesan |
| `source_occurrence` | Pembeda pesan identik dalam konteks sumber |
| `is_starred` | Status pesan dibintangi; default `false` |
| `metadata` | Metadata tambahan dalam JSONB |
| `created_at` | Waktu record dibuat |

Aturan:

- Satu pesan WhatsApp menjadi satu record `chat_messages`.
- Pesan multi-baris tetap menjadi satu record, bukan beberapa record.
- `sender_role` ditentukan melalui pemetaan username yang diberikan pengguna.
- Pesan sistem WhatsApp dapat menggunakan `sender_role = system`.
- Pesan yang tidak dapat dipetakan tidak boleh secara otomatis dianggap berasal dari Sakha atau Aya.
- `content_text` boleh null untuk pesan yang tidak memiliki isi teks.
- `is_starred` disiapkan sejak awal agar fitur starred messages dapat ditambahkan tanpa mengubah konsep penyimpanan dasar.
- Pesan yang sama dari import ulang tidak boleh membuat record baru apabila identitas sumbernya dapat dikenali sebagai duplikat.

### 5.5 `chat_message_attachments`

Relasi satu-ke-banyak antara pesan dan lampiran agar satu pesan dapat memiliki lebih dari satu media.

Kolom konseptual:

- `id`
- `message_id`
- `media_id` — nullable ketika file belum diimpor ke MinIO.
- `original_filename`
- `attachment_type`
- `mime_type`
- `import_status`
- `display_placeholder`
- `created_at`

Aturan:

- Satu pesan dapat memiliki nol atau lebih lampiran.
- Lampiran yang belum didukung tetap dapat direpresentasikan sebagai placeholder.
- `media_id` baru diisi ketika objek berhasil disimpan dan metadata media tersedia.
- Lampiran yang gagal diimpor tidak boleh membuat record pesan utama hilang.
- File fisik berada di MinIO, sedangkan relasi dan metadata berada di PostgreSQL.

### 5.6 Parsing dan Import

Ketentuan parsing:

- Parsing dilakukan di server, bukan di aplikasi Android.
- Server menerima file TXT atau teks yang ditempel pengguna.
- Server menggunakan `aya_username` dan `sakha_username` untuk memetakan pengirim.
- Awalan timestamp dan pengirim digunakan untuk mengenali awal pesan baru.
- Baris lanjutan yang tidak memiliki awalan pesan baru menjadi bagian dari isi pesan sebelumnya.
- Pesan sistem WhatsApp dikenali secara terpisah.
- Timestamp dinormalisasi dan disimpan sebagai waktu yang konsisten.
- Zona waktu sumber harus diperhitungkan ketika parsing.
- Format tanggal dan waktu harus diuji terhadap ekspor WhatsApp yang sebenarnya.
- Kesalahan parsing dicatat pada tingkat item agar pesan lain tetap dapat diproses.

Sumber arsip awal yang disiapkan untuk pengujian lokal:

`D:\skaya\arsip-chat\arsip-chat-masa-pkl.txt`

Path tersebut hanya referensi file lokal untuk pengujian parser, bukan path yang digunakan server produksi.

### 5.7 Strategi Fingerprint dan Deduplikasi

Fingerprint awal menggunakan SHA-256 atas representasi pesan yang telah dikanonisasi.

Komponen yang dapat digunakan:

- Identitas conversation atau sumber.
- Timestamp yang telah dinormalisasi.
- Username atau label pengirim.
- Role pengirim hasil pemetaan.
- Tipe pesan.
- Isi pesan.
- Metadata dan nama lampiran.
- Occurrence index untuk pesan yang benar-benar identik dalam konteks sumber.

Aturan:

- Jika sumber menyediakan identifier pesan yang stabil, prioritaskan identifier tersebut.
- Fingerprint konten digunakan sebagai fallback.
- Timestamp saja tidak cukup untuk mengidentifikasi pesan.
- Isi pesan saja tidak cukup untuk mengidentifikasi pesan.
- Jangan menghapus spasi, tanda baca, kapitalisasi, atau karakter secara agresif karena dapat menggabungkan dua pesan berbeda.
- Deduplikasi harus mempertimbangkan pesan identik yang memang dikirim beberapa kali.
- Unique constraint harus diterapkan pada cakupan identitas pesan yang sudah ditentukan.
- Simpan komponen sumber yang diperlukan untuk audit dan debugging.

Strategi fingerprint final harus divalidasi menggunakan arsip WhatsApp nyata, termasuk variasi ekspor dengan media dan tanpa media.

### 5.8 Starred Messages

Setiap record pesan memiliki:

`is_starred BOOLEAN NOT NULL DEFAULT FALSE`

Status ini menjadi dasar fitur membintangi pesan.

Operasi perubahan status starred harus tetap melalui backend dan memeriksa hak akses terhadap pesan terkait.

Endpoint khusus starred messages mengikuti kontrak API ketika fitur tersebut diimplementasikan.

### 5.9 Batas Fitur Our Chats

Our Chats merupakan arsip percakapan yang diimpor.

- Bukan layanan pesan realtime.
- Tidak mengirim pesan WhatsApp.
- Tidak menyinkronkan pesan WhatsApp secara otomatis.
- Data berasal dari file TXT atau teks yang diberikan pengguna.
- Fitur pencarian, filter, dan starred messages dapat dikembangkan di atas struktur pesan yang sama.

## 6. Our Memories

### 6.1 `memories`

Mewakili satu momen yang dibuat secara manual.

Kolom konseptual:

- `id`
- `title`
- `note`
- `memory_date`
- `created_by_role`
- `created_at`
- `updated_at`
- `status`

Keterangan:

- `memory_date` merupakan tanggal momen yang ditampilkan kepada pengguna.
- `created_by_role` bernilai `sakha` atau `aya`.
- `created_by_role` merupakan metadata konteks pembuatan, bukan bukti identitas fisik.
- Status dapat berupa `active`, `archived`, atau `deleted`, sesuai kebijakan pengelolaan data.

Informasi utama momen adalah judul, tanggal, catatan, dan satu atau lebih foto.

### 6.2 `memory_photos`

Relasi antara memory dan media.

Kolom konseptual:

- `id`
- `memory_id`
- `media_id`
- `display_order`
- `is_cover`
- `created_at`

Aturan:

- Satu memory dapat memiliki banyak foto.
- Satu foto dapat ditandai sebagai cover.
- Urutan foto disimpan melalui `display_order`.
- Foto disimpan di MinIO.
- Metadata dan referensi foto disimpan di PostgreSQL.
- Penghapusan relasi foto tidak otomatis menghapus objek media apabila objek tersebut masih direferensikan resource lain.

## 7. Signals

### 7.1 `signals`

Mewakili satu sinyal, bukan pesan percakapan.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `created_by_role` | Role pengirim |
| `target_role` | Role tujuan |
| `type` | Jenis Signal |
| `payload` | Data tambahan dalam JSONB |
| `status` | Status proses Signal |
| `created_at` | Waktu dibuat |
| `delivered_at` | Waktu delivery tercatat |
| `seen_at` | Waktu dilihat |
| `expires_at` | Waktu kedaluwarsa, jika berlaku |

Aturan:

- Signal ditujukan kepada role tertentu.
- Routing perangkat menggunakan `owner_role`, bukan role aktif.
- Seluruh perangkat aktif dengan `owner_role` sesuai `target_role` menjadi target pengiriman.
- Perangkat revoked tidak boleh menerima Signal.
- Payload harus divalidasi berdasarkan jenis Signal.
- Struktur payload tidak boleh sepenuhnya dipercayakan kepada klien.

### 7.2 `signal_deliveries`

Mencatat hasil pengiriman Signal ke masing-masing perangkat target.

Kolom konseptual:

- `id`
- `signal_id`
- `device_id`
- `status`
- `sent_at`
- `delivered_at`
- `seen_at`
- `failure_code`
- `created_at`
- `updated_at`

Aturan:

- Satu Signal dapat memiliki beberapa record delivery apabila role tujuan memiliki beberapa perangkat aktif.
- Status delivery disimpan per perangkat.
- Status seen harus dibedakan dari status delivery.
- FCM menerima pesan bukan bukti bahwa pengguna telah melihat notifikasi.
- Push notification menggunakan payload netral, misalnya **“Ada sinyal baru.”**
- Detail Signal diambil melalui API setelah klien melakukan otorisasi.

## 8. Whereabouts

Whereabouts memisahkan permintaan lokasi, sesi tracking aktif, lokasi terbaru, dan riwayat yang disimpan secara eksplisit.

### 8.1 `location_requests`

Mewakili permintaan untuk memperoleh lokasi perangkat target.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `requested_by_role` | Role yang meminta lokasi |
| `target_device_id` | FK ke perangkat target |
| `status` | Status permintaan |
| `requested_at` | Waktu permintaan |
| `expires_at` | Waktu kedaluwarsa permintaan |
| `completed_at` | Waktu permintaan selesai |
| `failure_code` | Kode kegagalan, nullable |

Status potensial:

- `pending`
- `fulfilled`
- `unavailable`
- `expired`
- `failed`
- `cancelled`

Aturan:

- Perangkat target ditentukan berdasarkan `owner_role`.
- Jika hanya ada satu perangkat aktif pada role tujuan, perangkat dapat dipilih otomatis.
- Jika terdapat beberapa perangkat aktif, peminta memilih perangkat berdasarkan informasi pembeda.
- Active role perangkat target tidak mengubah `owner_role`.
- Masa berlaku awal permintaan adalah lima menit.
- Expiry permintaan awal bukan batas durasi sesi tracking yang sudah berhasil dimulai.

### 8.2 `tracking_sessions`

Mewakili sesi tracking yang telah dimulai.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `location_request_id` | FK ke `location_requests.id` |
| `requested_by_role` | Role peminta |
| `target_device_id` | FK ke `devices.id` |
| `status` | Status sesi tracking |
| `started_at` | Waktu sesi dimulai |
| `last_location_at` | Waktu update lokasi terakhir |
| `stopped_at` | Waktu sesi dihentikan |
| `stop_reason` | Alasan sesi berhenti, nullable |
| `created_at` | Waktu record dibuat |
| `updated_at` | Waktu perubahan |

Status konseptual:

- `active`
- `stopped`
- `expired`
- `unavailable`
- `failed`

Aturan:

- Satu permintaan lokasi dapat menghasilkan sesi tracking.
- Sesi tracking memiliki identitas sendiri dan tidak bergantung pada masa berlaku awal request.
- Update lokasi harus mengacu pada `tracking_session_id`.
- Backend memeriksa status sesi sebelum menerima update lokasi.
- Sesi hanya dapat dihentikan oleh pihak yang berhak menurut kebijakan akses Whereabouts.
- Perangkat target yang offline tidak dapat memberikan lokasi baru.
- Lifecycle sesi, heartbeat, grace period, dan penanganan koneksi terputus perlu dirinci pada implementasi.

### 8.3 `latest_locations`

Menyimpan satu lokasi paling baru untuk setiap perangkat target.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `device_id` | Unique/FK ke `devices.id` |
| `tracking_session_id` | FK ke sesi tracking terakhir yang menghasilkan lokasi |
| `latitude` | Koordinat latitude |
| `longitude` | Koordinat longitude |
| `accuracy_m` | Estimasi akurasi dalam meter |
| `altitude` | Ketinggian, nullable |
| `speed` | Kecepatan, nullable |
| `heading` | Arah pergerakan, nullable |
| `source` | Sumber lokasi |
| `captured_at` | Waktu perangkat mengambil lokasi |
| `received_at` | Waktu backend menerima lokasi |
| `location_label` | Label lokasi, nullable |

Aturan:

- Satu perangkat memiliki satu record lokasi terbaru.
- Update baru menggantikan data lokasi terbaru sebelumnya.
- Data ini bukan riwayat perjalanan.
- Selama sesi tracking aktif, update dikirim ketika terjadi perubahan jarak yang bermakna dan secara berkala setiap 3–5 detik selama kondisi Android, jaringan, dan baterai memungkinkan.
- Update terlambat harus ditangani agar data yang lebih lama tidak menimpa lokasi yang lebih baru.
- IP-based location harus ditandai sebagai perkiraan berakurasi rendah.
- Koordinat presisi tidak boleh masuk ke log aplikasi umum.

### 8.4 `saved_location_history`

Menyimpan snapshot lokasi yang secara eksplisit dipilih pengguna melalui tindakan **“Simpan lokasi”**.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `location_request_id` | FK ke permintaan lokasi |
| `tracking_session_id` | FK ke sesi tracking, nullable |
| `device_id` | FK ke perangkat target |
| `latitude` | Koordinat latitude |
| `longitude` | Koordinat longitude |
| `accuracy_m` | Estimasi akurasi |
| `source` | Sumber lokasi |
| `location_label` | Label lokasi, nullable |
| `captured_at` | Waktu lokasi diambil |
| `saved_at` | Waktu lokasi disimpan |
| `saved_by_role` | Role yang menyimpan |
| `visibility_status` | `active` atau `hidden` |

Aturan:

- Riwayat hanya dibuat melalui tindakan eksplisit **“Simpan lokasi”**.
- Update lokasi biasa tidak otomatis masuk ke riwayat permanen.
- Sakha dapat menyimpan lokasi hasil pelacakan Aya dan hanya Sakha yang dapat melihat riwayat yang disimpannya. Aya berlaku sebaliknya.
- Backend memeriksa `saved_by_role` pada setiap operasi baca, ubah visibilitas, dan pulihkan.
- Tidak ada retensi otomatis pada rancangan awal.
- Riwayat disimpan di server sampai ada tindakan penghapusan atau kebijakan administratif yang ditetapkan.
- Aksi hapus dari aplikasi menerapkan soft hide (`hidden`), bukan menghapus record fisik.
- Data yang disembunyikan dapat dipulihkan melalui perubahan status menjadi `active`.
- Soft hide tidak boleh membuat data terlihat oleh role lain.
- Backup dan prosedur pemulihan data lokasi harus mengikuti kebijakan keamanan.

## 9. Music — Rencana Jangka Panjang

Music belum termasuk v0.1.

Entitas yang mungkin diperlukan:

- `music_tracks` untuk metadata track.
- `music_artists` dan `music_albums`.
- `playlists` dan `playlist_items`.
- `playback_states` untuk now-playing per role atau perangkat.
- `music_assets` hanya untuk aset yang memang boleh disimpan secara legal.

Jangan menetapkan skema katalog atau download final sebelum sumber musik, lisensi, ketentuan API, dan model penyimpanan diputuskan.

## 10. Games — Rencana Jangka Panjang

Games belum termasuk v0.1.

Daftar awal yang direncanakan:

- UNO.
- Ludo.
- Ular Tangga.
- Wordle.
- Susun Kata.

Entitas potensial:

- `game_sessions`
- `game_participants`
- `game_events` atau snapshot `game_state`
- `game_results`

Untuk multiplayer, server perlu menjadi otoritas state atau memvalidasi setiap transisi state.

Model final bergantung pada aturan tiap permainan serta kebutuhan reconnect dan resume.

Aset dan animasi direncanakan menggunakan kombinasi vector (SVG yang dikonversi ke VectorDrawable bila diperlukan), Compose Canvas, Compose animation, serta WebP untuk ilustrasi raster. Hindari GIF untuk animasi gameplay yang perlu dikendalikan secara interaktif.

## 11. Relasi Konseptual

```mermaid
erDiagram
  GOOGLE_ACCOUNTS ||--o{ DEVICES : registers
  DEVICES ||--o{ DEVICE_ROLE_LABELS : has
  DEVICES ||--o{ DEVICE_KEYS : binds
  DEVICES ||--o{ ROLE_SESSIONS : owns
  DEVICES ||--o{ FCM_DEVICE_TOKENS : receives

  DEVICES ||--o{ LOCATION_REQUESTS : targets
  LOCATION_REQUESTS ||--o| TRACKING_SESSIONS : starts
  DEVICES ||--o| LATEST_LOCATIONS : reports
  TRACKING_SESSIONS ||--o{ SAVED_LOCATION_HISTORY : produces

  CHAT_IMPORTS ||--o{ CHAT_IMPORT_BATCHES : contains
  CHAT_IMPORTS ||--o{ CHAT_MESSAGES : imports
  CONVERSATIONS ||--o{ CHAT_MESSAGES : contains
  CHAT_MESSAGES ||--o{ CHAT_MESSAGE_ATTACHMENTS : has

  MEDIA_OBJECTS ||--o{ CHAT_MESSAGE_ATTACHMENTS : referenced_by
  MEDIA_OBJECTS ||--o{ MEMORY_PHOTOS : referenced_by
  MEMORIES ||--o{ MEMORY_PHOTOS : contains

  SIGNALS ||--o{ SIGNAL_DELIVERIES : routes
  DEVICES ||--o{ SIGNAL_DELIVERIES : receives
```

Diagram menunjukkan hubungan utama secara konseptual. Constraint, kardinalitas, dan aturan penghapusan final harus diperiksa ketika migration SQL dibuat.

## 12. Indeks dan Constraint Awal

Rekomendasi indeks dan constraint:

### Identitas dan perangkat

- Unique index pada `google_accounts.google_sub`.
- Unique constraint pada `devices.google_account_id + installation_id`.
- Check constraint `devices.owner_role` hanya menerima `sakha` atau `aya`.
- Check constraint `devices.status` hanya menerima status yang diperbolehkan.
- Index perangkat berdasarkan `google_account_id + status`.
- Index perangkat berdasarkan `owner_role + status` untuk routing Whereabouts dan Signals.
- Unique constraint pada `device_role_labels.device_id + role`.
- Unique constraint pada `device_keys.device_id + key_version`.
- Index key berdasarkan `device_id + status`.

### Sessions dan FCM

- Partial unique index untuk satu sesi aktif per `device_id + role`.
- Index sesi berdasarkan `device_id`, `role`, dan `status`.
- Index `fcm_device_tokens.device_id + status`.
- Hash refresh token harus memiliki constraint keunikan sesuai strategi penyimpanan token.

### Our Chats

- Index import berdasarkan `created_by_device_id + created_at`.
- Index batch berdasarkan `import_id + batch_number`.
- Index pesan berdasarkan `(conversation_id, sent_at, id)`.
- Index pesan berdasarkan `import_id`.
- Unique fingerprint pesan dengan cakupan conversation dan identitas sumber yang telah ditetapkan.
- Index attachment berdasarkan `message_id`.
- Index pesan berdasarkan `is_starred` jika kebutuhan query starred messages membutuhkannya.
- Check constraint untuk `sender_role` dan status import.
- Validasi bahwa `aya_username` dan `sakha_username` tidak kosong sebelum import diproses.

### Media dan Memories

- Unique constraint pada `media_objects.bucket + object_key`.
- Index media berdasarkan `status`.
- Index `chat_message_attachments.message_id`.
- Index `memory_photos.memory_id + display_order`.
- Index memories berdasarkan `memory_date`.

### Signals

- Index Signals berdasarkan `target_role + created_at`.
- Index delivery berdasarkan `signal_id + device_id`.
- Index delivery berdasarkan `device_id + status`.
- Check constraint untuk role pengirim dan role tujuan.

### Whereabouts

- Index request lokasi berdasarkan `status + expires_at`.
- Index tracking session berdasarkan `target_device_id + status`.
- Index tracking session berdasarkan `requested_by_role + status`.
- Unique constraint `latest_locations.device_id`.
- Index latest location berdasarkan `captured_at`.
- Index riwayat berdasarkan `saved_by_role + saved_at`.
- Index riwayat berdasarkan `visibility_status`.
- Check constraint latitude `-90..90`.
- Check constraint longitude `-180..180`.
- Check constraint untuk status sesi dan sumber lokasi.

### Integritas Transaksi

- Registrasi perangkat harus menggunakan transaksi dan locking yang tepat.
- Pemeriksaan kuota tidak boleh hanya dilakukan di aplikasi Android.
- Pembuatan sesi role harus memastikan perangkat masih aktif.
- Revoke perangkat harus menonaktifkan seluruh sesi role secara konsisten.
- Proses import harus idempotent.
- Perubahan status import dan batch harus konsisten.
- Penulisan lokasi terbaru harus mencegah update lama menimpa data yang lebih baru.

## 13. Keputusan dan Hal yang Masih Terbuka

### 13.1 Keputusan yang telah ditetapkan

- Satu Google Account bersama menjadi identitas autentikasi Ours.
- Dua role produksi adalah `sakha` dan `aya`.
- Setiap perangkat dapat mengakses kedua role.
- Setiap perangkat memiliki satu `owner_role` tetap.
- Batas perangkat adalah empat perangkat unik aktif secara keseluruhan.
- Revoke administratif membebaskan slot kuota, menonaktifkan kedua sesi role, menolak token, dan mempertahankan record audit.
- Sesi Sakha dan Aya disimpan secara independen per perangkat.
- Pergantian role tidak menghapus sesi role lainnya.
- Access token menggunakan JWT dengan rekomendasi masa berlaku 15 menit.
- Refresh token menggunakan opaque token dengan masa berlaku awal 12 bulan dan rotasi.
- Satu perangkat dapat memiliki label berbeda untuk masing-masing role.
- Public key perangkat disimpan di backend, sedangkan private key tetap berada di Android Keystore.
- Kehilangan key setelah reinstall memerlukan prosedur recovery, bukan registrasi perangkat baru secara otomatis.
- Import Our Chats diproses di server.
- Pengguna wajib memberikan username WhatsApp Sakha dan Aya sebelum import.
- Satu pesan hasil parsing menjadi satu record.
- Import mendukung sumber file TXT dan teks yang ditempel langsung.
- Import diproses secara asynchronous.
- Satu batch pemrosesan internal berisi maksimal 25 pesan.
- Fingerprint awal menggunakan SHA-256 atas representasi pesan kanonis.
- Setiap pesan memiliki `is_starred` sejak awal.
- Signals ditujukan ke role dan dikirim ke seluruh perangkat aktif dengan `owner_role` yang sesuai.
- Whereabouts menargetkan satu perangkat berdasarkan `owner_role`.
- Jika terdapat beberapa perangkat aktif pada role tujuan, peminta memilih perangkat.
- Update lokasi terbaru dipisahkan dari riwayat permanen.
- Riwayat hanya dibuat melalui tindakan **“Simpan lokasi”**.
- Riwayat lokasi hanya dapat dilihat oleh role yang menyimpannya.
- Riwayat menggunakan soft hide dan restore.
- Music dan Games dimodelkan lebih rinci setelah dokumen inti selesai.

### 13.2 Hal yang perlu divalidasi sebelum migration final

1. Format detail ekspor WhatsApp, variasi pesan sistem, media, dan timezone harus diuji menggunakan arsip asli.
2. Fingerprint final dan deduplikasi lintas ekspor/batch harus diuji, terutama pesan identik pada waktu yang sama.
3. Penanganan username yang tidak cocok dengan pemetaan harus ditentukan secara detail.
4. Hubungan satu import dengan beberapa conversation perlu divalidasi berdasarkan format arsip yang sebenarnya.
5. Struktur reply/quote, edit, delete, reactions, dan pesan multi-media perlu dievaluasi.
6. Algoritma key, format public key, challenge-response, rotasi, dan recovery perlu ditetapkan pada dokumen keamanan.
7. Batas absolut dan idle timeout refresh session serta penanganan reuse token perlu ditetapkan.
8. Lifecycle tracking session, heartbeat, grace period, dan penghentian ketika koneksi terputus perlu dirinci.
9. Kebijakan backup dan pemulihan data lokasi tanpa retensi otomatis perlu ditetapkan.
10. Aturan penghapusan media yatim dan media yang direferensikan beberapa fitur perlu dirinci.
11. Detail status delivery dan seen Signals perlu divalidasi terhadap implementasi FCM.
12. Constraint dan strategi locking registrasi perangkat perlu diuji terhadap request bersamaan.

## 14. Dokumen Terkait

- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-API.md`
- `OURS-SECURITY.md`
- `OURS-ANDROID.md`
- `OURS-DEPLOYMENT.md`
- `../features/OURS-CHATS.md`
- `../features/OURS-MEMORIES.md`
- `../features/OURS-SIGNALS.md`
- `../features/OURS-WHEREABOUTS.md`

Dokumen terkait tidak otomatis berubah ketika `OURS-DATA-MODEL.md` diperbarui. Perubahan lintas dokumen harus ditinjau secara terpisah agar keputusan arsitektur, API, dan database tetap konsisten.

---

**End of Active Documentation — OURS Data Model**