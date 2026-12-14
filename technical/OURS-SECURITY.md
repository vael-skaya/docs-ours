# OURS --- Security Specification

> Dokumen rancangan keamanan Ours\
> Status dokumen: Draft teknis\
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

### 3.3 Perangkat

Perangkat adalah instalasi Ours yang didaftarkan. Setiap perangkat memiliki satu pemilik utama tetap (`sakha` atau `aya`) yang ditentukan saat registrasi atau melalui administrasi server. Perangkat tetap dapat mengakses kedua role, tetapi pemilik utama menentukan target perangkat untuk Whereabouts dan routing Signals. Role aktif tidak mengubah pemilik utama.

Model/manufacturer HP hanya metadata tampilan, bukan identifier perangkat. Identitas perangkat
aplikasi harus dibedakan dari identitas Google dan role.

**Rekomendasi:** gunakan installation identifier acak yang dibuat
aplikasi, disimpan secara aman, dan dipasangkan dengan kunci
kriptografis yang dibuat di Android Keystore. Hindari mengandalkan IMEI,
serial number, MAC address, atau fingerprint perangkat yang invasif dan
tidak stabil.

Kunci privat idealnya tidak dapat diekspor dari Android Keystore.
Backend menyimpan public key atau material verifikasi yang diperlukan.
Penggunaan proof-of-possession untuk request sensitif dapat dievaluasi
sebagai penguatan keamanan.

Detail mekanisme key attestation dan kompatibilitas perangkat masih TBD;
jangan menjadikan attestation sebagai syarat wajib sebelum dampaknya
diuji.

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

### 5.1 Keputusan sesi

Setiap perangkat dapat memiliki dua sesi independen: sesi role `sakha`
dan sesi role `aya`.

Aturan:
- Sesi Sakha dan Aya terpisah dan masing-masing terikat pada satu perangkat serta satu role.
- Berpindah role tidak memerlukan login ulang selama sesi role tujuan masih valid.
- Penggunaan normal tidak menyediakan tombol/alur logout. Aplikasi mempertahankan sesi secara otomatis selama sesi masih valid.
- Pencabutan administratif perangkat menonaktifkan kedua sesi pada perangkat tersebut.
- Setiap sesi divalidasi secara independen.
- Satu perangkat dengan dua sesi tetap dihitung sebagai satu perangkat unik.

### 5.2 Keputusan token

Desain token yang disetujui untuk rancangan Ours:
- Access token menggunakan JWT bertanda tangan.
- Refresh token menggunakan opaque token acak dengan entropi kriptografis yang kuat.
- Backend menyimpan hash refresh token, bukan nilai mentahnya.
- Refresh token hanya berlaku untuk satu sesi/perangkat/role.
- Refresh token dirotasi setiap kali refresh berhasil; token lama tidak dapat digunakan kembali.
- Penggunaan ulang refresh token yang sudah dirotasi memicu penanganan reuse (pencabutan token family/sesi terkait dan pencatatan event keamanan).
- JWT access token tetap harus dapat ditolak oleh backend setelah perangkat atau sesi dicabut. Untuk itu, backend memeriksa status sesi/perangkat atau menggunakan mekanisme revocation/version check yang setara.

JWT dipilih untuk access token karena masa berlakunya pendek dan klaimnya dapat diverifikasi. Opaque refresh token dipilih karena server dapat mengelola, merotasi, dan mencabutnya secara langsung.

### 5.3 Masa berlaku dan rotasi

Nilai rancangan yang diterima:
- Access token JWT: sekitar 15 menit.
- Refresh token opaque: masa berlaku awal 12 bulan.
- Refresh token dirotasi pada setiap refresh berhasil.
- Sliding expiration dapat memperpanjang masa berlaku selama sesi masih aktif dan memenuhi kebijakan server.

Batas idle maksimum dan batas absolut sesi masih perlu ditentukan sebelum implementasi. Masa berlaku 12 bulan bukan alasan untuk membiarkan token tanpa kontrol; perangkat yang di-revoke harus langsung ditolak oleh backend.

### 5.4 Penyimpanan di Android

-   Simpan token menggunakan mekanisme penyimpanan aman yang sesuai
    Android.
-   Kunci enkripsi atau kunci kriptografis dikelola melalui Android
    Keystore jika sesuai.
-   Jangan menyimpan token di plaintext SharedPreferences, file biasa,
    log, clipboard, atau database yang tidak dilindungi.
