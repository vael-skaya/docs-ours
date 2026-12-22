# OURS --- Security Specification

> Dokumen rancangan keamanan Ours\
> Status dokumen: Active\
> Status proyek: Perencanaan dan pengembangan bertahap\
> Klasifikasi: Internal --- sistem privat

------------------------------------------------------------------------

## 1. Tujuan

Dokumen ini menetapkan prinsip dan rancangan keamanan untuk autentikasi,
sesi, perangkat, otorisasi, komunikasi, media, lokasi, logging, dan
pembaruan aplikasi Ours.

Ours menyimpan data pribadi dua pengguna. Karena itu, keamanan tidak
boleh hanya bergantung pada aplikasi Android atau fakta bahwa aplikasi
didistribusikan secara privat. Backend harus memvalidasi setiap akses
yang dilindungi.

Dokumen ini membedakan: - **Keputusan:** hal yang sudah disepakati. -
**Rekomendasi:** rancangan teknis yang disarankan untuk diterapkan. -
**TBD:** hal yang memerlukan keputusan atau pengujian lebih lanjut.

## 2. Prinsip Keamanan

1.  Backend adalah otoritas untuk autentikasi sesi dan otorisasi.
2.  Google Sign-In membuktikan kontrol atas akun Google, bukan identitas
    fisik Sakha atau Aya.
3.  Role aktif adalah konteks aplikasi, bukan bukti identitas personal.
4.  Setiap sesi terikat pada satu perangkat dan satu role.
5.  Setiap request sensitif harus divalidasi di backend.
6.  Token dan secret tidak boleh ditanam permanen di APK.
7.  Data privat tidak boleh tersedia melalui URL publik permanen.
8.  Izin Android harus diminta pada saat fitur membutuhkannya dan sesuai
    tujuan.
9.  Operasi penting harus dapat dicabut dan diaudit.
10. Logging harus cukup untuk diagnosis, tetapi tidak membocorkan isi
    privat atau kredensial.

## 3. Model Identitas dan Kepercayaan

### 3.1 Google Account

Satu Google Account digunakan bersama oleh Sakha dan Aya. Google Sign-In
merupakan autentikasi awal.

Backend wajib memverifikasi Google ID token, minimal memeriksa: -
Signature token melalui mekanisme verifikasi resmi. - `iss` sesuai
issuer yang diizinkan. - `aud` sesuai OAuth client ID aplikasi yang
diharapkan. - `exp` belum kedaluwarsa. - `sub` tersedia dan cocok dengan
allowlist. - Klaim lain yang diwajibkan oleh konfigurasi OAuth.

Backend tidak boleh mempercayai email atau data profil yang dikirim
client tanpa validasi token. Identitas utama untuk allowlist adalah
`sub`, bukan alamat email yang dapat berubah.

Jika akun tidak terdaftar, backend menolak akses dengan pesan netral:

> Akun Google tidak terdaftar.

### 3.2 Role aktif

Role yang tersedia: - `sakha` - `aya`

Kedua role dapat digunakan pada perangkat terdaftar. Pemilihan role
tidak membuktikan siapa yang sedang memegang perangkat.

Backend harus mengikat setiap sesi ke satu role. Client tidak boleh
dapat mengubah role pada token atau menaikkan hak akses hanya dengan
mengirim parameter role yang berbeda.

## 3.3 Perangkat dan Identitas Kriptografis

Perangkat merupakan instalasi aplikasi Ours yang telah terdaftar. Setiap perangkat memiliki satu `owner_role` tetap (`sakha` atau `aya`) yang ditentukan ketika registrasi atau melalui administrasi server.

Setiap perangkat tetap dapat mengakses kedua role. `owner_role` merupakan atribut kepemilikan tetap perangkat dan tidak berubah ketika pengguna berganti role aktif.

Penggunaan `owner_role` berbeda berdasarkan fitur:

- Whereabouts: digunakan untuk menentukan perangkat yang memenuhi syarat sebagai target berdasarkan role tujuan. Jika terdapat beberapa perangkat aktif yang memenuhi syarat, pengguna dapat memilih perangkat target.
- Signals: digunakan untuk menentukan perangkat primary yang menjadi target pengiriman push notification.

Perangkat yang memiliki `owner_role` tertentu tetap dapat mengakses kedua role melalui sesi role masing-masing.

Model, manufacturer, brand, dan fingerprint perangkat merupakan metadata pendukung, bukan bukti autentikasi tunggal.

**Rekomendasi identitas perangkat:**

- Gunakan `installation_id` acak yang dibuat aplikasi.
- Gunakan pasangan public/private key melalui Android Keystore untuk device binding.
- Private key tidak boleh diekspor atau dikirim ke backend.
- Backend menyimpan public key yang terhubung dengan record perangkat.
- Jangan mengandalkan IMEI, serial number, MAC address, atau identifier hardware invasif sebagai identitas utama.

### Android Keystore

Konfigurasi private key harus memprioritaskan ketersediaan key selama instalasi aplikasi masih valid dan tidak bergantung pada perubahan biometrik atau konfigurasi lock screen yang tidak diperlukan.

Ketentuan:

- Key device binding tidak perlu mewajibkan autentikasi biometrik setiap kali digunakan.
- Jangan mengaktifkan autentikasi pengguna untuk setiap operasi private key apabila fitur tidak membutuhkannya.
- Hindari konfigurasi yang mengikat key pada biometric enrollment tertentu.
- Hindari konfigurasi authentication-bound key yang menyebabkan perubahan atau penghapusan screen lock menginvalidasi key.
- Perubahan PIN, password, pattern, atau data biometrik tidak boleh secara sengaja dijadikan pemicu invalidasi key pada konfigurasi yang dipilih.
- Aplikasi harus menangani kondisi key tidak tersedia, tidak valid, atau tidak dapat digunakan.
- Aplikasi tidak boleh membuat key baru secara diam-diam lalu menganggapnya sebagai identitas instalasi lama.

