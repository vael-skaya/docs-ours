# OURS — Project Overview

> Dokumen gambaran umum proyek Ours  
> Status dokumen: Aktif  
> Status proyek: Perencanaan dan pengembangan bertahap  
> Platform utama: Android

---

## 1. Gambaran Umum

Ours merupakan aplikasi Android privat yang dikembangkan untuk digunakan oleh Sakha dan Aya. Aplikasi ini dirancang sebagai ruang digital bersama untuk menyimpan kenangan, mengakses arsip percakapan, mengirim sinyal sederhana, mengetahui status koneksi perangkat, meminta lokasi secara on-demand, serta menikmati berbagai aktivitas bersama.

Ours bukan aplikasi sosial publik maupun produk SaaS. Arah pengembangannya berfokus pada kebutuhan pribadi kedua pengguna dengan pengalaman yang hangat, sederhana, ringan, dan terintegrasi.

Ours dirancang agar dapat terus berkembang. Fitur baru dapat ditambahkan mengikuti kebutuhan dan hasil evaluasi selama pengembangan. Karena itu, daftar fitur dalam dokumen ini tidak dianggap sebagai batas akhir produk.

## 2. Identitas dan Prinsip Produk

### 2.1 Identitas

- Nama aplikasi: Ours
- Pengguna: Sakha dan Aya
- Platform: Android
- Distribusi: APK privat/sideload
- Bahasa dokumentasi: Bahasa Indonesia

### 2.2 Prinsip pengembangan

1. **Private by design** — akses aplikasi dan data dibatasi untuk pengguna serta perangkat yang telah diotorisasi.
2. **Lightweight** — penggunaan CPU, RAM, penyimpanan, jaringan, dan baterai perlu dijaga agar tetap efisien.
3. **Personal** — antarmuka dan pengalaman penggunaan terasa hangat, bukan seperti dashboard administratif.
4. **Modular** — fitur dapat dikembangkan secara bertahap tanpa mengharuskan seluruh fitur dimuat ketika aplikasi dibuka.
5. **Secure** — autentikasi, otorisasi, penyimpanan, dan komunikasi antarkomponen dirancang dengan memperhatikan keamanan.
6. **Expandable** — struktur aplikasi memungkinkan penambahan fitur baru tanpa mengunci arah pengembangan sejak awal.

## 3. Platform dan Teknologi

Teknologi yang direncanakan:

| Bagian | Teknologi |
|---|---|
| Android application | Kotlin |
| UI | Jetpack Compose |
| Backend | Node.js + Fastify |
| Database | PostgreSQL |
| Object/media storage | MinIO |
| Push notification | Firebase Cloud Messaging (FCM) |
| Realtime communication | WebSocket / Socket.IO |
| Transport | HTTPS |

Pemilihan library, versi, dan detail implementasi dapat berubah berdasarkan kebutuhan teknis dan hasil evaluasi.

## 4. Pengguna, Autentikasi, dan Perangkat

### 4.1 Google Sign-In

Sakha dan Aya menggunakan satu Google Account yang sama untuk mengakses Ours. Google Sign-In digunakan sebagai mekanisme autentikasi awal.

Akses tidak diberikan hanya karena proses Google Sign-In berhasil. Backend tetap memverifikasi Google ID token dan memeriksa nilai `sub` (subject ID) terhadap akun yang telah didaftarkan atau diizinkan sebelumnya.

Akun Google yang tidak terdaftar harus ditolak dengan pesan netral:

> Akun Google tidak terdaftar.

### 4.2 Identitas pengguna dan role

Ours memiliki dua role utama:

- `sakha`
- `aya`

Karena kedua pengguna menggunakan Google Account yang sama, identitas pengguna di dalam aplikasi dibedakan melalui role yang tersedia pada setiap sesi.

Setiap perangkat memiliki satu `owner_role` tetap yang ditentukan ketika perangkat didaftarkan. `owner_role` merupakan identitas kepemilikan perangkat dan tidak berubah hanya karena pengguna berpindah role di dalam aplikasi.

Setiap perangkat yang telah terdaftar dapat mengakses kedua role. Masing-masing role memiliki sesi autentikasi yang terpisah sehingga pergantian role tidak menghapus atau mengakhiri sesi role lainnya.

### 4.3 Batas perangkat

Ours menggunakan batas perangkat berikut:

- Maksimal **4 perangkat terdaftar** secara keseluruhan.
- Maksimal **2 perangkat dengan `owner_role` Sakha**.
- Maksimal **2 perangkat dengan `owner_role` Aya**.
- Setiap perangkat memiliki satu `owner_role` tetap.
- Setiap perangkat dapat mengakses kedua role melalui sesi yang terpisah.
- Tidak menggunakan pairing code.

Pendaftaran perangkat baru tetap harus melewati validasi backend terhadap batas tersebut.

### 4.4 Primary device

Selain identitas dan status registrasi, perangkat memiliki penetapan primary device untuk masing-masing `owner_role`.

Primary device merupakan perangkat utama yang ditetapkan melalui pengelolaan server/admin, bukan dipilih secara bebas ketika pengguna mengirim sebuah sinyal.

Ketentuan utamanya:

- Setiap `owner_role` memiliki satu primary device.
- Primary device harus berasal dari perangkat terdaftar dengan `owner_role` yang sesuai.
- Primary device menjadi target pengiriman Signals untuk role tersebut.
- Perangkat lain yang terdaftar dengan `owner_role` sama tidak otomatis menerima Signals.
- Status role yang sedang aktif di aplikasi tidak memengaruhi penentuan target.
- Perubahan primary device dilakukan melalui pengelolaan server/admin.

Jika suatu role tidak memiliki primary device aktif, pembuatan Signals yang ditujukan kepada role tersebut ditolak. Sistem tidak membuat record Signals tanpa target perangkat yang valid.

Penggantian primary device ketika perangkat lama dicabut atau tidak lagi tersedia perlu dilakukan melalui pengelolaan server/admin. Mekanisme penggantian otomatis belum ditetapkan.

### 4.5 Pencabutan perangkat

Pencabutan perangkat merupakan tindakan server/admin, bukan fitur logout pengguna.

Ketika perangkat dicabut:

- Kedua sesi role pada perangkat tersebut dinonaktifkan.
- Access token perangkat harus ditolak oleh backend meskipun masa berlaku JWT belum berakhir.
- Slot perangkat yang digunakan dapat tersedia kembali.
- Record perangkat tetap dipertahankan untuk kebutuhan audit.
- Penetapan primary device perlu dievaluasi jika perangkat yang dicabut sebelumnya merupakan primary device.

Ours tidak menyediakan fitur logout sebagai tindakan pengguna dalam alur penggunaan aplikasi saat ini.

### 4.6 Alur akses

Secara umum, alur akses direncanakan sebagai berikut:

1. Pengguna melakukan Google Sign-In.
2. Backend memverifikasi Google ID token.
3. Backend memeriksa apakah akun Google termasuk dalam daftar yang diizinkan.
4. Perangkat didaftarkan dengan `owner_role` Sakha atau Aya.
5. Backend memvalidasi ketersediaan slot perangkat dan batas registrasi.
6. Backend menerbitkan kredensial autentikasi perangkat.
7. Perangkat dapat mengakses kedua role melalui sesi yang terpisah.
8. Pergantian role mengaktifkan sesi role yang sesuai tanpa menghapus sesi role lainnya.

Detail token, rotasi refresh token, dan mekanisme sesi dijelaskan lebih lanjut pada dokumentasi teknis autentikasi.

## 5. Home

Home menjadi halaman utama Ours sekaligus pusat akses ke fitur-fitur yang relevan bagi Sakha dan Aya.

Pendekatan visualnya menggunakan desain personal, hangat, modern, dan tidak terasa seperti dashboard administratif.

Elemen yang direncanakan:

- Sapaan atau informasi selamat datang.
- Tanggal mulai hubungan.
- Durasi hubungan yang dihitung secara dinamis.
- Status koneksi pasangan.
- Akses ke Whereabouts (nama tampilan: **Jejak**) dan Signals.
- Akses ke Our Chats.
- Akses ke Our Memories.
- Bagian **Games** yang menampilkan permainan yang tersedia.
- Mini Player ketika terdapat musik yang sedang diputar.
- Ikon Notification Center dengan badge jumlah notifikasi belum dibaca.
- Informasi aktivitas atau fitur lain yang relevan.

Tanggal mulai hubungan yang digunakan: **15 Agustus 2025**.

Informasi “Terakhir terhubung” merujuk pada koneksi aplikasi ke server, bukan bukti bahwa seseorang sedang memegang atau menggunakan perangkat.

Home tidak menampilkan teks seperti “Lokasi terakhir diperbarui 3 menit lalu”. Jika tidak ada informasi koneksi yang relevan, bagian status dapat disembunyikan atau ditampilkan dalam keadaan kosong.

### 5.1 Integrasi Games

Games ditampilkan sebagai salah satu bagian di halaman Home, bukan sebagai menu tersendiri pada bottom navigation.

Ketentuan awal:

- Home menampilkan pilihan permainan melalui kartu atau komponen yang sesuai dengan desain UI Ours.
- Pengguna dapat membuka permainan langsung dari bagian Games.
- Tindakan **“Lihat semua”** membuka halaman katalog Games di dalam aplikasi.
- Katalog menampilkan permainan yang tersedia dan dapat dimainkan.
- Permainan yang belum tersedia tidak boleh ditampilkan seolah-olah sudah dapat dimainkan.
- Penambahan permainan baru tidak perlu mengubah struktur utama navigasi aplikasi.

Games tetap merupakan domain fitur tersendiri. Pengelolaan sesi, status permainan, multiplayer, dan pemulihan koneksi tidak boleh membebani tanggung jawab utama halaman Home.

Detail tampilan kartu, susunan katalog, dan mekanisme pemilihan permainan dapat ditentukan pada tahap desain UI-UX.

## 6. Fitur Utama

### 6.1 Our Chats

Our Chats merupakan fitur untuk membaca arsip percakapan yang telah diimpor ke Ours. Fitur ini **bukan sistem chat baru** dan tidak menyediakan percakapan realtime untuk saling mengirim pesan.

Sakha menyiapkan dan mengimpor arsip percakapan. Aya tidak perlu melakukan proses impor. Setelah Aya masuk ke Ours, arsip yang tersedia dapat dibaca sesuai hak akses.

Rencana alur impor:

1. Arsip percakapan disiapkan.
2. Parser membaca isi arsip.
3. Data dinormalisasi ke format internal Ours.
4. Sistem melakukan deduplikasi.
5. Pesan disimpan sebagai record individual di PostgreSQL.
6. Media disimpan di MinIO dan metadata/referensinya dicatat di PostgreSQL.

Setiap pesan disimpan sebagai record tersendiri, bukan satu file JSON besar yang menampung seluruh percakapan.

Contoh atribut pesan:

- `id`
- `conversation_id`
- `sender`
- `message_type`
- `content`
- `source_timestamp`
- `message_timestamp`
- `media_id`
- `message_hash`
- `created_at`

`source_timestamp` mempertahankan informasi waktu asli dari arsip sumber, sedangkan `message_timestamp` merupakan waktu yang digunakan oleh sistem setelah normalisasi.

Proses impor harus idempotent: mengimpor arsip yang sama kembali tidak boleh menghasilkan duplikasi pesan.

### 6.2 Our Memories

Our Memories digunakan untuk menyimpan momen yang dibuat secara manual oleh pengguna.

Informasi yang dapat dimiliki sebuah momen:

- Judul.
- Foto.
- Tanggal.
- Catatan.

Dua pendekatan tampilan yang direncanakan:

**Tampilan timeline/kartu**
- Judul momen dan tanggal ditampilkan pada bagian atas.
- Foto ditampilkan setelahnya.
- Catatan ditampilkan sebagai keterangan.

**Tampilan detail**
- Judul momen.
- Foto.
- Tanggal.
- Catatan.

Metadata momen disimpan di PostgreSQL, sedangkan file media disimpan di MinIO.

### 6.3 Signals

Signals merupakan fitur komunikasi sederhana berbasis sinyal, bukan sistem chat.

Pengguna dapat mengirim sinyal kepada role lainnya menggunakan jenis sinyal yang telah disediakan aplikasi.

Jenis sinyal yang direncanakan:

- `simple` — sinyal sederhana.
- `preset` — sinyal berdasarkan pilihan yang telah disediakan.
- `custom` — sinyal dengan konten khusus sesuai batasan yang ditentukan aplikasi.

#### Target perangkat

Signals hanya dikirim ke **primary device** yang telah ditetapkan untuk role tujuan.

Pengiriman tidak dilakukan ke seluruh perangkat aktif yang memiliki `owner_role` sama. Perangkat yang sedang mengaktifkan role tertentu juga tidak otomatis menjadi target.

Jika primary device untuk role tujuan tidak tersedia atau tidak aktif, sistem menolak pembuatan Signals dan tidak menyimpan record Signals baru.

#### Masa berlaku dan status

Setiap Signals memiliki masa berlaku **24 jam** sejak dibuat.

Status utama Signals:

- `active` — sinyal masih berlaku.
- `seen` — sinyal sudah dilihat oleh role penerima.
- `expired` — masa berlaku sinyal telah berakhir.

Status `seen` berlaku pada tingkat role, bukan per perangkat. Artinya, ketika salah satu sesi yang sah untuk role penerima menandai sinyal sebagai sudah dilihat, status tersebut berlaku untuk role penerima secara keseluruhan.

Signals yang telah kedaluwarsa tetap menjadi bagian dari riwayat. Pengguna tidak diberikan tindakan untuk menghapus atau mengarsipkannya secara manual.

#### Pengiriman dan retry

FCM digunakan sebagai kanal pemberitahuan bahwa terdapat sinyal baru. Data Signals tetap disimpan dan dikelola oleh backend.

Sistem memiliki mekanisme retry untuk kegagalan pengiriman FCM yang bersifat sementara, dengan maksimal lima percobaan pengiriman secara keseluruhan. Percobaan dihentikan ketika sinyal kedaluwarsa atau ketika kegagalan bersifat permanen.

Kegagalan pengiriman ke satu perangkat tidak boleh menghambat pemrosesan sinyal lain.

#### Notifikasi Signals

Ketika Signals berhasil dibuat, Notification Center role tujuan menerima notifikasi `signal_received`.

Ketika Signals kedaluwarsa, Notification Center pengirim dan penerima masing-masing menerima notifikasi `signal_expired`.

Contoh isi notifikasi ketika Sakha mengirim sinyal kepada Aya:

- Pada Notification Center Sakha: “Sinyal yang kamu kirim kepada Aya telah kedaluwarsa.”
- Pada Notification Center Aya: “Sinyal dari Sakha telah kedaluwarsa.”

Identitas pengirim dan penerima ditentukan berdasarkan data role pada record Signals, bukan dengan menebak identitas dari teks notifikasi.

Detail payload, status delivery, retry, dan mekanisme expiry dijelaskan pada `features/OURS-SIGNALS.md` serta dokumentasi teknis terkait.

### 6.4 Notification Center

Notification Center merupakan pusat notifikasi di dalam Ours yang dapat digunakan oleh Signals maupun fitur lain.

Fitur lain di masa mendatang juga dapat membuat notifikasi melalui sistem yang sama, misalnya pengingat tanggal spesial, pembaruan sistem, dan aktivitas lain yang relevan.

#### Tampilan dan interaksi

Pada halaman Home tersedia ikon notifikasi dengan badge angka berbentuk rounded yang menunjukkan jumlah notifikasi belum dibaca.

Perilaku visual yang direncanakan:

- Ikon notifikasi memiliki animasi seperti bell yang berbunyi ketika terdapat notifikasi baru.
- Ketika ikon ditekan, animasi shared-element digunakan untuk transisi menuju Notification Center.
- Daftar notifikasi ditampilkan dengan animasi listing yang halus.
- Badge menampilkan jumlah notifikasi belum dibaca.
- Tampilan tetap nyaman digunakan ketika jumlah notifikasi bertambah.

Animasi dan transisi merupakan tanggung jawab implementasi UI Android, sedangkan backend menyediakan data notifikasi dan status pembacaannya.

#### Pengelompokan dan cakupan

Notification Center memiliki cakupan berdasarkan role.

Notifikasi untuk Sakha hanya ditampilkan pada Notification Center Sakha, sedangkan notifikasi untuk Aya ditampilkan pada Notification Center Aya.

Status baca juga mengikuti role. Ketika salah satu sesi perangkat menandai notifikasi sebagai sudah dibaca, perubahan tersebut harus tercermin pada sesi lain yang menggunakan role yang sama.

#### Riwayat dan penghapusan

Notifikasi yang sudah dibaca tetap ditampilkan sebagai riwayat.

Ketentuan penggunaan:

- Pengguna tidak dapat menghapus notifikasi.
- Pengguna tidak dapat mengarsipkan notifikasi secara manual.
- Notifikasi yang sudah dibaca tetap tersimpan.
- Notifikasi tidak dihapus hanya karena sudah dibaca.
- Notification Center tidak menyediakan tindakan penghapusan massal.

Notification Center menjadi sumber data utama notifikasi. Push notification hanya berfungsi sebagai kanal pemberitahuan agar pengguna mengetahui adanya aktivitas baru.

#### Jenis notifikasi

Jenis notifikasi awal yang direncanakan:

| Type | Keterangan |
|---|---|
| `signal_received` | Terdapat Signals baru untuk role penerima. |
| `signal_expired` | Signals telah kedaluwarsa. |
| `special_date_reminder` | Pengingat tanggal spesial. |
| `system_notice` | Informasi atau pemberitahuan sistem. |

Jenis notifikasi dapat bertambah seiring pengembangan fitur Ours.

Detail struktur data, endpoint, status baca, dan sinkronisasi lintas perangkat dijelaskan pada dokumentasi teknis API dan Data Model.

### 6.5 Whereabouts

Whereabouts memungkinkan pengguna memulai sesi pelacakan lokasi perangkat pasangan secara **on-demand**. Setelah sesi dimulai secara eksplisit, lokasi diperbarui berdasarkan perubahan jarak dan secara berkala setiap **3–5 detik** selama sesi aktif, dengan tetap mengikuti izin serta batasan background Android.

Fitur tidak berjalan diam-diam dan berhenti ketika sesi dihentikan atau halaman pelacakan ditinggalkan.

#### Alur permintaan lokasi

1. Sakha memulai sesi pelacakan dan memilih perangkat Aya yang menjadi target.
2. Backend membuat request awal dengan masa berlaku 5 menit dan meneruskannya melalui FCM.
3. Perangkat Aya memvalidasi request serta izin, lalu memulai layanan lokasi yang sesuai jika kondisi Android memungkinkan.
4. Selama sesi aktif, perangkat mengirim pembaruan saat terjadi perubahan jarak dan secara berkala setiap 3–5 detik.
5. Backend memperbarui lokasi terbaru dan meneruskan pembaruan agar peta Sakha ikut diperbarui.
6. Sesi berhenti ketika Sakha menghentikan pelacakan atau meninggalkan halaman pelacakan.

Expiry 5 menit berlaku untuk request awal yang belum mendapat respons, bukan durasi maksimum sesi yang sudah berjalan. Perangkat target dapat berada di background atau layar terkunci jika izin dan aturan Android memungkinkan. Perangkat mati, kehabisan baterai, force-stop, pembatasan produsen, atau jaringan terputus dapat menghentikan atau menunda pembaruan.

#### Pemilihan perangkat target

Jika terdapat lebih dari satu perangkat terdaftar dengan `owner_role` yang sama, pengguna dapat memilih perangkat yang akan menjadi target pelacakan.

Whereabouts tidak otomatis mengirim permintaan lokasi ke semua perangkat dengan role yang sama.

Pemilihan perangkat target pada Whereabouts berbeda dari mekanisme Signals yang secara khusus menggunakan primary device.

#### Sumber lokasi

- **Fused Location Provider/GPS:** sumber lokasi utama ketika izin dan layanan lokasi tersedia.
- Jika lokasi perangkat tidak tersedia atau tidak dapat divalidasi, sistem harus menampilkan status lokasi tidak tersedia atau menunggu pembaruan berikutnya.
- IP-based location tidak digunakan sebagai sumber koordinat perangkat maupun fallback lokasi.

Aplikasi harus mengikuti izin dan kontrol privasi Android. Fitur ini tidak boleh melewati izin sistem atau melakukan pelacakan tersembunyi.

#### Tampilan peta

Hasil pelacakan direncanakan dapat dibuka dalam tampilan peta interaktif. Peta akan memiliki pendekatan visual seperti aplikasi pencarian/peta modern, tetapi dengan desain antarmuka yang dibuat khusus agar sesuai dengan identitas Ours.

Informasi yang dapat ditampilkan:

- Penanda posisi perangkat.
- Nama atau informasi lokasi jika tersedia.
- Koordinat.
- Tingkat akurasi.
- Sumber lokasi.
- Waktu pelacakan.

Kandidat awal yang direkomendasikan adalah MapLibre Native untuk rendering Android dan MapTiler Cloud sebagai penyedia tile/style. Kombinasi ini masih berstatus kandidat dan perlu dikonfirmasi sebelum implementasi, termasuk pemeriksaan ketentuan penggunaan, biaya, serta kebijakan cache.

#### Riwayat lokasi

Data lokasi terbaru dan lokasi yang disimpan memiliki perlakuan berbeda:

- `latest_location`: diperbarui atau ditimpa oleh hasil pelacakan terbaru selama sesi aktif.
- `saved_location_history`: menyimpan satu snapshot lokasi yang secara eksplisit dipilih pengguna melalui tindakan **“Simpan lokasi”**.

Penyimpanan lokasi dilakukan melalui alur berikut:

1. Pengguna menekan tombol **“Simpan lokasi”** ketika sesi pelacakan masih aktif.
2. Aplikasi menampilkan popup untuk memasukkan nama lokasi.
3. Setelah pengguna mengonfirmasi penyimpanan, backend mengambil satu titik lokasi terbaru yang telah diterima dan divalidasi dari sesi tersebut.
4. Backend menyimpan snapshot lokasi ke PostgreSQL.
5. Lokasi yang tersimpan dapat dilihat kembali melalui aplikasi oleh role yang melakukan penyimpanan.

Setiap snapshot menyimpan informasi yang relevan, meliputi:

- Nama lokasi yang diberikan pengguna.
- Latitude dan longitude.
- Waktu pengambilan koordinat.
- Akurasi lokasi jika tersedia.
- Sumber lokasi.
- Referensi sesi pelacakan.
- Role yang menyimpan lokasi.

Satu tindakan penyimpanan menghasilkan satu titik koordinat, bukan seluruh rute perjalanan atau kumpulan titik lokasi selama sesi berlangsung.

Penyimpanan harus menggunakan data lokasi yang benar-benar tersedia dan telah divalidasi oleh backend. Jika tidak ada lokasi terbaru yang memenuhi persyaratan validitas, penyimpanan harus ditolak atau ditunda dengan informasi yang sesuai kepada pengguna.

Data riwayat disimpan di server, bukan hanya di penyimpanan lokal perangkat. Pengguna hanya dapat melihat riwayat lokasi yang disimpan oleh role miliknya sendiri.

### 6.6 Music

Music merupakan rencana pengembangan jangka panjang berupa fitur musik terintegrasi di dalam Ours.

Arah fitur yang ingin dieksplorasi:

- **Music Player:** memutar musik langsung dari aplikasi.
- **Music Search:** mencari musik berdasarkan judul, artis, album, dan informasi terkait.
- **Music Download:** mengunduh musik agar dapat disimpan dan diputar kembali.
- **Music Metadata:** menyimpan atau menampilkan informasi seperti judul, artis, album, artwork, lirik, durasi, dan metadata lain jika tersedia.
- **Playlist:** membuat, melihat, dan mengelola playlist.
- **Shared Music Activity:** Sakha dan Aya dapat mengetahui musik yang sedang diputar satu sama lain.
- **Playlist Ownership:** playlist dikelola secara terpisah berdasarkan role. Playlist milik Sakha hanya tersedia pada role Sakha, sedangkan playlist milik Aya hanya tersedia pada role Aya.

Sumber katalog musik, mekanisme pencarian, format file, penyimpanan, sinkronisasi aktivitas, dukungan lirik, dan mekanisme download belum ditentukan.

Implementasi harus memperhatikan lisensi dan hak distribusi konten. Kemampuan mengunduh dan menyimpan musik hanya dapat diterapkan pada sumber atau konten yang memang mengizinkannya.

### 6.7 Games

Games merupakan rencana pengembangan jangka panjang berupa kumpulan permainan yang dapat dimainkan Sakha dan Aya di dalam Ours.

Permainan yang ingin dieksplorasi antara lain:

- UNO.
- Ludo.
- Ular Tangga.
- Permainan lain yang dapat ditambahkan seiring perkembangan aplikasi.

#### Integrasi dengan Home dan navigasi

Games diakses melalui bagian Games pada halaman Home. Fitur ini tidak memiliki item tersendiri pada bottom navigation.

Alur navigasi yang direncanakan:

1. Pengguna membuka bagian Games pada Home.
2. Pengguna memilih permainan yang tersedia untuk langsung membukanya.
3. Pengguna dapat membuka katalog melalui tindakan “Lihat semua”.
4. Dari katalog, pengguna memilih permainan yang ingin dimainkan.

Katalog Games merupakan halaman internal Ours, bukan aplikasi atau website eksternal.

Struktur navigasi utama tetap terdiri dari empat menu:

- Home.
- Jejak (Whereabouts dan Signals).
- Musik.
- Settings.

Penambahan permainan baru dilakukan melalui modul Games tanpa perlu menambahkan menu navigasi utama baru.

Permainan yang belum tersedia atau belum siap dimainkan harus memiliki status yang jelas dan tidak boleh memberikan kesan bahwa permainan tersebut sudah berfungsi.

