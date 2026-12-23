# OURS — Chat Import

> **Status:** Planned — spesifikasi parser dan proses impor awal  
> **Sumber utama:** WhatsApp TXT export with media  
> **Backend processing:** Server-side asynchronous processing  
> **Penyimpanan:** PostgreSQL untuk pesan dan metadata, MinIO untuk media yang didukung

## 1. Tujuan dan Ruang Lingkup

Our Chats merupakan fitur untuk menyimpan dan membaca arsip percakapan WhatsApp yang diimpor ke Ours. Fitur ini bukan sistem chat baru dan tidak menyediakan pengiriman pesan secara realtime.

Tahap awal memprioritaskan:

- Impor pesan teks.
- Identifikasi pengirim berdasarkan pemetaan username sumber.
- Parsing timestamp dan urutan pesan.
- Dukungan pesan multi-baris.
- Identifikasi pesan sistem WhatsApp.
- Pencatatan metadata lampiran.
- Deduplikasi agar proses impor ulang tidak menghasilkan pesan ganda.
- Penyimpanan arsip secara privat.

Seluruh proses parsing dan penyimpanan dilakukan oleh backend. Android hanya bertugas menyediakan sumber arsip, input pemetaan pengirim, menampilkan progres, dan menyajikan hasil impor.

## 2. Format Sumber

### 2.1 Sumber utama

Format utama yang digunakan adalah WhatsApp TXT export with media.

Contoh:

```text
08/08/25 17.36 - aya: sakha, makasih banyaaak udah ngelarin tdes
08/08/25 17.37 - kha: sama-sama aya
08/08/25 18.18 - aya: iyaaa, sama-sama. maaf banget kalo tiba-tiba
08/08/25 18.18 - aya: ‎STK-20250808-WA0030.webp (file terlampir)
```

Format ini dipilih karena nama file lampiran dapat dipertahankan sebagai metadata dan dikaitkan dengan pesan yang sesuai.

### 2.2 Format tambahan

Format salinan chat juga dapat digunakan sebagai sumber tambahan setelah parser utama stabil.

Contoh:

```text
[9/8/2025, 18.21] aya: kha, di ruang dosir masih banyak banget kerjaannya?
[9/8/2025, 20.11] kha: Masih banyak banget
```

Kedua format harus menghasilkan struktur data internal yang konsisten.

Dukungan format tambahan tidak boleh diasumsikan tersedia sebelum parser dan pengujian format tersebut selesai.

### 2.3 Identifikasi format sumber

Backend harus mengidentifikasi format sumber berdasarkan pola struktur yang dikenali.

- Setiap format memiliki aturan parsing header dan timestamp tersendiri.
- Parser tidak boleh mengasumsikan seluruh ekspor WhatsApp menggunakan satu format tanggal atau pemisah yang sama.
- Format yang tidak dikenali harus ditolak atau ditandai sebagai masalah parsing.
- Parser tidak boleh memaksakan format yang tidak cocok menjadi pesan normal.
- Format sumber yang teridentifikasi harus dicatat pada proses impor untuk kebutuhan diagnostik dan pemrosesan ulang.

## 3. Pemetaan Pengirim

### 3.1 Tujuan pemetaan

Nama pengirim yang ditemukan pada ekspor WhatsApp harus dipetakan ke role Ours agar sistem dapat membedakan pesan Sakha dan Aya.

Frontend menyediakan dua input sebelum proses impor dikirim:

- **Username Aya:** nama pengirim Aya sebagaimana tertulis pada ekspor WhatsApp.
- **Username Sakha:** nama pengirim Sakha sebagaimana tertulis pada ekspor WhatsApp.

Nilai tersebut merupakan label pengirim pada file ekspor, bukan username akun WhatsApp, nomor telepon, atau username akun Ours.

### 3.2 Contoh pemetaan

Jika sumber memiliki pengirim:

```text
[9/8/2025, 18.21] aya: kha, di ruang dosir masih banyak banget kerjaannya?
[9/8/2025, 20.11] kha: Masih banyak banget
```

Pengguna mengisi:

| Input | Nilai |
|---|---|
| Username Aya | `aya` |
| Username Sakha | `kha` |

Backend menghasilkan pemetaan:

| Pengirim sumber | `sender_role` |
|---|---|
| `aya` | `aya` |
| `kha` | `sakha` |

### 3.3 Aturan pemetaan

- Kedua input wajib diisi sebelum impor dimulai.
- Kedua nilai harus berbeda dan tidak boleh kosong.
- Pemetaan berlaku untuk seluruh pesan dalam satu proses impor.
- Nilai pemetaan disimpan pada `chat_imports` agar konteks identitas pengirim tetap tersedia untuk audit dan pemrosesan ulang.
- Backend membandingkan nama pengirim yang ditemukan pada header sumber dengan kedua nilai pemetaan.
- Perbandingan harus dilakukan secara konsisten dan tidak boleh menghasilkan kecocokan ambigu.
- Backend tidak boleh menggunakan pencarian substring, pencarian kata, atau pencocokan sebagian untuk menentukan pengirim.
- Backend tidak boleh menebak identitas pengirim yang tidak cocok dengan pemetaan.
- Pengirim yang tidak dikenal harus ditandai sebagai masalah parsing atau validasi.
- Pesan dari pengirim yang tidak dikenal tidak boleh secara otomatis dimasukkan ke role Aya maupun Sakha.
- Pesan sistem WhatsApp diproses secara terpisah dan dapat menggunakan `sender_role = system`.

### 3.4 Normalisasi username

Sebelum membandingkan username dari header dengan input pengguna, backend boleh melakukan normalisasi terbatas:

- Menghapus whitespace yang tidak diperlukan pada awal dan akhir label.
- Menormalisasi representasi Unicode menggunakan NFC.
- Menggunakan aturan perbandingan yang konsisten untuk seluruh proses impor.

Normalisasi tidak boleh mengubah identitas pengirim secara agresif.

Backend tidak boleh:

- Menghapus karakter secara sembarangan.
- Menggunakan pencocokan sebagian.
- Menganggap dua nama berbeda sebagai orang yang sama hanya karena memiliki sebagian teks yang serupa.
- Menggunakan isi pesan untuk melengkapi atau menebak nama pengirim.

Nilai asli dari sumber tetap dipertahankan pada `sender_username`. Hasil normalisasi hanya digunakan untuk proses pencocokan.

### 3.5 Pengirim tidak dikenal

Jika ditemukan label pengirim yang tidak cocok dengan pemetaan:

- Backend mencatat label pengirim asli.
- Pesan ditandai sebagai tidak dikenal atau mengalami masalah pemetaan.
- Backend tidak boleh memasukkannya ke role Aya atau Sakha.
- Ringkasan hasil impor harus menunjukkan jumlah dan informasi diagnostik pengirim yang tidak dikenal.
- Pengguna dapat memperbaiki pemetaan dan menjalankan kembali proses impor sesuai mekanisme yang disediakan.

Pesan tidak boleh diam-diam kehilangan identitas pengirim atau ditampilkan seolah-olah berasal dari salah satu role.

## 4. Aturan Parsing

Parsing dilakukan sepenuhnya di backend.

### 4.1 Identifikasi pesan

- Backend mengenali awal pesan berdasarkan pola timestamp dan struktur header sesuai format sumber.
- Nama pengirim diambil hanya dari bagian header pesan.
- Baris yang tidak cocok dengan pola awal pesan baru dianggap sebagai lanjutan isi pesan sebelumnya, selama struktur sumber memungkinkan.
- Pesan multi-baris harus tetap disimpan sebagai satu pesan.
- Pesan sistem WhatsApp yang tidak memiliki pengirim biasa harus diklasifikasikan secara terpisah.
- Pesan yang tidak dapat dikenali secara aman tidak boleh dipaksakan menjadi pesan biasa.

