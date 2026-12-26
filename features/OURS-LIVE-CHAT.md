# OURS — Pesan

> **Status:** Active — spesifikasi fitur
> **Nama antarmuka:** Pesan
> **Platform awal:** Android — Kotlin + Jetpack Compose
> **Cakupan:** Percakapan realtime dan interaksi ajakan Games

## 1. Overview

Pesan merupakan fitur percakapan realtime antara role Sakha
dan Aya di Ours.

Pesan digunakan untuk percakapan baru. Our Chats merupakan
fitur terpisah untuk membaca arsip percakapan yang diimpor.
Data arsip tidak otomatis menjadi pesan realtime.

## 2. Akses dan Navigasi

- Pesan dapat dibuka dari Home.
- Notifikasi pesan atau ajakan Games dapat membuka Pesan
  dengan konteks terkait.
- Selama permainan berlangsung, pemain dapat membuka
  percakapan tanpa mengakhiri sesi permainan.
- Nama yang ditampilkan kepada pengguna adalah Pesan.

## 3. Percakapan

Pesan mendukung pengiriman dan penerimaan pesan realtime
antara kedua role.

Backend memvalidasi role pengirim dari sesi yang aktif.
Klien tidak dapat menetapkan identitas pengirim secara bebas.

Pesan disimpan sebagai data percakapan, bukan sebagai
notifikasi atau event permainan. Notifikasi dapat merujuk
pesan atau ajakan yang relevan tanpa menjadi sumber data utama.

## 4. Ajakan Games

Ajakan ditampilkan sebagai kartu di Pesan dengan informasi
pengirim, permainan, dan status ajakan.

Penerima dapat menerima atau menolak ajakan yang masih
pending. Pengirim dapat membatalkan ajakan yang masih pending.

Status yang digunakan:

- `pending`
- `accepted`
- `declined`
- `expired`
- `cancelled`

Notifikasi ajakan membuka kartu terkait di Pesan.
Setelah ajakan diterima, navigasi menuju sesi permainan
mengikuti status sesi yang dikonfirmasi backend.

Status ajakan tidak menggantikan status sesi Games.
Perubahan status harus divalidasi server agar tindakan
bersamaan tidak menghasilkan dua sesi dari satu ajakan.

## 5. Realtime dan Pemulihan

Klien menerima pembaruan percakapan dan ajakan melalui
kanal realtime yang terautentikasi.

Setelah koneksi terputus, klien mengambil kembali data
yang belum diterima. Data dari server menjadi acuan untuk
status ajakan dan sesi permainan.

Detail pengiriman ulang, deduplikasi, pagination, dan
indikator pengiriman pesan mengikuti kontrak API.

## 6. Privasi dan Akses

- Hanya role yang berwenang dapat mengakses percakapan.
- Pergantian role tidak boleh membocorkan cache atau
  tampilan role sebelumnya.
- Notifikasi mengikuti kebijakan role dan perangkat Ours.
- Akses terhadap ajakan dan sesi dibatasi kepada peserta.
- Pesan tidak mengubah atau menulis ulang arsip Our Chats.

## 7. State Antarmuka

Antarmuka perlu menangani loading, percakapan kosong,
koneksi terputus, pengiriman gagal, dan pemulihan koneksi.

Kartu ajakan menampilkan status terakhir dari server.
Tombol menerima atau menolak tidak tersedia apabila
ajakan sudah tidak pending.

## 8. Hal yang Belum Ditentukan

- Dukungan lampiran dan jenis media.
- Kebijakan edit, hapus, dan retensi pesan.
- Indikator mengetik dan detail tanda baca.
- Batas waktu kedaluwarsa ajakan.
- Kebijakan retry dan penyimpanan lokal.
- Detail desain kartu ajakan dan panel percakapan saat bermain.

## 9. Dokumentasi Terkait

- `OURS-HOME.md`
- `OURS-GAMES.md`
- `../technical/OURS-API.md`
- `../technical/OURS-DATA-MODEL.md`
- `../technical/OURS-SECURITY.md`
