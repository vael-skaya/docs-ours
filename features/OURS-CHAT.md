# OURS — Chats

> Dokumentasi fitur pembacaan arsip percakapan pada Ours.  
> Status dokumen: active  
> Platform: Android — Kotlin + Jetpack Compose  
> Domain: Our Chats

---

## 1. Gambaran Umum

Our Chats merupakan fitur untuk membaca, menjelajahi, dan mengelola pengalaman penggunaan arsip percakapan WhatsApp yang telah diimpor ke Ours.

Fitur ini memungkinkan Sakha dan Aya mengakses arsip percakapan yang sama sesuai hak akses yang diberikan oleh sistem.

Our Chats bukan layanan instant messaging dan tidak menyediakan pengiriman pesan baru secara realtime.

Seluruh pesan yang ditampilkan berasal dari arsip yang telah berhasil diproses dan disimpan oleh backend.

## 2. Tujuan dan Ruang Lingkup

Tanggung jawab Our Chats meliputi:

1. Menampilkan daftar percakapan yang tersedia.
2. Menampilkan isi percakapan berdasarkan urutan pesan.
3. Menampilkan informasi pengirim dan waktu pesan.
4. Menampilkan konten teks dan media yang didukung.
5. Menyediakan navigasi dan pemuatan pesan secara bertahap.
6. Menyediakan kemampuan Starred Messages.
7. Menyediakan pencarian dan penjelajahan arsip apabila mekanismenya telah ditentukan.
8. Menjaga pemisahan metadata dan preferensi berdasarkan role apabila berlaku.

Proses pemilihan sumber, parsing, validasi, dan penyimpanan arsip bukan tanggung jawab halaman pembacaan Our Chats.

Detail proses tersebut berada di `OURS-CHAT-IMPORT.md`.

## 3. Struktur Fitur

Our Chats memiliki beberapa area konseptual:

- Daftar percakapan.
- Detail percakapan.
- Tampilan pesan.
- Tampilan media.
- Starred Messages.

Struktur navigasi dan komposisi visual final mengikuti hasil perancangan UI/UX.

## 4. Daftar Percakapan

Halaman daftar percakapan menampilkan arsip percakapan yang tersedia bagi role aktif.

Setiap item percakapan dapat menampilkan informasi ringkas yang membantu pengguna mengenali arsip sebelum membukanya.

Informasi yang dapat digunakan meliputi:

- Nama percakapan.
- Informasi pesan terakhir.
- Waktu pesan terakhir.
- Identitas atau ringkasan peserta percakapan jika relevan.

Informasi tersebut harus berasal dari data percakapan yang tersedia di backend.

### 4.1 Interaksi

Pengguna dapat memilih salah satu percakapan untuk membuka halaman detail percakapan.

Akses hanya diberikan kepada percakapan yang diizinkan bagi sesi role aktif.

### 4.2 Kondisi Kosong

Jika belum terdapat arsip percakapan yang tersedia, aplikasi menampilkan empty state yang sesuai.

Empty state tidak boleh memberikan kesan bahwa proses impor sedang berjalan apabila tidak terdapat proses impor aktif.

## 5. Detail Percakapan

Halaman detail percakapan menampilkan pesan yang berasal dari arsip yang dipilih.

Tampilan harus mempertahankan konteks percakapan, urutan pesan, identitas pengirim, dan informasi waktu dari sumber.

### 5.1 Identitas Pengirim

Setiap pesan memiliki identitas pengirim yang telah dipetakan oleh backend.

Pengirim dapat berasal dari:

- `sakha`
- `aya`
- `system`

Pesan Sakha dan Aya ditampilkan dengan pembedaan visual yang konsisten.

Pesan sistem ditampilkan dengan gaya tersendiri dan tidak boleh disamakan dengan pesan pengguna biasa.

Client tidak boleh menebak identitas pengirim berdasarkan isi teks pesan.

### 5.2 Timestamp Pesan

Waktu yang ditampilkan merupakan `message_timestamp`, yaitu waktu pesan yang telah dinormalisasi dari arsip sumber.

`created_at` tidak digunakan sebagai pengganti waktu pesan.

Aturan:

