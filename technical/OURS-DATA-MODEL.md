# OURS — Data Model

> **Status:** Active  
> **API:** Ours API v1  
> **Database utama:** PostgreSQL  
> **Object storage:** MinIO  
> **Dokumen ini:** Acuan struktur entitas, relasi, dan aturan integritas data. Belum merupakan migration SQL final.

---

## 1. Tujuan

Dokumen ini menjadi acuan perancangan penyimpanan data Ours. Fokusnya adalah memisahkan identitas akun, perangkat, sesi role, data fitur, notifikasi, dan media agar aturan keamanan serta perilaku aplikasi dapat diterapkan secara konsisten.

Rancangan mengikuti keputusan produk berikut:

- Ours menggunakan satu Google Account bersama yang diverifikasi melalui backend dan allowlist.
- Terdapat dua role utama: `sakha` dan `aya`.
- Role aktif bukan bukti identitas fisik orang yang sedang memegang perangkat.
- Maksimal empat perangkat unik aktif secara keseluruhan.
- Maksimal dua perangkat aktif untuk masing-masing `owner_role`.
- Setiap perangkat terdaftar dapat mengakses kedua role.
- Setiap perangkat memiliki satu `owner_role` tetap.
- `owner_role` menentukan kepemilikan perangkat, bukan role yang sedang aktif.
- Setiap role memiliki satu primary device aktif yang ditetapkan melalui administrasi server.
- Setiap perangkat dapat memiliki sesi Sakha dan Aya secara independen.
- Pergantian role tidak menghapus atau menonaktifkan sesi role lainnya.
- Revoke merupakan pencabutan administratif dari server.
- Notification Center merupakan sistem notifikasi terpusat untuk seluruh fitur Ours.
- PostgreSQL menjadi sumber kebenaran notifikasi. FCM hanya menjadi kanal pemberitahuan.
- Notifikasi tidak dapat dihapus oleh pengguna dan tidak memiliki penghapusan otomatis berdasarkan umur.
- Signals hanya dikirim ke primary device role tujuan.
- Signals memiliki masa berlaku 24 jam.
- Our Chats merupakan arsip hasil impor, bukan sistem chat realtime.
- Setiap pesan hasil parsing disimpan sebagai satu record tersendiri.
- Whereabouts bersifat on-demand. Riwayat lokasi permanen hanya dibuat melalui tindakan eksplisit **“Simpan lokasi”**. Setiap penyimpanan menghasilkan satu snapshot baru yang dapat dilihat oleh role penyimpannya.

## 2. Prinsip Pemodelan

1. Gunakan UUID sebagai primary key internal untuk entitas utama.
2. Simpan waktu operasional sebagai `timestamptz` dan gunakan UTC pada backend.
3. Terapkan foreign key, unique constraint, check constraint, dan transaksi untuk menjaga integritas.
4. Jangan menyimpan file media besar sebagai `bytea` di PostgreSQL. Simpan objek di MinIO dan metadata di PostgreSQL.
5. Jangan menggunakan email sebagai identitas utama akun Google; gunakan nilai `sub` yang sudah diverifikasi.
6. Jangan menyamakan akun Google, role aktif, perangkat, dan sesi.
7. Hitung kuota berdasarkan perangkat unik, bukan jumlah sesi role.
8. Pisahkan lokasi terkini dari riwayat lokasi yang disimpan secara eksplisit.
9. Backend merupakan sumber kebenaran untuk data bersama dan sinkronisasi antarperangkat. Android dapat menyimpan salinan lokal yang persisten untuk mendukung akses cepat dan penggunaan offline, tetapi perubahan lokal harus disinkronkan dan divalidasi oleh backend.
10. Simpan token dalam bentuk hash apabila token perlu disimpan di database.
11. Data yang berasal dari klien harus divalidasi ulang oleh backend.
12. Data import harus memiliki identitas sumber dan mekanisme deduplikasi.
13. Data lokasi presisi, isi chat, token, dan informasi autentikasi diperlakukan sebagai data privat.
14. Notifikasi harus disimpan terpisah dari resource yang menjadi sumber event.
15. Pembuatan notifikasi dan pemrosesan event harus mendukung idempotency.
16. Pekerjaan background seperti expiry dan retry harus dapat dilanjutkan setelah worker mengalami restart atau kegagalan.
17. Status bisnis suatu fitur harus dipisahkan dari status pengiriman push notification.
18. Operasi yang memengaruhi batas perangkat atau primary device harus dijalankan secara atomik.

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
| `is_primary` | Menandai perangkat utama untuk `owner_role` |
| `platform` | Platform, untuk tahap awal `android` |
| `app_version` | Versi aplikasi terakhir yang dilaporkan |
| `status` | `active` atau `revoked` |
| `registered_at` | Waktu perangkat didaftarkan |
| `last_seen_at` | Waktu terakhir perangkat terlihat oleh backend |
| `revoked_at` | Waktu pencabutan, nullable |

Aturan:

- Maksimal empat perangkat aktif untuk satu akun Ours.
- Maksimal dua perangkat aktif untuk setiap `owner_role`.
- Setiap perangkat otomatis dapat memiliki sesi untuk role Sakha dan Aya.
- Dua sesi role pada satu perangkat tetap dihitung sebagai satu perangkat.
- `owner_role` ditetapkan ketika perangkat didaftarkan.
- `owner_role` tidak berubah hanya karena pengguna berpindah role aktif.
- Perubahan `owner_role`, jika diperlukan, dilakukan melalui administrasi server.
- `is_primary = true` menandakan perangkat utama untuk `owner_role` terkait.
- Setiap `owner_role` hanya boleh memiliki satu perangkat utama aktif.
- Perangkat secondary dapat tetap mengakses kedua role, tetapi tidak menjadi target Signals.
- Penetapan atau pergantian primary device dilakukan melalui administrasi server atau website administratif Ours.
- Perangkat revoked tidak dapat menjadi perangkat utama.
- Metadata produsen dan model perangkat digunakan untuk identifikasi manusia, bukan sebagai identifier keamanan utama.
- `installation_id` merupakan identifier instalasi, bukan bukti autentikasi yang berdiri sendiri.
- Pengecekan kuota harus atomik agar dua proses registrasi bersamaan tidak melampaui batas.
- Perangkat revoked tidak dihitung dalam kuota aktif sehingga slot tersedia kembali.
- Record perangkat tetap disimpan sebagai audit trail.
- Revoke menonaktifkan kedua sesi role, menolak refresh token, dan membuat backend menolak access token berikutnya meskipun JWT belum mencapai `exp`.

**Primary device dan routing Signals**

Penetapan perangkat utama merupakan konfigurasi server, bukan preferensi yang dapat dipilih secara bebas dari aplikasi Android.

Untuk Signals:

1. Backend membaca `target_role`.
2. Backend mencari perangkat dengan `owner_role` yang sama.
3. Perangkat harus berstatus `active` dan `is_primary = true`.
4. Hanya perangkat tersebut yang menjadi target delivery Signals.
5. Jika primary device tidak tersedia, pembuatan Signals ditolak dan record Signals tidak dibuat.
6. Perangkat secondary tidak menjadi fallback otomatis.

Perubahan primary device tidak mengubah target delivery Signals yang sudah dibuat sebelumnya.

Mekanisme penggantian primary device ketika perangkat sebelumnya dicabut atau tidak lagi aktif mengikuti tindakan administratif. Tidak ada penetapan primary otomatis pada rancangan ini.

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

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `device_id` | FK ke `devices.id` |
| `token` | Token FCM |
| `status` | `active` atau `invalid` |
| `created_at` | Waktu pembuatan |
| `updated_at` | Waktu perubahan |
| `last_success_at` | Waktu terakhir FCM menerima pengiriman, nullable |

**Aturan:**

- Satu perangkat hanya boleh memiliki satu token FCM berstatus `active` pada satu waktu.
- Satu token FCM hanya boleh terhubung dengan satu perangkat.
- Token FCM dapat berubah sepanjang siklus hidup instalasi aplikasi.
- Ketika backend menerima token baru untuk perangkat yang sama, token aktif sebelumnya harus dinonaktifkan dan token baru diaktifkan dalam satu transaksi.
- Jika token yang dikirim sama dengan token aktif yang sudah tersimpan, operasi harus bersifat idempotent dan tidak membuat record duplikat.
- Token FCM yang sudah tidak valid harus dinonaktifkan.
- Token dengan status `invalid` tidak boleh digunakan untuk pengiriman berikutnya.
- Token FCM diperlakukan sebagai data sensitif operasional.
- Token tidak boleh ditampilkan ke UI atau dicatat dalam log umum.
- Perubahan token harus disinkronkan ke backend.
- Penambahan, pembaruan, dan penonaktifan token harus menjaga agar tidak terdapat lebih dari satu token aktif untuk perangkat yang sama.

### 3.7 `role_preferences`

Menyimpan preferensi tampilan aplikasi untuk setiap role. Preferensi bersifat independen sehingga perubahan pada role Sakha tidak memengaruhi konfigurasi role Aya.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `google_account_id` | FK ke `google_accounts.id` |
| `role` | Role pemilik preferensi: `sakha` atau `aya` |
| `appearance` | Mode tampilan: `light`, `dark`, atau `system` |
| `color_theme` | Tema warna: `skaya_blue` atau `pink` |
| `version` | Nomor revisi preferensi untuk kontrol konflik sinkronisasi |
| `updated_by_device_id` | FK ke `devices.id`, perangkat yang terakhir memperbarui preferensi |
| `created_at` | Waktu record dibuat |
| `updated_at` | Waktu perubahan terakhir berdasarkan waktu server |

Aturan:

- Setiap kombinasi `google_account_id + role` hanya memiliki satu record preferensi.
- Setiap akun memiliki preferensi Sakha dan Aya secara independen.
- `role` hanya menerima nilai `sakha` atau `aya`.
- `appearance` hanya menerima nilai `light`, `dark`, atau `system`.
- `color_theme` hanya menerima nilai `skaya_blue` atau `pink`.
- Preferensi tidak melekat pada perangkat tertentu. Perangkat hanya menjadi sumber perubahan terakhir.
- `updated_by_device_id` digunakan untuk kebutuhan audit dan tidak menentukan kepemilikan preferensi.
- Backend menentukan akun dan perangkat berdasarkan sesi autentikasi. Klien tidak boleh menentukan `google_account_id` atau mengubah identitas perangkat melalui payload preferensi.
- Backend memvalidasi bahwa perangkat yang melakukan perubahan masih aktif dan memiliki sesi untuk role terkait.
- `version` bertambah setiap kali backend menerima perubahan preferensi yang berhasil.
- `updated_at` ditentukan oleh server, bukan dipercaya dari timestamp perangkat.
- Pembaruan harus mendukung optimistic concurrency agar perubahan dari perangkat yang menggunakan versi lama tidak menimpa perubahan yang lebih baru secara diam-diam.
- Jika versi yang dikirim klien tidak sesuai dengan versi terbaru backend, backend mengembalikan konflik beserta versi preferensi terbaru.
- Preferensi yang berubah ketika perangkat offline dapat disimpan secara lokal dan dimasukkan ke antrean sinkronisasi Android.
- Ketika koneksi kembali tersedia, perubahan lokal disinkronkan menggunakan mekanisme version checking.
- Perubahan lokal yang masih menunggu sinkronisasi tidak boleh langsung dianggap sebagai data backend yang sudah berhasil diperbarui.
- Nilai awal preferensi mengikuti default produk yang ditetapkan pada desain aplikasi. Nilai default final tidak ditentukan oleh struktur tabel ini.

**Cakupan preferensi**

Preferensi yang disimpan pada entitas ini:

| Pengaturan | Nilai |
|---|---|
| Appearance | `light`, `dark`, `system` |
| Color Theme | `skaya_blue`, `pink` |

Appearance dan Color Theme merupakan dua pengaturan independen. Perubahan salah satunya tidak mengubah nilai pengaturan lainnya.

Preferensi ini berlaku pada seluruh tampilan aplikasi untuk role terkait, bukan hanya pada halaman atau komponen tertentu.

### 3.8 `session_refresh_tokens`

Menyimpan riwayat refresh token yang diterbitkan untuk setiap role session agar proses rotasi, validasi, dan deteksi penggunaan ulang token dapat dilakukan.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `session_id` | FK ke `role_sessions.id` |
| `token_hash` | Hash refresh token |
| `status` | `active`, `rotated`, `revoked`, atau `expired` |
| `created_at` | Waktu token diterbitkan |
| `expires_at` | Waktu kedaluwarsa |
| `rotated_at` | Waktu token dirotasi, nullable |
| `revoked_at` | Waktu token dicabut, nullable |

`session_refresh_tokens` merupakan satu-satunya sumber penyimpanan hash refresh token. Tabel `role_sessions` tidak menyimpan salinan hash token.

`token_family_id` pada `role_sessions` mengidentifikasi token family milik sesi tersebut. Seluruh token dalam satu family terhubung melalui `session_id`.

Aturan:

- Token mentah tidak boleh disimpan di database.
- Setiap refresh token terikat pada satu role session.
- Satu role session hanya boleh memiliki satu refresh token aktif.
- Setiap rotasi membuat record token baru dan mengubah token sebelumnya menjadi `rotated`.
- Token yang sudah dirotasi tidak boleh digunakan kembali.
- Penggunaan kembali token yang sudah dirotasi harus memicu penanganan keamanan terhadap session terkait.
- Pembuatan dan rotasi token harus dilakukan secara atomik.
- Token yang telah expired atau revoked tidak boleh digunakan untuk refresh.
- Riwayat token dipertahankan untuk kebutuhan deteksi reuse dan audit sesuai kebijakan retensi.

## 4. Notification Center

Notification Center merupakan sistem notifikasi terpusat Ours. Seluruh fitur dapat menggunakan entitas notifikasi yang sama tanpa harus membuat tabel notifikasi terpisah untuk setiap fitur.

PostgreSQL menjadi sumber kebenaran Notification Center. FCM digunakan sebagai kanal pemberitahuan agar pengguna mengetahui adanya notifikasi baru.

### 4.1 `notifications`

Menyimpan notifikasi yang ditujukan kepada satu role.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `recipient_role` | Role penerima: `sakha` atau `aya` |
| `type` | Jenis notifikasi |
| `title` | Judul notifikasi |
| `body` | Isi notifikasi |
| `reference_type` | Jenis resource terkait, nullable |
| `reference_id` | ID resource terkait, nullable |
| `idempotency_key` | Kunci untuk mencegah notifikasi duplikat |
| `read_at` | Waktu notifikasi dibaca, nullable |
| `created_at` | Waktu notifikasi dibuat |

Aturan:

- Setiap notifikasi ditujukan kepada satu `recipient_role`.
- `type` menunjukkan kategori event yang menghasilkan notifikasi.
- `reference_type` dan `reference_id` menghubungkan notifikasi dengan resource terkait.
- Referensi resource tidak menggantikan pemeriksaan otorisasi resource.
- Isi notifikasi disusun atau divalidasi oleh backend.
- Klien tidak boleh menentukan `recipient_role` tanpa validasi otorisasi backend.
- `idempotency_key` digunakan untuk mencegah event yang sama menghasilkan notifikasi ganda.
- `read_at = NULL` berarti notifikasi belum dibaca.
- `read_at` berisi timestamp berarti notifikasi telah dibaca.
- Membaca notifikasi tidak menghapus record.
- Status baca berlaku pada tingkat role, bukan per perangkat.
- Perubahan status baca dari satu perangkat harus terlihat pada perangkat lain yang menggunakan role sama.

**Aturan retensi:**

- Pengguna tidak dapat menghapus satu notifikasi.
- Pengguna tidak dapat menghapus seluruh notifikasi.
- Tidak tersedia fitur archive manual.
- Tidak ada penghapusan otomatis berdasarkan umur notifikasi.
- Notifikasi tetap tersimpan sebagai riwayat.
- Pembersihan atau penghapusan permanen, apabila suatu saat diperlukan, merupakan tindakan administratif dan bukan fitur pengguna.

Notifikasi yang sudah dibaca maupun yang berkaitan dengan resource kedaluwarsa tetap disimpan.

### 4.2 Jenis Notifikasi

`type` menggunakan identifier yang konsisten dan dapat dikembangkan sesuai kebutuhan fitur.

Contoh jenis awal:

| Type | Sumber | Penerima | Keterangan |
|---|---|---|---|
| `signal_received` | Signals | `target_role` | Memberitahukan adanya Signals baru |
| `signal_expired` | Signals | Pengirim dan penerima | Memberitahukan Signals telah kedaluwarsa |
| `special_date_reminder` | Reminder | Role yang dituju | Pengingat tanggal spesial |
| `system_notice` | Sistem | Role yang dituju | Pemberitahuan sistem |

Jenis notifikasi baru dapat ditambahkan tanpa mengubah struktur dasar tabel.

### 4.3 Badge dan Antarmuka

Badge pada ikon notifikasi di halaman Home menampilkan jumlah notifikasi yang belum dibaca untuk role aktif.

Ketentuan:

- Jumlah badge dihitung berdasarkan `recipient_role` dan `read_at IS NULL`.
- Notifikasi baru meningkatkan jumlah badge.
- Ketika notifikasi dibaca, jumlah badge diperbarui.
- Jumlah harus tersinkronisasi antarperangkat yang menggunakan role sama.
- Notifikasi yang sudah dibaca tidak dihitung lagi.
- Notifikasi yang sudah kedaluwarsa tetap mengikuti status baca masing-masing.

Perilaku antarmuka yang direncanakan:

- Ikon notifikasi berbentuk lonceng.
- Badge angka berbentuk rounded.
- Lonceng memiliki animasi seperti sedang berbunyi ketika terdapat notifikasi baru.
- Animasi lonceng tidak berjalan terus-menerus tanpa adanya notifikasi baru.
- Membuka Notification Center menggunakan shared-element transition dari ikon notifikasi pada Home.
- Daftar notifikasi ditampilkan menggunakan animasi listing yang smooth, termasuk staggered animation jika sesuai.
- Item notifikasi memiliki penanda visual untuk status unread dan read.
- Detail notifikasi dapat mengarahkan pengguna ke resource terkait jika tersedia.

Detail desain visual dan durasi animasi ditentukan pada dokumen UI/UX.

### 4.4 Cakupan Role dan Perangkat

Notifikasi dimiliki oleh role penerima, bukan perangkat tertentu.

Artinya:

- Notification Center Sakha hanya menampilkan notifikasi `recipient_role = sakha`.
- Notification Center Aya hanya menampilkan notifikasi `recipient_role = aya`.
- Pengguna dapat mengakses notifikasi dari perangkat mana pun yang memiliki sesi role terkait.
- Membaca notifikasi pada satu perangkat memperbarui status baca untuk seluruh perangkat dengan role yang sama.
- Pergantian active role mengubah cakupan Notification Center yang ditampilkan.

### 4.5 Hubungan dengan Push Notification

Notifikasi internal dan push notification merupakan dua hal yang berbeda.

Alur konseptual:

1. Fitur menghasilkan event.
2. Backend memvalidasi event dan menentukan role penerima.
3. Backend menyimpan record `notifications`.
4. Backend menjadwalkan atau memproses pengiriman push notification.
5. Worker mengirim push melalui FCM sesuai kebijakan target perangkat fitur terkait.
6. Hasil pengiriman dicatat untuk kebutuhan observabilitas dan retry.

Ketentuan:

- Kegagalan FCM tidak boleh menghapus notifikasi internal.
- Notifikasi tetap tersedia melalui API Notification Center.
- Push notification bukan bukti bahwa pengguna telah membaca notifikasi.
- Setiap fitur dapat memiliki kebijakan target perangkat yang berbeda.
- Kebijakan primary device khusus Signals tidak otomatis berlaku untuk seluruh fitur.
- Pengingat tanggal spesial dan fitur mendatang dapat menggunakan sistem notifikasi yang sama.

### 4.6 `notification_deliveries`

Mencatat pengiriman push notification dari suatu notifikasi ke perangkat tujuan.

Entitas ini digunakan sebagai model pengiriman generik lintas fitur, sehingga status pengiriman push tidak dicampur dengan status baca Notification Center.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `notification_id` | FK ke `notifications.id` |
| `device_id` | FK ke `devices.id` |
| `fcm_device_token_id` | FK ke `fcm_device_tokens.id` |
| `status` | `pending`, `accepted`, atau `failed` |
| `attempt_count` | Jumlah percobaan |
| `last_attempt_at` | Waktu percobaan terakhir, nullable |
| `next_attempt_at` | Jadwal percobaan berikutnya, nullable |
| `accepted_at` | Waktu FCM menerima permintaan, nullable |
| `last_error_code` | Kode error terakhir, nullable |
| `last_error_message` | Informasi error yang aman untuk dicatat, nullable |
| `lease_owner` | Identifier worker yang sedang memproses pekerjaan, nullable |
| `lease_expires_at` | Batas waktu kepemilikan pekerjaan, nullable |
| `created_at` | Waktu record dibuat |
| `updated_at` | Waktu record diperbarui |

Aturan:

- Satu notifikasi dapat memiliki beberapa delivery record jika kebijakan fitur mengharuskan pengiriman ke beberapa perangkat.
- Satu delivery record mewakili satu target perangkat dan satu token FCM.
- Retry memperbarui record delivery yang sama, bukan membuat record baru.
- Status `accepted` berarti FCM menerima permintaan pengiriman, bukan berarti notifikasi tampil atau dibaca.
- Pengiriman push menggunakan model at-least-once karena worker dapat mengalami kegagalan setelah FCM menerima pesan tetapi sebelum hasil pengiriman tersimpan di PostgreSQL.
- Sistem tidak menjamin exactly-once delivery.
- Setiap notifikasi harus mempertahankan `notification_id` yang sama pada seluruh percobaan pengiriman.
- Retry tidak boleh membuat notifikasi internal baru hanya karena push sebelumnya belum tercatat berhasil.
- Android menggunakan `notification_id` sebagai identifier deduplikasi agar pengiriman ulang notifikasi yang sama tidak menghasilkan tampilan notifikasi ganda.
- Status `accepted` hanya menunjukkan bahwa FCM menerima permintaan pengiriman.
- Error permanen tidak perlu dicoba ulang.
- Token FCM yang dinyatakan invalid harus dinonaktifkan.
- Kebijakan retry dapat ditentukan berdasarkan jenis event atau fitur.
- Delivery yang sudah selesai atau gagal permanen tidak boleh diproses ulang tanpa tindakan yang memang diizinkan.
- Sebelum mengirim push, worker harus memastikan token masih berstatus `active` dan perangkat yang terkait masih berstatus `active`.
- Worker tidak boleh menggunakan token yang telah dinonaktifkan atau perangkat yang telah direvoke.
- Jika token dinyatakan invalid oleh FCM, backend harus menonaktifkan token tersebut agar tidak digunakan kembali.
- Perubahan status token dan perangkat harus diperhitungkan sebelum setiap percobaan pengiriman, termasuk retry.
- Jika perangkat atau token sudah tidak memenuhi syarat, delivery dihentikan tanpa mencoba mengirim menggunakan token tersebut.

**Pemisahan dengan Signals:**

- `notification_deliveries` merupakan catatan sekaligus mekanisme pengiriman push generik untuk notifikasi lintas fitur.
- `signal_deliveries` merupakan satu-satunya catatan dan mekanisme eksekusi pengiriman push khusus Signals.
- Notifikasi `signal_received` dan `signal_expired` tetap disimpan dalam tabel `notifications`, tetapi pengiriman push-nya hanya dijalankan melalui `signal_deliveries`.
- Pembuatan notifikasi Signals tidak boleh menghasilkan record delivery tambahan pada `notification_deliveries`.
- `signal_deliveries` menjadi sumber kebenaran status, percobaan, dan retry pengiriman push Signals.
- Jadwal retry khusus Signals mengikuti kebijakan pada bagian Signals, bukan kebijakan retry generik.
- Worker tidak boleh memproses event Signals melalui kedua mekanisme delivery secara bersamaan.

### 4.7 Worker dan Penjadwalan

PostgreSQL digunakan sebagai sumber data untuk status dan penjadwalan pekerjaan awal.

Pekerjaan background meliputi:

- Pembuatan dan pengiriman push notification.
- Retry pengiriman FCM.
- Expiry Signals.
- Pengingat terjadwal dari fitur lain.

Rekomendasi:

**Claim dan ownership pekerjaan:**

- Worker mengambil pekerjaan menggunakan transaksi database dan mekanisme `SELECT ... FOR UPDATE SKIP LOCKED`.
- Setiap pekerjaan yang berhasil di-claim memiliki `lease_owner` dan `lease_expires_at`.
- `lease_owner` mengidentifikasi instance worker yang sedang memegang pekerjaan.
- Identifier `lease_owner` harus unik untuk setiap instance proses worker dan tidak boleh menggunakan identifier service statis yang dipakai bersama oleh beberapa instance.
- Setiap proses claim yang berhasil harus menghasilkan `lease_token` baru yang unik, meskipun pekerjaan diambil kembali oleh instance worker yang sama.
- `lease_owner` mengidentifikasi instance proses worker, sedangkan `lease_token` mengidentifikasi kepemilikan spesifik dari satu proses claim.
- Setiap pembaruan hasil, status, checkpoint, atau perpanjangan lease harus memvalidasi `lease_owner`, `lease_token`, dan lease yang masih berlaku secara atomik.
- Worker yang menggunakan `lease_token` lama tidak boleh memperbarui pekerjaan setelah pekerjaan berhasil di-claim kembali.
- Ketika ownership berubah, seluruh eksekusi sebelumnya dianggap kehilangan hak untuk memperbarui pekerjaan.
- Worker hanya boleh memperbarui pekerjaan apabila identifier kepemilikan masih sesuai dan lease belum kedaluwarsa.
- Perpanjangan lease hanya dapat dilakukan oleh worker yang masih memiliki pekerjaan tersebut.
- Worker yang kehilangan ownership tidak boleh melanjutkan perubahan status atau hasil pekerjaan.
- Worker hanya boleh memperbarui pekerjaan yang masih dimilikinya.
- Worker dapat memperpanjang lease selama pekerjaan masih berjalan.
- Pekerjaan dengan lease kedaluwarsa dapat diambil kembali oleh worker lain.
- Claim pekerjaan dan pembaruan lease harus dilakukan secara atomik.
- Pekerjaan terminal tidak boleh di-claim kembali.

**Kegagalan dan pemulihan:**

- Jika worker berhenti sebelum menyelesaikan pekerjaan, lease akan kedaluwarsa.
- Worker lain dapat mengambil kembali pekerjaan tersebut setelah lease kedaluwarsa.
- Kegagalan sementara dapat dijadwalkan kembali menggunakan `next_attempt_at`.
- Kegagalan permanen harus mengakhiri pemrosesan sesuai status terminal pekerjaan.
- Pembaruan status dan pelepasan lease harus dilakukan secara konsisten.
- Worker tidak boleh menganggap pekerjaan selesai sebelum hasilnya berhasil disimpan ke PostgreSQL.

**Idempotency dan konkurensi:**

- Pemrosesan pekerjaan harus idempotent agar pekerjaan yang diambil ulang tidak menghasilkan data duplikat.
- Gunakan transaksi untuk perubahan data yang saling bergantung.
- Gunakan unique constraint atau idempotency key untuk mencegah duplikasi.
- Worker harus memeriksa kembali status resource sebelum melakukan efek samping.
- Pekerjaan yang sudah selesai, gagal permanen, atau kedaluwarsa tidak boleh diproses ulang tanpa mekanisme yang memang diizinkan.

**Pemulihan Chat Import:**

- Import dapat diproses dalam beberapa batch.
- Penyimpanan pesan, pembaruan jumlah hasil, dan pembaruan `last_processed_message_index` harus dilakukan dalam satu transaksi per batch.
- Jika worker berhenti, pemrosesan dilanjutkan dari posisi terakhir yang berhasil disimpan.
- Pesan yang sudah tersimpan tidak boleh dimasukkan kembali sebagai duplikat ketika batch dijalankan ulang.
- Status `completed`, `completed_with_errors`, dan `failed` merupakan status terminal.
- Status dan ringkasan import harus mencerminkan hasil pemrosesan yang benar-benar sudah tersimpan.

Detail durasi lease, interval perpanjangan lease, ukuran batch, dan batas retry ditetapkan pada implementasi.

Redis tidak diperlukan hanya untuk kebutuhan awal ini. Kebutuhan message broker tambahan dapat dievaluasi ketika volume pekerjaan meningkat.

## 5. Media dan Object Storage

### 5.1 `media_objects`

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

### 5.2 Relasi Media

Media dapat digunakan oleh beberapa fitur melalui tabel relasi yang sesuai.

Contoh:

- `chat_message_attachments` menghubungkan media dengan pesan arsip.
- `memory_photos` menghubungkan media dengan momen pada Our Memories.

Media tidak perlu disalin secara fisik di MinIO hanya karena direferensikan oleh fitur berbeda. Penggunaan ulang objek harus tetap mengikuti aturan otorisasi setiap resource.

Ketentuan lifecycle media:

- Penghapusan satu relasi media tidak otomatis menghapus objek fisik pada MinIO.
- Objek media hanya dapat dipertimbangkan untuk penghapusan ketika tidak lagi memiliki referensi yang masih aktif.
- Pemeriksaan referensi harus mempertimbangkan seluruh fitur yang menggunakan objek tersebut.
- Proses cleanup harus mencegah penghapusan objek yang masih digunakan oleh resource lain.
- Penghapusan objek fisik dan pembaruan metadata harus dapat dipulihkan atau direkonsiliasi ketika salah satu proses gagal.
- Objek yang sedang menunggu penyelesaian upload atau proses relasi tidak boleh dihapus sebelum statusnya dipastikan.
- Kebijakan masa tunggu sebelum cleanup objek yatim masih TBD.

## 6. Our Chats

Our Chats menyimpan arsip hasil impor. Tidak ada tabel pesan untuk percakapan realtime baru.

### 6.1 `chat_imports`

Mewakili satu proses import arsip, baik melalui file WhatsApp TXT maupun teks chat yang ditempel langsung.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `created_by_device_id` | FK ke `devices.id` |
| `source_type` | `file` atau `text` |
| `source_label` | Label sumber import |
| `source_fingerprint` | SHA-256 sumber jika tersedia |
| `aya_username` | Nama pengirim pada ekspor WhatsApp yang dipetakan sebagai Aya |
| `sakha_username` | Nama pengirim pada ekspor WhatsApp yang dipetakan sebagai Sakha |
| `conversation_name` | Nama percakapan opsional |
| `status` | Status proses import |
| `lease_owner` | Identifier worker yang sedang memproses import, nullable |
| `lease_expires_at` | Batas waktu kepemilikan pekerjaan, nullable |
| `last_processed_message_index` | Posisi pesan terakhir yang berhasil diproses, nullable |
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

- `aya_username` dan `sakha_username` wajib diberikan melalui input frontend sebelum import dikirim.
- Kedua input digunakan untuk memetakan nama pengirim yang muncul pada hasil ekspor WhatsApp ke role Ours.
- Nilai yang dimasukkan merupakan nama pengirim sebagaimana tertulis pada ekspor chat, bukan username akun atau nomor telepon WhatsApp.
- Kedua nilai pemetaan harus berbeda dan tidak boleh kosong.
- Jika ditemukan pengirim yang tidak dikenali, pesan terkait tidak boleh secara otomatis dimasukkan ke role Aya atau Sakha.
- `source_type = file` menggunakan upload file.
- `source_type = text` menggunakan teks yang ditempel langsung.
- Kedua jenis sumber menggunakan aturan parsing dan pemetaan pengirim yang sama.
- File TXT dibatasi maksimal 10 MB sesuai kontrak API.
- Import berjalan sebagai proses asynchronous agar request upload tidak harus menunggu seluruh arsip selesai diproses.
- Hasil import menyediakan ringkasan jumlah pesan yang berhasil, duplikat, dilewati, dan gagal.

### 6.2 `chat_messages`

Setiap pesan disimpan sebagai satu record tersendiri.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `conversation_id` | FK ke `conversations.id` |
| `import_id` | FK ke import yang pertama kali memasukkan pesan |
| `sender_role` | `sakha`, `aya`, atau `system` |
| `sender_username` | Nama pengirim sebagaimana tertulis pada sumber WhatsApp |
| `sender_label` | Label pengirim dari sumber |
| `source_message_key` | Identifier pesan dari sumber jika tersedia |
| `source_message_index` | Posisi pesan dalam sumber |
| `message_type` | Jenis pesan |
| `content_text` | Isi pesan teks, nullable |
| `source_timestamp` | Timestamp asli dari sumber sebelum normalisasi |
| `message_timestamp` | Timestamp yang telah dinormalisasi untuk penggunaan internal |
| `dedupe_fingerprint` | Fingerprint deterministik pesan |
| `source_occurrence` | Pembeda pesan identik dalam konteks sumber |
| `metadata` | Metadata tambahan dalam JSONB |
| `created_at` | Waktu record dibuat |

Aturan:

- Satu pesan WhatsApp menjadi satu record `chat_messages`.
- Pesan multi-baris tetap menjadi satu record, bukan beberapa record.
- `sender_username` menyimpan nama pengirim asli yang ditemukan pada sumber.
- `sender_role` ditentukan dengan membandingkan `sender_username` terhadap pemetaan pada record `chat_imports` terkait.
- Pesan sistem WhatsApp dapat menggunakan `sender_role = system`.
- Pesan dari pengirim yang tidak cocok dengan kedua pemetaan tidak boleh secara otomatis dianggap berasal dari Sakha atau Aya.
- `content_text` boleh null untuk pesan yang tidak memiliki isi teks.
- Pesan yang sama dari import ulang tidak boleh membuat record baru apabila identitas sumbernya dapat dikenali sebagai duplikat.
- `source_timestamp` harus mempertahankan informasi waktu sumber sebelum proses normalisasi.
- `message_timestamp` digunakan untuk pengurutan dan tampilan setelah normalisasi.
- Timestamp harus mempertimbangkan timezone sumber.
- Status Starred Messages tidak disimpan langsung pada record pesan.
- Metadata bintang dikelola melalui entitas terpisah agar perubahan status tidak mengubah data sumber pesan.
- Setiap metadata bintang harus merujuk pada pesan yang valid.
- Kepemilikan metadata bintang bersifat role-separated dan dikelola melalui entitas `chat_message_stars`.

### 6.3 Parsing dan Import

Ketentuan parsing:

- Parsing dilakukan di server, bukan di aplikasi Android.
- Server menerima file TXT atau teks yang ditempel pengguna.
- Sebelum import dikirim, frontend menyediakan dua input pemetaan pengirim.
- Awalan timestamp dan nama pengirim digunakan untuk mengenali awal pesan baru.
- Nama pengirim diambil dari bagian antara timestamp dan pemisah `:`.
- Baris lanjutan yang tidak memiliki awalan pesan baru menjadi bagian dari isi pesan sebelumnya.
- Pencocokan nama pengirim menggunakan pemetaan yang diberikan pengguna.
- Nama pengirim dinormalisasi dengan trim dan Unicode NFC sebelum pencocokan exact match.
- Tidak menggunakan substring matching atau fuzzy matching.
- Nama pengirim tidak boleh ditebak berdasarkan isi pesan.
- Pesan sistem WhatsApp dikenali secara terpisah.
- Pesan dengan nama pengirim yang tidak dikenal harus ditandai sebagai masalah parsing atau validasi.
- Kesalahan parsing dicatat pada tingkat item agar pesan lain tetap dapat diproses.

Sumber arsip awal yang disiapkan untuk pengujian lokal:

`D:\skaya\arsip-chat\arsip-chat-masa-pkl.txt`

Path tersebut hanya referensi file lokal untuk pengujian parser, bukan path yang digunakan server produksi.

### 6.4 Strategi Fingerprint dan Deduplikasi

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

### 6.5 Starred Messages

Starred Messages merupakan metadata tambahan yang dikelola Ours untuk menandai pesan tertentu.

Metadata ini dipisahkan dari `chat_messages` agar status bintang tidak mengubah data asli hasil import.

#### `chat_message_stars`

Entitas untuk menyimpan status bintang berdasarkan pesan dan role yang melakukan penandaan.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `message_id` | FK ke `chat_messages.id` |
| `role` | Role pemilik status bintang: `sakha` atau `aya` |
| `created_at` | Waktu pesan ditandai |
| `updated_at` | Waktu perubahan terakhir |

Ketentuan:

- Kepemilikan Starred Messages bersifat role-separated.
- Sakha hanya dapat melihat dan mengelola metadata bintang milik role Sakha.
- Aya hanya dapat melihat dan mengelola metadata bintang milik role Aya.
- Satu pesan dapat memiliki metadata bintang untuk kedua role secara independen.
- Kombinasi `message_id + role` harus unik.
- Membatalkan tanda bintang hanya menghapus metadata milik role yang melakukan tindakan tersebut.
- Operasi membintangi dan membatalkan bintang tidak mengubah isi pesan, pengirim, maupun timestamp sumber.
- Status bintang harus tetap tersedia setelah aplikasi ditutup dan dibuka kembali.
- Status bintang tidak boleh disimpulkan dari isi teks pesan.
- Metadata sumber dari WhatsApp dapat dievaluasi secara terpisah dan tidak otomatis menjadi status bintang Ours.
- Operasi perubahan harus memvalidasi hak akses terhadap pesan terkait dan role session aktif.

Struktur konseptual kepemilikan dan pemisahan metadata telah ditetapkan. Detail endpoint dan constraint fisik final ditentukan pada tahap implementasi.

### 6.6 Batas Fitur Our Chats

Our Chats merupakan arsip percakapan yang diimpor.

- Bukan layanan pesan realtime.
- Tidak mengirim pesan WhatsApp.
- Tidak menyinkronkan pesan WhatsApp secara otomatis.
- Data berasal dari file TXT atau teks yang diberikan pengguna.
- Fitur pencarian, filter, dan starred messages dapat dikembangkan di atas struktur pesan yang sama.

## 7. Our Memories

### 7.1 `memories`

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

### 7.2 `memory_photos`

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
- Setiap memory hanya boleh memiliki maksimal satu foto dengan `is_cover = true`.
- Memory boleh belum memiliki foto cover.
- Perubahan foto cover harus dilakukan dalam satu transaksi agar tidak ada dua foto cover aktif untuk memory yang sama.
- Urutan foto disimpan melalui `display_order`.
- Foto disimpan di MinIO.
- Metadata dan referensi foto disimpan di PostgreSQL.
- Penghapusan relasi foto tidak otomatis menghapus objek media apabila objek tersebut masih direferensikan resource lain.

## 8. Signals

