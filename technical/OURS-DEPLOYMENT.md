# OURS — Deployment & Operations

> Dokumen panduan deployment dan operasional sistem Ours.  
> Status dokumen: Active — rancangan awal  
> Status proyek: Perencanaan dan pengembangan bertahap  
> Platform backend: Linux server  
> API: Node.js + Fastify

---

## 1. Tujuan dan Ruang Lingkup

Dokumen ini menjelaskan rancangan deployment, konfigurasi lingkungan, pengelolaan layanan, keamanan operasional, pemeliharaan, backup, pemulihan, dan proses pembaruan sistem Ours.

Dokumen ini menjadi acuan ketika backend mulai dipersiapkan untuk dijalankan pada lingkungan server.

Dokumen ini membedakan:

- **Confirmed:** keputusan yang sudah ditetapkan dalam dokumentasi proyek.
- **Recommendation:** praktik teknis yang direkomendasikan untuk diterapkan.
- **TBD:** detail yang belum diputuskan dan membutuhkan evaluasi lebih lanjut.

Dokumen ini tidak menetapkan provider hosting, spesifikasi server, alamat IP, port publik, atau infrastruktur produksi tertentu sebelum keputusan tersebut dibuat.

## 2. Gambaran Infrastruktur

### 2.1 Komponen Layanan

Komponen backend Ours yang direncanakan:

| Komponen | Teknologi | Tanggung Jawab |
|---|---|---|
| API Backend | Node.js + Fastify | API, autentikasi, otorisasi, dan business logic. |
| Database | PostgreSQL | Penyimpanan data terstruktur dan relasional. |
| Object Storage | MinIO | Penyimpanan media dan file privat. |
| Push Notification | Firebase Cloud Messaging | Pengiriman push notification. |
| Realtime | WebSocket / Socket.IO | Koneksi dan event realtime. |
| Reverse Proxy | TBD | Terminasi HTTPS dan penerusan request ke layanan internal. |
| Android Client | Kotlin + Jetpack Compose | Aplikasi yang digunakan Sakha dan Aya. |

Backend merupakan pusat validasi akses dan pengelolaan data bersama. Android client tidak boleh memiliki akses langsung ke database maupun kredensial internal layanan.

### 2.2 Pemisahan Komponen

**Recommendation:**

- API Backend, PostgreSQL, dan MinIO dijalankan sebagai layanan yang terpisah secara logis.
- Database dan object storage tidak diekspos langsung ke internet.
- Komunikasi antarlayanan menggunakan jaringan internal yang dibatasi.
- Reverse proxy menjadi pintu masuk HTTP/HTTPS dari luar.
- Akses administratif server dibatasi untuk administrator yang berwenang.

Metode deployment, penggunaan container, dan topologi jaringan final masih TBD.

### 2.3 Domain dan Endpoint

Base URL API yang telah ditetapkan:

`https://api.skaya.id`

Base path:

`/api/v1/ours/`

Seluruh komunikasi API menggunakan HTTPS.

Detail domain untuk dashboard administrasi, endpoint monitoring, object storage, dan layanan internal belum ditentukan.

## 3. Lingkungan Deployment

Ours dapat menggunakan pemisahan lingkungan berikut:

| Lingkungan | Tujuan | Status |
|---|---|---|
| Local | Pengembangan pada perangkat developer. | Direncanakan |
| Development | Pengujian integrasi selama pengembangan. | TBD |
| Staging | Validasi sebelum perubahan diterapkan ke produksi. | TBD |
| Production | Menjalankan layanan yang digunakan aplikasi sebenarnya. | TBD |

Pemisahan lingkungan bertujuan mengurangi risiko perubahan yang belum diuji memengaruhi data dan layanan produksi.

Ketentuan:

1. Konfigurasi setiap lingkungan harus dipisahkan.
2. Kredensial dan secret tidak boleh digunakan bersama secara sembarangan.
3. Database development dan staging tidak boleh menggunakan database produksi.
4. Data privat produksi tidak boleh disalin ke lingkungan pengujian tanpa perlindungan dan otorisasi yang sesuai.
5. Perubahan yang akan diterapkan ke produksi harus melalui proses validasi terlebih dahulu.

Jumlah lingkungan dan mekanisme pengelolaannya masih TBD.