- Urutan pesan mengikuti urutan percakapan yang ditetapkan backend.
- Timestamp ditampilkan menggunakan format tanggal dan waktu yang mudah dibaca.
- Perubahan zona waktu untuk tampilan harus dilakukan secara konsisten.
- Pesan yang memiliki timestamp tidak valid tidak boleh diberi waktu hasil tebakan.

Detail sumber timestamp dan normalisasinya mengikuti `OURS-CHAT-IMPORT.md` dan `../technical/OURS-DATA-MODEL.md`.

### 5.3 Pengelompokan Pesan

Pesan dapat dikelompokkan secara visual berdasarkan pengirim dan waktu untuk meningkatkan keterbacaan.

Pengelompokan visual tidak boleh mengubah urutan atau identitas record pesan.

Aturan final mengenai batas waktu pengelompokan, jarak antar pesan, dan tampilan pemisah tanggal masih memerlukan keputusan UI/UX.

## 6. Pemuatan dan Navigasi Pesan

Pesan dalam satu percakapan dimuat secara bertahap melalui API.

Kontrak API awal menggunakan pagination dengan batas awal maksimal 50 pesan per permintaan.

Endpoint konseptual:

`GET /api/v1/ours/chats/{chat_id}/messages?limit=50&before=<cursor>`

### 6.1 Pagination

- Client mengambil pesan berdasarkan cursor yang diberikan backend.
- Pemuatan berikutnya dilakukan ketika pengguna menjelajahi bagian percakapan yang belum tersedia secara lokal.
- Pagination tidak boleh menyebabkan pesan yang sama tampil berulang.
- Urutan pesan harus tetap konsisten setelah beberapa halaman data digabungkan.
- Client tidak boleh membuat cursor sendiri berdasarkan asumsi urutan pesan.

### 6.2 Performa

Tampilan percakapan harus mempertimbangkan jumlah pesan yang dapat bertambah besar.

Implementasi Android perlu menggunakan pendekatan rendering yang efisien agar pemuatan pesan tidak menghambat scrolling dan interaksi.

Kebijakan cache lokal, batas memori, dan pemulihan posisi scrolling masih memerlukan keputusan implementasi.

## 7. Tampilan Media

Pesan dapat memiliki lampiran yang tersimpan sebagai objek privat.

Our Chats menampilkan media sesuai dukungan format dan status pemrosesan lampiran.

### 7.1 Gambar

Gambar yang telah berhasil diproses dapat ditampilkan langsung di dalam percakapan.

Ketentuan:

- Gambar harus mempertahankan rasio aslinya.
- Tampilan thumbnail tidak boleh mengubah objek sumber.
- Pengguna dapat membuka gambar untuk melihat detail apabila fitur preview tersedia.
- Akses gambar harus melewati mekanisme otorisasi backend.

### 7.2 Lampiran yang Belum Didukung

Jika suatu lampiran belum didukung atau gagal diproses, aplikasi tetap menampilkan representasi yang sesuai.

Contohnya berupa placeholder yang menunjukkan bahwa media tidak tersedia atau belum didukung.

Aplikasi tidak boleh menampilkan lampiran yang gagal diproses seolah-olah berhasil dibuka.

### 7.3 Format Media

Dukungan media dilakukan secara bertahap:

- Tahap awal memprioritaskan pesan teks dan metadata lampiran.
- Tahap berikutnya mencakup gambar dan stiker statis.
- Media kompleks seperti GIF, stiker animasi, video, audio, dan voice note dievaluasi secara terpisah.

Detail dukungan format, pemrosesan, dan penyimpanan mengikuti `OURS-CHAT-IMPORT.md`.

### 7.4 Akses Media

Media disimpan di MinIO dan diakses melalui backend dengan validasi autentikasi serta otorisasi.

Client tidak boleh menganggap URL resource media sebagai URL publik permanen.

## 8. Starred Messages

Starred Messages memungkinkan pengguna menandai pesan tertentu agar dapat ditemukan dan dibuka kembali dengan lebih mudah.

Status bintang merupakan metadata Ours yang terpisah dari isi pesan sumber.

### 8.1 Menandai Pesan

Pengguna dapat menambahkan tanda bintang pada pesan yang tersedia dan dapat diakses.

Pengguna juga dapat membatalkan tanda bintang yang sebelumnya dibuat.

Operasi tersebut tidak mengubah:

- Isi pesan.
- Pengirim pesan.
- Timestamp pesan.
- Identitas pesan sumber.

### 8.2 Kepemilikan Berdasarkan Role

Kepemilikan Starred Messages bersifat **role-separated**.

Ketentuannya:

- Bintang yang dibuat pada role `sakha` hanya berlaku untuk role `sakha`.
- Bintang yang dibuat pada role `aya` hanya berlaku untuk role `aya`.
- Kedua role dapat memberikan status bintang yang berbeda pada pesan sumber yang sama.
- Pergantian role harus memuat metadata bintang milik role tujuan.
- Status bintang tidak boleh terbawa atau tercampur antarrole.

### 8.3 Penyimpanan Metadata

Metadata Starred Messages disimpan melalui entitas `chat_message_stars`, terpisah dari record pesan sumber.

Kombinasi `message_id` dan `role` memiliki constraint unik sehingga satu pesan hanya memiliki satu status bintang untuk setiap role.

Backend wajib memvalidasi:

- Sesi role yang melakukan operasi.
- Hak akses terhadap pesan sumber.
- Kepemilikan metadata berdasarkan role aktif.
- Keberadaan pesan yang akan ditandai.

### 8.4 Halaman Starred Messages

Ours menyediakan area khusus untuk mengakses pesan yang telah diberi tanda bintang.

Daftar Starred Messages mengikuti role aktif.

Ketika sebuah item dipilih, aplikasi membuka percakapan terkait dan mengarahkan pengguna ke pesan sumbernya.

Jika pesan sumber tidak dapat diakses atau tidak tersedia, aplikasi harus menampilkan keadaan yang sesuai dan tidak menganggap navigasi berhasil.

Desain halaman, susunan item, filter, dan perilaku navigasi final masih memerlukan keputusan UI/UX.

### 8.5 Status Sinkronisasi

Perubahan metadata bintang harus tersimpan di backend agar tetap tersedia setelah aplikasi ditutup atau perangkat berganti.

Ketentuan:

- Backend menjadi sumber kebenaran status Starred Messages.
- Aplikasi dapat menggunakan optimistic update untuk memberikan respons UI yang cepat.
- Perubahan yang belum dikonfirmasi backend harus ditandai sebagai pending synchronization.
- Ketika koneksi tersedia kembali, aplikasi mengirim perubahan yang masih menunggu sinkronisasi.
- Retry tidak boleh menghasilkan metadata bintang duplikat.
- Operasi retry harus mempertahankan tujuan perubahan yang sama dan tidak boleh hanya mengulangi tindakan toggle tanpa mengetahui status terbaru.
- Ketika backend mengembalikan konflik atau status terbaru berbeda dari cache, aplikasi harus memperbarui state berdasarkan respons backend.
- Status bintang milik masing-masing role harus tetap terpisah selama proses sinkronisasi.
- Aplikasi tidak boleh menampilkan perubahan pending sebagai data yang sudah tersimpan permanen.

Detail endpoint, mekanisme idempotensi request, dan format respons konflik ditetapkan pada dokumentasi API ketika implementasi Starred Messages dimulai.

## 9. Pencarian dan Penjelajahan

Our Chats dapat dikembangkan dengan kemampuan pencarian dan filter untuk membantu pengguna menemukan pesan tertentu.

Kandidat kemampuan:

- Pencarian berdasarkan isi pesan.
- Pencarian berdasarkan pengirim.
- Pencarian berdasarkan rentang tanggal.
- Filter jenis pesan.
- Penjelajahan berdasarkan tanggal.
- Akses cepat menuju Starred Messages.

Ketersediaan, cakupan pencarian, dan mekanisme indeks belum ditetapkan sebagai spesifikasi final.

Pencarian harus tetap mengikuti hak akses role aktif dan tidak boleh mengembalikan pesan dari arsip yang tidak dapat diakses.

## 10. Loading, Empty State, dan Error

Our Chats harus menangani kondisi berikut:

### 10.1 Loading

Ketika daftar percakapan atau pesan sedang dimuat, aplikasi menampilkan indikator atau placeholder yang sesuai.

Pemuatan halaman berikutnya tidak boleh menghilangkan pesan yang telah ditampilkan sebelumnya.

### 10.2 Empty State

Empty state digunakan ketika:

- Belum terdapat arsip percakapan.
- Percakapan tidak memiliki pesan yang dapat ditampilkan.
- Belum terdapat pesan yang diberi tanda bintang.
- Hasil pencarian tidak ditemukan.

### 10.3 Error State

Jika permintaan data gagal, aplikasi menampilkan keadaan gagal yang sesuai dan menyediakan mekanisme percobaan ulang jika memungkinkan.

Kegagalan akses media tidak boleh menyebabkan seluruh percakapan gagal ditampilkan.

### 10.4 Offline

Ketika koneksi terputus, aplikasi dapat menampilkan data lokal yang masih tersedia dan layak digunakan.

Data yang belum berhasil disinkronkan tidak boleh ditampilkan sebagai perubahan yang sudah tersimpan secara permanen.

Kebijakan cache dan retensi data lokal mengikuti keputusan penyimpanan Android dan keamanan aplikasi.

## 11. Privasi dan Keamanan

Arsip percakapan merupakan data privat.

Ketentuan:

1. Seluruh akses percakapan harus melewati autentikasi dan otorisasi backend.
2. Client hanya boleh menampilkan percakapan dan pesan yang diizinkan.
3. Isi arsip tidak boleh dicatat ke log aplikasi maupun backend secara berlebihan.
4. Media harus diakses melalui mekanisme yang terkontrol.
5. Metadata Starred Messages harus mengikuti role aktif.
6. Pergantian role tidak boleh membocorkan metadata privat dari role sebelumnya.
7. Konten pesan diperlakukan sebagai data tidak tepercaya dan tidak boleh dieksekusi sebagai HTML, script, atau instruksi aplikasi.
8. Data lokal harus mengikuti kebijakan perlindungan penyimpanan aplikasi.

Detail keamanan mengikuti `../technical/OURS-SECURITY.md`.

## 12. Batas Tanggung Jawab Modul

Pembagian tanggung jawab:

| Modul | Tanggung jawab |
|---|---|
| Our Chats | Daftar percakapan, pembacaan pesan, navigasi, dan Starred Messages |
| Chat Import | Penerimaan sumber, parsing, validasi, deduplikasi, dan penyimpanan arsip |
| Media | Pengelolaan objek media, akses, dan streaming |
| Backend API | Autentikasi, otorisasi, validasi, dan penyediaan data |
| Data Model | Struktur penyimpanan dan relasi data |
| Android | Rendering, interaksi, pagination, dan pengelolaan state UI |

Our Chats tidak boleh mengimplementasikan ulang proses parsing atau membuat salinan permanen isi percakapan hanya untuk kebutuhan tampilan.

## 13. Hal yang Belum Ditentukan (TBD)

1. Desain final halaman daftar percakapan.
2. Desain final halaman detail percakapan.
3. Format pengelompokan pesan dan pemisah tanggal.
4. Format timestamp pada antarmuka.
5. Perilaku navigasi dan pemulihan posisi scrolling.
6. Kebijakan cache pesan dan media pada Android.
7. Mekanisme optimistic update Starred Messages.
8. Strategi retry dan sinkronisasi metadata bintang lintas perangkat.
9. Desain final halaman Starred Messages.
10. Kontrak endpoint khusus Starred Messages.
11. Fitur pencarian, filter, dan indeks pencarian.
12. Dukungan reply/quote, reactions, edit, dan delete dari arsip sumber.
13. Dukungan preview dan pemutaran media kompleks.
14. Penanganan pesan atau media yang sumbernya tidak lagi tersedia.

## 14. Dokumen Terkait

- `../OURS-PROJECT-OVERVIEW.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `OURS-CHAT-IMPORT.md`
- `../technical/OURS-API.md`
- `../technical/OURS-DATA-MODEL.md`
- `../technical/OURS-SECURITY.md`
- `../features/OURS-UI-UX.md`
- `../technical/OURS-ANDROID.md`

---

## Catatan Pemeliharaan

Dokumen ini menjadi acuan perilaku dan ruang lingkup fitur pembacaan Our Chats.

Perubahan harus diselaraskan dengan dokumentasi Chat Import, API, Data Model, Security, dan Android.

Hal yang belum diputuskan harus tetap ditandai sebagai TBD sampai dibahas dan disetujui.