Signals merupakan mekanisme pengiriman sinyal antar-role dan memiliki masa aktif 24 jam.

### 8.1 `signals`

Mewakili satu sinyal, bukan pesan percakapan.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `created_by_role` | Role pengirim |
| `target_role` | Role tujuan |
| `type` | Jenis Signals |
| `payload` | Data tambahan dalam JSONB |
| `status` | `active`, `seen`, atau `expired` |
| `created_at` | Waktu dibuat |
| `seen_at` | Waktu dilihat, nullable |
| `expires_at` | Waktu kedaluwarsa |

Aturan:

- Signals ditujukan kepada satu role.
- `created_by_role` dan `target_role` harus berbeda.
- Routing perangkat menggunakan `owner_role` dan `is_primary`, bukan role aktif.
- Hanya perangkat utama aktif milik `target_role` yang menjadi target Signals.
- Perangkat secondary tidak menjadi target Signals.
- Jika role tujuan tidak memiliki primary device aktif, backend menolak pembuatan Signals dan tidak membuat record.
- Satu Signals memiliki masa aktif 24 jam sejak `created_at`.
- `expires_at` dihitung sebagai `created_at + 24 hours`.
- Status `seen` hanya dapat ditetapkan oleh role penerima.
- Status `seen` berlaku pada tingkat role, bukan per perangkat.
- Status `expired` tidak dapat berubah kembali menjadi `active` atau `seen`.
- Record Signals tetap disimpan setelah kedaluwarsa.
- Payload harus divalidasi berdasarkan jenis Signals.
- Struktur payload tidak boleh sepenuhnya dipercayakan kepada klien.

Jenis Signals:

- `simple`
- `preset`
- `custom`

Setiap jenis memiliki aturan validasi payload tersendiri. Detail struktur payload ditetapkan dalam kontrak API dan dokumen fitur Signals.

### 8.2 `signal_deliveries`

Mencatat hasil pengiriman Signals ke perangkat utama role tujuan.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `signal_id` | FK ke `signals.id` |
| `device_id` | FK ke `devices.id` |
| `fcm_device_token_id` | FK ke `fcm_device_tokens.id`, nullable |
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
- Kombinasi `signal_id + device_id` harus unik.
- Retry memperbarui delivery record yang sama.
- Status delivery tidak menggantikan status Signals.
- FCM menerima permintaan pengiriman bukan bukti bahwa pengguna telah melihat Signals.
- Perubahan perangkat utama setelah Signals dibuat tidak mengubah target delivery Signals yang sudah ada.
- Maksimal lima percobaan keseluruhan, termasuk percobaan awal.
- Retry hanya dilakukan untuk error sementara yang berpotensi pulih.
- Error permanen, seperti token tidak valid, tidak perlu dicoba ulang.
- Retry dihentikan setelah Signals kedaluwarsa.
- Delivery yang sudah selesai, gagal permanen, atau kedaluwarsa tidak boleh diproses ulang.

Jadwal retry awal:

| Percobaan | Jadwal |
|---|---|
| 1 | Segera setelah Signals dibuat |
| 2 | 30 detik setelah kegagalan sebelumnya |
| 3 | 2 menit setelah kegagalan sebelumnya |
| 4 | 5 menit setelah kegagalan sebelumnya |
| 5 | 10 menit setelah kegagalan sebelumnya |

Jadwal dihitung relatif terhadap kegagalan percobaan sebelumnya. Retry hanya berlaku untuk error sementara dan tidak boleh melewati waktu expiry Signals.

### 8.3 Hubungan Signals dan Notification Center

Signals menggunakan tabel `notifications` yang sama dengan fitur lainnya.

Ketika Signals dibuat:

- Backend membuat notifikasi `signal_received` untuk `target_role`.
- Notifikasi disimpan dalam PostgreSQL.
- Backend menjadwalkan push notification.
- Push notification menggunakan body netral: **“Ada sinyal baru.”**
- Payload FCM membawa metadata generik seperti `notification_id`, `resource_type`, dan `resource_id`.
- Pengiriman push hanya diarahkan ke primary device role tujuan.

Ketika Signals kedaluwarsa:

- Backend memperbarui status menjadi `expired`.
- Backend membuat notifikasi `signal_expired` untuk `created_by_role`.
- Backend membuat notifikasi `signal_expired` untuk `target_role`.
- Kedua notifikasi memiliki isi sesuai perspektif masing-masing role.
- Identitas pengirim dan penerima ditentukan dari data role pada record Signals.
- Kombinasi resource, jenis notifikasi, dan penerima harus mencegah duplikasi.

Contoh ketika Sakha mengirim sinyal kepada Aya:

- Notification Center Sakha: “Sinyal yang kamu kirim kepada Aya telah kedaluwarsa.”
- Notification Center Aya: “Sinyal dari Sakha telah kedaluwarsa.”

Pembuatan notifikasi expiry dan perubahan status Signals harus dilakukan secara konsisten. Worker yang menjalankan proses berulang tidak boleh membuat notifikasi ganda.

### 8.4 Proses Expiry dan Retry

Expiry dan retry dijalankan oleh background worker, bukan bergantung pada aplikasi Android yang sedang terbuka.

Rekomendasi:

- PostgreSQL menjadi sumber penyimpanan jadwal pekerjaan awal.
- Worker mencari Signals yang telah melewati `expires_at`.
- Worker memperbarui status menjadi `expired` dan membuat dua notifikasi terkait.
- Worker retry mengambil delivery dengan status `pending` yang telah mencapai `next_attempt_at`.
- Worker menggunakan locking atau mekanisme claim agar beberapa proses tidak mengerjakan pekerjaan yang sama secara bersamaan.
- Transaksi database digunakan untuk perubahan yang membutuhkan konsistensi.
- Idempotency key dan unique constraint mencegah pembuatan data duplikat.
- Setiap operasi baca atau perubahan status Signals tetap memeriksa `expires_at`, sehingga kebenaran expiry tidak hanya bergantung pada worker.
- Retry harus memeriksa expiry sebelum setiap percobaan.
- Worker tidak boleh mengubah target delivery yang telah ditetapkan ketika Signals dibuat.

Detail implementasi worker dapat berkembang tanpa mengubah aturan bisnis Signals.

## 9. Whereabouts

Whereabouts memisahkan permintaan lokasi, sesi tracking aktif, lokasi terbaru, dan riwayat yang disimpan secara eksplisit.

### 9.1 `location_requests`

Mewakili permintaan untuk memperoleh lokasi perangkat target.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `requested_by_role` | Role yang meminta lokasi |
| `target_role` | Role pemilik perangkat yang diminta: `sakha` atau `aya` |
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

- `requested_by_role` ditentukan dari role session yang terautentikasi.
- `target_role` menunjukkan role pemilik perangkat yang diminta.
- `requested_by_role` dan `target_role` harus berbeda.
- Perangkat target harus memiliki `owner_role` yang sama dengan `target_role`.
- Jika hanya ada satu perangkat aktif yang memenuhi syarat, backend dapat memilihnya secara otomatis.
- Jika terdapat beberapa perangkat aktif yang memenuhi syarat, peminta harus memilih satu perangkat.
- Perangkat revoked atau tidak memenuhi syarat tidak boleh dipilih.
- Active role perangkat target tidak mengubah `owner_role`.
- Satu permintaan hanya memiliki satu perangkat target.
- Masa berlaku awal permintaan adalah lima menit sejak `requested_at`.
- Permintaan yang belum diterima dan dimulai sebelum expiry tidak dapat digunakan untuk memulai sesi.
- Expiry permintaan awal bukan batas durasi sesi tracking yang sudah berhasil dimulai.
- Pemilihan perangkat Whereabouts berbeda dari routing Signals yang menggunakan primary device.

### 9.2 `tracking_sessions`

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
| `last_heartbeat_at` | Waktu heartbeat terakhir, nullable |
| `last_location_received_at` | Waktu update lokasi terakhir diterima backend, nullable |
| `last_location_sequence` | Nomor urut update lokasi terakhir yang berhasil diterima, default `0` |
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
- `target_device_id` harus sama dengan perangkat target pada `location_requests` terkait.
- Sesi hanya dapat dibuat dari permintaan yang valid dan belum kedaluwarsa.
- Satu permintaan hanya boleh menghasilkan satu sesi tracking.
- Update lokasi hanya dapat diterima selama status sesi masih `active`.
- Permintaan penghentian dari pihak yang berwenang harus mengubah status sesi di backend.
- Setelah sesi dihentikan, backend tidak boleh menerima update lokasi baru untuk sesi tersebut.
- Perangkat target harus diberi instruksi untuk menghentikan proses pengambilan lokasi.
- Perangkat target juga wajib menghentikan proses tracking ketika mengetahui sesi tidak lagi valid.
- `last_heartbeat_at` dan `last_location_received_at` merupakan informasi operasional yang berbeda.
- Penanganan perangkat offline, heartbeat, dan grace period tidak boleh mengubah status sesi secara keliru hanya karena satu update terlambat.
- Setiap update lokasi dalam satu tracking session memiliki `sequence_number` yang meningkat secara monoton.
- Backend hanya menerima update dengan `sequence_number` lebih besar daripada `last_location_sequence`.
- Pemeriksaan dan pembaruan `last_location_sequence` harus dilakukan secara atomik.
- Update dengan nomor urut yang sama atau lebih kecil dianggap duplikat atau terlambat dan tidak boleh mengubah lokasi terbaru.
- Penghentian sesi tetap mencegah penerimaan update baru, terlepas dari nomor urutnya.

