# OURS — Our Memories

> Dokumen spesifikasi fitur Our Memories.  
> Status dokumen: Active — rancangan awal  
> Status fitur: Planned  
> Platform: Android  
> Backend: Node.js + Fastify

---

## 1. Tujuan dan Ruang Lingkup

Our Memories merupakan fitur untuk menyimpan dan melihat kembali momen penting yang dibuat secara manual oleh pengguna.

Fitur ini dirancang sebagai ruang dokumentasi kenangan Sakha dan Aya di dalam Ours. Setiap momen dapat memuat informasi berupa judul, tanggal, catatan, dan satu atau lebih foto.

Our Memories bukan sistem pencadangan galeri otomatis. Momen hanya dibuat melalui tindakan pengguna.

Dokumen ini menjelaskan perilaku fitur, struktur informasi, pengelolaan foto, interaksi pengguna, integrasi backend, serta ketentuan keamanan.

Detail yang belum diputuskan ditandai sebagai **TBD (To Be Determined)**.

## 2. Konsep dan Prinsip

### 2.1 Konsep Utama

Setiap momen merupakan satu entri kenangan yang dapat berisi:

- Judul momen.
- Tanggal momen.
- Catatan atau deskripsi.
- Satu atau lebih foto.

Contoh momen:

| Informasi | Contoh |
|---|---|
| Judul | Hari Pertama Bertemu |
| Tanggal | 15 Agustus 2025 |
| Catatan | Hari ketika hubungan kami dimulai. |
| Foto | Satu atau beberapa foto terkait momen. |

Tanggal momen merupakan tanggal kejadian yang ditampilkan kepada pengguna, bukan otomatis tanggal ketika record dibuat.

### 2.2 Prinsip Pengembangan

1. **Manual by default:** momen dibuat melalui tindakan eksplisit pengguna.
2. **Personal and meaningful:** informasi momen dapat disimpan sebagai kenangan, bukan sekadar kumpulan file.
3. **Media separated:** metadata momen dan file foto disimpan pada sistem penyimpanan yang berbeda.
4. **Backend-authoritative:** backend memvalidasi akses dan perubahan data.
5. **Recoverable:** kegagalan jaringan atau upload tidak boleh membuat aplikasi menampilkan data seolah-olah sudah tersimpan.
6. **Private by default:** foto dan informasi momen tidak boleh tersedia melalui akses publik tanpa otorisasi.

## 3. Struktur Informasi Momen

### 3.1 Informasi Utama

| Field | Keterangan |
|---|---|
| `title` | Judul momen. |
| `memory_date` | Tanggal kejadian atau tanggal momen. |
| `note` | Catatan atau deskripsi tambahan. |
| `created_by_role` | Role yang membuat momen (`sakha` atau `aya`). |
| `created_at` | Waktu record dibuat. |
| `updated_at` | Waktu terakhir record diperbarui. |
| `status` | Status pengelolaan momen. |

`created_by_role` merupakan metadata konteks pembuatan. Field tersebut tidak membuktikan identitas fisik orang yang sedang memegang perangkat.

### 3.2 Judul

Judul digunakan untuk mengidentifikasi momen.

Ketentuan:

- Judul ditampilkan pada kartu dan halaman detail.
- Judul wajib diisi sebelum momen disimpan.
- Judul harus divalidasi backend.
- Batas panjang judul masih TBD.

### 3.3 Tanggal

Tanggal momen menunjukkan kapan kejadian berlangsung.

Ketentuan:

- Tanggal dapat ditentukan oleh pengguna.
- Tanggal momen tidak harus sama dengan tanggal pembuatan record.
- Tanggal ditampilkan pada kartu dan halaman detail.
- Format penyimpanan dan aturan zona waktu perlu konsisten antara Android dan backend.

Aturan tanggal minimum, maksimum, dan format input masih TBD.

### 3.4 Catatan

Catatan merupakan informasi tambahan yang dapat menjelaskan konteks sebuah momen.

Ketentuan:

- Catatan bersifat opsional.
- Catatan ditampilkan pada kartu dan halaman detail sesuai kebutuhan layout.
- Konten teks harus diperlakukan sebagai data, bukan instruksi yang dapat dieksekusi.
- Batas panjang catatan masih TBD.

### 3.5 Foto

Satu momen dapat memiliki satu atau lebih foto.

Foto digunakan untuk memberikan konteks visual terhadap momen yang disimpan.

Ketentuan:

- Pengguna dapat menambahkan foto ketika membuat atau mengelola momen.
- Foto dapat ditampilkan dalam urutan tertentu.
- Salah satu foto dapat ditandai sebagai cover.
- Foto disimpan pada MinIO.
- Metadata dan relasi foto disimpan di PostgreSQL.

