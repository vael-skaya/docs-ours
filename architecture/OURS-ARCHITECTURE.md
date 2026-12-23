# OURS --- Architecture

> Dokumen arsitektur tingkat sistem Ours\
> Status dokumen: Aktif --- rancangan awal\
> Status proyek: Perencanaan dan pengembangan bertahap\
> Platform utama: Android

------------------------------------------------------------------------

## 1. Tujuan Dokumen

Dokumen ini menjelaskan batas sistem, komponen utama, tanggung jawab
tiap komponen, alur komunikasi, serta prinsip arsitektur Ours. Dokumen
ini menjadi acuan bagi rancangan data, API, keamanan, dan implementasi
Android.

Dokumen ini bukan spesifikasi implementasi final. Detail yang belum
diputuskan ditandai sebagai **TBD (To Be Determined)** dan tidak boleh
dianggap sebagai keputusan yang sudah disahkan.

## 2. Ringkasan Sistem

Ours adalah aplikasi Android privat untuk Sakha dan Aya. Aplikasi
Android berkomunikasi dengan backend milik proyek melalui HTTPS. Backend
menjadi pusat validasi akses, aturan bisnis, pengelolaan sesi, dan akses
data.

Komponen utama:

  -----------------------------------------------------------------------
  Komponen                Teknologi yang          Tanggung jawab
                          direncanakan            
  ----------------------- ----------------------- -----------------------
  Android client          Kotlin, Jetpack Compose Antarmuka, interaksi
                                                  pengguna, penyimpanan
                                                  lokal terbatas, izin
                                                  Android, dan komunikasi
                                                  ke backend

  Backend API             Node.js, Fastify        Autentikasi aplikasi,
                                                  otorisasi, aturan
                                                  bisnis, dan API

  Database                PostgreSQL              Data terstruktur,
                                                  relasi, metadata, dan
                                                  status operasional

  Object storage          MinIO                   Foto, media arsip
                                                  percakapan, dan objek
                                                  privat lainnya

  Push notification       Firebase Cloud          Mengirim notifikasi
                          Messaging               atau permintaan event
                                                  ke perangkat

  Realtime channel        WebSocket / Socket.IO   Event realtime dan
                                                  status koneksi aplikasi

  Transport               HTTPS                   Komunikasi
                                                  client-server
  -----------------------------------------------------------------------

Backend adalah sumber kebenaran untuk data bersama dan hak akses. Client
tidak boleh menjadi satu-satunya pihak yang menentukan apakah suatu
operasi diizinkan.

## 3. Prinsip Arsitektur

1.  **Backend-authoritative:** keputusan akses dan perubahan data
    bersama divalidasi oleh backend.
2.  **Private by default:** endpoint dan objek media tidak terbuka untuk
    publik tanpa otorisasi.
3.  **Identity is not role:** Google Account, role aktif, perangkat, dan
    sesi merupakan konsep yang berbeda.
4.  **Least privilege:** setiap sesi hanya memperoleh izin yang
    diperlukan untuk operasi yang diizinkan.
5.  **Modular:** fitur dipisahkan agar dapat dikembangkan bertahap.
6.  **Efficient client:** pekerjaan jaringan, lokasi, media, dan
    realtime mengikuti batasan baterai serta background execution
    Android.
7. **Explicit persistence:** data permanen hanya disimpan sesuai tindakan dan perilaku fitur yang disepakati. Contohnya, riwayat lokasi hanya dibuat melalui tindakan eksplisit "Simpan lokasi", yang menyimpan satu snapshot koordinat terbaru dari sesi pelacakan aktif.
8.  **Recoverable:** kegagalan jaringan dan proses aplikasi harus
    ditangani tanpa menganggap operasi berhasil sebelum backend
    mengonfirmasi.

## 4. Batas Kepercayaan dan Identitas

Ours menggunakan satu Google Account bersama. Google Sign-In hanya
membuktikan bahwa proses autentikasi Google berhasil untuk akun
tersebut. Backend memverifikasi ID token dan mencocokkan klaim `sub`
dengan allowlist.

Konsep berikut tidak boleh digabungkan:

-   **Google identity:** akun Google yang berhasil diverifikasi. Dalam
    rancangan saat ini, Sakha dan Aya menggunakan satu akun yang sama.
-   **Active role:** konteks penggunaan yang dipilih, yaitu `sakha` atau
    `aya`.