#### Arsitektur fitur

Games dikembangkan sebagai domain fitur yang terpisah dari Home.

Home bertanggung jawab menampilkan akses dan informasi ringkas, sedangkan modul Games menangani:

- Katalog dan informasi permainan.
- Sesi permainan.
- Status dan progres permainan.
- Komunikasi multiplayer.
- Sinkronisasi status permainan.
- Penanganan koneksi terputus dan pemulihan sesi.

Pemisahan ini bertujuan menjaga agar penambahan permainan tidak membuat struktur Home dan navigasi utama semakin kompleks.

#### Prinsip aset dan performa

Fitur Games harus dirancang agar ringan dan tidak membebani perangkat.

Prinsip yang direncanakan:

- Mengutamakan SVG untuk aset vektor seperti ikon, kartu, bidak, dan ilustrasi sederhana.
- Menggunakan WebP atau format raster terkompresi untuk gambar yang membutuhkan detail visual.
- Mempertimbangkan rendering langsung melalui Jetpack Compose Canvas untuk elemen yang dapat digambar secara dinamis.
- Menggunakan sprite sheet hanya ketika sesuai dengan kebutuhan animasi.
- Menghindari aset beresolusi besar yang tidak diperlukan.
- Mengutamakan animasi yang efisien.
- Memperhatikan penggunaan CPU, RAM, baterai, jaringan, dan penyimpanan.

Format aset tidak harus terbatas pada SVG dan WebP. Pemilihan format dilakukan berdasarkan kebutuhan visual, ukuran file, kualitas, dukungan platform, dan biaya rendering.

#### Mekanisme permainan

Aspek yang perlu dirancang:

- Permainan multiplayer antara Sakha dan Aya.
- Sinkronisasi status permainan secara realtime.
- Sistem giliran pemain.
- Penanganan koneksi terputus.
- Pemulihan sesi permainan jika diperlukan.
- Penyimpanan progres atau riwayat permainan jika dibutuhkan.

Teknologi multiplayer, aturan tiap permainan, dan detail implementasi belum ditentukan.

## 7. Status Koneksi dan Realtime

WebSocket atau Socket.IO direncanakan untuk menangani status koneksi aplikasi ke server dan kebutuhan event realtime.

HTTP API tetap digunakan untuk operasi umum, seperti:

- Login dan validasi akses.
- Pengambilan data Home.
- Membaca arsip percakapan.
- Mengelola kenangan.
- Mengirim dan menerima permintaan lokasi.
- Mengelola Signals.
- Mengambil dan memperbarui status notifikasi.
- Menyimpan hasil pelacakan.
- Pengaturan aplikasi.

Koneksi WebSocket berbeda dari proses pelacakan lokasi. Status koneksi hanya menunjukkan kapan aplikasi terakhir berhasil terhubung ke server, bukan bukti bahwa pengguna sedang aktif memegang perangkat.

Android dapat membatasi aktivitas jaringan di latar belakang. Karena itu, koneksi realtime dapat terputus dan perlu memiliki mekanisme reconnect yang sesuai. Detail event, heartbeat, dan strategi reconnect belum ditentukan.

## 8. Sistem Administrasi Server

Ours direncanakan memiliki mekanisme administrasi server untuk mengelola kebutuhan operasional dan konfigurasi aplikasi.

Pada tahap awal, pengelolaan dapat dilakukan langsung melalui server. Dalam pengembangan berikutnya, dapat dibuat website admin khusus yang hanya dapat diakses oleh administrator yang berwenang.

Arah pengelolaan yang direncanakan meliputi:

- Pengelolaan database.
- Pengelolaan kredensial dan konfigurasi layanan.
- Pemantauan status server dan layanan.
- Pengelolaan perangkat terdaftar.
- Penetapan dan penggantian primary device.
- Pencabutan perangkat.
- Pemantauan proses operasional backend.
- Pengelolaan kebutuhan administrasi lain yang relevan.

Website admin merupakan sarana administratif, bukan bagian dari aplikasi Android yang digunakan sehari-hari oleh Sakha dan Aya.

Akses administrasi harus dibatasi dengan autentikasi dan otorisasi khusus. Kredensial rahasia tidak boleh ditampilkan atau disimpan secara sembarangan di antarmuka admin.

Untuk operasional Linux, layanan aplikasi direncanakan berjalan menggunakan user sistem non-root bernama `ours`. Aktivitas administratif yang memerlukan hak istimewa harus menggunakan mekanisme privilege yang dibatasi sesuai kebutuhan.

Website admin, struktur hak akses, dan detail implementasinya belum dianggap tersedia sampai benar-benar dikembangkan.

## 9. Sistem Pembaruan Aplikasi

Ours direncanakan didistribusikan sebagai APK privat dengan mekanisme pemeriksaan pembaruan sendiri.

Gambaran alur:

1. Aplikasi memeriksa informasi versi terbaru ketika dibuka.
2. Jika tersedia versi lebih baru, aplikasi menampilkan informasi pembaruan.
3. Pengguna dapat menekan tombol “Perbarui”.
4. Aplikasi mengunduh APK pembaruan.
5. Aplikasi membuka Android Package Installer.
6. Pengguna mengonfirmasi pemasangan melalui installer Android.