## 4. Konfigurasi dan Secrets Management

Konfigurasi layanan harus dipisahkan dari source code.

Informasi konfigurasi dapat mencakup:

- Database connection string.
- Kredensial PostgreSQL.
- Konfigurasi MinIO.
- Secret signing key untuk token.
- Konfigurasi Firebase Admin SDK.
- Konfigurasi reverse proxy.
- Pengaturan lingkungan aplikasi.
- Kredensial layanan eksternal lainnya.

### 4.1 Ketentuan Secrets

1. Secret tidak boleh ditulis langsung ke source code.
2. Secret tidak boleh dimasukkan ke repository Git.
3. File konfigurasi yang mengandung secret harus memiliki permission terbatas.
4. Secret tidak boleh dicetak ke log.
5. Akses secret hanya diberikan kepada layanan atau administrator yang membutuhkannya.
6. Secret produksi harus dipisahkan dari secret development.
7. Rotasi secret harus dilakukan melalui prosedur yang terkontrol.
8. Backup secret harus dilindungi dan tidak disimpan bersama backup biasa tanpa enkripsi.

**Recommendation:** Gunakan environment variables atau mekanisme secrets management yang sesuai dengan lingkungan deployment. Untuk sistem yang lebih matang, pertimbangkan secret manager khusus.

Lokasi penyimpanan secret, mekanisme rotasi, dan prosedur recovery masih TBD.

## 5. Deployment Backend

### 5.1 Persiapan

Sebelum deployment, pastikan:

- Source code berasal dari repository dan revision yang benar.
- Versi Node.js sesuai dengan kebutuhan proyek.
- Dependency terpasang berdasarkan lockfile.
- Konfigurasi lingkungan tersedia.
- Koneksi database telah disiapkan.
- Object storage tersedia apabila dibutuhkan.
- Reverse proxy dan HTTPS telah dikonfigurasi.
- Proses migrasi database telah diperiksa.
- Health check layanan dapat digunakan.

Versi runtime Node.js, package manager, dan strategi build final masih TBD.

### 5.2 Proses Deployment

Alur deployment yang direkomendasikan:

1. Tentukan revision source code yang akan dirilis.
2. Ambil source code dari repository.
3. Pasang dependency sesuai lockfile.
4. Jalankan pemeriksaan kualitas dan pengujian.
5. Siapkan konfigurasi layanan.
6. Periksa kompatibilitas perubahan database.
7. Jalankan migrasi yang diperlukan.
8. Build aplikasi apabila proses build dibutuhkan.
9. Jalankan atau perbarui layanan backend.
10. Periksa health check dan log.
11. Lakukan smoke test terhadap endpoint penting.
12. Pastikan layanan dapat diakses melalui HTTPS.

Deployment tidak boleh dianggap berhasil hanya karena proses build atau restart selesai. Kondisi layanan setelah deployment tetap harus diverifikasi.

### 5.3 Process Management

Backend harus dijalankan sebagai layanan yang dapat dikelola dan dipantau.

**Recommendation:**

- Gunakan process manager atau service manager Linux.
- Pastikan layanan dapat dimulai kembali setelah server reboot.
- Atur restart policy untuk menangani proses yang berhenti secara tidak terduga.
- Jalankan proses dengan user sistem non-root.
- Pisahkan hak akses proses backend dari hak administratif server.

Rancangan arsitektur proyek menetapkan penggunaan user sistem non-root bernama `ours` untuk layanan Linux.

Pilihan process manager dan konfigurasi final masih TBD.

### 5.3.1 Background Worker Service

Background worker dijalankan sebagai layanan terpisah dari HTTP API agar pemrosesan pekerjaan tidak bergantung pada lifecycle request API.

Ketentuan:

- Worker menggunakan source code dan konfigurasi backend yang sesuai dengan revision deployment.
- Worker dijalankan menggunakan user sistem non-root `ours`.
- Worker dapat dimulai kembali setelah server reboot.
- Worker memiliki restart policy untuk menangani proses yang berhenti secara tidak terduga.
- Worker menggunakan PostgreSQL untuk mengambil dan memperbarui pekerjaan.
- Worker tidak boleh mengakses pekerjaan tanpa mekanisme claim dan ownership yang valid.
- Jumlah instance worker dapat disesuaikan berdasarkan kebutuhan pemrosesan.
- Beberapa instance harus aman berjalan bersamaan dengan mekanisme locking dan lease.
- Penghentian worker harus memperhatikan pekerjaan yang sedang berjalan.
- Pekerjaan yang tidak selesai harus dapat dipulihkan oleh worker lain setelah lease kedaluwarsa.