### 9.3 `latest_locations`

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
- Update lokasi hanya boleh memperbarui data jika berasal dari sesi tracking yang valid.
- Backend menggunakan `received_at` sebagai waktu penerimaan dan `captured_at` sebagai waktu pengambilan lokasi.
- Update yang lebih lama tidak boleh menimpa data terbaru yang telah diterima dan divalidasi.
- Ketika sesi dihentikan, record lokasi terbaru tetap dapat tersedia sebagai lokasi terakhir yang diterima, tetapi tidak boleh ditampilkan sebagai lokasi yang sedang diperbarui.
- Data lokasi terbaru bukan riwayat perjalanan dan tidak otomatis dipindahkan ke `saved_location_history`.
- Update pada `latest_locations` tidak memperbarui atau menghapus snapshot yang telah tersimpan pada `saved_location_history`.
- Satu perangkat dapat memiliki banyak record `saved_location_history` yang berasal dari sesi tracking berbeda maupun sesi yang sama.
- Koordinat presisi tidak boleh masuk ke log aplikasi umum.

### 9.4 `saved_location_history`

Menyimpan snapshot lokasi yang secara eksplisit dipilih pengguna melalui tindakan **“Simpan lokasi”**.

Setiap tindakan penyimpanan yang berhasil menghasilkan satu record baru. Record yang sudah ada tidak diperbarui atau ditimpa oleh penyimpanan berikutnya.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key |
| `location_request_id` | FK ke permintaan lokasi |
| `tracking_session_id` | FK ke sesi tracking aktif yang menghasilkan lokasi |
| `device_id` | FK ke perangkat target |
| `name` | Nama lokasi yang diberikan pengguna |
| `latitude` | Koordinat latitude |
| `longitude` | Koordinat longitude |
| `accuracy_m` | Estimasi akurasi dalam meter, nullable |
| `altitude` | Ketinggian, nullable |
| `speed` | Kecepatan, nullable |
| `heading` | Arah pergerakan, nullable |
| `source` | Sumber lokasi |
| `location_label` | Label lokasi, nullable |
| `captured_at` | Waktu lokasi diambil |
| `saved_at` | Waktu lokasi disimpan |
| `saved_by_role` | Role yang menyimpan |
| `visibility_status` | `active` atau `hidden` |

Aturan:

- Riwayat hanya dibuat melalui tindakan eksplisit **“Simpan lokasi”** ketika sesi tracking masih aktif.
- Aplikasi meminta pengguna memberikan nama lokasi sebelum penyimpanan.
- Setiap penyimpanan menghasilkan satu snapshot dari satu titik koordinat.
- Backend mengambil koordinat terbaru yang telah divalidasi dari sesi tracking terkait.
- Klien tidak menjadi sumber kebenaran koordinat yang disimpan.
- `tracking_session_id` wajib mengacu pada sesi tracking aktif yang valid.
- Backend memvalidasi usia dan kualitas data lokasi sebelum menyimpan snapshot.
- Setiap record menyimpan satu pasangan latitude dan longitude, bukan seluruh rute perjalanan.
- Pengguna dapat menyimpan banyak lokasi, termasuk beberapa lokasi dari sesi tracking yang sama.
- Record baru tidak menimpa record lokasi sebelumnya.
- Snapshot yang sudah tersimpan tidak berubah ketika `latest_locations` menerima pembaruan.
- Backend menentukan `saved_by_role` berdasarkan session terautentikasi.
- Riwayat terikat pada `saved_by_role`.
- Sakha dapat menyimpan lokasi perangkat Aya, tetapi hanya Sakha yang dapat melihat dan mengelola record tersebut. Aya berlaku sebaliknya.
- Backend memeriksa `saved_by_role` pada setiap operasi daftar, detail, hide, dan restore.
- Jika lokasi terbaru tidak tersedia, tidak valid, atau terlalu lama, penyimpanan harus ditolak atau ditunda.
- Batas usia maksimum lokasi yang dapat disimpan ditetapkan pada implementasi.
- Seluruh record disimpan di PostgreSQL.
- Riwayat tidak memiliki penghapusan otomatis berdasarkan umur pada rancangan awal.
- Aksi hide menerapkan soft hide (`hidden`), bukan penghapusan fisik.
- Data yang disembunyikan dapat dipulihkan melalui restore menjadi `active`.
- Soft hide tidak boleh membuat data terlihat oleh role lain.
- Koordinat riwayat dapat digunakan aplikasi untuk membuka lokasi melalui Google Maps.
- Backup dan pemulihan data lokasi harus mengikuti kebijakan keamanan.

## 10. Music

Music belum termasuk v0.1.

File audio, metadata koleksi, playlist, dan queue
dikelola lokal pada perangkat. Playlist dan Favorit
dipisahkan berdasarkan role dan tidak otomatis
disinkronkan ke backend.

Entitas backend yang diusulkan:

### 10.1 `music_playback_activity`

Mencatat aktivitas pemutaran per role untuk statistik
dan rekap di masa depan.

Data konseptual:
- ID aktivitas dan role.
- Identitas track yang stabil untuk pencocokan.
- Waktu pemutaran dan durasi.
- Informasi minimum yang diperlukan untuk statistik.

Aktivitas dapat disimpan lokal terlebih dahulu dan
disinkronkan ketika koneksi tersedia. Deduplikasi
diperlukan agar retry tidak menggandakan statistik.

File audio dan path lokal tidak disimpan di backend.
Identitas track lintas perangkat dan aturan penghitungan
pemutaran masih TBD.

## 11. Games

Games belum termasuk v0.1.

Multiplayer bersifat privat antara role Sakha dan Aya.
Lawan komputer tidak dibuat sebagai akun pengguna.

Entitas konseptual:

### 11.1 `game_invitations`

Menyimpan pengirim, penerima, jenis permainan,
status, waktu dibuat, waktu kedaluwarsa, dan referensi
sesi jika ajakan diterima.

Status: pending, accepted, declined, expired, cancelled.

### 11.2 `game_sessions`

Menyimpan jenis permainan, mode, status, state atau
snapshot, versi state, serta waktu mulai dan selesai.

### 11.3 `game_participants`

Menghubungkan sesi dengan peserta dan posisi pemain.
Lawan komputer direpresentasikan sebagai peserta sistem,
bukan akun atau role Ours baru.

### 11.4 `game_events`

Mencatat tindakan atau perubahan state apabila riwayat
event diperlukan untuk sinkronisasi dan pemulihan.
Kebutuhan penyimpanan seluruh event masih TBD.

### 11.5 `game_results`

Mencatat hasil sesi bersama. Statistik personal dihitung
atau disimpan terpisah berdasarkan role dan hasil yang
relevan bagi masing-masing pemain.

### 11.6 Integritas

- Ajakan hanya dapat direspons oleh penerima yang sah.
- Pembatalan hanya dapat dilakukan pengirim.
- Penerimaan ajakan dan pembuatan sesi harus atomik.
- State permainan bersama divalidasi oleh backend.
- Akses sesi dibatasi kepada peserta.
- Hasil tidak boleh ditentukan sepihak oleh klien.

Skema final, indeks, retensi, reconnect, dan aturan
permainan ditentukan sebelum migration.

### 11.7 Pesan Realtime

Pesan berbeda dari `chat_messages` yang menyimpan arsip
Our Chats.

Entitas konseptual:

- `live_messages`: pesan realtime, role pengirim,
  waktu dibuat, dan referensi percakapan.
- `live_message_reads`: posisi atau status baca
  berdasarkan role.
- `live_conversations`: konteks percakapan privat
  antara kedua role, jika diperlukan oleh skema final.

Kartu ajakan Games merujuk `game_invitations`.
Notifikasi merujuk sumber ajakan yang sama, bukan
menyimpan salinan status ajakan sebagai sumber kebenaran.

Akses pesan dibatasi berdasarkan role dan sesi.
Skema lampiran, retensi, dan penghapusan belum final.

## 12. Relasi Konseptual

```mermaid
erDiagram
  GOOGLE_ACCOUNTS ||--o{ DEVICES : registers
  GOOGLE_ACCOUNTS ||--o{ ROLE_PREFERENCES : configures
  DEVICES ||--o{ DEVICE_ROLE_LABELS : has
  DEVICES ||--o{ DEVICE_KEYS : binds
  DEVICES ||--o{ ROLE_SESSIONS : owns
  DEVICES ||--o{ FCM_DEVICE_TOKENS : receives

  NOTIFICATIONS ||--o{ NOTIFICATION_DELIVERIES : sends
  DEVICES ||--o{ NOTIFICATION_DELIVERIES : receives
  FCM_DEVICE_TOKENS ||--o{ NOTIFICATION_DELIVERIES : uses

  SIGNALS ||--o| SIGNAL_DELIVERIES : routes
  DEVICES ||--o{ SIGNAL_DELIVERIES : receives
  FCM_DEVICE_TOKENS ||--o{ SIGNAL_DELIVERIES : uses

  DEVICES ||--o{ LOCATION_REQUESTS : targets
  LOCATION_REQUESTS ||--o| TRACKING_SESSIONS : starts
  DEVICES ||--o| LATEST_LOCATIONS : reports
  TRACKING_SESSIONS ||--o{ SAVED_LOCATION_HISTORY : produces

  CHAT_IMPORTS ||--o{ CHAT_MESSAGES : imports
  CHAT_MESSAGES ||--o{ CHAT_MESSAGE_STARS : starred_by
  CONVERSATIONS ||--o{ CHAT_MESSAGES : contains
  CHAT_MESSAGES ||--o{ CHAT_MESSAGE_ATTACHMENTS : has

  MEDIA_OBJECTS ||--o{ CHAT_MESSAGE_ATTACHMENTS : referenced_by
  MEDIA_OBJECTS ||--o{ MEMORY_PHOTOS : referenced_by
  MEMORIES ||--o{ MEMORY_PHOTOS : contains
```

Diagram menunjukkan hubungan utama secara konseptual. `reference_type` dan `reference_id` pada `notifications` merupakan referensi polimorfik, sehingga relasinya tidak ditampilkan sebagai foreign key biasa.

Constraint, kardinalitas, dan aturan penghapusan final harus diperiksa ketika migration SQL dibuat.