Pembaruan tidak dilakukan secara diam-diam. Proses tetap mengikuti konfirmasi dan pengaturan keamanan Android, termasuk izin instalasi dari sumber terkait jika diperlukan.

Semua versi aplikasi harus menggunakan signing key yang sama agar pembaruan dapat dipasang sebagai update aplikasi yang sama. Signing key perlu disimpan dan dicadangkan dengan aman.

Host pembaruan, format manifest, skema versioning, dan detail implementasi belum ditentukan.

## 10. Personalisasi dan Design Direction

Arah visual Ours menggunakan pendekatan **Balanced Playful**: minimalisme modern sebagai fondasi, dengan karakter playful melalui ilustrasi, bentuk komponen, dan detail interaksi.

Antarmuka harus tetap terlihat profesional, hangat, personal, dan nyaman digunakan. Elemen dekoratif tidak boleh mengganggu keterbacaan maupun fungsi utama aplikasi.

### 10.1 Prinsip visual

- Modern minimalism sebagai dasar desain.
- Ilustrasi cute dan profesional sebagai elemen pendukung.
- Komponen dengan sudut membulat secara wajar.
- Tata letak dan spacing yang seimbang, tidak terlalu padat maupun terlalu renggang.
- Tipografi yang konsisten dan mudah dibaca.
- Animasi transisi serta micro-interaction yang halus.
- Shared-element transition digunakan ketika meningkatkan kesinambungan navigasi.
- Tidak menggunakan gradient, blur dekoratif, glow, atau dekorasi berlebihan.
- Tidak menggunakan emoji sebagai pengganti ikon antarmuka.
- Menghindari pure white (`#FFFFFF`) dan pure black (`#000000`) sebagai warna utama permukaan aplikasi.

### 10.2 Tipografi

Typeface utama yang digunakan adalah **Plus Jakarta Sans**.

Tipografi harus memiliki hierarki yang jelas untuk judul, subjudul, isi, label, dan informasi sekunder. Ukuran, ketebalan, serta jarak antarbaris perlu disesuaikan dengan konteks komponen.

### 10.3 Appearance

Pengguna dapat memilih mode tampilan:

- `light`
- `dark`
- `system`

Mode `system` mengikuti preferensi tampilan sistem Android.

Light dan Dark menggunakan semantic color palette masing-masing. Warna latar, permukaan, teks, outline, dan elemen status harus disesuaikan agar tetap nyaman dibaca serta memiliki kontras yang memadai.

Warna permukaan utama tidak menggunakan pure white atau pure black.

### 10.4 Color Theme

Ours menyediakan dua pilihan warna tema:

| Theme | HEX |
|---|---|
| Skaya Blue | `#6A7BFF` |
| Pink | `#FE0094` |

Warna tema digunakan sebagai primary/accent color pada komponen dan interaksi yang relevan.

Warna semantic seperti teks, latar, permukaan, status, error, dan success tetap mengikuti aturan desain serta kebutuhan kontras. Pemilihan Color Theme tidak boleh membuat informasi penting sulit dibaca.

### 10.5 Personalisasi per role

Appearance dan Color Theme merupakan dua pengaturan yang independen.

Keduanya disimpan secara terpisah untuk masing-masing role:

- Sakha memiliki preferensi Appearance dan Color Theme sendiri.
- Aya memiliki preferensi Appearance dan Color Theme sendiri.
- Mengubah preferensi Sakha tidak mengubah preferensi Aya, begitu pula sebaliknya.
- Pergantian role memuat preferensi milik role yang sedang aktif.

Preferensi disimpan secara lokal pada perangkat dan disinkronkan dengan backend agar dapat digunakan lintas perangkat.

Penyimpanan lokal digunakan agar perubahan dapat langsung diterapkan tanpa harus menunggu respons server. Sinkronisasi dilakukan ketika koneksi tersedia, dengan mekanisme versioning dan penanganan konflik sesuai dokumentasi teknis.

### 10.6 Identitas dan aset visual

Logo dan ikon aplikasi Ours menggunakan konsep **Interlocking Shapes**, yaitu dua bentuk abstrak yang saling terhubung tetapi tetap mempertahankan identitas masing-masing.

Konsep ini merepresentasikan dua individu yang terhubung dalam satu ruang bersama.

Launcher icon menggunakan pendekatan Adaptive Icon Android dengan aset vector yang dibundel bersama aplikasi.

Warna ikon yang digunakan saat ini:

- Bentuk pertama: `#82A5DB`.
- Bentuk kedua: `#F29B82`.
- Background: `#FFFFFF`.

Foreground icon menggunakan skala sekitar 65% dengan titik pusat sebagai acuan penempatan agar bentuk memiliki ruang kosong yang cukup di dalam adaptive icon.

Launcher icon menggunakan identitas warna tetap dan tidak berubah otomatis ketika pengguna mengganti Color Theme aplikasi.

Ikon antarmuka lainnya menggunakan aset lokal yang konsisten dengan identitas visual Ours. Aset harus tetap tersedia secara offline dan tidak bergantung pada pemuatan ikon dari layanan eksternal.

## 11. Arsitektur Penyimpanan dan Keamanan

### 11.1 Penyimpanan

- PostgreSQL digunakan untuk data terstruktur, metadata, relasi, dan informasi operasional.
- MinIO digunakan untuk penyimpanan objek seperti foto, media percakapan, dan file lain.
- Referensi objek dan metadata media disimpan di PostgreSQL.