API dan worker dapat menggunakan repository aplikasi yang sama, tetapi lifecycle proses, konfigurasi operasional, dan pemantauannya dipisahkan.

Nama service, command startup, jumlah instance, dan konfigurasi process manager ditentukan ketika deployment mulai diimplementasikan.

### 5.4 Containerization

Docker atau teknologi container sejenis dapat dipertimbangkan untuk mengisolasi layanan dan menyederhanakan proses deployment.

Namun, penggunaan container belum ditetapkan sebagai keputusan final.

Jika container digunakan:

- Gunakan image yang versinya jelas.
- Hindari penggunaan tag `latest` untuk deployment produksi.
- Jangan menyimpan secret di dalam image.
- Gunakan persistent volume untuk data yang harus bertahan.
- Batasi hak akses container.
- Pisahkan jaringan internal layanan.
- Sediakan prosedur pembaruan dan rollback image.

Orchestration seperti Kubernetes tidak menjadi persyaratan awal dan belum ditentukan.

## 6. Database Management

PostgreSQL merupakan sumber kebenaran untuk data terstruktur Ours.

### 6.1 Migrasi Database

Setiap perubahan skema database harus dikelola melalui migration.

Ketentuan:

1. Perubahan skema harus tercatat dan dapat ditelusuri.
2. Migration harus diuji sebelum diterapkan ke produksi.
3. Perubahan yang berisiko merusak data harus memiliki rencana pemulihan.
4. Deployment backend harus mempertimbangkan kompatibilitas antara versi aplikasi dan skema database.
5. Migration tidak boleh dijalankan secara bersamaan oleh beberapa proses deployment tanpa mekanisme koordinasi.
6. Migration yang telah diterapkan tidak boleh dianggap dapat dibatalkan secara otomatis.

Strategi migration tool, penamaan migration, dan kebijakan rollback masih TBD.

### 6.2 Database Access

- Database hanya dapat diakses oleh layanan yang memiliki otorisasi.
- Akses administratif menggunakan kredensial terpisah.
- Aplikasi Android tidak memperoleh kredensial PostgreSQL.
- Koneksi database menggunakan konfigurasi dan kredensial yang sesuai.
- Hak akses database diberikan berdasarkan kebutuhan layanan.
- Aktivitas administratif yang relevan harus dapat diaudit.

### 6.3 Backup Database

**Recommendation:**

- Buat backup PostgreSQL secara berkala.
- Simpan backup di lokasi yang terpisah dari server produksi.
- Lindungi backup menggunakan enkripsi.
- Batasi akses terhadap file backup.
- Terapkan kebijakan retensi.
- Lakukan pengujian restore secara berkala.

Frekuensi backup, retensi, lokasi penyimpanan, dan target pemulihan masih TBD.

## 7. Object Storage Management

MinIO digunakan untuk menyimpan objek privat seperti foto kenangan dan media arsip percakapan.

### 7.1 Ketentuan Operasional

1. Bucket privat secara default.
2. Akses objek harus melalui kontrol backend atau mekanisme akses sementara yang dibatasi.
3. Kredensial MinIO tidak boleh ditanam di APK.
4. Akses administratif MinIO harus dibatasi.
5. Metadata objek harus konsisten dengan referensi yang tersimpan di PostgreSQL.
6. Penghapusan atau pemindahan objek harus mempertimbangkan relasi metadata dan kebutuhan pemulihan.

### 7.2 Backup Object Storage

Backup object storage harus mempertimbangkan:

- Isi objek.
- Struktur bucket.
- Metadata dan konfigurasi yang diperlukan.
- Konsistensi dengan referensi objek di PostgreSQL.
- Perlindungan backup dan akses administratif.

**Recommendation:** Gunakan strategi backup yang memastikan objek dan metadata dapat dipulihkan secara konsisten.

Metode replikasi, snapshot, frekuensi backup, dan retensi masih TBD.