## 13. Indeks dan Constraint Awal

Rekomendasi indeks dan constraint:

### Identitas dan perangkat

- Unique index pada `google_accounts.google_sub`.
- Unique constraint pada `devices.google_account_id + installation_id`.
- Check constraint `devices.owner_role` hanya menerima `sakha` atau `aya`.
- Check constraint `devices.status` hanya menerima status yang diperbolehkan.
- Partial unique index pada `devices.owner_role` untuk memastikan hanya satu perangkat utama aktif per role.
- Index perangkat berdasarkan `google_account_id + status`.
- Index perangkat berdasarkan `owner_role + status`.
- Unique constraint pada `device_role_labels.device_id + role`.
- Unique constraint pada `device_keys.device_id + key_version`.
- Index key berdasarkan `device_id + status`.

Partial unique index untuk perangkat utama secara konseptual:

```sql
CREATE UNIQUE INDEX uq_devices_primary_owner_role
ON devices (owner_role)
WHERE is_primary = TRUE AND status = 'active';
```

Pengecekan batas maksimal empat perangkat aktif dan maksimal dua perangkat per `owner_role` harus dilakukan dalam transaksi.

Untuk registrasi perangkat, backend direkomendasikan menggunakan mekanisme berikut:

1. Mulai transaksi database.
2. Lock record `google_accounts` terkait menggunakan `SELECT ... FOR UPDATE`.
3. Periksa apakah `installation_id` sudah terdaftar.
4. Hitung perangkat dengan status `active` untuk akun tersebut.
5. Periksa batas maksimal empat perangkat aktif secara keseluruhan.
6. Periksa batas maksimal dua perangkat aktif berdasarkan `owner_role`.
7. Buat atau perbarui record perangkat sesuai hasil validasi.
8. Commit transaksi.

Lock pada record akun membuat proses registrasi perangkat untuk akun yang sama berjalan secara serial sehingga dua transaksi tidak dapat melewati pemeriksaan kuota secara bersamaan.

Jika pemeriksaan gagal, transaksi harus dibatalkan tanpa membuat perangkat baru.

Penetapan primary device harus dilakukan dalam transaksi. Proses pergantian harus memastikan tidak ada dua primary aktif untuk role yang sama pada saat transaksi selesai.

### Sessions dan FCM

- Partial unique index untuk satu sesi aktif per `device_id + role`.
- Index sesi berdasarkan `device_id`, `role`, dan `status`.
- Index `fcm_device_tokens.device_id + status`.
- Unique constraint pada `fcm_device_tokens.token` untuk memastikan satu token FCM hanya terhubung dengan satu record perangkat.
- Partial unique index pada `fcm_device_tokens.device_id` untuk record dengan `status = 'active'`, agar satu perangkat hanya memiliki satu token FCM aktif.
- `session_refresh_tokens.token_hash` harus memiliki unique constraint agar satu hash token tidak dapat digunakan oleh lebih dari satu record.
- Setiap `session_refresh_tokens.session_id` harus mengarah ke `role_sessions.id`.
- Maksimal satu refresh token berstatus `active` untuk setiap `session_id`, dijamin melalui partial unique index.

### Preferensi Role

- Unique constraint pada `role_preferences.google_account_id + role`.
- Check constraint `role_preferences.role` hanya menerima `sakha` atau `aya`.
- Check constraint `role_preferences.appearance` hanya menerima `light`, `dark`, atau `system`.
- Check constraint `role_preferences.color_theme` hanya menerima `skaya_blue` atau `pink`.
- Foreign key `role_preferences.google_account_id` mengarah ke `google_accounts.id`.
- Foreign key `role_preferences.updated_by_device_id` mengarah ke `devices.id` dan dapat bernilai null.
- Index `role_preferences.google_account_id + role` untuk pengambilan preferensi berdasarkan akun dan role.
- `version` harus berupa bilangan positif dan diperbarui secara atomik oleh backend.

### Sinkronisasi Preferensi

- Perubahan preferensi harus menggunakan optimistic concurrency berdasarkan `version`.
- Backend hanya menerima pembaruan apabila versi yang diharapkan sesuai dengan versi terbaru.
- Pembaruan yang berhasil menaikkan `version` dan memperbarui `updated_at` dalam satu operasi atomik.
- Konflik versi tidak boleh menyebabkan perubahan terbaru di backend tertimpa secara diam-diam.
- Sinkronisasi ulang dari perangkat harus memeriksa versi terbaru sebelum menerapkan perubahan yang tertunda.

### Notification Center

- Index `notifications.recipient_role + created_at` untuk daftar notifikasi.
- Partial index `notifications.recipient_role + created_at` untuk record dengan `read_at IS NULL`.
- Unique index pada `notifications.idempotency_key` jika nilainya tidak null.
- Index `notifications.reference_type + reference_id`.
- Index `notification_deliveries.notification_id + status`.
- Index `notification_deliveries.status + next_attempt_at`.
- Index `notification_deliveries.status + next_attempt_at + lease_expires_at` untuk pencarian delivery yang siap diproses atau perlu diambil kembali setelah lease kedaluwarsa.
- Unique constraint pada kombinasi `notification_id + device_id + fcm_device_token_id` sesuai kebijakan pengiriman.
- Check constraint `recipient_role` hanya menerima `sakha` atau `aya`.
- Check constraint status delivery hanya menerima nilai yang ditetapkan.

### Our Chats

- Index import berdasarkan `created_by_device_id + created_at`.
- Index `chat_imports.status + lease_expires_at` untuk pencarian import yang menunggu diproses atau perlu dipulihkan setelah lease kedaluwarsa.
- Index batch berdasarkan `import_id + batch_number` jika tabel batch digunakan.
- Index pesan berdasarkan `(conversation_id, message_timestamp, id)`.
- Index pesan berdasarkan `import_id`.
- Unique fingerprint pesan dengan cakupan conversation dan identitas sumber yang telah ditetapkan.
- Index attachment berdasarkan `message_id`.
- Unique constraint pada kombinasi `chat_message_stars.message_id + role` agar satu pesan hanya memiliki satu status bintang untuk setiap role.
- Index `chat_message_stars.message_id + role` untuk pencarian metadata berdasarkan pesan dan role.
- Check constraint `chat_message_stars.role` hanya menerima `sakha` atau `aya`.
- Foreign key `chat_message_stars.message_id` mengarah ke `chat_messages.id`.
- Check constraint untuk `sender_role` dan status import.
- Validasi bahwa `aya_username` dan `sakha_username` tidak kosong sebelum import diproses.

### Media dan Memories

- Unique constraint pada `media_objects.bucket + object_key`.
- Index media berdasarkan `status`.
- Index `chat_message_attachments.message_id`.
- Index `memory_photos.memory_id + display_order`.
- Partial unique index pada `memory_photos.memory_id` untuk record dengan `is_cover = TRUE`, agar setiap memory hanya memiliki maksimal satu foto cover.
- Index memories berdasarkan `memory_date`.

### Signals

- Index Signals berdasarkan `target_role + created_at`.
- Index Signals berdasarkan `status + expires_at` untuk proses expiry.
- Unique constraint pada `signal_deliveries.signal_id` untuk memastikan satu delivery per Signal.
- Index delivery berdasarkan `device_id + delivery_status`.
- Index delivery berdasarkan `delivery_status + next_attempt_at`.
- Index `signal_deliveries.delivery_status + next_attempt_at + lease_expires_at` untuk pencarian delivery yang siap diproses atau perlu diambil kembali setelah lease kedaluwarsa.
- Check constraint untuk role pengirim dan role tujuan.
- Check constraint status Signals dan delivery.

### Whereabouts

- Index request lokasi berdasarkan `status + expires_at`.
- Index request berdasarkan `requested_by_role + created_at`.
- Index request berdasarkan `target_role + status`.
- Index request berdasarkan `target_device_id + status`.
- Unique constraint pada `tracking_sessions.location_request_id` agar satu permintaan hanya menghasilkan satu sesi.
- Index tracking session berdasarkan `target_device_id + status`.
- Index tracking session berdasarkan `requested_by_role + status`.
- Index tracking session berdasarkan `status + last_heartbeat_at` untuk kebutuhan pemeriksaan sesi.
- Unique constraint `latest_locations.device_id`.
- Index latest location berdasarkan `received_at`.
- Index riwayat berdasarkan `saved_by_role + saved_at`.
- Index riwayat berdasarkan `visibility_status`.
- Check constraint latitude `-90..90`.
- Check constraint longitude `-180..180`.
- Check constraint untuk role peminta dan role tujuan.
- Check constraint untuk status request, sesi, dan sumber lokasi.
- Validasi bahwa `target_role` berbeda dari `requested_by_role`.
- Validasi bahwa perangkat target memiliki `owner_role` sesuai `target_role`.

### Integritas Transaksi

- Registrasi perangkat harus menggunakan transaksi dan locking yang tepat.
- Pemeriksaan kuota tidak boleh hanya dilakukan di aplikasi Android.
- Penetapan primary device harus atomik dan mempertahankan satu primary aktif per role.
- Revoke perangkat harus menonaktifkan seluruh sesi role secara konsisten.
- Perubahan primary device tidak boleh mengubah delivery Signals yang sudah dibuat.
- Pembuatan notifikasi harus idempotent.
- Pembuatan notifikasi dan penjadwalan pengiriman push harus konsisten.
- Proses expiry harus idempotent dan aman ketika dijalankan berulang.
- Retry FCM harus memperbarui delivery record yang sama.
- Proses import harus idempotent.
- Perubahan status import dan batch harus konsisten.
- Penulisan lokasi terbaru harus mencegah update lama menimpa data yang lebih baru.
- Preferensi role harus memiliki satu record untuk setiap kombinasi akun dan role.
- Pembaruan preferensi harus menggunakan pemeriksaan versi dan menaikkan `version` secara atomik.
- Konflik sinkronisasi preferensi harus ditangani secara eksplisit dan tidak boleh menghasilkan lost update.