-   **Device:** instalasi aplikasi pada perangkat Android yang telah
    didaftarkan.
-   **Role session:** sesi aplikasi yang terikat pada satu perangkat dan
    satu role.
-   **Authorization:** keputusan backend mengenai operasi dan resource
    yang boleh diakses.

Pemilihan role tidak membuktikan siapa orang yang secara fisik sedang
memegang perangkat. Karena itu, role adalah konteks aplikasi, bukan
verifikasi identitas biologis atau autentikasi personal yang kuat.

## 5. Model Perangkat dan Sesi

### 5.1 Batas perangkat

- Maksimal **4 perangkat unik** terdaftar secara keseluruhan.
- Maksimal **2 perangkat unik untuk setiap `owner_role`**, yaitu `sakha` dan `aya`.
- Setiap perangkat yang terdaftar otomatis dapat menggunakan role `sakha` dan `aya`.
- Tidak menggunakan pairing code pada rancangan saat ini.
- Setiap perangkat memiliki satu pemilik utama tetap (`sakha` atau `aya`), ditetapkan saat registrasi atau melalui administrasi server. Perangkat tetap dapat mengakses kedua role.
- `owner_role` digunakan untuk menentukan perangkat yang memenuhi syarat sebagai target Whereabouts dan Signals.
- Whereabouts memungkinkan peminta memilih satu perangkat aktif dengan `owner_role` sesuai role tujuan. Jika hanya ada satu perangkat yang memenuhi syarat, perangkat tersebut dapat dipilih secara otomatis.
- Signals menggunakan perangkat utama (`is_primary`) dari role tujuan sebagai target push notification.
- Pergantian active role tidak mengubah `owner_role` maupun status primary perangkat.
- Revoke administratif dari server mengakhiri seluruh sesi role pada perangkat, langsung membebaskan slot kuota, dan mempertahankan record perangkat untuk audit.

Kuota dihitung berdasarkan perangkat unik, bukan jumlah sesi. Satu perangkat dengan dua sesi role tetap dihitung sebagai satu perangkat.

### 5.2 Sesi terpisah per role

Setiap perangkat dapat memiliki dua sesi independen:

-   Sesi `sakha`.
-   Sesi `aya`.

Perilaku yang ditetapkan:

-   Berpindah role mengaktifkan sesi role tujuan yang sudah ada.
-   Berpindah role tidak mewajibkan Google Sign-In ulang selama
    autentikasi awal masih valid dan sesi tujuan masih sah.
-   Tidak ada tombol/alur logout pengguna untuk penggunaan normal.
-   Aplikasi mempertahankan sesi secara otomatis selama sesi perangkat
    masih valid.
-   Berpindah role mengaktifkan sesi role tujuan yang sudah tersedia.
-   Revoke administratif mencabut kedua sesi pada perangkat tersebut.

Detail format access token, refresh token, rotasi, masa berlaku, penyimpanan token di Android, dan deteksi penyalahgunaan dibahas dalam `../technical/OURS-SECURITY.md`.

Setiap sesi role memiliki konteks otorisasi sendiri meskipun berasal dari perangkat yang sama.

Ketentuan:
- Sesi `sakha` hanya memberikan konteks akses role Sakha.
- Sesi `aya` hanya memberikan konteks akses role Aya.
- Data dan preferensi yang dipisahkan berdasarkan role harus mengikuti sesi role yang sedang digunakan.
- Perpindahan role tidak boleh menyebabkan data privat dari role sebelumnya terbawa ke konteks role tujuan.
- Backend tetap memvalidasi sesi, status perangkat, dan otorisasi resource pada setiap operasi yang dilindungi.
- Pencabutan salah satu perangkat mengakhiri seluruh sesi role yang terkait dengan perangkat tersebut.

### 5.3 Revoke dan pemulihan perangkat

Revoke adalah operasi administratif dari server, bukan logout dan bukan
akibat aplikasi ditutup. Backend menandai perangkat `revoked`, mencabut
kedua sesi role, menolak refresh token, dan menolak access token JWT pada
request berikutnya meskipun JWT belum kedaluwarsa. Slot kuota langsung
tersedia kembali, tetapi record perangkat dipertahankan untuk audit.

Pemilik utama perangkat tidak berubah ketika role aktif berganti.
Model/manufacturer HP hanya metadata tampilan; installation ID menjadi
identifier instalasi. Prosedur pemulihan perangkat dan penggantian
pemilik utama harus dibatasi pada administrasi server.