## 8. Reverse Proxy, HTTPS, dan Network Exposure

Seluruh akses API publik harus menggunakan HTTPS.

Reverse proxy direncanakan menjadi lapisan penerima request dari internet dan meneruskannya ke backend melalui jaringan yang dibatasi.

### 8.1 Ketentuan Reverse Proxy

- Meneruskan request ke layanan backend yang sesuai.
- Menangani terminasi TLS.
- Meneruskan header yang diperlukan secara aman.
- Memiliki batas ukuran request yang sesuai dengan kebutuhan upload.
- Memiliki timeout yang mempertimbangkan request API dan koneksi realtime.
- Tidak mengekspos layanan internal yang tidak diperlukan.
- Mempertahankan dukungan WebSocket apabila digunakan.

Pilihan reverse proxy, konfigurasi TLS, dan batas request masih TBD.

### 8.2 Network Exposure

Layanan yang tidak memerlukan akses publik sebaiknya hanya tersedia melalui jaringan internal.

Contohnya:

- PostgreSQL.
- MinIO internal endpoint.
- Dashboard administrasi.
- Monitoring internal.
- Layanan pendukung lainnya.

Akses SSH dan administrasi server harus dibatasi menggunakan mekanisme autentikasi dan kontrol jaringan yang sesuai.

Port publik final belum ditentukan.

## 9. Logging dan Monitoring

Sistem harus memiliki observability yang cukup untuk mendeteksi gangguan dan membantu diagnosis.

### 9.1 Logging

Log backend dapat mencatat:

- Waktu kejadian.
- Tingkat log.
- Komponen atau layanan.
- Request ID atau correlation ID.
- Kategori error.
- Status operasi.
- Event keamanan yang relevan.
- Informasi diagnosis yang tidak bersifat rahasia.

Log tidak boleh memuat:

- Access token atau refresh token.
- Password dan secret.
- Private key.
- Kredensial database atau object storage.
- Isi privat percakapan.
- Koordinat lokasi atau data sensitif lain yang tidak diperlukan untuk diagnosis.

Data yang dicatat harus mengikuti prinsip minimisasi data.

### 9.2 Monitoring

Komponen yang perlu dipantau:

- Ketersediaan API.
- Status PostgreSQL.
- Status MinIO.
- Penggunaan CPU dan RAM.
- Penggunaan disk.
- Ruang penyimpanan yang tersisa.
- Kegagalan request.
- Error aplikasi.
- Koneksi realtime.
- Kegagalan pengiriman push notification apabila metrik tersedia.

Monitoring background worker perlu mencakup:

- Status dan jumlah instance worker aktif.
- Jumlah pekerjaan yang menunggu diproses.
- Umur pekerjaan tertua yang belum selesai.
- Jumlah pekerjaan yang sedang diproses.
- Jumlah lease yang kedaluwarsa.
- Jumlah pekerjaan yang berhasil, gagal, dan dijadwalkan ulang.
- Durasi pemrosesan pekerjaan.
- Jumlah retry dan kegagalan permanen.
- Jumlah Chat Import yang tertahan atau gagal diselesaikan.

### 9.3 Health Check

Backend sebaiknya menyediakan pemeriksaan kesehatan layanan.

Pemeriksaan dapat membedakan:

- **Liveness:** proses aplikasi masih berjalan.
- **Readiness:** layanan siap menerima request.
- **Dependency health:** kondisi dependency penting seperti PostgreSQL dan MinIO.

Endpoint health check tidak boleh membocorkan konfigurasi internal, secret, atau informasi infrastruktur yang sensitif.

Format endpoint, metrik, dashboard, dan sistem alert masih TBD.

## 10. Android Release dan Distribution

Ours direncanakan didistribusikan sebagai APK privat dengan mekanisme pemeriksaan pembaruan sendiri.

### 10.1 Build Release

Sebelum APK dirilis:

1. Pastikan source code berasal dari revision yang benar.
2. Jalankan build release.
3. Jalankan pemeriksaan dan pengujian yang relevan.
4. Pastikan application ID dan versioning sesuai.
5. Pastikan APK ditandatangani menggunakan signing key yang benar.
6. Verifikasi integritas artefak hasil build.
7. Siapkan informasi versi untuk mekanisme pemeriksaan update.

### 10.2 Signing Key