Jumlah maksimum foto per momen, ukuran maksimum, dan format yang didukung masih TBD.

## 4. Tampilan dan Navigasi

Our Memories dapat diakses melalui bagian Our Memories pada halaman Home.

Fitur ini memiliki dua pendekatan tampilan utama.

### 4.1 Timeline / Kartu

Tampilan utama dirancang untuk menampilkan kumpulan momen dalam bentuk timeline atau kartu.

Informasi yang dapat ditampilkan:

1. Judul momen.
2. Tanggal momen.
3. Foto cover.
4. Catatan atau ringkasan catatan.

Tampilan harus memudahkan pengguna mengenali momen tanpa perlu membuka setiap detail.

Urutan default daftar momen, apakah berdasarkan tanggal kejadian atau waktu pembuatan, masih TBD.

### 4.2 Detail Momen

Ketika pengguna membuka sebuah kartu, aplikasi menampilkan detail momen.

Informasi yang ditampilkan:

- Judul.
- Tanggal.
- Foto.
- Catatan.

Jika sebuah momen memiliki beberapa foto, aplikasi menampilkan seluruh foto sesuai urutan yang tersimpan.

Perilaku galeri foto, pembesaran gambar, dan navigasi antarfoto masih TBD.

### 4.3 Navigasi

Alur navigasi konseptual:

1. Pengguna membuka Home.
2. Pengguna memilih Our Memories.
3. Aplikasi menampilkan daftar momen.
4. Pengguna memilih salah satu momen.
5. Aplikasi menampilkan detail momen.
6. Pengguna dapat kembali ke daftar momen.

Tindakan pembuatan dan pengelolaan momen tersedia dari area Our Memories. Penempatan tombol dan detail interaksi visual ditentukan pada implementasi UI/UX.

## 5. Pembuatan Momen

Pengguna dapat membuat momen baru secara manual.

Alur konseptual:

1. Pengguna membuka Our Memories.
2. Pengguna memilih tindakan tambah momen.
3. Aplikasi menampilkan formulir pembuatan momen.
4. Pengguna mengisi judul.
5. Pengguna menentukan tanggal momen.
6. Pengguna dapat menambahkan catatan.
7. Pengguna memilih satu atau lebih foto jika diperlukan.
8. Aplikasi mengirim data dan foto ke backend.
9. Backend memvalidasi input serta menyimpan metadata dan relasi media.
10. Aplikasi menampilkan momen setelah proses penyimpanan berhasil.

Validasi akhir dan status keberhasilan harus berasal dari backend.

### 5.1 Pemilihan Foto

Foto dipilih melalui mekanisme pemilihan media Android yang sesuai.

Ketentuan:

- Pengguna memilih foto secara eksplisit.
- Aplikasi tidak memindai atau mengunggah seluruh galeri secara otomatis.
- Foto yang dipilih harus diperiksa sebelum upload.
- Aplikasi menampilkan informasi foto yang dipilih sebelum momen disimpan.
- Kegagalan upload harus dapat diketahui pengguna.

Penggunaan Android Photo Picker atau mekanisme pemilihan media lain ditentukan pada implementasi Android.

### 5.2 Upload Foto

Upload foto dapat dilakukan melalui API media yang telah disediakan.

Alur konseptual:

1. Android mengirim file ke backend.
2. Backend memvalidasi file.
3. Backend menyimpan objek ke MinIO.
4. Backend membuat atau memperbarui metadata media di PostgreSQL.
5. Backend mengembalikan referensi media.
6. Referensi media dihubungkan dengan momen melalui `memory_photos`.

Momen tidak boleh dianggap berhasil tersimpan apabila operasi yang diwajibkan belum selesai.

Jika upload sebagian berhasil tetapi proses pembuatan momen gagal, sistem harus memiliki mekanisme untuk menangani objek media yang belum terhubung ke resource.

Detail transaksi, retry, dan cleanup media yatim masih TBD.

## 6. Pengelolaan Momen

### 6.1 Edit Momen

Pengguna dapat mengubah informasi momen yang telah dibuat.

Informasi yang dapat diperbarui:

- Judul.
- Tanggal.
- Catatan.
- Foto yang terhubung.

Backend harus memvalidasi kepemilikan dan otorisasi resource sebelum menerima perubahan.

Aturan konflik ketika momen yang sama diperbarui dari beberapa perangkat masih TBD.

### 6.2 Pengelolaan Foto

Pengelolaan foto mencakup:

- Menambahkan foto.
- Mengatur urutan foto.
- Menentukan foto cover.
- Menghapus relasi foto dari momen.

Perubahan relasi foto tidak otomatis menghapus objek fisik dari MinIO apabila objek tersebut masih digunakan oleh resource lain.