## 6. Gambaran Komponen

### 6.1 Android client

Tanggung jawab:

-   Menjalankan Google Sign-In.
-   Mengirim ID token Google ke backend untuk verifikasi.
-   Menyelesaikan registrasi perangkat.
-   Menyimpan kredensial sesi secara aman sesuai rancangan keamanan.
-   Mengelola sesi `sakha` dan `aya` secara terpisah.
-   Menampilkan role aktif.
-   Meminta dan menampilkan data melalui API.
-   Mengelola izin Android untuk fitur yang memerlukannya.
-   Menerima push notification.
-   Mengelola koneksi realtime secara efisien.
-   Menjalankan pemeriksaan update dan menyerahkan instalasi APK kepada
    Android Package Installer.

Android client tidak menyimpan secret backend dan tidak dipercaya untuk
memutuskan hak akses.

### 6.2 Backend API

Tanggung jawab:

-   Memverifikasi Google ID token.
-   Memvalidasi allowlist berdasarkan `sub`.
-   Mendaftarkan dan mengelola perangkat.
-   Menerbitkan, memvalidasi, memperbarui, dan mencabut sesi aplikasi.
-   Memvalidasi role aktif pada setiap request yang memerlukan konteks
    role.
-   Menegakkan otorisasi untuk resource dan operasi.
-   Menyimpan serta mengambil data PostgreSQL.
-   Mengelola metadata objek MinIO.
-   Mengatur alur push notification dan event realtime.
-   Menyediakan informasi versi aplikasi.
-   Mencatat event keamanan dan operasional yang relevan tanpa
    mengumpulkan data berlebihan.

### 6.3 PostgreSQL

Digunakan untuk data relasional dan terstruktur, misalnya:

-   Akun/allowlist Google.
-   Perangkat terdaftar.
-   Sesi dan status pencabutannya, sesuai rancangan keamanan.
-   Data fitur.
-   Metadata media.
-   Permintaan dan hasil lokasi.
-   Metadata versi atau distribusi aplikasi jika dipilih.

Skema final berada di `../technical/OURS-DATA-MODEL.md`.

### 6.4 MinIO

Digunakan untuk objek privat seperti foto kenangan dan media arsip
percakapan. PostgreSQL menyimpan metadata dan referensi objek, bukan isi
file besar.

Akses objek harus melalui kontrol backend atau mekanisme akses sementara
yang dibatasi. Bucket tidak boleh dibuat publik hanya demi kemudahan
client.

### 6.5 FCM

FCM digunakan sebagai kanal pengiriman push notification dan pemicu
event ke perangkat. FCM bukan sumber kebenaran untuk status perangkat
maupun hasil lokasi.

Pengiriman pesan FCM tidak menjamin perangkat menerima atau memproses
event saat itu juga. Backend harus menangani timeout, perangkat offline,
token FCM kedaluwarsa, dan hasil yang tidak tersedia.

### 6.6 WebSocket / Socket.IO

Digunakan untuk event realtime yang memang memerlukan koneksi aktif,
termasuk pembaruan status koneksi aplikasi dan kelak event multiplayer
atau aktivitas bersama.

WebSocket bukan pengganti seluruh HTTP API. Operasi data biasa tetap
menggunakan HTTPS API.

Status koneksi hanya menunjukkan konektivitas aplikasi ke server. Status
tersebut tidak membuktikan seseorang sedang memegang atau menggunakan
perangkat.

## 7. Alur Utama

### 7.1 Autentikasi dan aktivasi perangkat

1.  Pengguna memulai Google Sign-In di Android.
2.  Android memperoleh Google ID token.
3.  Android mengirim token ke endpoint autentikasi backend.
4.  Backend memverifikasi token menggunakan mekanisme resmi Google.
5.  Backend mengambil dan memvalidasi `sub` terhadap allowlist.
6.  Jika akun tidak diizinkan, akses ditolak dengan pesan netral:
    **"Akun Google tidak terdaftar."**
7.  Jika akun diizinkan, backend memproses registrasi atau pengenalan
    perangkat.
8.  Backend memeriksa batas empat perangkat unik.
9.  Setelah perangkat sah, aplikasi dapat membuat atau melanjutkan sesi
    role secara independen.
10. Android masuk ke Home sesuai role aktif.

Detail urutan teknis registrasi perangkat dan penerbitan token akan
dirinci dalam dokumen API dan Security.

### 7.2 Perpindahan role