### 4.2 Parsing header menggunakan regex

Regex digunakan untuk mengenali struktur awal pesan berdasarkan format sumber yang telah diidentifikasi.

Contoh pola konseptual untuk format salinan chat:

```regex
^\[(?<timestamp>[^\]]+)\]\s(?<sender>[^:\r\n]+):\s?
```

Contoh tersebut hanya menggambarkan pemisahan timestamp dan pengirim. Implementasi sebenarnya harus menggunakan parser timestamp yang sesuai dengan format sumber dan melakukan validasi struktur lebih lanjut.

Aturan implementasi:

1. Parsing dilakukan per baris dengan mempertahankan urutan sumber.
2. Regex harus menggunakan anchor awal baris (`^`) agar hanya mengenali struktur header pada awal baris.
3. Timestamp harus berada pada posisi header sesuai format sumber.
4. Pengirim diambil dari bagian header sebelum pemisah isi pesan.
5. Isi pesan dimulai setelah pemisah header dan tidak boleh ikut digunakan untuk menentukan identitas pengirim.
6. Baris yang tidak cocok dengan pola header diperlakukan sebagai lanjutan isi pesan sebelumnya apabila konteksnya valid.
7. Setiap format sumber harus memiliki pola dan pengujian parsing tersendiri.

**Penting:** Backend tidak boleh mencari kemunculan username seperti `aya`, `kha`, atau `sakha` di seluruh isi pesan untuk menentukan pengirim.

Contoh:

```text
[9/8/2025, 18.21] aya: kha, di ruang dosir masih banyak banget kerjaannya?
```

Hasil parsing:

| Field | Nilai |
|---|---|
| `sender_username` | `aya` |
| `sender_role` | `aya` |
| `message_text` | `kha, di ruang dosir masih banyak banget kerjaannya?` |

Kata `kha` pada isi pesan tidak boleh dianggap sebagai pengirim Sakha.

Prinsip ini juga berlaku apabila isi pesan menyebut nama pengirim lain, username yang sama, atau kata yang kebetulan menyerupai label pengirim.

### 4.3 Timestamp pesan

Setiap pesan memiliki waktu yang berasal dari arsip percakapan.

Timestamp pesan merupakan waktu ketika pesan dikirim atau tercatat dalam sumber WhatsApp, bukan waktu ketika pesan dimasukkan ke database Ours.

Aturan:

- Timestamp sumber harus diparsing berdasarkan format tanggal dan waktu yang teridentifikasi.
- Timestamp asli dari sumber dipertahankan untuk kebutuhan audit dan pemrosesan ulang.
- Timestamp hasil parsing dinormalisasi ke format internal yang konsisten.
- Timestamp pesan digunakan sebagai acuan tanggal dan jam ketika pesan dirender di Ours Chat.
- Urutan pesan sumber harus dipertahankan.
- Zona waktu sumber harus ditentukan berdasarkan konteks arsip yang diketahui.
- Backend tidak boleh menebak zona waktu secara diam-diam.
- Jika timestamp tidak dapat diparsing, pesan terkait ditandai sebagai masalah parsing dan tidak boleh diberi timestamp hasil tebakan.

Untuk penyimpanan, timestamp yang telah dinormalisasi menggunakan tipe waktu yang mendukung zona waktu, seperti PostgreSQL `TIMESTAMPTZ`, dan disimpan secara konsisten dalam UTC.

Informasi timestamp asli dan konteks timezone harus tetap tersedia agar nilai sumber tidak hilang akibat normalisasi.

### 4.4 Timestamp penyimpanan database

Selain waktu pesan dari sumber, setiap record pesan memiliki timestamp yang menunjukkan kapan data tersebut dibuat di database Ours.

Gunakan `created_at` untuk mencatat waktu pembuatan record di database.

Aturan:

- `message_timestamp` berasal dari timestamp percakapan pada arsip.
- `created_at` berasal dari waktu record dibuat di database.
- Kedua nilai memiliki tujuan berbeda dan tidak boleh saling menggantikan.
- `created_at` harus dibuat oleh backend atau database, bukan dipercaya dari client.
- Retry atau pemrosesan ulang tidak boleh mengubah `created_at` record yang sudah berhasil dibuat.
- Waktu penyimpanan tidak boleh digunakan sebagai pengganti timestamp pesan ketika merender percakapan.
- Pemrosesan ulang atau impor ulang tidak boleh mengganti `message_timestamp` dari pesan yang sudah berhasil disimpan.
- Jika pesan yang sama ditemukan kembali melalui deduplikasi, record yang sudah ada harus dipertahankan tanpa membuat timestamp penyimpanan baru.
- Koreksi timestamp hanya boleh dilakukan melalui mekanisme koreksi data yang eksplisit dan tercatat, bukan sebagai efek samping retry.

Contoh:

| Field | Nilai | Kegunaan |
|---|---|---|
| `message_timestamp` | 2025-09-08 18:21 | Waktu pesan dikirim menurut arsip |
| `created_at` | 2026-12-16 10:30 | Waktu record dimasukkan ke database |

Dengan demikian, meskipun percakapan diimpor pada tahun 2026, Ours Chat tetap menampilkan pesan pada tanggal dan jam aslinya di tahun 2025.

### 4.5 Isi pesan

- Pertahankan isi teks asli sedekat mungkin.
- Jangan menghapus tanda baca, emoji, kapitalisasi, atau whitespace secara agresif.
- Pesan multi-baris tetap menjadi satu record.
- Isi pesan yang kosong diperbolehkan apabila pesan memang tidak memiliki teks, misalnya pesan yang hanya berisi lampiran.
- Metadata tambahan dapat disimpan terpisah tanpa mengubah isi pesan asli.

### 4.6 Lampiran

- Identifikasi nama file lampiran dari struktur sumber.
- Lampiran yang muncul sebagai baris terpisah harus dikaitkan dengan pesan yang benar berdasarkan struktur dan urutan sumber.
- Satu pesan dapat memiliki lebih dari satu lampiran.
- Simpan nama file asli, ekstensi, MIME/type hasil identifikasi, ukuran jika tersedia, dan status pemrosesan.
- Nama file asli hanya menjadi metadata dan tidak digunakan sebagai object key publik.
- Lampiran yang tidak dapat diproses tetap dicatat sebagai metadata jika informasinya tersedia.

### 4.7 Starred Messages

Ours menyediakan kemampuan untuk menandai pesan yang diimpor sebagai pesan berbintang (Starred Messages).

Penandaan bintang merupakan metadata yang dikelola oleh Ours dan tidak mengubah isi pesan asli dari arsip WhatsApp.

Ketentuan:

- Pesan yang valid dan tersimpan dapat ditandai sebagai starred.
- Pengguna dapat menambahkan atau membatalkan tanda bintang pada pesan.
- Status starred tidak boleh mengubah `message_timestamp`, `sender_role`, atau isi pesan.
- Status starred harus tetap tersedia setelah aplikasi ditutup dan dibuka kembali.
- Status starred tidak boleh disimpulkan hanya dari isi teks pesan.
- Kepemilikan Starred Messages menggunakan pendekatan **role-separated**.
- Bintang yang dibuat ketika menggunakan role `sakha` hanya berlaku dan terlihat pada role `sakha`.
- Bintang yang dibuat ketika menggunakan role `aya` hanya berlaku dan terlihat pada role `aya`.
- Kedua role dapat memberikan status bintang yang berbeda pada pesan sumber yang sama.
- Metadata starred disimpan secara terpisah dari record pesan sumber melalui entitas `chat_message_stars`.
- Jika format sumber menyediakan metadata bintang yang dapat diidentifikasi secara andal, dukungan impor metadata tersebut harus dievaluasi secara terpisah.

Dengan demikian, status starred merupakan preferensi masing-masing role dan tidak mengubah data percakapan asli.