Konfigurasi tersebut mengurangi risiko invalidasi yang disebabkan oleh perubahan keamanan layar kunci atau biometrik. Namun, Android Keystore tetap berada di bawah kebijakan keamanan sistem operasi dan hardware. Karena itu, tidak ada jaminan bahwa key akan selalu tersedia dalam seluruh kondisi perangkat.

### Uninstall dan Reinstall

Key Android Keystore terikat dengan identitas aplikasi pada perangkat. Uninstall dapat menghapus key yang terkait dengan aplikasi.

Ketentuan:

- Sistem tidak boleh menjanjikan private key tetap tersedia setelah aplikasi di-uninstall.
- Jika aplikasi dipasang ulang dan key lama hilang, aplikasi harus menjalankan prosedur pemulihan.
- Key baru tidak boleh otomatis dianggap sebagai pengganti key lama tanpa verifikasi backend.
- Pembuatan key baru tidak otomatis mendaftarkan perangkat baru atau menambah slot kuota.
- Backend harus mempertahankan record perangkat lama untuk kebutuhan pemeriksaan dan audit.
- Jika kepemilikan perangkat lama tidak dapat diverifikasi, backend tidak boleh memberikan akses hanya berdasarkan kesamaan fingerprint perangkat.

### Challenge-Response dan Key Rotation

Backend dapat menggunakan challenge-response untuk membuktikan bahwa aplikasi memiliki private key yang terhubung dengan perangkat.

Rekomendasi mekanisme:

1. Backend menerbitkan challenge acak yang memiliki masa berlaku singkat.
2. Aplikasi menandatangani challenge menggunakan private key.
3. Aplikasi mengirim hasil tanda tangan kepada backend.
4. Backend memverifikasi tanda tangan menggunakan public key yang tersimpan.
5. Challenge yang sudah digunakan harus ditolak untuk mencegah replay.

Jika key perlu diganti:

- Key baru harus diverifikasi sebelum diaktifkan.
- Penggantian key harus tercatat.
- Key lama dinonaktifkan setelah proses rotasi berhasil.
- Backend mempertahankan relasi key dengan perangkat yang sama apabila proses pemulihan telah diverifikasi.

Detail algoritma, format public key, challenge-response, key attestation, dan prosedur recovery ditetapkan pada implementasi keamanan.

## 4. Google Sign-In dan Pertukaran Token

Alur yang direkomendasikan:

1.  Android menjalankan Google Sign-In menggunakan OAuth client yang
    sesuai.
2.  Android menerima Google ID token.
3.  Android mengirim ID token ke endpoint backend melalui HTTPS.
4.  Backend memverifikasi token secara server-side.
5.  Backend memeriksa `sub` terhadap allowlist.
6.  Jika valid, backend melanjutkan proses registrasi atau pengenalan
    perangkat.
7.  Backend menerbitkan kredensial sesi Ours yang terpisah dari Google
    token.

Google ID token tidak boleh digunakan sebagai access token API Ours.
Token Google hanya menjadi bukti autentikasi awal dan tidak boleh
disimpan sebagai kredensial sesi jangka panjang.

Backend tidak boleh menerima keputusan autentikasi hanya berdasarkan
email, nama, foto profil, atau boolean seperti `googleLoginSuccess` dari
client.

## 5. Model Sesi

### 5.1 Sesi Independen

Setiap perangkat dapat memiliki dua sesi independen:

- Sesi `sakha`.
- Sesi `aya`.

Setiap sesi terikat pada satu kombinasi `device_id + role`.

Ketentuan:

- Sesi Sakha dan Aya disimpan serta divalidasi secara independen.
- Perangkat dapat mempertahankan kedua sesi selama masih valid.
- Pergantian role mengaktifkan sesi role tujuan.
- Pergantian role tidak menghapus atau menonaktifkan sesi role lainnya.
- Backend memvalidasi sesi berdasarkan perangkat dan role yang terikat pada token.
- Client tidak boleh mendapatkan akses role lain hanya dengan mengubah parameter role pada request.

### 5.2 Access Token

Access token menggunakan JWT bertanda tangan dengan masa berlaku rancangan sekitar 15 menit.

Ketentuan:

- JWT hanya digunakan sebagai access token Ours.
- Token memuat identitas sesi dan role yang diperlukan untuk validasi.
- Backend memeriksa status sesi dan perangkat pada setiap request terlindungi atau menggunakan mekanisme revocation yang setara.
- JWT dari perangkat atau sesi yang telah dicabut harus ditolak meskipun klaim `exp` belum tercapai.
- Secret signing key tidak boleh disimpan di APK atau repository.

### 5.3 Refresh Token

Refresh token menggunakan opaque token acak dengan entropi kriptografis yang kuat.

Ketentuan:

- Masa berlaku awal rancangan adalah 12 bulan.
- Backend menyimpan hash refresh token, bukan token mentah.
- Refresh token terikat pada satu sesi, perangkat, dan role.
- Refresh token dirotasi setiap kali refresh berhasil.
- Token lama tidak dapat digunakan kembali.
- Reuse token yang sudah dirotasi memicu penanganan keamanan terhadap token family atau sesi terkait.
- Batas idle dan absolut sesi harus ditentukan sebelum implementasi final.
- Token family terikat pada satu role session dan tidak digunakan bersama oleh role session lainnya.
- Penggunaan refresh token yang sudah dirotasi dianggap sebagai indikasi kemungkinan kompromi token.
- Jika reuse terdeteksi, backend harus mencabut token family dan role session yang terkait.
- Role session lainnya pada perangkat yang sama tidak otomatis dicabut karena setiap role session memiliki siklus autentikasi independen.
- Rotasi token harus dilakukan secara atomik untuk mencegah dua request refresh bersamaan menghasilkan beberapa token aktif.
- Jika dua request menggunakan refresh token yang sama secara bersamaan, hanya satu proses rotasi yang boleh berhasil. Request lainnya harus ditolak dan ditangani sesuai kebijakan deteksi reuse.
- Access token yang terikat pada session yang dicabut harus langsung ditolak oleh backend.