1.  Pengguna memilih role tujuan.
2.  Android memeriksa apakah sesi role tujuan tersedia secara lokal.
3.  Backend memvalidasi sesi ketika digunakan.
4.  Jika sesi masih sah, aplikasi mengaktifkan konteks role tujuan.
5.  Jika sesi tidak tersedia atau telah dicabut, aplikasi menjalankan
    alur pemulihan sesi yang ditentukan dokumen Security.

Perpindahan role tidak boleh mengubah identitas Google atau identitas
perangkat.

### 7.3 Akses data fitur

1.  Android mengirim request HTTPS dengan kredensial sesi role yang
    sesuai.
2.  Backend memvalidasi sesi dan status perangkat.
3.  Backend memeriksa izin operasi dan kepemilikan resource.
4.  Backend membaca atau mengubah data.
5.  Backend mengembalikan hasil yang telah difilter sesuai otorisasi.

Validasi dilakukan di server untuk setiap operasi yang dilindungi, bukan
hanya saat login.

### 7.4 Permintaan lokasi

1. Peminta memulai sesi pelacakan dari halaman Jejak (Whereabouts). Peminta menentukan role tujuan. Backend mencari perangkat aktif dengan `owner_role` yang sesuai. Jika terdapat satu perangkat, perangkat dapat dipilih otomatis. Jika terdapat beberapa perangkat, peminta memilih satu perangkat tujuan.
2. Backend membuat request awal dengan expiry 5 menit dan mengirim pemicu FCM ke perangkat yang dipilih. Perangkat target memvalidasi request, status perangkat, sesi, dan izin lokasi. Jika diizinkan serta didukung kondisi Android, perangkat memulai layanan lokasi yang sesuai, termasuk foreground service bertipe `location` bila diperlukan, dengan notifikasi sistem yang transparan.
3.  Selama sesi aktif, perangkat mengirim lokasi ketika terjadi perubahan jarak yang memenuhi ambang dan secara berkala setiap 3–5 detik.
4.  Backend memperbarui satu `latest_location` per perangkat dan meneruskan pembaruan kepada peminta agar peta dapat diperbarui.
5. Sesi dihentikan ketika peminta menghentikan pelacakan, meninggalkan halaman, atau sesi berakhir. Backend memperbarui status sesi dan memberi tahu perangkat target agar menghentikan layanan lokasi. Perangkat target juga harus menghentikan layanan ketika menerima perintah penghentian atau mendeteksi bahwa sesi sudah tidak valid.
6.  Riwayat permanen hanya dibuat ketika peminta melakukan tindakan simpan secara eksplisit.

Expiry 5 menit hanya berlaku untuk request awal yang belum mendapat respons, bukan durasi maksimum sesi yang sudah berjalan. Pelacakan background/layar terkunci tunduk pada izin, foreground service, network availability, battery optimization, dan pembatasan Android atau produsen perangkat. Keberhasilan dan interval 3–5 detik tidak dapat dijamin pada semua kondisi. Jika perangkat offline atau tidak dapat memproses request, aplikasi harus menampilkan keadaan gagal/tertunda yang jujur. IP-based location tidak digunakan sebagai sumber koordinat perangkat maupun fallback lokasi. Jika lokasi perangkat tidak tersedia atau tidak dapat divalidasi, sistem harus menampilkan status lokasi tidak tersedia atau menunggu pembaruan berikutnya.

#### Penyimpanan lokasi

Ketika sesi pelacakan masih aktif, peminta dapat memilih tindakan "Simpan lokasi". Sistem menjalankan alur berikut:

1. Peminta memasukkan nama lokasi melalui popup.
2. Setelah dikonfirmasi, backend mengambil satu titik lokasi terbaru yang telah diterima dan divalidasi dari sesi aktif.
3. Backend menyimpan snapshot tersebut ke PostgreSQL sebagai riwayat lokasi.
4. Snapshot dapat diakses kembali oleh role yang melakukan penyimpanan.

Setiap snapshot merupakan satu pasangan latitude dan longitude, bukan seluruh rute perjalanan. Backend menentukan data koordinat berdasarkan sesi yang valid dan tidak menerima koordinat sembarang dari client sebagai sumber utama penyimpanan.

Apabila tidak tersedia koordinat terbaru yang memenuhi persyaratan validitas, backend tidak boleh membuat riwayat lokasi dengan data yang tidak valid atau kedaluwarsa.

