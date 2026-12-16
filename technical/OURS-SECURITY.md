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

Setiap perangkat tetap dapat mengakses kedua role. `owner_role` hanya digunakan untuk menentukan target perangkat pada Whereabouts dan routing Signals, bukan menentukan role aktif.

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

### 5.4 Penyimpanan Token Android

- Simpan token menggunakan mekanisme penyimpanan aman Android.
- Jangan menyimpan token dalam plaintext SharedPreferences, file biasa, log, clipboard, atau database yang tidak dilindungi.
- Jangan memasukkan token ke URL atau query string.
- Jangan mencetak header Authorization ke log.
- Gunakan perlindungan kunci penyimpanan yang sesuai dengan kemampuan Android Keystore.
- Aplikasi harus menangani penolakan sesi oleh backend dan tidak terus menggunakan kredensial yang sudah tidak berlaku.

### 5.5 Pergantian Role

Pergantian role merupakan perpindahan konteks penggunaan aplikasi.

Ketika pengguna berpindah role:

1. Aplikasi meminta pergantian role kepada backend.
2. Backend memeriksa sesi role tujuan pada perangkat tersebut.
3. Backend memastikan perangkat dan sesi masih aktif.
4. Backend menerbitkan access token sesuai role tujuan.
5. Aplikasi menggunakan sesi role tujuan.
6. Sesi role sebelumnya tetap dipertahankan selama masih valid.

Pergantian role tidak mengubah `owner_role` perangkat.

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

Signals ditujukan kepada role tertentu.

Backend menentukan perangkat penerima berdasarkan `owner_role`, bukan active role.

Ketentuan:

- Hanya perangkat aktif dengan `owner_role` yang sesuai yang menjadi target.
- Perangkat revoked tidak boleh menerima Signal.
- Payload harus divalidasi berdasarkan jenis Signal.
- Data privat tidak boleh dimasukkan ke payload push jika tidak diperlukan.
- Status diterima FCM tidak boleh dianggap sebagai bukti bahwa pengguna telah melihat Signal.

### 7.3 Whereabouts

Whereabouts merupakan fitur berbasis permintaan pengguna dan tidak boleh melakukan pelacakan tersembunyi.

Ketentuan:

- Permintaan lokasi harus memiliki konteks role peminta dan perangkat target.
- Perangkat target ditentukan berdasarkan `owner_role`.
- Backend memvalidasi sesi tracking dan perangkat sebelum menerima update lokasi.
- Update lokasi tidak otomatis menjadi riwayat permanen.
- Riwayat permanen hanya dibuat melalui tindakan eksplisit **“Simpan lokasi”**.
- Riwayat hanya dapat dibaca, disembunyikan, dan dipulihkan oleh role yang menyimpannya.
- Backend harus memeriksa `saved_by_role` pada setiap operasi terhadap riwayat.
- Koordinat presisi tidak boleh dicatat dalam log umum.
- IP-based location harus diberi label perkiraan dengan akurasi rendah.
- Aplikasi tidak boleh melewati permission Android atau menjalankan pelacakan tersembunyi.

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
- IP-based location, jika digunakan, harus diberi label perkiraan dengan akurasi rendah.
- Hasil lokasi terbaru dapat memperbarui `latest_locations`.
- Riwayat permanen hanya disimpan setelah pengguna memilih **“Simpan lokasi”**.
- Riwayat terikat pada `saved_by_role`.
- Riwayat hanya dapat dilihat oleh role yang menyimpannya.
- Operasi hide dan restore harus memeriksa role pemilik riwayat.
- Update lokasi biasa tidak otomatis masuk ke riwayat permanen.
- Logging tidak boleh mencatat koordinat presisi kecuali terdapat kebutuhan operasional yang benar-benar dibenarkan dan dibatasi.

Retensi lokasi, penghapusan permanen, dan masa simpan permintaan lokasi masih perlu ditetapkan.

## 11. Keamanan Push dan Realtime

### FCM

- Token FCM diperlakukan sebagai data perangkat yang perlu dilindungi.
- Backend mengaitkan token FCM dengan perangkat terdaftar.
- Token FCM yang kedaluwarsa atau tidak valid harus dapat dinonaktifkan atau diperbarui.
- Payload push sebaiknya tidak memuat isi privat atau koordinat sensitif.
- FCM hanya menjadi mekanisme pengiriman, bukan sumber kebenaran.
- Perangkat revoked tidak boleh menjadi target pengiriman baru.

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
- [ ] Riwayat lokasi hanya dibuat melalui tindakan “Simpan lokasi”.
- [ ] Riwayat lokasi hanya dapat diakses role penyimpannya.
- [ ] Tidak ada pelacakan lokasi tersembunyi.
- [ ] WebSocket memvalidasi sesi dan otorisasi event.
- [ ] APK release ditandatangani dengan key yang konsisten.
- [ ] Update diverifikasi sebelum installer dibuka.
- [ ] Backup dan secret production memiliki kontrol akses.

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

## 17. Dokumen Terkait

- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-DATA-MODEL.md`
- `OURS-API.md`
- `OURS-ANDROID.md`
- `OURS-DEPLOYMENT.md`
- `../features/OURS-CHATS.md`
- `../features/OURS-WHEREABOUTS.md`

Dokumen terkait tidak otomatis berubah ketika `OURS-SECURITY.md` diperbarui. Setiap perubahan lintas dokumen harus ditinjau secara terpisah agar keputusan arsitektur, API, database, dan keamanan tetap konsisten.