### 5.4 Penyimpanan Token Android

- Simpan token menggunakan mekanisme penyimpanan aman Android.
- Jangan menyimpan token dalam plaintext SharedPreferences, file biasa, log, clipboard, atau database yang tidak dilindungi.
- Jangan memasukkan token ke URL atau query string.
- Jangan mencetak header Authorization ke log.
- Gunakan perlindungan kunci penyimpanan yang sesuai dengan kemampuan Android Keystore.
- Aplikasi harus menangani penolakan sesi oleh backend dan tidak terus menggunakan kredensial yang sudah tidak berlaku.
- Access token dan refresh token harus disimpan berdasarkan identitas role session masing-masing.
- Kredensial Sakha dan Aya tidak boleh saling menimpa.
- Ketika role berganti, aplikasi menggunakan kredensial yang sesuai dengan role tujuan.
- Token yang ditolak backend harus segera dianggap tidak valid oleh aplikasi dan tidak digunakan kembali.
- Penghapusan kredensial lokal tidak boleh dianggap sebagai pengganti pencabutan session di backend.

### 5.5 Pergantian Role

Pergantian role merupakan perpindahan konteks penggunaan aplikasi.

Ketika pengguna berpindah role:

1. Aplikasi meminta pergantian role kepada backend.
2. Backend memeriksa sesi role tujuan pada perangkat tersebut.
3. Backend memastikan perangkat dan sesi masih aktif.
4. Backend menerbitkan access token baru sesuai role tujuan.
5. Aplikasi menggunakan access token untuk role tujuan.
6. Sesi role sebelumnya tetap dipertahankan selama masih valid.

Pergantian role tidak mengubah `owner_role` perangkat.

Ketentuan:

- Respons pergantian role hanya memberikan access token baru untuk role tujuan.
- Refresh token setiap role session disimpan secara independen oleh aplikasi.
- Aplikasi menggunakan refresh token yang sudah tersimpan untuk role tujuan ketika membutuhkan access token baru.
- Pergantian role tidak merotasi, mengganti, atau mencabut refresh token role tujuan.
- Refresh token role sebelumnya tetap dipertahankan selama session masih valid.
- Jika role tujuan sudah memiliki session aktif, backend menggunakan session tersebut.
- Backend tidak boleh menerbitkan access token untuk role yang tidak memiliki session valid pada perangkat tersebut.
- Android tidak boleh menggunakan refresh token dari role lain untuk memperbarui access token.

## 6. Registrasi, Kuota, dan Pencabutan Perangkat

### 6.1 Aturan Kuota

Ketentuan:

- Maksimal empat perangkat unik aktif secara keseluruhan.
- Setiap perangkat dapat mengakses kedua role.
- Maksimal dua perangkat aktif dihitung untuk masing-masing `owner_role`.
- Dua sesi role pada satu perangkat tetap dihitung sebagai satu perangkat.
- Perangkat revoked tidak lagi menggunakan slot perangkat aktif.
- Record perangkat yang telah direvoke tetap disimpan untuk audit.

Pemeriksaan kuota harus dilakukan secara atomik di backend untuk mencegah registrasi bersamaan melewati batas.

### 6.2 Revoke Perangkat oleh Administrator

Revoke merupakan tindakan administratif dari sisi server.

Ketika perangkat direvoke, backend harus:

- Mengubah status perangkat menjadi `revoked`.
- Menonaktifkan seluruh sesi Sakha dan Aya pada perangkat tersebut.
- Menolak access token perangkat meskipun JWT belum kedaluwarsa.
- Menolak refresh token dan token family yang terkait.
- Membebaskan slot kuota perangkat aktif.
- Mempertahankan record perangkat dan metadata audit.
- Mencatat waktu, aktor administratif, dan alasan pencabutan tanpa menyimpan rahasia.
- Menonaktifkan seluruh token FCM aktif yang terhubung dengan perangkat tersebut.
- Memastikan token FCM perangkat revoked tidak dapat digunakan untuk pengiriman baru.
- Memastikan worker memvalidasi kembali status perangkat dan token sebelum setiap percobaan pengiriman, termasuk retry.

Pemeriksaan status perangkat dan sesi harus diterapkan pada setiap request terlindungi atau melalui mekanisme revocation yang memberikan efek setara.

### 6.3 Perangkat Hilang, Reinstall, atau Key Tidak Tersedia

Jika perangkat hilang, aplikasi di-install ulang, atau private key tidak lagi tersedia:

- Backend tidak boleh langsung menganggap instalasi baru sebagai perangkat lama.
- Backend tidak boleh langsung mendaftarkan instalasi baru sebagai perangkat tambahan tanpa pemeriksaan.
- Pemulihan harus menggunakan prosedur verifikasi yang disetujui.
- Fingerprint perangkat hanya menjadi informasi pendukung.
- Jika key lama masih tersedia dan dapat dibuktikan kepemilikannya, proses pemulihan dapat mempertahankan identitas perangkat.
- Jika key lama hilang, public key baru hanya boleh dihubungkan dengan perangkat lama setelah verifikasi berhasil.
- Jika pemulihan gagal diverifikasi, akses terhadap perangkat lama harus tetap ditolak.