Pemilihan perangkat Whereabouts tidak bergantung pada status primary device. Perangkat yang dipilih harus memiliki `owner_role` sesuai role tujuan dan masih terdaftar aktif.

Pemilihan satu perangkat untuk Whereabouts hanya berlaku pada sesi pelacakan tersebut. Pemilihan ini tidak mengubah konfigurasi perangkat utama yang digunakan oleh Signals.

### 7.5 Media privat

1.  Client meminta akses media kepada backend.
2.  Backend memvalidasi sesi dan izin atas resource.
3.  Backend memberikan akses terkontrol, misalnya streaming melalui
    backend atau signed URL berumur pendek.
4.  Client mengakses objek sesuai batas waktu dan izin.
5.  URL sementara tidak boleh dianggap sebagai URL publik permanen.

Pilihan mekanisme final ditetapkan dalam dokumen Security dan API.

## 8. Pembagian HTTP dan Realtime

  Kebutuhan                                    Kanal utama
  -------------------------------------------- -----------------------
  Google token verification / login aplikasi   HTTPS
  Registrasi perangkat                         HTTPS
  Membuat, memperbarui, dan logout sesi        HTTPS
  Membaca atau mengubah data fitur             HTTPS
  Upload/download media                        HTTPS
  Pemeriksaan update                           HTTPS
  Push notification / pemicu perangkat         FCM
  Event realtime saat aplikasi terhubung       WebSocket / Socket.IO

Koneksi realtime dapat terputus karena jaringan atau pembatasan
background Android. Client perlu reconnect dengan backoff dan memuat
ulang state penting melalui HTTP API setelah tersambung kembali.

## 9. Modul Fitur

Modul fitur direncanakan dipisahkan berdasarkan domain:

- **Home:** pusat informasi, ringkasan aktivitas, navigasi, mini player, dan akses menuju fitur lainnya.
- **Jejak:** area antarmuka yang mengintegrasikan Whereabouts dan Signals. Kedua fitur tetap memiliki domain dan aturan bisnis tersendiri.
- **Our Chats:** pembacaan arsip percakapan yang diimpor, bukan chat baru.
- **Our Memories:** momen manual dan media.
- **Music:** pemutar musik, pencarian, metadata, konten yang sah, dan playlist.
- **Games:** katalog dan pengalaman permainan, termasuk multiplayer dan sinkronisasi state.
- **App Update:** pemeriksaan versi dan alur instalasi APK yang dikonfirmasi pengguna.
- **Personalization:** tema dan preferensi tampilan.

Games dapat ditampilkan melalui bagian khusus pada Home dan halaman katalog Games. Games bukan item navigasi utama tersendiri pada bottom navigation.

Navigasi utama Android terdiri dari:
- Home
- Jejak
- Musik
- Settings

Integrasi antarmuka tidak mengharuskan seluruh fitur berbagi domain backend atau model data yang sama.

Fitur selain fondasi v0.1 tidak otomatis masuk ke rilis awal.

## 10. Ruang Lingkup v0.1

v0.1 berfokus pada fondasi:

1.  Google Login.
2.  Verifikasi ID token dan allowlist.
3.  Registrasi perangkat dengan batas empat perangkat unik.
4.  Pembuatan dan pengelolaan konteks sesi role Sakha/Aya.
5.  Home dummy dengan sapaan "Selamat Datang".
6.  Pemeriksaan pembaruan aplikasi.

Fitur lanjutan dikembangkan setelah fondasi autentikasi, perangkat,
sesi, dan update stabil.

## 11. Kegagalan dan Ketahanan

Sistem setidaknya perlu menangani:

-   Token Google tidak valid atau kedaluwarsa.
-   Akun tidak ada di allowlist.
-   Kuota perangkat penuh.
-   Sesi role dicabut atau kedaluwarsa.
-   Perangkat dicabut.
-   Backend atau database tidak tersedia.
-   Koneksi internet terputus.
-   Push notification tidak terkirim atau tidak diproses.
-   WebSocket terputus.
-   Upload/download media gagal.
-   Update APK gagal diunduh atau ditolak installer.

Client harus membedakan error autentikasi, otorisasi, validasi,
jaringan, dan server. Operasi yang gagal tidak boleh ditampilkan sebagai
sukses.

## 12. Observability dan Privasi

Logging backend perlu membantu diagnosis dan audit keamanan, tetapi
tidak boleh mencatat rahasia seperti access token, refresh token, Google
ID token mentah, atau isi privat percakapan.