## 5. Alur Impor

### 5.1 Persiapan sumber

Pengguna menyiapkan salah satu sumber berikut:

- File WhatsApp TXT export with media.
- Teks chat yang ditempel langsung, apabila format tersebut didukung.

Frontend menyediakan input pemetaan pengirim Aya dan Sakha sebelum mengirim permintaan impor.

### 5.2 Validasi awal

Backend memvalidasi:

- Hak akses perangkat dan role yang melakukan impor.
- Jenis sumber yang didukung.
- Ukuran sumber.
- Kelengkapan input pemetaan pengirim.
- Kedua nilai pemetaan tidak kosong dan tidak sama.
- Integritas file atau teks sumber.
- Kemampuan parser mengenali struktur dasar sumber.

File TXT dibatasi maksimal 10 MB sesuai kontrak API.

Attachment individual dibatasi maksimal 50 MB sesuai ketentuan Data Model dan API.

Validasi awal tidak boleh dianggap sebagai bukti bahwa seluruh pesan dan lampiran berhasil diproses.

### 5.3 Pemrosesan asynchronous

Proses impor dijalankan secara asynchronous agar request awal tidak perlu menunggu seluruh arsip selesai diproses.

Alur konseptual:

1. Client mengirim sumber dan pemetaan pengirim ke backend.
2. Backend memvalidasi request dan otorisasi.
3. Backend membuat record `chat_imports`.
4. Status awal ditetapkan menjadi `queued`.
5. Backend menjadwalkan proses parsing dan impor.
6. Worker mengambil pekerjaan dan mengubah status menjadi `processing`.
7. Parser membaca sumber dan membentuk pesan individual.
8. Backend memisahkan header, timestamp, pengirim, dan isi pesan.
9. Backend memetakan pengirim ke role Ours berdasarkan hasil parsing header.
10. Backend memeriksa fingerprint dan deduplikasi.
11. Pesan serta metadata yang valid disimpan ke PostgreSQL.
12. Media yang didukung diproses dan disimpan ke MinIO.
13. Backend memperbarui progres dan ringkasan hasil.
14. Setelah seluruh pekerjaan selesai, status impor diperbarui sesuai hasil akhirnya.

Kegagalan satu pesan atau lampiran tidak boleh membuat sistem diam-diam menganggap seluruh impor berhasil.

### 5.3.1 Lifecycle Sumber Import

Sumber import harus memiliki lifecycle penyimpanan yang terpisah dari hasil parsing.

Ketentuan:

- Sumber import harus disimpan secara durable sebelum request awal berakhir.
- Worker hanya boleh membaca sumber dari penyimpanan yang telah dipastikan tersedia.
- Sumber mentah tidak boleh disimpan pada lokasi publik.
- Akses terhadap sumber mentah hanya diberikan kepada proses backend yang memiliki kebutuhan pemrosesan.
- Sumber harus tetap tersedia selama proses import masih membutuhkan pemrosesan atau pemulihan.
- Kegagalan worker tidak boleh menyebabkan sumber yang masih diperlukan untuk retry hilang.
- Sumber mentah dan pesan hasil parsing merupakan dua kategori data yang berbeda dan dapat memiliki kebijakan retensi berbeda.
- Penghapusan sumber mentah tidak boleh menghapus pesan yang telah berhasil disimpan ke database.

Masa retensi setelah import selesai, mekanisme penghapusan sumber, dan penanganan sumber ketika import dibatalkan masih TBD.

### 5.4 Hasil impor

Ringkasan hasil impor setidaknya mencakup:

- Total pesan yang ditemukan.
- Pesan baru yang berhasil disimpan.
- Pesan duplikat.
- Pesan yang dilewati.
- Pesan yang gagal diproses.
- Pesan dengan pengirim tidak dikenal.
- Lampiran yang berhasil diproses.
- Lampiran yang gagal diproses.
- Ringkasan error yang aman untuk debugging.