Prosedur administratif untuk menangani perangkat hilang dan penggantian perangkat perlu ditetapkan sebelum produksi.

## 7. Otorisasi dan Perlindungan Resource

Backend harus memeriksa:

1. Apakah sesi valid dan belum dicabut?
2. Apakah perangkat yang terikat pada sesi masih aktif?
3. Role apa yang terikat pada sesi?
4. Apakah operasi diizinkan untuk role tersebut?
5. Apakah resource yang diminta dapat diakses oleh role tersebut?
6. Apakah perangkat memiliki hak akses terhadap resource terkait?

Otorisasi harus diterapkan pada setiap operasi baca, buat, ubah, dan hapus.

Jangan mengandalkan pemeriksaan UI, route guard client, atau parameter role dari request sebagai satu-satunya kontrol keamanan.

Role aktif bukan bukti identitas fisik orang yang sedang memegang perangkat. Jika fitur tertentu membutuhkan konfirmasi personal yang lebih kuat, fitur tersebut memerlukan mekanisme autentikasi tambahan yang dirancang secara khusus.

### 7.1 Perlindungan Our Chats

Our Chats menyimpan arsip percakapan WhatsApp yang diberikan pengguna. Isi chat dan informasi pengirim diperlakukan sebagai data privat.

Ketentuan keamanan import:

- File TXT dan teks yang ditempel pengguna harus divalidasi di backend.
- Backend harus memvalidasi ukuran, format, encoding, dan struktur sumber sebelum parsing.
- Batas file TXT mengikuti kontrak API, maksimal 10 MB.
- Parsing dilakukan di server dan tidak boleh mengeksekusi konten dari file.
- Konten chat diperlakukan sebagai data tidak tepercaya.
- Jangan menjalankan HTML, script, URL, atau instruksi yang ditemukan di dalam isi chat.
- Nama file harus disanitasi dan tidak boleh digunakan sebagai path penyimpanan langsung.
- Proses import harus memiliki batas penggunaan resource dan timeout yang sesuai.
- Error parser tidak boleh mengungkap stack trace atau detail internal kepada klien.

**Validasi pemetaan pengirim:**

Sebelum import, frontend meminta dua nilai:

- `aya_username`: nama pengirim yang mewakili Aya pada ekspor WhatsApp.
- `sakha_username`: nama pengirim yang mewakili Sakha pada ekspor WhatsApp.

Backend harus:

- Memastikan kedua nilai tidak kosong.
- Memastikan kedua nilai berbeda.
- Menggunakan pemetaan tersebut untuk menentukan `sender_role`.
- Menyimpan nilai pemetaan pada record import agar proses dapat diaudit.
- Tidak menentukan identitas pengirim berdasarkan isi pesan.
- Tidak menebak pengirim yang tidak cocok dengan kedua nilai pemetaan.
- Menandai pesan dengan pengirim tidak dikenal sebagai masalah parsing atau validasi.
- Memastikan pesan yang gagal dipetakan tidak otomatis masuk ke role Sakha atau Aya.

Pemetaan pengirim merupakan konfigurasi untuk satu proses import, bukan identitas akun WhatsApp atau autentikasi pengguna.

**Perlindungan data arsip:**

- Isi pesan tidak boleh dicatat dalam log umum.
- Nama pengirim dan isi pesan tidak boleh dimasukkan ke telemetry umum tanpa kebutuhan yang jelas.
- Arsip dan attachment harus mengikuti otorisasi resource.
- Import yang gagal atau dibatalkan harus ditangani tanpa meninggalkan data parsial yang tidak konsisten.
- Deduplikasi tidak boleh menggabungkan pesan berbeda hanya karena isi atau timestamp sama.

### 7.2 Signals

Signals ditujukan kepada role tertentu dan menggunakan perangkat primary sebagai target pengiriman push notification.

Ketentuan:

- Setiap perangkat memiliki `owner_role` tetap.
- Perangkat primary ditentukan berdasarkan `owner_role`, bukan active role.
- Hanya perangkat primary yang menjadi target push notification Signals.
- Perangkat non-primary tetap dapat membaca Signals dan melakukan tindakan yang diizinkan apabila memiliki sesi role penerima yang valid.
- Status Signals berlaku pada tingkat role, bukan hanya perangkat tertentu.
- Perangkat revoked tidak boleh menerima push notification atau mengakses resource Signals.
- Payload harus divalidasi berdasarkan jenis Signal.
- Data privat tidak boleh dimasukkan ke payload push jika tidak diperlukan.
- Status diterima FCM tidak boleh dianggap sebagai bukti bahwa pengguna telah melihat Signal.

### 7.3 Whereabouts

Whereabouts merupakan fitur berbasis permintaan pengguna dan tidak boleh melakukan pelacakan tersembunyi.

Ketentuan:

- Permintaan lokasi harus berasal dari tindakan pengguna yang jelas.
- Backend menentukan perangkat target berdasarkan `owner_role` yang sesuai dengan role tujuan.
- Jika hanya terdapat satu perangkat aktif yang memenuhi syarat, backend dapat memilih perangkat tersebut secara otomatis.
- Jika terdapat beberapa perangkat aktif yang memenuhi syarat, pengguna harus dapat memilih perangkat target.
- Pemilihan perangkat Whereabouts tidak bergantung pada perangkat primary Signals.
- Satu sesi tracking hanya memiliki satu perangkat target.
- Backend memvalidasi sesi tracking, perangkat, role, dan status permintaan sebelum menerima update lokasi.
- Update lokasi hanya diterima dari sesi tracking yang valid dan aktif.
- Perangkat target harus menghentikan layanan lokasi ketika sesi dihentikan atau tidak lagi valid.
- Update lokasi hanya memperbarui posisi terkini dan tidak otomatis menjadi riwayat permanen.
- Penyimpanan riwayat hanya dilakukan melalui tindakan eksplisit **"Simpan lokasi"** ketika sesi tracking masih aktif.
- Ketika pengguna menyimpan lokasi, aplikasi meminta nama lokasi melalui popup.
- Backend mengambil satu koordinat terakhir yang tervalidasi dari sesi tracking aktif dan menyimpannya sebagai snapshot baru.
- Snapshot hanya berisi satu pasangan latitude dan longitude, bukan keseluruhan rute atau kumpulan koordinat sesi.
- Setiap tindakan penyimpanan yang berhasil menghasilkan record baru. Snapshot sebelumnya tidak boleh ditimpa oleh penyimpanan berikutnya.
- Backend tidak boleh mempercayai koordinat arbitrer yang dikirim oleh client sebagai sumber snapshot.
- Jika koordinat terakhir tidak tersedia, tidak valid, atau terlalu lama, backend harus menolak atau menunda penyimpanan.
- Setiap snapshot terikat pada `tracking_session_id` dan `saved_by_role`.
- Riwayat hanya dapat dibaca, disembunyikan, dan dipulihkan oleh role yang menyimpannya.
- Backend harus memeriksa `saved_by_role` pada setiap operasi terhadap riwayat.
- Koordinat presisi tidak boleh dicatat dalam log umum.
- Lokasi harus diperoleh melalui sumber lokasi perangkat yang memiliki izin sesuai kebijakan Android.
- IP address tidak boleh digunakan sebagai sumber atau fallback lokasi perangkat.
- Aplikasi tidak boleh melewati permission Android atau menjalankan pelacakan tersembunyi.

### 7.4 Starred Messages

Starred Messages merupakan metadata Ours yang terhubung dengan pesan hasil import, bukan perubahan terhadap data pesan aslinya.

Ketentuan:

- Operasi star dan unstar harus memvalidasi akses terhadap pesan yang menjadi target.
- Backend harus memastikan pesan tersebut merupakan bagian dari arsip yang dapat diakses oleh sesi peminta.
- Client tidak boleh membuat metadata starred untuk pesan yang tidak dapat diaksesnya.
- Operasi star dan unstar harus divalidasi berdasarkan sesi terautentikasi.
- Kepemilikan metadata starred bersifat **role-separated**.
- Star milik Sakha hanya dapat diakses melalui role Sakha, sedangkan star milik Aya hanya dapat diakses melalui role Aya.
- Pesan sumber yang sama dapat memiliki metadata starred secara independen untuk kedua role.
- Metadata disimpan sebagai entitas terpisah, yaitu `chat_message_stars`.
- Backend harus mencegah duplikasi metadata untuk kombinasi pesan dan role yang sama.
- Pengubahan status starred tidak boleh mengubah isi pesan, pengirim, atau timestamp pesan asli.
- Data starred tidak boleh dianggap sebagai bukti bahwa pesan asli memiliki status starred pada WhatsApp.

Akses terhadap metadata starred harus selalu divalidasi berdasarkan role aktif dan kepemilikan pesan sumber.

## 8. Keamanan Komunikasi

- Seluruh komunikasi client-server menggunakan HTTPS.
- Jangan menonaktifkan validasi sertifikat TLS pada release build.
- Jangan mengirim kredensial melalui query string.
- Terapkan timeout dan batas ukuran request.
- Terapkan rate limiting pada autentikasi, refresh token, registrasi perangkat, pergantian role, import, upload media, dan endpoint sensitif.
- Validasi autentikasi dan otorisasi koneksi WebSocket sesuai sesi Ours.
- Koneksi realtime harus kehilangan akses ketika sesi atau perangkat dicabut.
- Reconnect harus melakukan autentikasi ulang atau validasi sesi.
- Jangan menganggap koneksi WebSocket yang masih terbuka sebagai bukti sesi tetap sah.

## 9. Keamanan PostgreSQL dan MinIO

### 9.1 PostgreSQL

- Database tidak diekspos langsung ke internet.
- Akses database hanya diberikan kepada service backend yang memerlukannya.
- Gunakan akun database dengan hak minimum.
- Pisahkan kredensial development, staging, dan production.
- Gunakan parameterized query atau ORM/query builder yang aman.
- Terapkan constraint dan transaksi untuk operasi yang memengaruhi identitas, sesi, dan kuota perangkat.
- Backup harus dienkripsi atau dilindungi dengan kontrol akses yang setara.
- Rahasia koneksi tidak boleh masuk repository.

### 9.2 MinIO

- Bucket media bersifat privat secara default.
- Jangan memberikan akses anonymous/public untuk objek privat.
- Backend memvalidasi otorisasi sebelum memberikan akses media.
- Jika menggunakan presigned URL, masa berlaku harus pendek dan scope objek harus spesifik.
- Hindari menyimpan URL sementara sebagai referensi permanen.
- Validasi ukuran, tipe konten, magic bytes, dan nama file saat upload.
- Jangan mempercayai MIME type dari client tanpa pemeriksaan.
- Gunakan object key internal yang tidak bergantung pada nama file pengguna.
- Pertimbangkan scanning file sesuai kebutuhan dan kemampuan infrastruktur.
- Terapkan cleanup dan reconciliation untuk objek yatim.

## 10. Privasi Lokasi

Whereabouts bersifat on-demand dan bukan pelacakan latar belakang terus-menerus tanpa sepengetahuan pengguna.

Ketentuan:

- Permintaan lokasi harus berasal dari tindakan pengguna yang jelas.
- Perangkat target mengikuti permission dan kebijakan Android.
- Aplikasi tidak boleh melewati izin sistem atau melakukan pelacakan tersembunyi.
- Jika perangkat offline, lokasi baru tidak dapat diperoleh melalui perangkat tersebut.
- Lokasi terbaru dapat memperbarui `latest_locations`. Record ini bersifat mutable dan dapat diperbarui oleh koordinat terbaru.
- Update lokasi biasa tidak otomatis masuk ke riwayat permanen.
- Riwayat permanen hanya dibuat setelah pengguna memilih **"Simpan lokasi"** ketika sesi tracking masih aktif dan memberikan nama lokasi.
- Backend mengambil satu koordinat terakhir yang tervalidasi dari sesi aktif untuk membuat snapshot.
- Client tidak boleh menentukan atau mengirim koordinat arbitrer sebagai sumber snapshot.
- Setiap penyimpanan berhasil membuat record baru pada `saved_location_history`. Record sebelumnya tidak boleh ditimpa atau diubah oleh penyimpanan berikutnya.
- Snapshot menyimpan satu pasangan koordinat latitude dan longitude, bukan keseluruhan rute.
- Setiap snapshot terikat pada `tracking_session_id` dan `saved_by_role`.
- Role yang menyimpan riwayat ditentukan oleh sesi terautentikasi di backend, bukan berdasarkan nilai `saved_by_role` yang dikirim client.
- Riwayat hanya dapat dilihat oleh role yang menyimpannya.
- Role lain tidak boleh mengakses riwayat melalui manipulasi ID resource atau parameter request.
- Hide merupakan penyembunyian riwayat, bukan penghapusan permanen.
- Riwayat yang disembunyikan dapat dipulihkan oleh role pemiliknya.
- Detail lokasi yang disimpan dapat digunakan untuk membuka koordinat melalui Google Maps.
- Operasi hide dan restore harus memeriksa role pemilik riwayat.
- IP address tidak boleh digunakan sebagai sumber atau fallback lokasi perangkat.
- Jika lokasi perangkat tidak tersedia atau tidak memenuhi validasi, aplikasi harus menampilkan status unavailable atau pending.
- Logging tidak boleh mencatat koordinat presisi kecuali terdapat kebutuhan operasional yang benar-benar dibenarkan dan dibatasi.

Retensi lokasi, penghapusan permanen, batas usia koordinat yang dapat disimpan, dan masa simpan permintaan lokasi masih perlu ditetapkan.

## 11. Keamanan Push dan Realtime

### FCM

- Token FCM diperlakukan sebagai data perangkat yang perlu dilindungi.
- Backend mengaitkan token FCM dengan perangkat terdaftar.
- Token FCM yang kedaluwarsa atau tidak valid harus dapat dinonaktifkan atau diperbarui.
- Payload push sebaiknya tidak memuat isi privat atau koordinat sensitif.
- FCM hanya menjadi mekanisme pengiriman, bukan sumber kebenaran.
- Perangkat revoked tidak boleh menjadi target pengiriman baru.
- Satu perangkat hanya boleh memiliki satu token FCM aktif.
- Token FCM harus unik dan tidak boleh digunakan oleh lebih dari satu perangkat.
- Rotasi token harus menonaktifkan token lama sebelum token baru digunakan untuk pengiriman.
- Token invalid harus dinonaktifkan dan tidak boleh digunakan kembali.
- Revoke perangkat harus menonaktifkan seluruh token FCM yang terhubung dengannya.
- Worker wajib memeriksa status token dan perangkat sebelum pengiriman.
- Token FCM tidak boleh dicatat dalam log plaintext, termasuk log error dan debugging.
- Log operasional hanya boleh menyimpan identifier internal token atau informasi error yang sudah disanitasi.

### WebSocket / Socket.IO

- Autentikasi koneksi menggunakan sesi Ours yang valid.
- Event diotorisasi berdasarkan role dan resource.
- Jangan menyiarkan event privat ke seluruh koneksi tanpa filter.
- Reconnect harus melakukan autentikasi ulang atau validasi sesi.
- Sesi yang dicabut tidak boleh terus menerima event privat.
- Backend harus dapat menutup koneksi terkait setelah revoke.

## 12. APK dan Pembaruan

- APK release harus ditandatangani dengan signing key yang sama untuk seluruh pembaruan.
- Signing key tidak boleh disimpan di repository atau dibundel ke APK.
- Signing key harus memiliki backup aman dan akses terbatas.
- Informasi update harus berasal dari endpoint HTTPS Ours.
- Manifest update sebaiknya memuat version code, version name, ukuran, URL unduhan, dan checksum.
- Verifikasi checksum dilakukan sebelum instalasi.
- Pertimbangkan tanda tangan digital pada metadata update agar integritas manifest juga dapat diverifikasi.
- Instalasi tetap melalui Android Package Installer dan memerlukan konfirmasi pengguna.
- Jangan melakukan silent install atau melewati mekanisme keamanan Android.

Host update, format manifest, algoritma checksum/signature, dan prosedur rotasi kunci masih perlu ditetapkan.

## 13. Logging, Audit, dan Monitoring

Event yang layak dicatat:

- Login berhasil atau gagal.
- Penolakan allowlist.
- Registrasi perangkat.
- Perangkat mencapai batas kuota.
- Pergantian role berhasil atau gagal.
- Refresh token gagal atau terdeteksi reuse.
- Pencabutan sesi atau perangkat oleh administrator.
- Kegagalan verifikasi device key.
- Pemulihan atau rotasi device key.
- Import Our Chats berhasil atau gagal, beserta ringkasan jumlah item.
- Pengirim chat tidak cocok dengan pemetaan import.
- Akses resource ditolak.
- Kegagalan operasi penting.
- Error layanan dan kegagalan konektivitas.

Jangan mencatat:

- Access token atau refresh token mentah.
- Google ID token mentah.
- Private key atau secret.
- Isi pesan privat.
- Foto atau file media.
- Koordinat lokasi presisi dalam log umum.
- Payload privat Signals.
- Isi arsip chat lengkap.

Log perlu memiliki timestamp, kategori event, identifier internal yang tidak sensitif, dan correlation/request ID.

Masa retensi log, akses administrator, serta prosedur audit masih perlu ditetapkan.

### 13.1 Data Retention dan Lifecycle

Setiap kategori data harus memiliki aturan retensi dan lifecycle yang jelas.

Inventaris awal:

| Kategori Data | Lokasi Penyimpanan | Ketentuan Retensi |
|---|---|---|
| Data akun dan perangkat | PostgreSQL | Mengikuti lifecycle akun dan perangkat. |
| Session dan refresh token | PostgreSQL dan Android | Mengikuti masa berlaku serta pencabutan session. |
| FCM token | PostgreSQL | Token tidak aktif atau invalid tidak boleh digunakan untuk pengiriman. |
| Notification Center | PostgreSQL | Tidak ada penghapusan otomatis berdasarkan umur pada rancangan awal. |
| Arsip mentah Chat Import | Penyimpanan privat | Masa retensi masih TBD. |
| Pesan hasil import | PostgreSQL | Kebijakan retensi dan penghapusan permanen masih TBD. |
| Media dan attachment | MinIO dan PostgreSQL | Mengikuti relasi resource serta lifecycle media. |
| Our Memories | PostgreSQL dan MinIO | Kebijakan penghapusan permanen dan media terkait masih TBD. |
| Latest Location | PostgreSQL | Masa retensi masih TBD. |
| Saved Location History | PostgreSQL | Tidak ada penghapusan otomatis berdasarkan umur pada rancangan awal. |
| Log aplikasi dan audit | Sistem logging | Masa retensi masih TBD. |
| Backup database dan object storage | Storage backup | Masa retensi masih TBD. |
| Cache Android | Internal app storage | Mengikuti kebijakan penyimpanan lokal aplikasi. |

Ketentuan umum:

- Retensi data harus ditentukan berdasarkan kategori, sensitivitas, kebutuhan operasional, dan kebutuhan fitur.
- Tidak boleh menganggap seluruh data harus disimpan selamanya hanya karena belum tersedia mekanisme penghapusan.
- Penghapusan data harus mempertimbangkan relasi antarentitas dan objek media.
- Penghapusan metadata tidak boleh menyebabkan objek media yang masih digunakan resource lain ikut terhapus.
- Data yang dihapus dari sistem aktif harus memiliki kebijakan penanganan terhadap cache, backup, dan salinan operasional lainnya.
- Proses penghapusan permanen harus memiliki otorisasi dan dapat diaudit.
- Data yang disimpan untuk kebutuhan audit tidak boleh memuat isi privat yang tidak diperlukan.
- Penghapusan atau pembersihan data tidak boleh merusak integritas referensi database.

**Backup dan salinan lokal:**

- Backup harus mengikuti kebijakan retensi backup tersendiri.
- Penghapusan data dari database produksi tidak otomatis berarti data tersebut sudah hilang dari backup yang sebelumnya dibuat.
- Prosedur pemulihan backup harus mempertimbangkan data yang telah dihapus setelah backup dibuat.
- Cache Android harus memiliki mekanisme invalidasi ketika data tidak lagi boleh digunakan oleh sesi terkait.
- Salinan sementara yang tidak lagi diperlukan harus dapat dibersihkan melalui mekanisme yang aman.
- Pemulihan backup tidak boleh secara diam-diam mengaktifkan kembali sesi, token, atau akses perangkat yang telah dicabut.

Durasi retensi, pemicu penghapusan, metode penghapusan, dan kebijakan pengecualian ditentukan sebelum implementasi lifecycle data terkait dinyatakan final.

## 14. Ancaman yang Perlu Diperhitungkan

| Ancaman | Mitigasi utama |
|---|---|
| Google token palsu | Verifikasi signature dan klaim token di backend. |
| Akun tidak diizinkan | Allowlist berbasis `sub`. |
| Pencurian refresh token | Penyimpanan aman, hash di server, rotasi, dan deteksi reuse. |
| Perangkat hilang | Revoke administratif terhadap seluruh sesi perangkat. |
| Role dimanipulasi client | Role terikat pada sesi dan divalidasi backend. |
| IDOR/resource enumeration | Otorisasi pada setiap resource. |
| Akses media tanpa izin | Bucket privat dan akses terkontrol. |
| Import chat berbahaya | Validasi file, parser terisolasi, batas ukuran, dan konten sebagai data tidak tepercaya. |
| Salah pemetaan pengirim | Pemetaan eksplisit dan penolakan pengirim yang tidak dikenal. |
| Request berlebihan | Rate limiting, quota, dan batas payload. |
| Kebocoran secret | Secret manager/environment terproteksi dan redaksi log. |
| Replay atau penyalahgunaan sesi | Rotasi token, validasi sesi, dan challenge-response dengan nonce. |
| Invalidasi device key | Konfigurasi Keystore tanpa ketergantungan biometrik atau screen lock yang tidak diperlukan, serta prosedur recovery. |
| APK update dimodifikasi | Signing APK, checksum, dan verifikasi metadata update. |
| Kebocoran data lokasi | Permission Android, permintaan eksplisit, akses terbatas, dan penyimpanan riwayat secara eksplisit. |

## 15. Checklist Sebelum Rilis