Data operasional seperti perangkat, sesi, Signals, notifikasi, dan riwayat aktivitas perlu disimpan dengan relasi yang jelas agar dapat dikelola dan diaudit.

### 11.2 Keamanan

Prinsip keamanan yang direncanakan:

- Seluruh komunikasi backend menggunakan HTTPS.
- Backend melakukan autentikasi dan otorisasi pada setiap endpoint sesuai kebutuhan.
- Akses data dibatasi berdasarkan identitas, role, perangkat, dan kepemilikan resource.
- Token autentikasi perangkat dipisahkan dari identitas Google.
- Sesi Sakha dan Aya dipisahkan meskipun menggunakan akun Google yang sama.
- Pencabutan perangkat harus berlaku di sisi server.
- Media privat tidak dibuka melalui URL publik tanpa kontrol akses.
- Akses media dapat menggunakan mekanisme akses terkontrol atau signed URL yang sesuai.
- Arsip percakapan, foto, dan data lokasi diperlakukan sebagai data privat.
- Akses lokasi mengikuti izin dan kontrol privasi Android.
- Akses administrasi server dibatasi untuk pihak yang berwenang.

Detail implementasi token, manajemen sesi, enkripsi data, kebijakan retensi, dan mekanisme akses media dijelaskan lebih lanjut pada dokumentasi teknis.

## 12. Ruang Lingkup Ours v0.1

Versi awal Ours dibatasi pada fondasi aplikasi dan autentikasi. Fitur lanjutan tidak menjadi persyaratan rilis v0.1.

Ruang lingkup v0.1:

1. Google Login.
2. Validasi Google Account melalui allowlist.
3. Registrasi perangkat.
4. Penetapan `owner_role` perangkat.
5. Dukungan sesi terpisah untuk role Sakha dan Aya.
6. Validasi batas perangkat.
7. Home dummy dengan sapaan sederhana “Selamat Datang”.
8. Pemeriksaan pembaruan aplikasi.

Fitur Our Chats, Our Memories, Signals, Notification Center, Whereabouts, Music, Games, personalisasi tema, dan status realtime dikembangkan pada tahap berikutnya setelah fondasi aplikasi siap.

## 13. Arah Pengembangan

Ours tidak dibatasi pada fitur yang tercantum dalam ruang lingkup awal. Pengembangan dapat bertambah mengikuti kebutuhan Sakha dan Aya, hasil evaluasi, serta kemungkinan teknis.

Untuk menjaga kejelasan dokumentasi, setiap fitur atau gagasan dapat diberi status:

| Status | Keterangan |
|---|---|
| Proposed | Ide atau usulan yang sedang dipertimbangkan. |
| Exploring | Sedang dieksplorasi dari sisi kebutuhan atau teknis. |
| Planned | Telah direncanakan untuk dikembangkan, tetapi belum dikerjakan. |
| In Development | Sedang diimplementasikan. |
| Implemented | Sudah diimplementasikan. |
| Deferred | Ditunda untuk waktu yang belum ditentukan. |
| Cancelled | Tidak dilanjutkan. |

Status fitur perlu diperbarui seiring perubahan keputusan proyek. Keberadaan fitur dalam dokumen overview tidak otomatis berarti fitur tersebut sudah tersedia atau termasuk dalam versi v0.1.

## 14. Dokumentasi Teknis

Dokumen ini menjadi gambaran umum proyek. Pembahasan teknis yang lebih rinci dapat dipisahkan ke dokumen berikut ketika kebutuhan dan desainnya sudah cukup matang:

- `architecture/OURS-ARCHITECTURE.md` — arsitektur aplikasi dan backend.
- `features/OURS-CHAT.md` — antarmuka percakapan, daftar pesan, media, dan Starred Messages.
- `features/OURS-CHAT-IMPORT.md` — format arsip, parser, normalisasi, deduplikasi, dan proses impor.
- `features/OURS-MEMORIES.md` — pengelolaan momen dan media.
- `features/OURS-SIGNALS.md` — mekanisme sinyal dan notifikasi Signals.
- `features/OURS-WHEREABOUTS.md` — permintaan lokasi, peta, dan riwayat.
- `features/OURS-MUSIC.md` — pemutar musik, katalog, metadata, download, dan playlist.
- `features/OURS-GAMES.md` — permainan, aset, rendering, dan multiplayer.
- `features/OURS-UI-UX.md` — rancangan antarmuka, interaksi, animasi, dan design direction.
- `technical/OURS-DATA-MODEL.md` — rancangan struktur data.
- `technical/OURS-API.md` — rancangan endpoint API.
- `technical/OURS-SECURITY.md` — autentikasi, otorisasi, sesi, dan perlindungan data.

Dokumen tambahan dibuat ketika diperlukan. Tidak semua dokumen harus tersedia sejak tahap awal.

---

## Catatan Pemeliharaan Dokumen

`OURS-PROJECT-OVERVIEW.md` merupakan dokumen gambaran umum yang dapat diperbarui ketika keputusan produk berubah atau arah pengembangan bertambah.

Perubahan pada dokumen ini sebaiknya mencerminkan keputusan yang benar-benar telah dibahas. Hal yang belum diputuskan tetap ditandai sebagai belum ditentukan dan tidak diasumsikan sebagai keputusan final.