Informasi progres harus berasal dari status pemrosesan backend, bukan perkiraan client.

## 6. Batch dan Progres

- Satu batch berisi maksimal **25 pesan**.
- Batch diproses secara terkontrol dan sekuensial pada tahap awal, bukan 25 request paralel.
- Backend memperbarui progres berdasarkan jumlah pesan yang telah diproses.
- Proses yang gagal dapat dicoba ulang sesuai kebijakan retry.
- Retry tidak boleh menggandakan pesan yang telah berhasil disimpan.
- Progres harus tetap konsisten apabila worker berhenti atau mengalami restart.
- Status proses disimpan di database agar client dapat mengambil kembali informasi impor setelah aplikasi ditutup atau koneksi terputus.

Pembagian batch merupakan strategi pemrosesan internal backend dan tidak mengharuskan client mengirim setiap batch secara terpisah.

## 7. Fingerprint dan Deduplikasi

Deduplikasi diperlukan untuk mencegah pesan ganda ketika sumber yang sama diimpor kembali atau ketika proses impor harus diulang.

### 7.1 Strategi fingerprint

Kandidat awal menggunakan SHA-256 atas representasi pesan yang telah dinormalisasi secara konsisten.

Prioritas identifikasi:

1. Jika sumber menyediakan identifier pesan yang stabil dan dapat dipercaya, gunakan identifier tersebut sebagai identitas sumber.
2. Jika tidak tersedia, hitung fingerprint dari kombinasi identitas percakapan atau sumber, timestamp ternormalisasi, pengirim ternormalisasi, tipe pesan, isi teks yang dipertahankan secara konservatif, metadata lampiran, dan occurrence index.
3. Simpan informasi diagnostik yang diperlukan untuk menelusuri hasil deduplikasi.

Jangan menggunakan isi pesan saja atau timestamp saja sebagai identitas unik.

Dua pesan yang sama persis pada waktu yang sama tetap dapat merupakan dua kejadian berbeda.

Occurrence index harus ditentukan berdasarkan urutan sumber yang stabil, bukan nomor urut lokal per batch.

### 7.2 Pengujian deduplikasi

Strategi fingerprint harus diuji terhadap:

- Pesan identik yang muncul berurutan.
- Pesan multi-baris.
- Pesan dengan beberapa lampiran.
- Pesan tanpa teks.
- Ekspor dengan media dibandingkan ekspor tanpa media.
- Impor ulang sumber yang sama.
- Retry batch yang sama.
- Impor arsip yang saling tumpang tindih.

### 7.3 Konsistensi database

- Gunakan constraint unik PostgreSQL pada cakupan sumber atau percakapan yang tepat.
- Operasi impor harus idempotent.
- Retry tidak boleh membuat record pesan baru apabila pesan yang sama telah tersimpan.
- Deduplikasi tidak boleh menghapus pesan berbeda yang kebetulan memiliki isi sama.

Fingerprint SHA-256 tetap berstatus rancangan awal sampai pengujian terhadap arsip nyata selesai.

## 8. Model Data Konseptual

Struktur utama yang digunakan:

| Tabel | Tanggung jawab |
|---|---|
| `chat_imports` | Menyimpan proses impor, sumber, pemetaan pengirim, status, dan ringkasan hasil |
| `conversations` | Menyimpan identitas arsip percakapan |
| `chat_messages` | Menyimpan setiap pesan secara individual |
| `chat_message_attachments` | Menghubungkan pesan dengan satu atau lebih lampiran |
| `media_objects` | Menyimpan metadata objek media di MinIO |

### 8.1 Relasi pengirim

- `chat_imports.aya_username` menyimpan label pengirim sumber yang dipetakan sebagai Aya.
- `chat_imports.sakha_username` menyimpan label pengirim sumber yang dipetakan sebagai Sakha.
- `chat_messages.sender_username` menyimpan nama pengirim asli dari sumber.
- `chat_messages.sender_role` menyimpan hasil pemetaan menjadi `aya`, `sakha`, atau `system`.