Aturan penghapusan objek media yang tidak lagi memiliki referensi harus mengikuti mekanisme lifecycle media.

### 6.3 Arsip dan Penghapusan

Data Model telah menyediakan status konseptual:

- `active`
- `archived`
- `deleted`

Namun, perilaku antarmuka dan kebijakan pengelolaan masing-masing status belum ditetapkan secara final.

Hal yang masih perlu diputuskan:

- Apakah momen yang diarsipkan tetap ditampilkan pada daftar utama.
- Apakah momen yang dihapus dapat dipulihkan.
- Apakah penghapusan merupakan soft delete atau permanent delete.
- Apakah penghapusan momen turut menghapus relasi foto.
- Bagaimana objek media yang tidak lagi digunakan dibersihkan.

Sebelum keputusan tersebut ditetapkan, status database tidak boleh ditafsirkan sebagai perilaku UI yang sudah final.

## 7. Model Data dan Penyimpanan

Our Memories menggunakan PostgreSQL untuk metadata dan MinIO untuk penyimpanan foto.

### 7.1 `memories`

Mewakili satu momen yang dibuat secara manual.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | UUID primary key. |
| `title` | Judul momen. |
| `note` | Catatan momen. |
| `memory_date` | Tanggal kejadian. |
| `created_by_role` | Role pembuat momen. |
| `created_at` | Waktu pembuatan record. |
| `updated_at` | Waktu pembaruan terakhir. |
| `status` | Status momen. |

### 7.2 `memory_photos`

Menyimpan relasi antara momen dan objek media.

Kolom konseptual:

| Kolom | Keterangan |
|---|---|
| `id` | Identifier relasi. |
| `memory_id` | Referensi ke `memories.id`. |
| `media_id` | Referensi ke media. |
| `display_order` | Urutan foto dalam momen. |
| `is_cover` | Penanda foto cover. |
| `created_at` | Waktu relasi dibuat. |

Aturan:

- Satu momen dapat memiliki banyak foto.
- Satu foto dapat ditandai sebagai cover.
- Urutan foto ditentukan melalui `display_order`.
- Relasi foto disimpan di PostgreSQL.
- File foto disimpan di MinIO.
- Satu objek media dapat digunakan oleh resource berbeda selama otorisasi setiap resource tetap ditegakkan.

Detail constraint dan aturan konsistensi mengikuti `../technical/OURS-DATA-MODEL.md`.

## 8. API Integration

REST API menjadi jalur utama untuk pengelolaan momen.

Base URL:

`https://api.skaya.id/api/v1/ours/`

Operasi media menggunakan endpoint media bersama yang telah didefinisikan pada dokumentasi API.

Rancangan operasi untuk Our Memories:

| Operasi | Keterangan |
|---|---|
| List memories | Mengambil daftar momen. |
| Get memory | Mengambil detail satu momen. |
| Create memory | Membuat momen baru. |
| Update memory | Memperbarui informasi momen. |
| Update memory photos | Mengelola relasi dan urutan foto. |
| Archive memory | Mengarsipkan momen jika perilakunya telah ditetapkan. |
| Delete memory | Menghapus momen sesuai kebijakan yang disepakati. |

Nama endpoint, HTTP method, struktur request/response, pagination, dan error code khusus Our Memories masih TBD.

Endpoint media bersama:

- `POST /media`
- `GET /media/{media_id}`
- `GET /media/{media_id}/download`

Seluruh operasi tetap menggunakan autentikasi dan otorisasi backend.

## 9. Sinkronisasi dan Penyimpanan Lokal

Backend merupakan sumber kebenaran untuk metadata momen dan relasi media.

Android dapat menyimpan salinan lokal untuk mendukung pemuatan cepat dan pengalaman penggunaan yang lebih baik.

Ketentuan:

- Data lokal tidak menggantikan validasi backend.
- Perubahan yang belum dikonfirmasi server tidak boleh dianggap tersimpan secara permanen.
- Aplikasi harus menangani kondisi offline.
- Setelah koneksi tersedia, aplikasi dapat memuat ulang data dari backend.
- Konflik pembaruan antarperangkat harus ditangani secara konsisten.

Strategi cache foto, batas penyimpanan lokal, sinkronisasi offline, dan resolusi konflik masih TBD.

## 10. Keamanan dan Privasi

Our Memories menyimpan informasi personal dan foto privat.

Ketentuan keamanan:

1. Seluruh komunikasi client-server menggunakan HTTPS.
2. Backend memvalidasi sesi dan role pada setiap operasi yang dilindungi.
3. Akses momen dan foto harus melalui pemeriksaan otorisasi.
4. Bucket MinIO harus tetap privat.
5. Kredensial MinIO tidak boleh ditanam di APK.
6. Validasi upload mencakup ukuran, ekstensi, MIME type, dan file signature.
7. MIME type dari client tidak boleh menjadi satu-satunya dasar validasi.
8. Object key internal tidak boleh bergantung pada nama file pengguna.
9. Secret dan token tidak boleh ditulis ke log.
10. Aplikasi tidak boleh mengunggah foto tanpa tindakan pengguna yang jelas.