Data lokasi, media, dan arsip percakapan perlu diperlakukan sebagai data
sensitif secara operasional. Retensi log, retensi lokasi, backup, dan
penghapusan data masih perlu dirinci dalam dokumen Security.

## 13. Keputusan dan Hal yang Belum Ditentukan

### Keputusan yang sudah ditetapkan

-   Android menggunakan Kotlin dan Jetpack Compose.
-   Backend menggunakan Node.js dan Fastify.
-   PostgreSQL untuk data terstruktur.
-   MinIO untuk object/media storage.
-   FCM untuk push notification.
-   WebSocket / Socket.IO untuk kebutuhan realtime.
-   Satu Google Account digunakan bersama dan diverifikasi melalui allowlist.
-   Role aktif adalah konteks terpisah dari identitas Google.
-   Setiap perangkat dapat memiliki sesi Sakha dan Aya secara terpisah.
-   Maksimal empat perangkat unik aktif secara keseluruhan.
-   Semua perangkat terdaftar otomatis memperoleh akses ke kedua role.
-   Setiap perangkat memiliki satu pemilik utama tetap untuk routing perangkat.
-   Tidak ada alur logout pengguna pada penggunaan normal; sesi dipertahankan otomatis selama valid.
-   Revoke administratif membebaskan slot kuota dan mencabut kedua sesi perangkat.
-   Our Chats adalah arsip impor, bukan chat baru.
-   Whereabouts dimulai secara on-demand; selama sesi aktif lokasi diperbarui berdasarkan perubahan jarak dan secara berkala setiap 3–5 detik, dengan tunduk pada batasan Android. Riwayat permanen memerlukan tindakan simpan secara eksplisit.
-   APK update memerlukan konfirmasi melalui Android Package Installer.
- Jejak merupakan nama tampilan yang mengintegrasikan Whereabouts dan Signals; identitas internal Whereabouts tetap `whereabouts`.
- Whereabouts menggunakan pemilihan satu perangkat aktif berdasarkan `owner_role`, bukan primary device.
- Signals menggunakan primary device berdasarkan `owner_role` sebagai target push notification.
- Perangkat non-primary tetap dapat mengakses Signals melalui sesi role yang valid.
- Starred Messages pada Our Chats disimpan sebagai metadata terpisah dari isi pesan sumber. Kepemilikan metadata menggunakan pendekatan role-separated, sehingga bintang yang dibuat dalam role Sakha dan Aya dikelola secara independen.
- Appearance dan Color Theme disimpan secara terpisah untuk masing-masing role.
- Games diakses melalui Home dan katalog Games, bukan melalui item bottom navigation tersendiri.
- Batas maksimal usia koordinat terbaru yang masih dianggap valid untuk tindakan "Simpan lokasi".

### Belum ditentukan (TBD)

-   Batas absolut/idle timeout refresh session dan detail kebijakan reuse token.
-   Detail device identifier dan mitigasi spoofing.
-   Mekanisme recovery dan penggantian perangkat.
-   Struktur schema PostgreSQL.
-   Kontrak endpoint API dan format error.
-   Strategi upload/download dan akses sementara MinIO.
-   Provider peta.
-   Detail event WebSocket dan strategi reconnect.
-   Host update, manifest, checksum, dan distribusi APK.
-   Kebijakan backup, retensi, dan penghapusan data.
-   Hosting, deployment topology, dan monitoring produksi.

## 14. Dokumen Terkait

-   `../OURS-PROJECT-OVERVIEW.md`
-   `../technical/OURS-SECURITY.md`
-   `../technical/OURS-DATA-MODEL.md`
-   `../technical/OURS-API.md`
-   `../technical/OURS-ANDROID.md`
-   `../technical/OURS-DEPLOYMENT.md`
-   `../features/OURS-HOME.md`
-   `../features/OURS-CHAT.md`
-   `../features/OURS-MEMORIES.md`
-   `../features/OURS-SIGNALS.md`
-   `../features/OURS-WHEREABOUTS.md`
-   `../features/OURS-MUSIC.md`
-   `../features/OURS-GAMES.md`

------------------------------------------------------------------------

## Catatan Pemeliharaan

Perbarui dokumen ini ketika batas sistem atau keputusan arsitektur
berubah. Jangan mengubah status TBD menjadi keputusan final tanpa
pembahasan dan persetujuan.