- [ ] Google ID token diverifikasi server-side.
- [ ] Allowlist menggunakan `sub`.
- [ ] Google token tidak digunakan sebagai token API Ours.
- [ ] Kuota perangkat diperiksa secara atomik.
- [ ] Sesi Sakha dan Aya terpisah.
- [ ] Pergantian role mempertahankan sesi role lainnya.
- [ ] Revoke administratif mencabut kedua sesi perangkat.
- [ ] Pencabutan perangkat langsung memblokir request berikutnya.
- [ ] Request tanpa sesi valid ditolak.
- [ ] Role tidak dapat dinaikkan melalui manipulasi client.
- [ ] Otorisasi resource diuji untuk seluruh endpoint.
- [ ] Android Keystore tidak mewajibkan biometrik untuk setiap penggunaan key.
- [ ] Perubahan biometrik dan screen lock diuji terhadap konfigurasi key.
- [ ] Kondisi key hilang atau invalid ditangani dengan prosedur recovery.
- [ ] Reinstall tidak otomatis membuat perangkat baru.
- [ ] Challenge-response menggunakan nonce dan menolak replay.
- [ ] Token tidak tersimpan plaintext atau tercetak di log.
- [ ] Import Our Chats memvalidasi file dan konten.
- [ ] Pemetaan username Aya dan Sakha divalidasi.
- [ ] Pengirim yang tidak dikenal tidak otomatis dipetakan ke role.
- [ ] Database dan MinIO tidak terbuka ke publik.
- [ ] Signed URL, jika digunakan, berumur pendek dan terbatas pada resource.
- [ ] Permission lokasi diminta sesuai kebutuhan.
- [ ] Snapshot lokasi hanya dibuat melalui tindakan eksplisit “Simpan lokasi” saat sesi tracking aktif.
- [ ] Backend mengambil koordinat terakhir yang tervalidasi dari sesi aktif, bukan mempercayai koordinat arbitrer dari client.
- [ ] Setiap penyimpanan berhasil membuat snapshot baru tanpa menimpa snapshot sebelumnya.
- [ ] Snapshot hanya menyimpan satu pasangan koordinat latitude dan longitude.
- [ ] Setiap snapshot terikat pada tracking_session_id dan saved_by_role.
- [ ] Riwayat lokasi hanya dapat diakses role penyimpannya.
- [ ] Hide dan restore riwayat hanya dapat dilakukan oleh role pemiliknya.
- [ ] IP address tidak digunakan sebagai sumber atau fallback lokasi perangkat.
- [ ] Tidak ada pelacakan lokasi tersembunyi.
- [ ] WebSocket memvalidasi sesi dan otorisasi event.
- [ ] APK release ditandatangani dengan key yang konsisten.
- [ ] Update diverifikasi sebelum installer dibuka.
- [ ] Backup dan secret production memiliki kontrol akses.
- [ ] Pemilihan perangkat Whereabouts divalidasi berdasarkan `owner_role`.
- [ ] Whereabouts tidak bergantung pada perangkat primary Signals.
- [ ] Satu sesi Whereabouts hanya memiliki satu perangkat target.
- [ ] Perangkat target menghentikan layanan lokasi ketika sesi tidak lagi valid.
- [ ] Update lokasi hanya diterima dari sesi tracking aktif.
- [ ] Riwayat lokasi memerlukan tindakan eksplisit, konfirmasi, dan nama.
- [ ] Role pemilik riwayat ditentukan dan divalidasi oleh backend.
- [ ] Hide dan restore riwayat hanya dapat dilakukan oleh role pemiliknya.
- [ ] Perangkat non-primary dapat mengakses Signals sesuai otorisasi role.
- [ ] Push notification Signals hanya diarahkan ke perangkat primary.
- [ ] Operasi Starred Messages memvalidasi akses terhadap pesan sumber.
- [ ] Metadata Starred Messages tidak dapat digunakan untuk memodifikasi pesan asli.
- [ ] Kepemilikan Starred Messages bersifat role-separated.
- [ ] Metadata starred hanya dapat diakses oleh role pemiliknya.
- [ ] Kombinasi message_id dan role tidak dapat memiliki metadata starred duplikat.

## 16. Hal yang Masih TBD

- Batas idle dan absolut sesi.
- Kebijakan final sliding expiration dan batas maksimum refresh session.
- Strategi penanganan reuse token family secara rinci.
- Algoritma, format, dan parameter keamanan Android Keystore.
- Strategi challenge-response dan proof-of-possession.
- Prosedur pemulihan key setelah reinstall atau key invalid.
- Proses administratif untuk perangkat hilang atau diganti.
- Kebutuhan autentikasi tambahan untuk operasi berisiko tinggi.
- Retensi dan penghapusan data lokasi.
- Retensi audit log.
- Enkripsi backup dan prosedur pemulihan.
- Verifikasi tanda tangan manifest update.
- Prosedur respons insiden.
- Detail constraint dan implementasi unique `(message_id, role)` untuk `chat_message_stars`.
- Detail validasi dan idempotensi operasi star/unstar.
- Kebijakan retensi dan penghapusan permanen riwayat lokasi.
- Detail status permintaan dan sesi Whereabouts.
- Mekanisme heartbeat, grace period, dan penanganan perangkat offline pada sesi Whereabouts.
- Batas usia maksimum koordinat terakhir yang dapat digunakan untuk Simpan lokasi.
- Penanganan idempotensi atau duplikasi request pada penyimpanan snapshot lokasi.

## 17. Dokumen Terkait

- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-DATA-MODEL.md`
- `OURS-API.md`
- `OURS-ANDROID.md`
- `OURS-DEPLOYMENT.md`
- `../features/OURS-CHATS.md`
- `../features/OURS-WHEREABOUTS.md`

Dokumen terkait tidak otomatis berubah ketika `OURS-SECURITY.md` diperbarui. Setiap perubahan lintas dokumen harus ditinjau secara terpisah agar keputusan arsitektur, API, database, dan keamanan tetap konsisten.