### 10.1 Visibilitas Antar-Role

Data Model mencatat `created_by_role` sebagai konteks role pembuat momen.

Namun, aturan apakah momen yang dibuat oleh Sakha otomatis terlihat oleh Aya, atau apakah terdapat pemisahan akses berdasarkan role, masih perlu dikonfirmasi.

`created_by_role` tidak boleh otomatis dianggap sebagai aturan pembatasan akses sebelum kebijakan visibilitas ditetapkan.

## 11. State dan Penanganan Error

Aplikasi harus menyediakan keadaan yang jelas untuk setiap proses.

| Kondisi | Perilaku yang Diharapkan |
|---|---|
| Loading | Menampilkan indikator pemuatan. |
| Empty | Menampilkan keadaan ketika belum ada momen. |
| Success | Menampilkan data yang berhasil dimuat atau disimpan. |
| Network error | Menampilkan informasi bahwa koneksi bermasalah. |
| Upload error | Menampilkan foto yang gagal diunggah dan statusnya. |
| Validation error | Menampilkan informasi input yang perlu diperbaiki. |
| Authorization error | Menolak akses terhadap resource yang tidak diizinkan. |
| Not found | Menampilkan keadaan ketika momen tidak tersedia. |

Operasi yang gagal tidak boleh ditampilkan sebagai keberhasilan.

Jika sebagian foto gagal diunggah, aplikasi harus memberikan informasi yang jelas mengenai hasil setiap proses dan tidak membuat relasi terhadap media yang belum berhasil tersedia.

## 12. UI/UX Direction

Our Memories mengikuti design direction Ours, yaitu **Balanced Playful**.

Ketentuan visual:

- Modern minimalism sebagai fondasi.
- Tampilan hangat dan personal.
- Kartu dengan sudut membulat secara wajar.
- Tipografi Plus Jakarta Sans.
- Spacing seimbang.
- Foto menjadi elemen visual utama pada kartu momen.
- Animasi dan transisi halus.
- Tidak menggunakan gradient, blur dekoratif, glow, atau emoji sebagai pengganti ikon.
- Mengikuti Appearance dan Color Theme yang sedang aktif.

Detail komponen, layout, ukuran foto, interaksi galeri, dan animasi mengikuti `features/OURS-UI-UX.md`.

## 13. Hal yang Belum Ditentukan

| Area | Detail |
|---|---|
| Visibilitas | Apakah momen dapat dilihat kedua role atau dipisahkan berdasarkan role. |
| Form | Layout dan interaksi formulir pembuatan/edit momen. |
| Tanggal | Aturan format, zona waktu, dan validasi tanggal. |
| Judul | Batas panjang judul. |
| Catatan | Batas panjang catatan. |
| Foto | Jumlah maksimum foto per momen. |
| Foto | Format dan ukuran maksimum file. |
| Cover | Perilaku ketika cover dihapus atau tidak tersedia. |
| Gallery | Interaksi preview, zoom, dan navigasi foto. |
| Sorting | Urutan default daftar momen. |
| Search | Apakah pencarian momen diperlukan. |
| Archive | Perilaku arsip pada UI. |
| Delete | Soft delete, restore, dan permanent delete. |
| Offline | Strategi cache dan perubahan ketika offline. |
| API | Endpoint dan struktur response final. |
| Sync | Resolusi konflik perubahan antarperangkat. |

## 14. Dokumen Terkait

- `../OURS-PROJECT-OVERVIEW.md` — gambaran umum dan ruang lingkup fitur.
- `../architecture/OURS-ARCHITECTURE.md` — arsitektur sistem dan tanggung jawab komponen.
- `OURS-UI-UX.md` — design direction dan rancangan antarmuka.
- `../technical/OURS-API.md` — kontrak API dan akses media.
- `../technical/OURS-DATA-MODEL.md` — struktur data `memories`, `memory_photos`, dan media.
- `../technical/OURS-SECURITY.md` — keamanan autentikasi, otorisasi, dan media.
- `../technical/OURS-DEPLOYMENT.md` — deployment dan operasional backend.

---

## Catatan Pemeliharaan Dokumen

Dokumen ini menjadi acuan pengembangan Our Memories dan harus diperbarui ketika keputusan produk, struktur data, API, atau rancangan UI/UX berubah.

Detail yang belum disepakati harus tetap ditandai sebagai TBD dan tidak boleh dianggap sebagai perilaku fitur yang sudah final.
