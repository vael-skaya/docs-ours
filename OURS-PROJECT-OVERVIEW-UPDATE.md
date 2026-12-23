# Catatan Pembaruan — OURS-PROJECT-OVERVIEW

> **Status dokumen: Arsip historis — bukan sumber keputusan aktif.**
>
> Catatan dalam dokumen ini merupakan usulan pembaruan dari tahap sebelumnya. Keputusan yang berlaku harus mengikuti dokumentasi utama dan dokumen teknis terbaru. Jangan menerapkan kembali isi dokumen ini tanpa melakukan verifikasi terhadap keputusan terbaru.

## 4.2 Identitas dan role

Sakha dan Aya menggunakan satu Google Account bersama untuk autentikasi awal. Backend memverifikasi Google ID token dan memeriksa `sub` terhadap allowlist.

Ours menyediakan dua konteks role: `sakha` dan `aya`. Keduanya dapat dipilih pada perangkat yang terdaftar. Role aktif adalah konteks penggunaan aplikasi, bukan bukti identitas fisik orang yang sedang memegang perangkat.

Backend harus membedakan Google identity, active role, device identity, primary device owner, role session, dan authorization.

## 4.3 Batas dan kepemilikan perangkat

Ours mendukung maksimal **empat perangkat unik aktif secara keseluruhan**.

- Setiap perangkat dapat mengakses kedua role.
- Tidak ada batas maksimal dua perangkat per role.
- Satu perangkat dengan dua sesi role tetap dihitung sebagai satu perangkat unik.
- Setiap perangkat memiliki satu pemilik utama tetap: `sakha` atau `aya`.
- Pemilik utama ditetapkan saat registrasi atau melalui administrasi server dan tidak berubah ketika role aktif berganti.
- Whereabouts dan routing Signals menggunakan pemilik utama perangkat, bukan role yang sedang aktif.
- Model/manufacturer HP hanya informasi tampilan; installation ID menjadi identifier instalasi.

## 4.4 Sesi dan pencabutan akses

Setiap perangkat dapat memiliki sesi Sakha dan Aya yang terpisah. Berpindah role mengaktifkan sesi role tujuan yang masih valid tanpa mengharuskan Google Sign-In ulang.

Ours tidak menyediakan tombol/alur logout pengguna untuk penggunaan normal. Aplikasi mempertahankan sesi secara otomatis selama sesi perangkat masih valid.

**Revoke** adalah pencabutan akses administratif dari server, bukan logout dan bukan akibat aplikasi ditutup. Revoke:
- menandai perangkat sebagai `revoked`;
- mencabut kedua sesi role pada perangkat;
- menolak refresh token terkait;
- membuat backend menolak access token perangkat pada request berikutnya, meskipun JWT belum kedaluwarsa;
- langsung membebaskan slot kuota perangkat aktif;
- mempertahankan record perangkat untuk audit.

## 4.5 Token sesi

Desain yang diterima untuk rancangan:
- Access token: JWT, rekomendasi masa berlaku 15 menit.
- Refresh token: opaque token, masa berlaku awal 12 bulan.
- Refresh token dirotasi setiap kali refresh berhasil dan disimpan sebagai hash di backend.
- Sliding expiration dapat memperpanjang sesi sesuai kebijakan server. Batas absolut dan idle timeout ditetapkan sebelum implementasi.

## 4.6 Our Chats

Sumber impor pertama adalah ekspor WhatsApp TXT dengan media. Tahap awal memprioritaskan pesan teks dan mempertahankan metadata/placeholder lampiran yang belum didukung. Stiker gambar statis dan media lain dapat ditambahkan bertahap; stiker animasi, GIF, video, dan audio ditunda dari tahap awal.

Impor diproses maksimal 25 pesan per batch dengan retry dan deduplikasi idempotent. Algoritma fingerprint awal menggunakan SHA-256 atas data pesan yang dinormalisasi secara konservatif dan akan divalidasi terhadap arsip asli.

## 4.7 Our Memories

Satu memory dapat memiliki banyak foto. Metadata disimpan di PostgreSQL dan file foto disimpan di MinIO.

## 4.8 Whereabouts dan Signals

Whereabouts tetap on-demand. Perangkat target ditentukan berdasarkan pemilik utama perangkat, bukan role aktif. Jika hanya ada satu perangkat aktif milik role target, perangkat dipilih otomatis; jika ada beberapa, pengguna memilih perangkat berdasarkan nama/model dan pembeda yang cukup. Riwayat hanya disimpan ketika role pelacak memilih “Simpan pelacakan”; riwayat hanya dapat dilihat oleh role penyimpan. Retensi otomatis tidak diterapkan. Aksi hapus di aplikasi mengubah status menjadi `hidden` dan data dapat dipulihkan.

Signals ditujukan ke role tertentu dan dikirim ke seluruh perangkat aktif yang memiliki pemilik utama (`owner_role`) sesuai role tujuan. Pengiriman dilacak per perangkat; kegagalan satu perangkat tidak menghentikan pengiriman ke perangkat lain. Role yang sedang aktif di perangkat tidak memengaruhi routing.

## 4.9 Music, Games, dan UI

Home menggunakan mini player fixed di atas bottom navigation. Mini player tidak ikut scroll. Ketika dibuka, mini player berkembang menjadi full player melalui shared element transition. Saat playback berhenti/jeda dengan track tersedia, mini player dapat bertransisi ke tampilan kaset ringkas dengan animasi menggulung dan menyusut.

Daftar awal Games: UNO, Ludo, Ular Tangga, Wordle, dan Susun Kata. Strategi aset menggunakan kombinasi vector (SVG/VectorDrawable), Compose Canvas/animation, dan WebP sesuai kebutuhan. Music dan Games belum termasuk v0.1.