### 8.2 Timestamp pesan dan penyimpanan

Setiap pesan harus membedakan waktu percakapan dari waktu penyimpanan database.

| Field konseptual | Sumber | Kegunaan |
|---|---|---|
| `source_timestamp` | Arsip WhatsApp | Mempertahankan representasi tanggal dan waktu asli dari sumber |
| `message_timestamp` | Hasil parsing backend | Menyimpan waktu pesan yang telah dinormalisasi untuk ditampilkan di Ours Chat |
| `created_at` | Backend/database | Mencatat waktu record pesan dibuat di database |

Ketentuan:

- `source_timestamp` tidak boleh diisi menggunakan waktu impor.
- `message_timestamp` tidak boleh menggunakan `created_at` sebagai fallback.
- `created_at` dibuat oleh backend/database dan tidak berasal dari arsip maupun client.
- Timestamp harus konsisten dalam penyimpanan dan konversi timezone.
- Detail kolom dan tipe data final mengikuti `../technical/OURS-DATA-MODEL.md`.

### 8.3 Prinsip penyimpanan pesan

- Satu pesan sumber menjadi satu record `chat_messages`.
- Pesan multi-baris tidak dipecah menjadi beberapa record.
- Pesan sistem dibedakan dari pesan pengguna.
- Pesan tanpa teks tetap dapat disimpan jika struktur sumber dan metadata pesannya valid.
- Pesan yang gagal diproses tidak boleh dimasukkan sebagai pesan normal tanpa penanda masalah.
- Timestamp pesan dan timestamp penyimpanan harus tetap terpisah.

Detail kolom, tipe data, constraint, dan relasi final mengikuti `../technical/OURS-DATA-MODEL.md`.

## 9. Dukungan Media Bertahap

### Tahap 1 — Teks dan placeholder

- Impor pesan teks.
- Simpan metadata lampiran yang ditemukan.
- Tampilkan placeholder untuk media yang belum didukung.
- Stiker animasi, GIF, video, audio, dan voice note belum perlu dirender.

### Tahap 2 — Gambar dan stiker statis

- Impor foto dan gambar umum.
- Impor stiker statis WebP.
- Simpan objek media ke MinIO.
- Simpan metadata dan relasi media ke PostgreSQL.
- Pertahankan nama file asli sebagai metadata, bukan sebagai object key publik.

### Tahap 3 — Media kompleks

Evaluasi dukungan untuk:

- Stiker animasi.
- GIF.
- Video.
- Audio.
- Voice note.

Dukungan tahap ini ditentukan setelah format sumber, kebutuhan pemutaran, dan biaya pemrosesan diketahui.

Jangan mengonversi seluruh media animasi ketika impor awal. Metadata dan placeholder tetap dipertahankan agar dukungan dapat ditambahkan kemudian.

## 10. Privasi dan Keamanan

- Seluruh proses impor harus melewati autentikasi dan otorisasi backend.
- Hak akses diperiksa berdasarkan sesi role dan perangkat yang melakukan operasi.
- Arsip mentah dan media tidak boleh dibuat publik.
- File yang diterima harus divalidasi berdasarkan jenis dan ukuran yang diizinkan.
- Nama file tidak boleh langsung digunakan sebagai lokasi penyimpanan.
- Backend tidak boleh mempercayai MIME type yang dikirim client tanpa validasi.
- Path lokal pengguna tidak boleh diasumsikan tersedia di server.
- Isi pesan, arsip, token, dan data privat tidak boleh dicatat ke log secara berlebihan.
- Error yang ditampilkan kepada client harus aman dan tidak membocorkan detail internal server.
- File yang gagal diproses tidak boleh diam-diam dianggap berhasil.
- Akses baca arsip dan media tetap harus divalidasi oleh backend.
- Parser harus membatasi ukuran input, jumlah baris, dan penggunaan resource agar arsip yang tidak wajar tidak menyebabkan konsumsi resource berlebihan.
- Proses parsing harus memperlakukan seluruh isi arsip sebagai data tidak tepercaya.