-   Jangan memasukkan token ke URL atau query string.
-   Hindari mencetak header Authorization ke log.
-   Bersihkan kredensial lokal ketika aplikasi menerima konfirmasi revoke
    atau ketika sesi tidak lagi valid. Tidak ada logout pengguna pada
    alur normal.

### 5.5 Tidak ada logout pengguna pada alur normal

Ours tidak menyediakan tombol logout untuk penggunaan normal. Aplikasi mempertahankan sesi secara otomatis selama sesi masih valid. Perpindahan role hanya mengaktifkan sesi role lain pada perangkat yang sama.

Kebijakan ini tidak menghilangkan kemampuan pencabutan akses. Developer/administrator tetap dapat melakukan revoke dari server. Jika perangkat kehilangan koneksi, server tetap menjadi sumber kebenaran; aplikasi tidak boleh mengklaim revoke berhasil sebelum backend mengonfirmasinya.

## 6. Registrasi, Kuota, dan Pencabutan Perangkat

### 6.1 Aturan kuota

Keputusan final:
- Maksimal empat perangkat unik aktif secara keseluruhan.
- Setiap perangkat otomatis memperoleh akses ke kedua role.
- Tidak ada batas maksimal dua perangkat per role.
- Dua sesi role pada satu perangkat tetap dihitung sebagai satu perangkat.
- Perangkat revoked langsung tidak dihitung dalam kuota aktif; record tetap dipertahankan untuk audit.

Pemeriksaan kuota harus dilakukan secara atomik di backend untuk
mencegah dua registrasi bersamaan melewati batas empat perangkat.

### 6.2 Revoke perangkat oleh administrator

Revoke adalah tindakan administratif dari sisi server, bukan logout pengguna, bukan akibat aplikasi ditutup, dan bukan akibat pergantian role.

Revoke perangkat harus:
- Menandai perangkat sebagai `revoked`.
- Mencabut seluruh sesi Sakha dan Aya yang terikat pada perangkat tersebut.
- Menolak request berikutnya dari perangkat tersebut, termasuk JWT access token yang belum kedaluwarsa.
- Menolak refresh token terkait dan menangani token family yang terkait.
- Membebaskan satu slot kuota perangkat aktif secara langsung.
- Mempertahankan record perangkat dan metadata audit; jangan menghapus riwayat perangkat hanya untuk membebaskan slot.
- Mencatat waktu, aktor administratif, dan alasan pencabutan tanpa menyimpan rahasia.

Pemeriksaan status perangkat/sesi harus dilakukan pada request terlindungi atau melalui mekanisme revocation yang memberi efek setara. Jangan mengandalkan expiry JWT saja.

### 6.3 Perangkat hilang atau diganti

Alur pemulihan, siapa yang berwenang mencabut perangkat, serta bagaimana
slot perangkat dibuka kembali masih TBD.

**Rekomendasi:** sediakan mekanisme administrasi pemilik yang
terautentikasi kuat untuk melihat perangkat terdaftar dan mencabut
perangkat yang hilang. Jangan membuat proses penggantian perangkat
bergantung hanya pada identifier yang dapat disalin.

## 7. Otorisasi

Backend harus memeriksa: 1. Apakah sesi valid dan belum dicabut? 2.
Apakah perangkat yang terikat pada sesi masih aktif? 3. Role apa yang
terikat pada sesi? 4. Apakah operasi diizinkan untuk role tersebut? 5.
Apakah resource yang diminta memang dapat diakses oleh konteks tersebut?

Jangan mengandalkan pemeriksaan UI, route guard client, atau parameter
role dari request sebagai satu-satunya kontrol keamanan.

Akses resource harus diperiksa pada setiap operasi baca, ubah, hapus,
dan akses media. Terapkan validasi input dan batas ukuran payload.

Karena role tidak membuktikan identitas fisik, jangan menganggap bahwa
role `sakha` memastikan Sakha secara pribadi yang sedang menggunakan
perangkat. Jika suatu fitur di masa depan memerlukan konfirmasi personal
yang kuat, fitur tersebut membutuhkan mekanisme autentikasi tambahan
yang dirancang khusus.

## 8. Keamanan Komunikasi

-   Seluruh komunikasi client-server menggunakan HTTPS.
-   Jangan menonaktifkan validasi sertifikat TLS di release build.
-   Jangan mengirim kredensial melalui query string.
-   Terapkan timeout dan batas ukuran request.
-   Terapkan rate limiting pada login, refresh, registrasi perangkat,
    dan endpoint sensitif.
-   Validasi origin dan autentikasi koneksi WebSocket sesuai model sesi.
-   Ketika sesi dicabut, koneksi realtime terkait harus ditutup atau
    kehilangan otorisasi.