- Seluruh versi aplikasi harus menggunakan signing key yang sama agar dapat dipasang sebagai pembaruan aplikasi yang sama.
- Signing key tidak boleh disimpan di repository.
- Akses signing key harus dibatasi.
- Backup signing key harus dilindungi dengan aman.
- Kehilangan signing key dapat menghambat penerbitan pembaruan yang kompatibel dengan instalasi sebelumnya.

### 10.3 Distribusi Update

Alur pembaruan mengikuti rancangan pada dokumen Architecture dan API:

1. Android memeriksa informasi versi terbaru.
2. Backend memberikan informasi versi yang tersedia.
3. Aplikasi menampilkan informasi pembaruan.
4. Pengguna memilih untuk memperbarui.
5. APK diunduh.
6. Android Package Installer menangani proses pemasangan.
7. Pengguna mengonfirmasi pemasangan.

Pembaruan tidak dilakukan secara diam-diam.

Lokasi penyimpanan APK, format manifest, mekanisme verifikasi integritas, dan proses publikasi masih TBD.

## 11. Backup, Recovery, dan Disaster Recovery

Ours harus memiliki prosedur pemulihan untuk menghadapi kerusakan server, kehilangan data, kegagalan storage, atau kesalahan operasional.

### 11.1 Data yang Perlu Dilindungi

- PostgreSQL.
- Objek pada MinIO.
- Konfigurasi layanan.
- Secret dan signing key yang diperlukan untuk pemulihan.
- Artefak rilis aplikasi yang masih dibutuhkan.
- Dokumentasi operasional.

### 11.2 Recovery

Prosedur pemulihan secara umum:

1. Identifikasi sumber gangguan.
2. Amankan lingkungan dan cegah kerusakan lanjutan.
3. Siapkan server atau lingkungan pemulihan.
4. Pulihkan konfigurasi dan secret yang diperlukan.
5. Pulihkan PostgreSQL dari backup yang valid.
6. Pulihkan objek MinIO dan konfigurasi bucket.
7. Verifikasi konsistensi metadata dan objek.
8. Jalankan layanan backend.
9. Periksa health check dan integrasi dependency.
10. Lakukan smoke test.
11. Pulihkan akses layanan secara bertahap.
12. Dokumentasikan kejadian dan tindakan pemulihan.

Pemulihan harus mempertimbangkan konsistensi antara database dan object storage. Memulihkan salah satunya tanpa mempertimbangkan yang lain dapat menghasilkan referensi objek yang tidak tersedia atau objek tanpa metadata.

### 11.3 Recovery Objectives

Target berikut masih perlu ditentukan:

- **RPO (Recovery Point Objective):** batas kehilangan data yang dapat diterima.
- **RTO (Recovery Time Objective):** target waktu pemulihan layanan.
- Frekuensi backup.
- Masa retensi backup.
- Lokasi penyimpanan backup.
- Jadwal pengujian restore.

Backup yang belum pernah diuji restore tidak boleh dianggap sebagai mekanisme pemulihan yang telah terbukti.

## 12. Update, Rollback, dan Maintenance

### 12.1 Update Backend

Setiap pembaruan backend harus memperhatikan:

- Kompatibilitas API.
- Kompatibilitas skema database.
- Perubahan konfigurasi.
- Dampak terhadap sesi aktif.
- Dampak terhadap koneksi realtime.
- Dampak terhadap proses upload dan download.
- Kebutuhan restart layanan.

### 12.2 Rollback

Rollback dilakukan ketika deployment menyebabkan gangguan yang tidak dapat diterima atau menghasilkan perilaku yang tidak sesuai.

Sebelum rollback:

1. Identifikasi versi terakhir yang diketahui berjalan dengan baik.
2. Periksa apakah perubahan database kompatibel dengan versi sebelumnya.
3. Periksa apakah perubahan data sudah terjadi.
4. Tentukan apakah rollback aplikasi cukup atau diperlukan prosedur pemulihan database.
5. Jalankan rollback sesuai prosedur yang telah diuji.
6. Verifikasi layanan setelah rollback.

Rollback kode tidak otomatis membatalkan perubahan database atau mengembalikan data yang telah berubah.

### 12.3 Maintenance

Aktivitas pemeliharaan dapat mencakup:

- Pembaruan dependency.
- Pembaruan sistem operasi.
- Pemeriksaan kapasitas disk.
- Pemeriksaan backup.
- Pengujian restore.
- Pemeriksaan log dan error.
- Rotasi secret.
- Pemeriksaan sertifikat TLS.
- Evaluasi keamanan layanan.
- Penghapusan artefak atau data sementara sesuai kebijakan retensi.

Jadwal maintenance dan prosedur pemberitahuan gangguan masih TBD.

## 13. Incident Handling

Gangguan operasional harus ditangani secara terstruktur.

Alur penanganan:

1. Deteksi dan identifikasi gangguan.
2. Tentukan komponen yang terdampak.
3. Evaluasi dampak terhadap data dan pengguna.
4. Batasi dampak apabila diperlukan.
5. Pulihkan layanan atau lakukan mitigasi.
6. Verifikasi kondisi setelah pemulihan.
7. Catat penyebab, dampak, dan tindakan perbaikan.
8. Evaluasi pencegahan agar kejadian serupa tidak terulang.

Insiden keamanan harus ditangani dengan prioritas terhadap perlindungan kredensial, data privat, sesi, perangkat, dan integritas sistem.

## 14. Access Control Operasional

Akses administrasi server harus dibatasi berdasarkan kebutuhan.

Ketentuan:

- Layanan aplikasi berjalan menggunakan user sistem non-root bernama `ours`.
- Aktivitas yang memerlukan hak istimewa menggunakan mekanisme privilege yang dibatasi.
- Kredensial administrator tidak digunakan oleh proses aplikasi.
- Akses database dan MinIO dipisahkan berdasarkan tanggung jawab layanan.
- Akses SSH dibatasi untuk administrator yang berwenang.
- Perubahan konfigurasi dan aktivitas administratif penting perlu dapat ditelusuri.
- Dashboard administrasi, jika dikembangkan, harus memiliki autentikasi dan otorisasi khusus.

Prosedur pembuatan akun administrator, metode SSH authentication, dan pembagian hak akses lebih lanjut masih TBD.

## 15. Keputusan yang Belum Ditentukan

Hal-hal berikut memerlukan keputusan sebelum deployment produksi:

| Area | Detail yang Belum Ditentukan |
|---|---|
| Hosting | Provider, lokasi server, dan spesifikasi infrastruktur. |
| Deployment | Bare metal, VM, Docker, atau pendekatan lainnya. |
| Environments | Jumlah dan pemisahan lingkungan. |
| CI/CD | Platform dan proses otomatisasi deployment. |
| Runtime | Versi Node.js dan package manager. |
| Process Management | Process manager atau service manager. |
| Reverse Proxy | Teknologi dan konfigurasi final. |
| Database | Versi PostgreSQL dan strategi migration. |
| Object Storage | Konfigurasi MinIO dan strategi backup. |
| Secrets | Mekanisme penyimpanan, rotasi, dan recovery. |
| Monitoring | Platform monitoring, logging, dan alerting. |
| Backup | Frekuensi, retensi, lokasi, dan enkripsi. |
| Recovery | RPO, RTO, dan prosedur restore final. |
| Android Release | Build pipeline, distribusi APK, dan manifest update. |
| Maintenance | Jadwal dan prosedur pemeliharaan. |

## 16. Dokumen Terkait

- `OURS-PROJECT-OVERVIEW.md` — gambaran umum proyek Ours.
- `architecture/OURS-ARCHITECTURE.md` — arsitektur sistem dan pembagian tanggung jawab komponen.
- `technical/OURS-API.md` — kontrak komunikasi Android dan backend.
- `technical/OURS-DATA-MODEL.md` — struktur data dan relasi database.
- `technical/OURS-SECURITY.md` — autentikasi, otorisasi, sesi, dan perlindungan data.
- `technical/OURS-ANDROID.md` — implementasi teknis aplikasi Android.

---

## Catatan Pemeliharaan Dokumen

Dokumen ini merupakan pedoman deployment dan operasional yang berkembang mengikuti kesiapan infrastruktur Ours.

Detail yang belum diputuskan harus tetap ditandai sebagai TBD. Rekomendasi teknis tidak otomatis menjadi keputusan final sebelum dievaluasi dan disepakati.
