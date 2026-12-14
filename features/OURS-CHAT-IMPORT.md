# OURS — Chat Import

> **Status:** Planned — spesifikasi parser dan impor awal
> **Sumber pertama:** WhatsApp TXT export with media
> **Penyimpanan:** PostgreSQL untuk pesan/metadata, MinIO untuk file media yang didukung

## 1. Tujuan dan batasan tahap awal

Our Chats adalah arsip percakapan WhatsApp yang diimpor, bukan sistem chat baru.

Tahap awal memprioritaskan:
- Pesan teks.
- Pengirim dan timestamp.
- Urutan pesan.
- Pesan multi-baris.
- Metadata lampiran dan placeholder untuk media yang belum didukung.

Sumber arsip yang disiapkan pengguna berada di `D:\skaya\arsip-chat\arsip-chat-masa-pkl.txt`. File harus diunggah atau disediakan ke proses impor yang berwenang; path lokal Windows tersebut bukan path yang dapat dibaca langsung oleh server.

## 2. Format sumber yang diketahui

Contoh ekspor dengan media:

```text
08/08/25 17.36 - aya: sakha, makasih banyaaak udah ngelarin tdes
08/08/25 17.37 - kha: sama-sama aya
08/08/25 18.18 - aya: iyaaa, sama-sama. maaf banget kalo tiba-tiba
08/08/25 18.18 - aya: ‎STK-20250808-WA0030.webp (file terlampir)
```

Contoh salinan chat:

```text
[8/8/2025, 17.36] aya: sakha, makasih banyaaak udah ngelarin tdes
[8/8/2025, 17.37] kha: sama-sama aya
```

Sumber utama yang dipilih adalah ekspor TXT dengan media karena nama file lampiran dapat dipertahankan. Format salinan chat dapat dipertimbangkan sebagai format tambahan setelah parser utama stabil.

## 3. Aturan parsing

- Kenali awalan pesan berdasarkan pola timestamp dan pemisah pengirim.
- Baris berikutnya yang tidak cocok dengan pola awal pesan baru dianggap lanjutan isi pesan sebelumnya.
- Kenali pesan sistem WhatsApp yang tidak memiliki pengirim biasa dan klasifikasikan terpisah.
- Normalisasi tanggal/waktu ke representasi internal yang konsisten; timezone sumber harus ditetapkan dari konteks arsip dan tidak boleh ditebak diam-diam.
- Pertahankan teks asli sedekat mungkin. Jangan menghapus tanda baca, emoji, kapitalisasi, atau whitespace secara agresif.
- Lampiran yang muncul sebagai baris terpisah perlu dikaitkan ke pesan yang benar berdasarkan struktur arsip dan urutannya.
- Nama file, ekstensi, MIME/type hasil identifikasi, dan status impor disimpan sebagai metadata lampiran.

## 4. Dukungan media bertahap

### Tahap 1 — teks dan placeholder

- Impor pesan teks.
- Catat nama file dan tipe lampiran jika tersedia.
- Tampilkan placeholder untuk media yang belum diimpor.
- Stiker animasi, GIF, video, dan audio belum perlu dirender.

### Tahap 2 — gambar dan stiker statis

- Impor foto/gambar umum dan stiker statis WebP.
- Simpan objek di MinIO dan metadata di PostgreSQL.
- Pertahankan nama file asli sebagai metadata, bukan sebagai object key publik.

### Tahap 3 — media kompleks

Evaluasi stiker animasi, GIF, video, audio, dan voice note setelah format sumber serta kebutuhan pemutaran diketahui. Jangan mengonversi semua media animasi saat impor awal. Pertahankan placeholder dan metadata sumber agar dukungan dapat ditambahkan kemudian.

## 5. Batch dan progres

- Satu batch berisi maksimal **25 pesan**.
- Batch diproses secara terkontrol/sekuensial pada tahap awal; bukan 25 request paralel.
- Backend melaporkan progres berdasarkan jumlah pesan yang berhasil diproses.
- Batch gagal dapat dicoba ulang.
- Retry tidak boleh menggandakan pesan yang sudah tersimpan.
- Proses impor menyimpan status, ringkasan hasil, dan error yang aman untuk debugging.

## 6. Fingerprint dan deduplikasi

Kandidat awal menggunakan SHA-256 atas representasi pesan kanonis.

Urutan prioritas:
1. Jika sumber menyediakan identifier pesan yang stabil dan dapat dipercaya, gunakan identifier tersebut sebagai kunci deduplikasi sumber.
2. Jika tidak tersedia, hitung fingerprint dari kombinasi identitas percakapan/sumber, timestamp ternormalisasi, pengirim ternormalisasi, tipe pesan, isi teks yang dipertahankan secara konservatif, metadata/nama lampiran, dan occurrence index untuk membedakan pesan identik.
3. Simpan komponen pembentuk fingerprint atau metadata diagnostik yang diperlukan untuk audit parser.

Jangan menggunakan isi pesan saja atau timestamp saja sebagai kunci. Dua pesan yang sama persis pada menit yang sama tetap dapat merupakan dua kejadian berbeda. Occurrence index harus ditentukan dari urutan pesan sumber yang stabil, bukan nomor urut lokal per batch.

Fingerprint SHA-256 adalah rancangan awal dan wajib diuji terhadap arsip nyata, termasuk:
- Pesan identik berurutan.
- Pesan multi-baris.
- Pesan dengan beberapa lampiran.
- Ekspor dengan media dibandingkan ekspor tanpa media.
- Impor ulang batch yang sama.
- Impor arsip yang saling tumpang tindih.

Gunakan constraint unik di PostgreSQL pada cakupan sumber/percakapan yang tepat. Operasi impor harus idempotent.

## 7. Model data konseptual

- `chat_imports`: satu proses impor, sumber, status, ringkasan, waktu mulai/selesai.
- `conversations`: arsip percakapan.
- `chat_messages`: pesan teks/metadata, timestamp, pengirim, source key, fingerprint, occurrence.
- `chat_message_attachments`: relasi satu-ke-banyak lampiran per pesan.
- `media_objects`: metadata object MinIO untuk file yang berhasil diimpor.

## 8. Privasi dan integritas

- Hak impor dan baca diperiksa di backend.
- Arsip mentah dan media tidak dibuat publik.
- Path lokal pengguna tidak boleh diasumsikan tersedia pada server.
- File yang gagal diimpor tidak boleh diam-diam dianggap berhasil.
- Pesan asli tidak boleh diubah hanya untuk memudahkan rendering.

## 9. Belum ditetapkan

- Format final dan variasi ekspor setelah file asli diperiksa.
- Timezone yang benar untuk seluruh arsip.
- Penanganan reply/quote, edit, delete, reactions, dan pesan sistem secara lengkap.
- Strategi final deduplikasi lintas ekspor berbeda yang tidak memiliki source message ID stabil.
- Batas ukuran file dan strategi upload arsip besar.
- Dukungan media tahap 2 dan tahap 3.