-   Jangan menganggap koneksi WebSocket yang masih terbuka sebagai bukti
    sesi tetap sah tanpa pemeriksaan status.

## 9. Keamanan PostgreSQL dan MinIO

### 9.1 PostgreSQL

-   Database tidak diekspos langsung ke internet.
-   Akses database hanya diberikan kepada service backend yang
    memerlukannya.
-   Gunakan akun database dengan hak minimum.
-   Pisahkan kredensial development dan production.
-   Gunakan parameterized query atau ORM/query builder yang aman.
-   Backup harus dilindungi dan aksesnya dibatasi.
-   Rahasia koneksi tidak boleh masuk repository.

### 9.2 MinIO

-   Bucket media privat secara default.
-   Jangan memberikan akses anonymous/public untuk objek privat.
-   Backend memvalidasi otorisasi sebelum memberi akses media.
-   Jika menggunakan presigned URL, masa berlaku harus pendek dan scope
    objek harus spesifik.
-   Hindari menyimpan URL sementara sebagai referensi permanen.
-   Validasi ukuran, tipe konten, dan nama file saat upload.
-   Jangan mempercayai MIME type dari client tanpa pemeriksaan yang
    sesuai.
-   Pertimbangkan scanning file sesuai kebutuhan dan kemampuan
    infrastruktur.

## 10. Privasi Lokasi

Whereabouts bersifat on-demand, bukan pelacakan latar belakang
terus-menerus.

Ketentuan: - Permintaan lokasi harus berasal dari tindakan pengguna yang
jelas. - Perangkat target mengikuti permission dan kebijakan Android. -
Aplikasi tidak boleh melewati izin sistem atau melakukan pelacakan
tersembunyi. - Jika perangkat offline, lokasi baru tidak dapat diambil
melalui alur tersebut. - IP-based location, jika digunakan, harus diberi
label perkiraan dengan akurasi rendah. - Hasil terbaru dapat memperbarui
`latest_location`. - Riwayat permanen hanya disimpan setelah pengguna
memilih "Simpan pelacakan". - Akses hasil lokasi hanya diberikan kepada
sesi yang berwenang. - Logging tidak boleh mencatat koordinat presisi
kecuali ada kebutuhan operasional yang benar-benar dibenarkan dan
dibatasi.

Retensi lokasi, penghapusan riwayat, dan masa simpan permintaan lokasi
masih TBD.

## 11. Keamanan Push dan Realtime

### FCM

-   Token FCM diperlakukan sebagai data perangkat yang perlu dilindungi.
-   Backend mengaitkan token FCM dengan perangkat yang terdaftar.
-   Token FCM yang kedaluwarsa atau tidak valid harus dapat
    diperbarui/dihapus.
-   Payload push sebaiknya tidak memuat isi privat atau koordinat
    sensitif jika tidak diperlukan.
-   FCM hanya menjadi mekanisme pengiriman, bukan sumber kebenaran.

### WebSocket / Socket.IO

-   Autentikasi koneksi harus menggunakan sesi Ours yang valid.
-   Event harus diotorisasi berdasarkan role dan resource.
-   Jangan menyiarkan event privat ke seluruh koneksi tanpa filter.
-   Reconnect harus melakukan autentikasi ulang atau validasi sesi.
-   Sesi yang dicabut tidak boleh terus menerima event privat.

## 12. APK dan Pembaruan

-   APK release harus ditandatangani dengan signing key yang sama untuk
    seluruh pembaruan aplikasi.
-   Signing key tidak boleh disimpan di repository atau dibundel ke APK.
-   Signing key harus memiliki backup aman dan akses terbatas.
-   Informasi update harus berasal dari endpoint yang dilindungi HTTPS.
-   Manifest update sebaiknya memuat version code, version name, ukuran,
    URL unduhan, dan checksum.
-   Verifikasi checksum dilakukan sebelum instalasi.
-   Pertimbangkan tanda tangan digital pada metadata update agar
    integritas manifest juga dapat diverifikasi.
-   Instalasi tetap melalui Android Package Installer dan memerlukan
    konfirmasi pengguna.
-   Jangan melakukan silent install atau melewati mekanisme keamanan
    Android.

Host update, format manifest, algoritma checksum/signature, dan prosedur
rotasi kunci masih TBD.

## 13. Logging, Audit, dan Monitoring

Event yang layak dicatat: - Login berhasil/gagal. - Penolakan
allowlist. - Registrasi perangkat. - Perangkat mencapai batas kuota. -
Refresh token gagal atau terdeteksi reuse. - Logout dan pencabutan
sesi. - Pencabutan perangkat. - Akses ditolak. - Kegagalan operasi
penting.