## 11. Penanganan Kegagalan

Sistem harus mampu menangani kondisi berikut:

- File tidak valid atau rusak.
- Format ekspor tidak dikenali.
- Timestamp tidak dapat diparsing.
- Zona waktu sumber tidak diketahui.
- Header pesan tidak dapat dikenali.
- Nama pengirim tidak cocok dengan pemetaan.
- Isi pesan mengandung nama yang sama dengan username pengirim lain.
- Pesan tidak dapat diproses.
- Lampiran tidak ditemukan.
- Lampiran tidak didukung.
- Upload atau penyimpanan media gagal.
- Database tidak tersedia.
- Worker berhenti ketika proses impor berlangsung.
- Batch gagal dan membutuhkan retry.
- Sumber yang sama dikirim kembali.

Kegagalan harus tercermin pada status dan ringkasan impor. Proses retry harus mempertahankan idempotensi.

Parser tidak boleh mengubah pesan yang gagal dikenali menjadi pesan normal hanya untuk melanjutkan proses.

## 12. Status Impor

Status konseptual pada `chat_imports`:

| Status | Keterangan |
|---|---|
| `queued` | Impor diterima dan menunggu pemrosesan |
| `processing` | Backend sedang memproses sumber |
| `completed` | Seluruh proses selesai tanpa error yang perlu dilaporkan |
| `completed_with_errors` | Proses selesai tetapi terdapat pesan atau lampiran yang gagal atau dilewati karena masalah |
| `failed` | Proses impor gagal dan tidak dapat diselesaikan |

Status tersebut harus mencerminkan kondisi backend yang sebenarnya.

Status `completed` tidak boleh digunakan jika terdapat kegagalan yang seharusnya dilaporkan sebagai error.

## 13. Hal yang Belum Ditentukan

Hal berikut masih memerlukan pembahasan atau pengujian:

- Variasi format ekspor WhatsApp yang benar-benar digunakan setelah arsip asli diperiksa.
- Timezone final untuk seluruh arsip.
- Penanganan reply/quote, edit, delete, reactions, dan pesan sistem secara lengkap.
- Strategi final deduplikasi lintas ekspor berbeda tanpa source message ID stabil.
- Penanganan beberapa arsip yang berasal dari percakapan yang sama.
- Strategi upload arsip besar jika batas sumber nantinya berubah.
- Detail antrean worker dan kebijakan retry.
- Dukungan media tahap 2 dan tahap 3.
- Kebijakan retensi arsip mentah setelah impor selesai.
- Mekanisme pemulihan jika worker berhenti di tengah proses.
- Constraint database final untuk memastikan satu pesan hanya memiliki satu status starred per role.
- Detail endpoint untuk menambah dan menghapus tanda bintang.
- Detail endpoint dan mekanisme pengambilan daftar Starred Messages berdasarkan role aktif.
- Tampilan dan navigasi halaman Starred Messages.
- Penanganan metadata starred dari arsip WhatsApp apabila format sumber menyediakannya.
- Struktur penyimpanan dan endpoint untuk menambah atau menghapus tanda bintang.
- Tampilan dan navigasi halaman Starred Messages.

## 14. Dokumen Terkait

- `../OURS-PROJECT-OVERVIEW.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `../technical/OURS-API.md`
- `../technical/OURS-DATA-MODEL.md`
- `../technical/OURS-SECURITY.md`

---

## Catatan Pemeliharaan

Dokumen ini menjadi acuan perilaku dan ruang lingkup fitur impor Our Chats.

Perubahan harus diselaraskan dengan API, Data Model, dan Security. Hal yang belum diputuskan tetap berstatus TBD sampai dibahas dan disetujui.

Jangan menganggap fitur atau dukungan media telah tersedia hanya karena sudah tercantum dalam rancangan ini.