## 14. Keputusan dan Hal yang Masih Terbuka

### 14.1 Keputusan yang telah ditetapkan

**Identitas dan perangkat**

- Satu Google Account bersama menjadi identitas autentikasi Ours.
- Dua role produksi adalah `sakha` dan `aya`.
- Setiap perangkat dapat mengakses kedua role.
- Setiap perangkat memiliki satu `owner_role` tetap.
- Batas perangkat adalah empat perangkat unik aktif secara keseluruhan dan maksimal dua perangkat untuk setiap `owner_role`.
- Setiap role memiliki satu primary device yang ditetapkan melalui administrasi server.
- Perangkat secondary tidak menjadi target Signals.
- Revoke administratif membebaskan slot kuota, menonaktifkan kedua sesi role, menolak token, dan mempertahankan record audit.
- Sesi Sakha dan Aya disimpan secara independen per perangkat.
- Pergantian role tidak menghapus sesi role lainnya.
- Access token menggunakan JWT dengan rekomendasi masa berlaku 15 menit.
- Refresh token menggunakan opaque token dengan masa berlaku awal 12 bulan dan rotasi.
- Satu perangkat dapat memiliki label berbeda untuk masing-masing role.
- Public key perangkat disimpan di backend, sedangkan private key tetap berada di Android Keystore.
- Kehilangan key setelah reinstall memerlukan prosedur recovery, bukan registrasi perangkat baru secara otomatis.

**Preferensi dan Personalisasi**

- Ours menyediakan pengaturan Appearance dan Color Theme.
- Appearance memiliki tiga pilihan: `light`, `dark`, dan `system`.
- Color Theme memiliki dua pilihan: `skaya_blue` dan `pink`.
- Appearance dan Color Theme merupakan pengaturan independen.
- Preferensi disimpan secara terpisah untuk role Sakha dan Aya.
- Perubahan preferensi satu role tidak mengubah preferensi role lainnya.
- Preferensi disimpan di perangkat Android dan backend.
- Penyimpanan lokal digunakan untuk penerapan langsung, akses cepat, serta dukungan perubahan ketika offline.
- Backend menjadi sumber kebenaran untuk sinkronisasi antarperangkat.
- Setiap perubahan preferensi yang diterima backend memiliki nomor versi.
- Sinkronisasi menggunakan version checking untuk mencegah perubahan lama menimpa perubahan terbaru secara tidak terdeteksi.
- Preferensi tidak terikat pada perangkat yang melakukan perubahan.
- Nilai default awal mengikuti ketentuan desain produk.

**Notification Center**

- Notification Center merupakan sistem notifikasi terpusat untuk seluruh fitur Ours.
- Setiap notifikasi memiliki satu `recipient_role`.
- Notifikasi disimpan di PostgreSQL dan FCM hanya berfungsi sebagai kanal pemberitahuan.
- Status baca berlaku pada tingkat role dan tersinkronisasi antarperangkat.
- Notifikasi yang sudah dibaca tetap tersimpan.
- Pengguna tidak dapat menghapus satu notifikasi maupun seluruh notifikasi.
- Tidak tersedia fitur archive manual.
- Tidak ada penghapusan otomatis berdasarkan umur notifikasi.
- Pembersihan permanen, jika diperlukan, merupakan tindakan administratif.
- Badge Home menampilkan jumlah notifikasi yang belum dibaca dengan bentuk rounded.
- Ikon notifikasi memiliki animasi lonceng ketika terdapat notifikasi baru.
- Membuka Notification Center menggunakan shared-element transition.
- Daftar notifikasi menggunakan animasi listing yang smooth.
- Push notification dapat digunakan oleh seluruh fitur Ours sesuai kebutuhan dan kebijakan masing-masing fitur.
- Pengiriman push tidak menjamin notifikasi sudah diterima atau dibaca oleh pengguna.

**Signals**

- Signals ditujukan ke satu role.
- Signals hanya dikirim ke primary device aktif milik `target_role`.
- Jika tidak ada primary device aktif, pembuatan Signals ditolak tanpa membuat record.
- Signals memiliki masa aktif 24 jam.
- Jenis Signals adalah `simple`, `preset`, dan `custom`.
- Status Signals adalah `active`, `seen`, dan `expired`.
- Status `seen` merupakan status role-level, bukan status per perangkat.
- Status `expired` tidak dapat diubah kembali menjadi `active` atau `seen`.
- Record Signals tidak dihapus ketika kedaluwarsa.
- Setiap Signals memiliki satu delivery record untuk primary device tujuan.
- Retry FCM maksimal lima percobaan keseluruhan: segera, 30 detik, 2 menit, 5 menit, dan 10 menit setelah kegagalan sebelumnya.
- Retry hanya dilakukan untuk error sementara.
- Retry dihentikan setelah Signals kedaluwarsa.
- Expiry membuat notifikasi untuk pengirim dan penerima.
- Payload FCM menggunakan struktur generik dan tidak memuat informasi privat yang tidak diperlukan.

**Our Chats**

- Import Our Chats diproses di server.
- Pengguna wajib memberikan username WhatsApp Sakha dan Aya sebelum import.
- Satu pesan hasil parsing menjadi satu record.
- Import mendukung sumber file TXT dan teks yang ditempel langsung.
- Import diproses secara asynchronous.
- Fingerprint awal menggunakan SHA-256 atas representasi pesan kanonis.
- Starred Messages disimpan sebagai metadata terpisah dari record pesan asli.
- Status bintang tidak mengubah isi, pengirim, atau timestamp pesan.
- Kepemilikan Starred Messages bersifat role-separated.
- Sakha dan Aya memiliki status bintang yang independen terhadap pesan sumber yang sama.
- Metadata Starred Messages disimpan terpisah dari record pesan asli melalui `chat_message_stars`.
- Kombinasi `message_id + role` menjadi identitas unik metadata bintang.
- Timestamp asli dan timestamp hasil normalisasi disimpan terpisah.
- Pencocokan nama pengirim menggunakan exact match setelah trim dan Unicode NFC.

**Whereabouts**

- Whereabouts menargetkan satu perangkat berdasarkan `owner_role`.
- Jika terdapat beberapa perangkat aktif pada role tujuan, peminta memilih perangkat.
- Satu sesi tracking hanya menggunakan satu perangkat target.
- Masa berlaku awal permintaan lokasi adalah lima menit dan tidak menjadi batas durasi sesi yang sudah dimulai.
- Update lokasi hanya diterima untuk sesi yang masih valid dan aktif.
- `latest_locations` menyimpan satu lokasi terbaru untuk setiap perangkat dan dapat diperbarui oleh update lokasi baru.
- `saved_location_history` menyimpan snapshot lokasi yang dipilih secara eksplisit oleh pengguna.
- Setiap tindakan Simpan lokasi menghasilkan satu record baru, tanpa menimpa record sebelumnya.
- Satu snapshot berisi satu pasangan koordinat dari lokasi terbaru yang telah divalidasi pada sesi tracking aktif.
- Pengguna dapat menyimpan banyak lokasi dari sesi yang sama maupun sesi berbeda.
- Snapshot disimpan di PostgreSQL dan tidak berubah ketika lokasi terbaru diperbarui.
- Riwayat terikat pada `saved_by_role` dan hanya dapat dilihat serta dikelola oleh role yang menyimpannya.
- Riwayat menggunakan soft hide dan restore.
- Tidak ada penghapusan otomatis berdasarkan umur pada rancangan awal.
- Nama fitur yang ditampilkan kepada pengguna adalah Jejak, sedangkan identifier internal tetap `whereabouts`.
- Riwayat dapat dibuka melalui Google Maps.

**Fitur mendatang**

- Music dan Games dimodelkan lebih rinci setelah dokumen inti selesai.

### 14.2 Hal yang perlu divalidasi sebelum migration final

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
13. Mekanisme penggantian primary device ketika perangkat utama dicabut atau tidak aktif perlu ditetapkan.
14. Detail mekanisme transactional outbox atau penjadwalan pekerjaan background perlu dipastikan saat implementasi worker.
15. Kebijakan target perangkat dan retry push notification untuk masing-masing fitur perlu ditentukan ketika fitur tersebut dikembangkan.
16. Implementasi harus memastikan notifikasi `signal_received` dan `signal_expired` hanya diproses melalui `signal_deliveries`, sedangkan delivery push generik fitur selain Signals menggunakan `notification_deliveries`.
17. Struktur final metadata Starred Messages dan constraint keunikannya.
18. Detail status permintaan lokasi, termasuk diterima, ditolak, kedaluwarsa, dan gagal.
19. Kebijakan heartbeat, grace period, dan penanganan sesi ketika perangkat target offline.
20. Batas usia maksimum lokasi terbaru yang masih dianggap valid untuk tindakan Simpan lokasi.
21. Detail constraint dan strategi transaksi ketika membuat snapshot lokasi agar tidak terjadi penyimpanan ganda akibat request berulang.
22. Kebijakan pembatasan ukuran dan jumlah record riwayat lokasi jika diperlukan pada skala penggunaan mendatang.

## 15. Dokumen Terkait

- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-API.md`
- `OURS-SECURITY.md`
- `OURS-ANDROID.md`
- `OURS-DEPLOYMENT.md`
- `../features/OURS-CHAT.md`
- `../features/OURS-MEMORIES.md`
- `../features/OURS-SIGNALS.md`
- `../features/OURS-WHEREABOUTS.md`
- `../features/OURS-UI-UX.md`

Dokumen terkait tidak otomatis berubah ketika `OURS-DATA-MODEL.md` diperbarui. Perubahan lintas dokumen harus ditinjau secara terpisah agar keputusan arsitektur, API, dan database tetap konsisten.

---

**End of Active Documentation — OURS Data Model**