Jangan mencatat: - Access token atau refresh token mentah. - Google ID
token mentah. - Password atau secret. - Isi pesan privat. - Foto atau
file media. - Koordinat lokasi presisi dalam log umum.

Log perlu memiliki timestamp, kategori event, identifier internal yang
tidak sensitif, dan correlation/request ID. Masa retensi log dan akses
administrator masih TBD.

## 14. Ancaman yang Perlu Diperhitungkan

  -----------------------------------------------------------------------
  Ancaman                             Mitigasi utama
  ----------------------------------- -----------------------------------
  Google token palsu                  Verifikasi signature dan klaim
                                      token di backend

  Akun tidak diizinkan                Allowlist berbasis `sub`

  Pencurian refresh token             Penyimpanan aman, hash di server,
                                      rotasi, deteksi reuse

  Perangkat hilang                    Pencabutan perangkat dan seluruh
                                      sesi terkait

  Role dimanipulasi client            Role terikat pada sesi dan
                                      divalidasi backend

  IDOR/resource enumeration           Otorisasi pada setiap resource

  Akses media tanpa izin              Bucket privat dan akses terkontrol

  Request berlebihan                  Rate limiting, quota, dan batas
                                      payload

  Kebocoran secret                    Secret manager/environment
                                      terproteksi, redaksi log

  Replay atau penyalahgunaan sesi     Rotasi token dan evaluasi
                                      proof-of-possession

  APK update dimodifikasi             Signing APK, checksum, dan
                                      verifikasi metadata update

  Kebocoran data lokasi               Permission Android, on-demand,
                                      akses terbatas, retensi eksplisit
  -----------------------------------------------------------------------

## 15. Checklist Sebelum Rilis

-   [ ] Google ID token diverifikasi server-side.
-   [ ] Allowlist menggunakan `sub`.
-   [ ] Google token tidak digunakan sebagai token API Ours.
-   [ ] Kuota empat perangkat diperiksa secara atomik.
-   [ ] Sesi Sakha dan Aya terpisah.
-   [ ] Tidak ada alur logout pengguna pada penggunaan normal.
-   [ ] Revoke administratif mencabut kedua sesi perangkat.
-   [ ] Pencabutan perangkat mencabut kedua sesi.
-   [ ] Request tanpa sesi valid ditolak.
-   [ ] Role tidak dapat dinaikkan melalui manipulasi client.
-   [ ] Otorisasi resource diuji untuk seluruh endpoint.
-   [ ] Token tidak tersimpan plaintext atau tercetak di log.
-   [ ] Database dan MinIO tidak terbuka ke publik.
-   [ ] Signed URL, jika digunakan, berumur pendek.
-   [ ] Permission lokasi diminta sesuai kebutuhan.
-   [ ] Tidak ada pelacakan lokasi tersembunyi.
-   [ ] WebSocket memvalidasi sesi dan otorisasi event.
-   [ ] APK release ditandatangani dengan key yang konsisten.
-   [ ] Update diverifikasi sebelum installer dibuka.
-   [ ] Backup dan secret production memiliki kontrol akses.

## 16. Hal yang Masih TBD

-   Batas idle dan absolut sesi.
-   Kebijakan final sliding expiration dan batas maksimum refresh session.
-   Strategi penanganan reuse token family secara rinci.
-   Strategi proof-of-possession dan Android Keystore.
-   Proses pemulihan/pergantian perangkat.
-   Kebutuhan autentikasi tambahan untuk operasi berisiko tinggi.
-   Retensi dan penghapusan data lokasi.
-   Retensi audit log.
-   Enkripsi backup dan prosedur pemulihan.
-   Verifikasi tanda tangan manifest update.
-   Prosedur respons insiden.

## 17. Dokumen Terkait

-   `../architecture/OURS-ARCHITECTURE.md`
-   `OURS-DATA-MODEL.md`
-   `OURS-API.md`
-   `OURS-ANDROID.md`
-   `OURS-DEPLOYMENT.md`
-   `../features/OURS-WHEREABOUTS.md`

------------------------------------------------------------------------

## Catatan Pemeliharaan

Nilai teknis yang masih TBD tidak boleh diimplementasikan sebagai asumsi
diam-diam. Rekomendasi dalam dokumen ini perlu ditinjau terhadap versi
Android yang ditargetkan, kemampuan backend, dan hasil pengujian
keamanan sebelum dianggap final.
