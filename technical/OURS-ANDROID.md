# OURS — Android Application

> **Status dokumen:** Draft teknis  
> **Status proyek:** Perencanaan dan pengembangan bertahap  
> **Platform:** Android  
> **Package:** `id.skaya.ours`  
> **Bahasa:** Kotlin  
> **UI Framework:** Jetpack Compose

---

## 1. Tujuan Dokumen

Dokumen ini menjelaskan rancangan teknis aplikasi Android Ours, meliputi teknologi, arsitektur aplikasi, pengelolaan state, sistem desain, penyimpanan lokal, komunikasi backend, lifecycle, permission, dan strategi pengujian.

Dokumen ini menjadi acuan implementasi sisi Android. Detail perilaku dan kebutuhan masing-masing fitur tetap mengikuti dokumentasi fitur terkait.

Hal yang belum diputuskan secara eksplisit ditandai sebagai **TBD (To Be Determined)** dan tidak boleh dianggap sebagai keputusan final.

## 2. Teknologi Android

Teknologi utama yang digunakan atau direncanakan:

| Komponen | Teknologi |
|---|---|
| Bahasa | Kotlin |
| UI Framework | Jetpack Compose |
| Arsitektur | MVVM |
| Asynchronous | Kotlin Coroutines |
| Reactive State | Kotlin Flow / StateFlow |
| Dependency Injection | TBD |
| Local Preferences | Jetpack DataStore |
| Structured Local Database | Room, jika diperlukan |
| Networking | TBD |
| Image Loading | TBD |
| Push Notification | Firebase Cloud Messaging |
| Realtime | WebSocket / Socket.IO |
| Location | Fused Location Provider |
| Secure Key Storage | Android Keystore |

Pemilihan library tambahan harus mempertimbangkan kompatibilitas, pemeliharaan, keamanan, ukuran aplikasi, dan performa.

Versi Android Gradle Plugin, Kotlin, Compose BOM, Gradle, serta minimum Android SDK ditetapkan ketika konfigurasi proyek dibuat.

## 3. Prinsip Pengembangan

1. **Maintainable:** struktur kode harus mudah dipahami, diuji, dan dikembangkan.
2. **Modular:** setiap domain fitur memiliki batas tanggung jawab yang jelas.
3. **Lifecycle-aware:** operasi mengikuti lifecycle Android dan tidak mengasumsikan aplikasi selalu aktif.
4. **Offline-aware:** kondisi tanpa jaringan harus ditangani dengan benar.
5. **Backend-authoritative:** backend menjadi sumber kebenaran untuk data bersama, autentikasi, dan otorisasi.
6. **Secure by design:** data sensitif dan kredensial tidak disimpan sembarangan.
7. **Performance-conscious:** penggunaan CPU, RAM, baterai, jaringan, dan penyimpanan diperhatikan.
8. **Accessible:** antarmuka memperhatikan kontras, ukuran teks, dan aksesibilitas.
9. **Consistent:** komponen, warna, tipografi, dan interaksi mengikuti design system Ours.

## 4. Arsitektur Aplikasi

Aplikasi menggunakan pendekatan MVVM dengan pemisahan tanggung jawab UI, Domain, dan Data.

### 4.1 Presentation Layer

Bertanggung jawab atas:

- Jetpack Compose UI.
- Navigation.
- ViewModel.
- UI State.
- User interaction.
- Penerapan design system dan theme.

UI tidak boleh berisi proses bisnis kompleks atau akses database secara langsung.

### 4.2 Domain Layer

Bertanggung jawab atas:

- Business rules.
- Use cases.
- Domain models.
- Kontrak repository.
- Validasi proses yang menjadi tanggung jawab aplikasi.

Domain Layer tidak bergantung langsung pada Jetpack Compose atau implementasi penyimpanan tertentu.

### 4.3 Data Layer

Bertanggung jawab atas:

- Repository implementation.
- Remote data source.
- Local data source.
- DTO dan pemetaan model.
- Penyimpanan preferensi.
- Sinkronisasi data.
- Penanganan error jaringan.

### 4.4 Alur komunikasi

```text
Compose UI
    |
ViewModel
    |
Use Case
    |
Repository
   / \
  /   \
Local  Remote
Data   Data
       |
    Backend API
```

Repository mengatur sumber data yang digunakan dan menentukan bagaimana data lokal serta remote disinkronkan.

## 5. Struktur Package

Struktur awal yang direkomendasikan:

```text
id.skaya.ours/
├── app/
│   ├── OursApplication.kt
│   └── MainActivity.kt
│
├── core/
│   ├── common/
│   ├── designsystem/
│   ├── navigation/
│   ├── network/
│   ├── database/
│   ├── datastore/
│   ├── security/
│   └── notifications/
│
├── data/
│   ├── auth/
│   ├── device/
│   ├── preferences/
│   └── ...
│
├── domain/
│   ├── auth/
│   ├── device/
│   ├── preferences/
│   └── ...
│
└── feature/
    ├── onboarding/
    ├── home/
    ├── chats/
    ├── memories/
    ├── signals/
    ├── whereabouts/
    ├── notifications/
    └── settings/
```

Struktur dapat berkembang mengikuti kompleksitas aplikasi. Pemisahan menjadi Gradle module tersendiri dilakukan ketika memang memberikan manfaat terhadap isolasi, build, atau pemeliharaan.

## 6. UI Architecture dan State Management

Jetpack Compose menggunakan pendekatan deklaratif.

Ketentuan implementasi:

- UI dibangun dari state.
- ViewModel mengelola state dan menerima user action.
- UI mengamati state melalui mekanisme lifecycle-aware.
- Perubahan state menghasilkan pembaruan UI.
- Business logic tidak ditempatkan di Composable.
- Efek samping seperti request jaringan dikelola di luar komposisi UI.
- State sementara dan state yang perlu dipertahankan harus dibedakan.

Setiap halaman sebaiknya memiliki representasi kondisi yang jelas, misalnya:

- Initial.
- Loading.
- Success.
- Empty.
- Error.
- Offline atau pending, jika relevan.

UI tidak boleh menampilkan operasi sebagai berhasil sebelum hasilnya benar-benar dikonfirmasi oleh sumber yang berwenang.

## 7. Design Direction

Arah visual Ours menggunakan pendekatan **Balanced Playful**.

Prinsip utamanya:

- Minimalism modern sebagai dasar.
- Ilustrasi cute secara terukur untuk memberikan karakter personal.
- Komponen rounded dengan proporsi yang konsisten.
- Tampilan bersih dan tetap profesional.
- Animasi halus dan memiliki tujuan.
- Menghindari tampilan yang terlalu kaku seperti dashboard SaaS.
- Tidak menggunakan gradient, glow, atau dekorasi berlebihan.

Ours harus terasa hangat dan personal tanpa mengorbankan keterbacaan maupun kemudahan penggunaan.

Detail rancangan halaman dan interaksi dijelaskan pada `features/OURS-UI-UX.md`.

## 8. Design System

Design system menjadi sumber utama komponen dan token visual.

### 8.1 Appearance

Pilihan Appearance:

| Value | Perilaku |
|---|---|
| `light` | Menggunakan tampilan terang |
| `dark` | Menggunakan tampilan gelap |
| `system` | Mengikuti pengaturan sistem Android |

Warna latar tidak menggunakan putih murni `#FFFFFF` atau hitam murni `#000000` sebagai warna utama. Gunakan warna soft yang nyaman dilihat.

### 8.2 Color Theme

Tersedia dua pilihan Color Theme:

| Value | Nama | HEX |
|---|---|---|
| `skaya_blue` | Skaya Blue | `#6A7BFF` |
| `pink` | Pink | `#FE0094` |

Keduanya merupakan pilihan tema utama dengan kedudukan yang setara.

Color Theme diterapkan melalui semantic design tokens, bukan hanya mengganti warna tombol tertentu.

### 8.3 Semantic Color

Warna semantic tetap memiliki makna fungsional:

- Error.
- Success.
- Warning.
- Information.
- Primary text.
- Secondary text.
- Surface.
- Background.
- Outline dan divider.

Warna error atau success tidak otomatis berubah menjadi warna aksen hanya karena pengguna memilih Pink atau Skaya Blue.

### 8.4 Typography

Gunakan tipografi yang konsisten dan mudah dibaca.

Arah tipografi Ours menggunakan **Plus Jakarta Sans**. File font perlu dibundel sebagai resource aplikasi agar tampilan tetap konsisten tanpa koneksi internet.

### 8.5 Component

Komponen umum dikelola secara terpusat, antara lain:

- Button.
- Text field.
- Card.
- Dialog.
- Bottom sheet.
- Navigation bar.
- Top app bar.
- Badge.
- Loading indicator.
- Empty state.
- Error state.

Komponen harus mendukung Light dan Dark Appearance serta kedua Color Theme.

## 9. Role-Based Personalization

Preferensi tampilan disimpan secara terpisah untuk role `sakha` dan `aya`.

Setiap role memiliki dua pengaturan:

- Appearance.
- Color Theme.

Perubahan pengaturan pada satu role tidak boleh mengubah preferensi role lainnya.

### 9.1 Penyimpanan

Preferensi disimpan di dua tempat:

1. **Android local storage:** untuk penerapan instan, persistensi lokal, dan penggunaan offline.
2. **Backend:** untuk sinkronisasi preferensi antarsesi dan antarperangkat.

Data lokal menggunakan Jetpack DataStore karena preferensi ini merupakan data konfigurasi sederhana, bukan kumpulan data relasional.

### 9.2 Local-first behavior

Ketika pengguna mengubah preferensi:

1. Aplikasi menyimpan perubahan ke penyimpanan lokal.
2. UI segera menerapkan perubahan tanpa menunggu respons server.
3. Aplikasi menandai perubahan sebagai pending synchronization.
4. Aplikasi mengirim perubahan ke backend ketika jaringan tersedia.
5. Backend memvalidasi role berdasarkan sesi aktif.
6. Backend menyimpan perubahan dan mengembalikan versi terbaru.
7. Aplikasi memperbarui metadata sinkronisasi lokal.

Dengan demikian, pengguna tetap dapat mengganti tema ketika offline.

### 9.3 Sinkronisasi

Setiap konfigurasi memiliki `version` yang dikelola backend.

Android mengirim versi terakhir yang diketahui sebagai `expected_version` ketika memperbarui preferensi.

Jika versi tidak cocok:

- Backend mengembalikan konflik.
- Android tidak boleh menimpa data terbaru secara diam-diam.
- Aplikasi mengambil konfigurasi terbaru.
- Perubahan lokal yang belum tersinkronisasi harus ditangani melalui mekanisme resolusi konflik yang eksplisit.

Ketika role berganti, aplikasi memuat preferensi milik role tujuan, baik dari cache lokal maupun hasil sinkronisasi backend.

Detail struktur tabel dan endpoint mengikuti:

- `technical/OURS-DATA-MODEL.md`
- `technical/OURS-API.md`

## 10. Icon System

Ikon aplikasi harus tersedia sebagai resource lokal dan dapat digunakan tanpa koneksi internet.

Ketentuan:

- Mengutamakan aset vektor.
- Menggunakan Android Vector Drawable XML untuk ikon UI yang sesuai.
- Ukuran dan visual ikon konsisten.
- Ikon tidak digantikan emoji.
- Ikon harus mendukung warna sesuai semantic design tokens.
- Aset ikon tidak perlu diunduh dari server ketika aplikasi berjalan.

Aset ilustrasi dapat menggunakan format lain sesuai kebutuhan visual dan performa.

## 11. App Icon dan Branding

Konsep ikon aplikasi Ours menggunakan **Interlocking Shapes**.

Konsep ini terdiri dari dua bentuk abstrak dengan sudut membulat yang saling terhubung. Keduanya merepresentasikan dua individu yang saling terhubung tanpa kehilangan identitas masing-masing.

Implementasi:

- Android Adaptive Icon.
- Vector Drawable sebagai sumber aset vektor.
- Foreground dan background dipisahkan sesuai format Adaptive Icon.
- Tidak menggunakan gradient.
- Bentuk utama tetap konsisten pada berbagai ukuran ikon.

Ikon aplikasi tidak otomatis berubah ketika pengguna mengganti Color Theme. Identitas brand tetap dipertahankan.

## 12. Motion dan Animation

Animasi digunakan untuk memperjelas hubungan antarhalaman, respons interaksi, dan perubahan state.

Arah motion:

- Shared-element transition.
- Transisi antarhalaman yang halus.
- Micro-interaction pada tombol dan komponen.
- Animasi perubahan state.
- Animasi list dan konten.
- Spring-like motion yang tidak berlebihan.

Ketentuan:

1. Animasi tidak boleh menghambat interaksi.
2. Hindari animasi yang mengganggu keterbacaan.
3. Perhatikan performa perangkat.
4. Gunakan kembali elemen visual secara konsisten ketika melakukan shared-element transition.
5. Sediakan pendekatan yang lebih sederhana ketika pengguna mengaktifkan pengurangan animasi pada sistem.

Shared-element dan morph transition harus diuji untuk memastikan teks, ikon, dan elemen penting tidak menghilang atau tertinggal selama transisi.

## 13. Navigation

Navigasi aplikasi dikelola secara terpusat.

Ketentuan:

- Perpindahan halaman mengikuti struktur navigasi aplikasi.
- State halaman dipertahankan jika memang dibutuhkan.
- Perpindahan role tidak boleh tertukar dengan perpindahan halaman biasa.
- Perubahan role harus mengaktifkan sesi dan preferensi role tujuan.
- Deep link harus divalidasi sebelum membuka resource yang dilindungi.

Struktur navigasi final mengikuti rancangan UI/UX dan perkembangan fitur.

## 14. Local Storage

Penyimpanan lokal digunakan untuk kebutuhan yang memang memerlukan persistensi pada perangkat.

| Jenis data | Penyimpanan yang direncanakan |
|---|---|
| Preferensi Appearance dan Color Theme | DataStore |
| Pending preference synchronization | DataStore atau penyimpanan lokal terstruktur |
| Data terstruktur offline | Room, jika diperlukan |
| Kredensial sesi | Penyimpanan aman sesuai dokumen Security |
| Private key perangkat | Android Keystore |
| Cache gambar dan media | Cache aplikasi |
| Data sementara | Internal app storage |

Data lokal bukan pengganti backend sebagai sumber kebenaran untuk data bersama.

Cache harus memiliki aturan invalidasi dan pembaruan yang jelas. Data sensitif tidak boleh disimpan dalam cache tanpa perlindungan yang sesuai.

### 14.1 Cache dan Offline Data Policy

Penyimpanan cache lokal harus mengikuti identitas akun, role, dan resource yang bersangkutan.

Ketentuan:

- Data cache harus dipisahkan berdasarkan akun dan role aktif.
- Cache milik role Sakha tidak boleh ditampilkan atau digunakan ketika aplikasi sedang berada dalam konteks role Aya, begitu pula sebaliknya.
- Data lokal hanya boleh digunakan untuk mempercepat pemuatan dan menyediakan akses offline terhadap data yang sebelumnya telah tersedia.
- Data cache tidak boleh dianggap sebagai sumber kebenaran terbaru ketika backend dapat diakses.
- Aplikasi harus dapat membedakan data yang masih valid, data yang belum diperbarui, dan data yang belum berhasil disinkronkan.
- Ketika data ditampilkan dari cache dalam kondisi offline, aplikasi harus memberikan indikasi bahwa data tersebut merupakan salinan lokal.
- Data sensitif harus disimpan pada penyimpanan internal aplikasi dengan perlindungan yang sesuai.
- Kredensial autentikasi tidak boleh disimpan sebagai bagian dari cache data fitur.
- Ketika sesi dinyatakan tidak valid atau perangkat dicabut, aplikasi harus menghentikan akses terhadap cache yang terkait dengan sesi tersebut.
- Pembersihan cache tidak boleh menghapus data backend.

Masa berlaku cache, batas ukuran penyimpanan lokal, dan strategi pembersihan otomatis ditentukan berdasarkan kebutuhan masing-masing fitur.

## 15. Networking dan Backend Integration

Komunikasi Android dengan backend menggunakan HTTPS REST API.

Ketentuan:

- Semua endpoint mengikuti prefix `/api/v1/ours/`.
- Format pertukaran data menggunakan JSON kecuali endpoint tertentu memerlukan format lain.
- Request yang memerlukan autentikasi menggunakan sesi role yang sesuai.
- Token tidak boleh dicatat ke log.
- Error HTTP harus dipetakan menjadi kondisi yang dapat ditangani UI.
- Timeout dan kegagalan jaringan harus ditangani.
- Request yang aman untuk diulang dapat menggunakan retry dengan batas yang jelas.
- Operasi yang berpotensi menghasilkan duplikasi harus mengikuti idempotency policy jika disediakan API.

WebSocket atau Socket.IO digunakan untuk kebutuhan realtime ketika koneksi tersedia. HTTP API tetap menjadi jalur utama untuk pengambilan dan perubahan data umum.

### 15.1 Push Notification Handling

Push notification menggunakan Firebase Cloud Messaging (FCM).

Ketentuan:

- Payload push menggunakan `notification_id` yang diterbitkan backend sebagai identifier notifikasi internal.
- Android harus mempertahankan `notification_id` ketika memproses pesan FCM.
- Pengiriman ulang dengan `notification_id` yang sama tidak boleh menghasilkan notifikasi internal atau tampilan notifikasi baru yang dianggap sebagai event berbeda.
- Android harus menerapkan deduplikasi berdasarkan `notification_id`, termasuk ketika notifikasi sebelumnya masih tampil, sudah diproses, atau telah ditutup pengguna.
- Notification tag dan identifier notifikasi Android dapat digunakan untuk mengelola tampilan serta pembaruan notifikasi yang sama.
- Android harus memiliki mekanisme pencatatan identifier notifikasi yang telah diproses menggunakan penyimpanan lokal yang sesuai.
- Pencatatan identifier tidak boleh hanya bergantung pada state Activity, ViewModel, atau proses aplikasi yang dapat hilang ketika aplikasi dihentikan.
- Push notification hanya berfungsi sebagai pemberitahuan. Untuk memperoleh detail resource, aplikasi tetap menggunakan API dengan autentikasi dan otorisasi yang sesuai.
- Payload FCM tidak boleh dianggap sebagai sumber kebenaran status resource.
- Penanganan permission, token refresh, serta kondisi aplikasi foreground dan background harus mengikuti lifecycle dan ketentuan Android.
- Kegagalan memproses push tidak boleh menyebabkan aplikasi menganggap resource backend telah berhasil diperbarui.
- Jika aplikasi harus mengendalikan deduplikasi sebelum notifikasi ditampilkan, mekanisme pengiriman FCM harus memungkinkan aplikasi memproses payload terlebih dahulu sebelum membuat notifikasi Android.
- Penanganan notifikasi tidak boleh bergantung pada tampilan otomatis FCM yang melewati mekanisme deduplikasi aplikasi.
- Pembuatan atau pembaruan notifikasi Android harus menggunakan hasil pemeriksaan `notification_id` dari penyimpanan lokal yang persisten.

Detail implementasi penyimpanan identifier, masa penyimpanan catatan deduplikasi, dan pengelolaan notifikasi ditetapkan ketika integrasi FCM dimulai.


## 16. Lifecycle dan Background Execution

Android memiliki batasan terhadap pekerjaan yang berjalan ketika aplikasi berada di background.

Implementasi harus mempertimbangkan:

- Activity dan process lifecycle.
- Foreground service.
- WorkManager untuk pekerjaan tertunda yang sesuai.
- Notification permission.
- Location permission.
- Network availability.
- Battery optimization.
- Pembatasan background dari produsen perangkat.

Pekerjaan yang membutuhkan eksekusi terus-menerus tidak boleh diasumsikan dapat berjalan hanya dengan coroutine atau proses background biasa.

Untuk Whereabouts, layanan lokasi harus mengikuti izin Android dan ketentuan foreground service yang berlaku. Notifikasi sistem harus transparan ketika layanan memerlukannya.

## 17. Asset Management

Aset statis yang dibutuhkan aplikasi sebaiknya dibundel di APK.

Contoh:

- App icon.
- Logo.
- UI icon.
- Ilustrasi.
- Font.
- Asset animasi tertentu.

Pemilihan format:

| Aset | Format yang dipertimbangkan |
|---|---|
| Ikon sederhana | Vector Drawable |
| Ilustrasi vektor | Vector Drawable atau format vektor yang didukung pipeline |
| Foto dan ilustrasi raster | WebP atau format raster sesuai kebutuhan |
| Animasi kompleks | Format animasi yang sesuai dengan kebutuhan dan performa |

Optimalkan ukuran dan resolusi aset. Hindari menyimpan banyak variasi aset yang sebenarnya dapat dihasilkan dari komponen atau token desain.

## 18. Permission Management

Permission diminta ketika pengguna mulai menggunakan fitur yang membutuhkannya, bukan seluruhnya saat pertama kali membuka aplikasi.

Ketentuan:

- Jelaskan tujuan permission sebelum memunculkan dialog sistem ketika konteksnya membutuhkan penjelasan.
- Jangan meminta permission yang tidak diperlukan.
- Tangani permission yang ditolak.
- Sediakan alternatif UI ketika fitur tidak dapat digunakan.
- Jangan melewati kontrol permission Android.
- Jangan melakukan pelacakan lokasi secara tersembunyi.

Permission lokasi dan notifikasi harus mengikuti kebutuhan masing-masing fitur serta versi Android.

## 19. Accessibility

Antarmuka perlu memperhatikan:

- Content description pada ikon yang bermakna.
- Kontras warna yang memadai.
- Ukuran target sentuh yang nyaman.
- Skalabilitas teks.
- Dukungan screen reader.
- Urutan fokus yang logis.
- Informasi yang tidak disampaikan hanya melalui warna.
- Pengurangan animasi jika diminta oleh pengaturan sistem.

Komponen custom harus diuji menggunakan accessibility service Android.

## 20. Error Handling

Error harus dikelompokkan berdasarkan sumbernya:

- Authentication error.
- Authorization error.
- Validation error.
- Network error.
- Server error.
- Local storage error.
- Permission error.
- Device capability error.

UI menampilkan pesan yang dapat dipahami pengguna tanpa membocorkan detail internal, token, atau informasi sensitif.

Kegagalan operasi harus dapat dibedakan dari kondisi pending atau belum tersinkronisasi.

## 21. Performance dan Testing

### 21.1 Performance

Perhatikan:

- Recomposition yang tidak diperlukan.
- Penggunaan state yang terlalu luas.
- Ukuran aset.
- Penggunaan RAM.
- Beban CPU.
- Konsumsi baterai.
- Jumlah request jaringan.
- Pengelolaan coroutine.
- Lifecycle-aware collection.
- Performa animasi dan transisi.

### 21.2 Testing

Pengujian direncanakan mencakup:

- Unit test untuk domain dan use case.
- Repository test.
- ViewModel test.
- UI test untuk Composable.
- Navigation test.
- DataStore persistence test.
- Preference synchronization test.
- Offline dan conflict handling test.
- Authentication dan session flow test.
- Permission dan lifecycle test.
- Performance test untuk halaman dan animasi penting.

Pengujian harus mencakup kedua role serta Light, Dark, Skaya Blue, dan Pink.

## 22. Development Workflow

Urutan pengembangan yang disarankan:

1. Menyiapkan konfigurasi Android project.
2. Menyiapkan struktur package dan dependency.
3. Membuat core design system.
4. Menyiapkan navigation.
5. Menyiapkan network dan error handling.
6. Menyiapkan local storage.
7. Mengintegrasikan autentikasi dan device session.
8. Mengintegrasikan role switching.
9. Mengintegrasikan preference storage dan synchronization.
10. Mengembangkan halaman dan fitur secara bertahap.

Perubahan arsitektur atau dependency utama perlu dicatat agar konsisten dengan dokumentasi proyek.

## 23. Keputusan yang Sudah Ditetapkan

- Platform awal Ours adalah Android.
- Bahasa pemrograman Kotlin.
- UI menggunakan Jetpack Compose.
- Package aplikasi `id.skaya.ours`.
- Arah visual menggunakan Balanced Playful.
- Appearance mendukung Light, Dark, dan System.
- Color Theme terdiri dari Skaya Blue `#6A7BFF` dan Pink `#FE0094`.
- Warna latar utama tidak menggunakan putih murni atau hitam murni.
- Preferensi Appearance dan Color Theme disimpan terpisah untuk role Sakha dan Aya.
- Preferensi disimpan di perangkat dan backend.
- Perubahan preferensi diterapkan secara lokal terlebih dahulu dan disinkronkan ke backend.
- Sinkronisasi menggunakan version checking untuk mencegah perubahan saling menimpa tanpa diketahui.
- Ikon UI tersedia sebagai aset lokal dan tidak menggunakan emoji sebagai pengganti ikon.
- Konsep app icon adalah Interlocking Shapes.
- Identitas ikon aplikasi tidak berubah otomatis mengikuti Color Theme.
- Animasi diarahkan agar halus, konsisten, dan memperhatikan performa.

## 24. Hal yang Belum Ditentukan (TBD)

- Minimum Android SDK.
- Versi Kotlin, Gradle, Android Gradle Plugin, dan Compose BOM.
- Dependency Injection framework.
- HTTP client dan serialization library.
- WebSocket client library.
- Image loading library.
- Detail modularisasi Gradle.
- Detail TTL, batas ukuran, invalidasi, dan pembersihan cache untuk masing-masing fitur.
- Detail UI/UX dan implementasi state ketika pengguna menyelesaikan konflik sinkronisasi preferensi.
- Detail strategi pemulihan private key Android Keystore.
- Detail analytics dan crash reporting.
- Detail CI/CD dan automated release.
- Detail testing device matrix.

## 25. Dokumen Terkait

- `../OURS-PROJECT-OVERVIEW.md`
- `../architecture/OURS-ARCHITECTURE.md`
- `../features/OURS-UI-UX.md`
- `OURS-API.md`
- `OURS-DATA-MODEL.md`
- `OURS-SECURITY.md`
- `../features/OURS-WHEREABOUTS.md`
- `../features/OURS-SIGNALS.md`

---

# 26. Pembaruan Arah Pengembangan Aplikasi

## 26.1 Urutan Prioritas Pengembangan

Pengembangan Ours dilakukan secara bertahap dengan urutan prioritas berikut:

1. **Whereabouts** — menyelesaikan fitur lokasi dan seluruh alur utamanya.
2. **Ours Chat** — mengembangkan fitur komunikasi dan pengelolaan percakapan.
3. **Music Player** — mengembangkan pemutar musik, library, playlist, downloader, dan sinkronisasi.
4. **Fitur lainnya** — menyelesaikan Signals, Notification Center, Settings, Games, dan fitur yang masih tersisa.
5. **Stabilization dan Refinement** — melakukan pengujian menyeluruh, perbaikan bug, penyempurnaan UI/UX, optimasi performa, keamanan, dan konsumsi baterai.

Setiap tahap harus memiliki implementasi yang dapat diuji sebelum berlanjut ke tahap berikutnya. Urutan ini merupakan prioritas pengembangan, bukan berarti fitur lain tidak boleh disiapkan secara arsitektural sejak awal.

# 27. Pembaruan Design System dan Layout

## 27.1 Spacing dan Component Sizing

Ours harus memiliki layout yang nyaman, tidak terlalu padat, tetapi juga tidak menyisakan ruang kosong secara berlebihan.

Gunakan skala spacing dasar:

| Token | Ukuran |
|---|---:|
| `space_1` | 4 dp |
| `space_2` | 8 dp |
| `space_3` | 12 dp |
| `space_4` | 16 dp |
| `space_5` | 20 dp |
| `space_6` | 24 dp |
| `space_8` | 32 dp |

Rekomendasi awal ukuran komponen:

| Komponen | Ukuran |
|---|---:|
| Minimum touch target | 48 × 48 dp |
| Padding card | 16 dp |
| Radius card | 16–20 dp |
| Jarak antarseksi | 24 dp |
| Artwork pada detail section musik | Contoh 100 × 100 dp |
| Artwork pada baris lagu | Sekitar 48–56 dp |
| Tinggi mini player | Sekitar 64–72 dp |

Ukuran tersebut merupakan pedoman awal dan harus tetap adaptif terhadap ukuran layar, kepadatan konten, serta accessibility settings.

## 27.2 Semantic Color Palette

Selain warna aksen, design system perlu memiliki nilai warna semantic yang konsisten untuk Light dan Dark Appearance.

Usulan awal:

| Semantic Token | Light | Dark |
|---|---|---|
| `background` | `#F5F6FC` | `#171923` |
| `surface` | `#FCFCFF` | `#202331` |
| `surface_variant` | `#ECEEF6` | `#292D3D` |
| `text_primary` | `#24263A` | `#F1F2F8` |
| `text_secondary` | `#6D7186` | `#A8ADBF` |
| `outline` | `#DDE0EB` | `#3A3F52` |

Color Theme tetap menggunakan:

- Skaya Blue: `#6A7BFF`.
- Pink: `#FE0094`.

Warna aksen diterapkan melalui semantic tokens agar seluruh halaman, termasuk Musik, mengikuti tema aktif.

Nilai palet di atas merupakan rekomendasi awal yang harus divalidasi melalui pengujian kontras dan prototipe sebelum ditetapkan sebagai token produksi. Jangan menggunakan warna aksen secara otomatis untuk semua teks, ikon, dan status apabila hasilnya mengurangi keterbacaan.

## 27.3 Motion Design pada Halaman Musik

Halaman Musik harus memiliki animasi modern, halus, dan konsisten dengan Balanced Playful.

Jenis animasi yang dianjurkan:

- Transisi antar-tab dengan perpindahan konten yang halus.
- Shared-element transition antara mini player dan full player.
- Animasi artwork ketika lagu berubah.
- Micro-interaction pada tombol playback, favorit, shuffle, dan repeat.
- Animasi masuk dan keluar pada daftar lagu.
- Animasi loading, empty state, dan perubahan status unduhan.
- Animasi expand/collapse untuk panel atau informasi tambahan.

Animasi menggunakan warna dari Color Theme yang sedang aktif. Jangan menambahkan warna aksen baru khusus untuk Musik.

Rekomendasi durasi awal animasi interaksi adalah sekitar 180–320 ms. Durasi akhir disesuaikan dengan jenis gerakan dan hasil pengujian perangkat.

# 28. Navigation dan Penamaan Halaman

## 28.1 Bottom Navigation Utama

Navigasi utama Ours direncanakan memiliki empat bagian:

1. Home.
2. Halaman gabungan Whereabouts dan Signals.
3. Musik.
4. Settings.

Nama tampilan fitur Whereabouts diubah menjadi **Jejak**. ID internal tetap `whereabouts` agar tidak memerlukan perubahan identifier pada backend atau struktur data.

Signals tetap menggunakan nama `Signals`.

Nama tampilan dan identifier internal tidak harus sama. Seluruh label antarmuka mengikuti bahasa Indonesia, kecuali nama fitur yang memang dipertahankan seperti Signals.

## 28.2 Navigation Musik

Halaman Musik memiliki empat tab:

| Urutan | Label UI | Internal ID |
|---|---|---|
| 1 | Untuk Kamu | `for_you` |
| 2 | Koleksi | `library` |
| 3 | Daftar Putar | `playlists` |
| 4 | Unduhan | `downloads` |

Tab Untuk Kamu menjadi halaman pertama ketika pengguna membuka Musik.

Judul tab Untuk Kamu tidak perlu ditampilkan kembali sebagai heading besar di dalam kontennya. Tampilan harus tetap bersih dan langsung memperlihatkan bagian-bagian musik.

## 28.3 Header Musik

Header halaman Musik menyediakan beberapa tindakan di sisi kanan:

- Search: membuka pencarian lagu.
- Unduhan: membuka pengelola unduhan.
- Pengunduh Musik: membuka halaman pencarian sumber musik untuk diunduh.
- Pengaturan: membuka pengaturan khusus Musik.

Ikon harus menggunakan aset lokal dan mengikuti semantic color tokens.

Pengelola Unduhan dan Pengunduh Musik merupakan dua fungsi berbeda. Pengelola Unduhan mengatur proses unduh yang sudah dibuat, sedangkan Pengunduh Musik digunakan untuk mencari dan memilih lagu dari sumber yang didukung.

# 29. Music Player — UI dan Perilaku

## 29.1 Halaman Untuk Kamu

Halaman Untuk Kamu berisi beberapa bagian dalam urutan berikut:

1. Terakhir Ditambahkan.
2. Baru Diputar.
3. Paling Sering Diputar.
4. Unggulan.

Setiap bagian memiliki judul, daftar lagu, dan artwork.

Setiap item lagu setidaknya menampilkan:

- Artwork.
- Judul lagu.
- Nama artis atau penyanyi.

Jumlah item maksimum:

| Bagian | Maksimum item |
|---|---:|
| Terakhir Ditambahkan | 50 lagu |
| Baru Diputar | 50 lagu |
| Paling Sering Diputar | 100 lagu |

Bagian Terakhir Ditambahkan, Baru Diputar, dan Paling Sering Diputar menyediakan kontrol untuk membuka halaman detail masing-masing bagian.

Pada bagian Paling Sering Diputar, jumlah pemutaran setiap lagu harus ditampilkan secara jelas. Contohnya: `Diputar 24 kali`.

## 29.2 Detail Setiap Bagian

Halaman detail bagian musik menggunakan layout sederhana dan proporsional.

Urutan layout:

1. Artwork representatif berada di tengah bagian atas.
2. Ukuran artwork relatif kecil, dengan contoh ukuran 100 × 100 dp.
3. Judul bagian ditampilkan di bawah artwork.
4. Daftar lagu ditampilkan setelah judul bagian.

Artwork tidak boleh memenuhi layar atau mengambil ruang yang terlalu besar.

Artwork representatif mengikuti karakter bagian:

- Terakhir Ditambahkan: menggunakan lagu terbaru.
- Baru Diputar: menggunakan lagu yang paling baru diputar.
- Paling Sering Diputar: menggunakan lagu dengan jumlah pemutaran tertinggi.

Setiap lagu di dalam daftar tetap menampilkan artwork, judul, dan artis.

## 29.3 Bagian Unggulan

Unggulan merupakan daftar lagu pilihan sistem dan dapat berisi banyak lagu.

Ketentuan:

- Pemilihan lagu dilakukan oleh sistem, bukan hanya berdasarkan pilihan manual pengguna.
- Frekuensi pemutaran dapat menjadi salah satu sinyal untuk memasukkan lagu ke Unggulan.
- Sistem dapat mempertimbangkan aktivitas pemutaran dan informasi lagu lainnya.
- Lagu yang sering diputar berpeluang masuk ke bagian Unggulan.
- Unggulan bukan playlist yang hanya berisi satu lagu.
- Urutan dan pemilihan lagu dapat berubah mengikuti hasil evaluasi sistem.

Layout Unggulan:

- Menggunakan listing vertikal.
- Sekitar tiga item terlihat pada tampilan awal.
- Penambahan konten ketika digulir dilakukan secara bertahap, dengan enam item per batch.
- Lebar layout item sekitar 60–75% dari area konten yang tersedia, menyesuaikan ukuran layar.
- Setiap item menampilkan artwork, judul lagu, dan artis.

Sistem rekomendasi Unggulan dapat dikembangkan bertahap. Frekuensi pemutaran merupakan salah satu sinyal, bukan satu-satunya faktor penentu.

## 29.4 Pencatatan Pemutaran

Setiap lagu yang benar-benar mulai diputar harus tercatat dalam riwayat pemutaran.

Ketentuan awal:

- Memilih lagu tanpa memulai playback tidak dihitung sebagai pemutaran.
- Memulai playback membuat satu catatan pemutaran.
- Pause dan resume pada sesi yang sama tidak membuat hitungan baru.
- Memutar ulang lagu sebagai sesi playback baru menambah hitungan.
- Riwayat digunakan untuk bagian Baru Diputar dan Paling Sering Diputar.

Riwayat pemutaran dan jumlah pemutaran harus dibedakan dari sekadar aktivitas memilih lagu.

# 30. Music Library dan Pengelolaan File

## 30.1 Struktur Penyimpanan Ours

Struktur penyimpanan audio yang dikelola Ours:

```text
/Music/Ours/
├── Library/
├── Playlists/
└── Metadata/
```

Ketentuan:

- Semua audio yang disimpan atau diimpor ke Library Ours berada langsung di dalam folder `Library/`.
- Tidak perlu membuat subfolder berdasarkan artis.
- Playlist disimpan pada bagian `Playlists/`.
- Metadata dan manifest berada pada bagian `Metadata/`.
- File hasil unduhan yang berhasil disimpan diarahkan ke `Library/`.
- Unduhan merupakan fitur dan tampilan pengelolaan proses, bukan folder audio tersendiri.

Contoh file:

```text
/Music/Ours/Library/
├── Judul Lagu A - Artis A.mp3
├── Judul Lagu B - Artis B.flac
└── Judul Lagu C - Artis C.m4a

/Music/Ours/Playlists/
└── Favorite.m3u8

/Music/Ours/Metadata/
└── library.json
```

Penamaan file menggunakan pola `Judul Lagu - Artis.ext` jika metadata tersedia. Penanganan nama file duplikat harus dilakukan tanpa menimpa audio yang sudah ada.

## 30.2 External Music Sources

Library Ours tidak hanya menampilkan audio yang berada di folder `/Music/Ours/Library/`.

Aplikasi harus dapat mendeteksi dan memutar musik yang berada di luar folder Ours selama pengguna memberikan akses yang sesuai.

Ketentuan:

- Pengguna dapat menambahkan beberapa folder sumber musik.
- Setiap folder yang sudah ditambahkan dapat dipindai oleh aplikasi.
- Pemindaian dapat dilakukan secara rekursif pada subfolder.
- File audio eksternal tetap ditampilkan di Koleksi.
- File eksternal tetap tercatat dalam `library.json`.
- File eksternal dapat diputar langsung tanpa harus dipindahkan.
- Ours tidak otomatis memindahkan file eksternal.
- Pengguna dapat menggunakan tindakan Import to Ours untuk menyalin audio ke Library Ours.
- Pengguna dapat menghapus folder sumber dari daftar pemindaian tanpa menghapus file aslinya.

Ours menyediakan tampilan pemilihan folder sendiri yang memungkinkan pengguna memilih beberapa folder sumber musik sekaligus dalam satu proses.

Implementasi menggunakan Storage Access Framework (SAF) untuk memperoleh akses terhadap direktori yang dipilih pengguna. Karena pemilih direktori standar Android tidak menyediakan pemilihan beberapa direktori sekaligus, Ours perlu mengelola interaksi multi-select melalui tampilan pemilihan folder di dalam aplikasi.

Ketentuan pemilihan dan pemindaian folder:

- Pengguna dapat memilih beberapa folder dalam satu tampilan pemilihan.
- Folder dapat ditelusuri secara bertahap melalui struktur direktori yang dapat diakses aplikasi.
- Pengguna dapat memilih atau membatalkan pilihan folder sebelum mengonfirmasi.
- Folder yang tidak memiliki file audio tidak perlu ditampilkan sebagai pilihan sumber musik.
- Akses URI direktori yang diberikan pengguna harus dipertahankan menggunakan persisted URI permission apabila tersedia.
- Ours tidak boleh mengakses direktori di luar cakupan izin yang diberikan pengguna.

**Optimasi performa pemilihan folder:**

- Jangan memindai seluruh isi storage secara rekursif ketika tampilan pemilihan pertama kali dibuka.
- Tampilkan direktori secara bertahap sesuai navigasi pengguna.
- Pemindaian isi direktori dilakukan ketika diperlukan, bukan sekaligus untuk seluruh storage.
- Gunakan lazy loading pada daftar folder agar hanya item yang diperlukan untuk tampilan yang dimuat.
- Hindari membaca metadata lengkap setiap file audio hanya untuk menampilkan daftar folder.
- Pemindaian folder dan deteksi file audio dilakukan melalui pekerjaan asynchronous agar antarmuka tetap responsif.
- Tampilkan progres atau indikator pemuatan ketika pengambilan isi direktori membutuhkan waktu.
- Hasil pemindaian yang masih relevan dapat disimpan dalam cache untuk mengurangi pemindaian berulang.
- Operasi pemindaian harus dapat menangani folder dengan jumlah file dan subfolder yang besar tanpa membekukan UI.

Setelah pengguna mengonfirmasi pilihan, Ours menyimpan referensi folder yang dipilih dan menjalankan pemindaian musik secara terpisah dari proses pemilihan folder.

Aplikasi tidak boleh mengasumsikan seluruh lokasi file dapat diakses melalui absolute filesystem path karena Android menerapkan Scoped Storag

## 30.3 Library Manifest

`library.json` mencatat metadata lagu yang dikenal oleh Ours, termasuk file internal maupun eksternal.

Setiap entri lagu sekurang-kurangnya memiliki:

- `track_id`
- `title`
- `artist`
- `album`
- `duration_ms`
- `mime_type`
- `source_type`
- `added_at`
- `availability`

Informasi file dapat mencakup:

- `relative_path` untuk file yang dikelola Ours.
- URI referensi untuk file eksternal.
- `size_bytes` jika tersedia.
- Informasi sumber folder atau sumber impor.
- Checksum jika diperlukan untuk verifikasi integritas.

`source_type` membedakan file yang dikelola Ours dan file eksternal.

Manifest tidak boleh menganggap seluruh lagu memiliki relative path di dalam folder Library. Referensi eksternal harus disimpan dengan cara yang sesuai dengan aturan akses Android.

Jika akses terhadap file eksternal hilang atau file dipindahkan, metadata lagu tetap dapat dipertahankan, tetapi status ketersediaannya harus diperbarui.

Backend tetap menjadi sumber kebenaran untuk sinkronisasi katalog dan playlist lintas perangkat. Referensi file lokal tidak boleh dianggap sebagai jaminan bahwa file audio tersedia pada perangkat lain.

Ours harus dapat membaca metadata yang tertanam di dalam file audio untuk mengenali informasi lagu secara otomatis.

Metadata internal file menjadi sumber utama identifikasi lagu ketika tersedia. Nama file hanya digunakan sebagai fallback apabila informasi metadata tidak tersedia atau tidak lengkap.
Aplikasi perlu mendeteksi informasi berikut jika tersedia:
- Title / judul lagu.
- Artist / artis atau penyanyi.
- Album / judul album.
- Album Artist.
- Track Number.
- Disc Number.
- Genre.
- Release Year / tanggal rilis.
- Duration / durasi lagu.
- Embedded Artwork / cover album.
- Lyrics / lirik.
- Composer.
- Copyright.
- Informasi metadata tambahan yang didukung format audio.
Urutan sumber informasi:
1. Metadata yang tertanam di dalam file audio.
2. Metadata dari sumber atau provider lagu, jika tersedia.
3. Informasi yang diperoleh melalui analisis nama file sebagai fallback.
Ours tidak boleh langsung menganggap nama file sebagai judul lagu apabila metadata internal tersedia.

Jika sebagian metadata tidak tersedia, aplikasi tetap harus menggunakan informasi lain yang berhasil dibaca. Jangan membatalkan pemindaian hanya karena satu atau beberapa tag tidak ditemukan.
MP3 menjadi prioritas dukungan pembacaan metadata.

Untuk MP3, implementasi perlu mendukung pembacaan tag ID3, termasuk:
- ID3v2.3.
- ID3v2.4.
- ID3v1 sebagai fallback apabila tersedia.
- APIC untuk embedded artwork.
- USLT untuk lirik.
- SYLT untuk lirik tersinkronisasi apabila tersedia.
Format lain dapat didukung melalui parser metadata yang sesuai, misalnya Vorbis Comments untuk FLAC dan metadata atoms untuk MP4/M4A.

MediaMetadataRetriever dapat dievaluasi untuk ekstraksi metadata dasar dan artwork. Untuk dukungan tag yang lebih lengkap, gunakan parser metadata yang kompatibel dengan Android.

Durasi sebaiknya diperoleh dari informasi media yang dapat dibaca atau dianalisis oleh media parser, bukan hanya mengandalkan tag teks.
Jika file audio memiliki artwork yang tertanam:
- Ours harus dapat mengekstrak artwork tersebut.
- Artwork digunakan pada item lagu, mini player, Full Player, dan halaman detail terkait.
- Artwork dapat disimpan dalam cache aplikasi untuk mengurangi pembacaan berulang.
- Artwork yang tidak tersedia menggunakan fallback visual yang konsisten dengan design system.
Jika file audio memiliki metadata lirik, Ours dapat mengekstraknya dan menampilkannya pada fitur lirik Full Player.

Jenis lirik yang perlu dipertimbangkan:
- Unsynchronized lyrics.
- Synchronized lyrics dengan timestamp.
- Format lirik lain yang dapat dibaca oleh parser yang digunakan.
Jika tidak ada lirik di dalam file, tampilkan kondisi lirik tidak tersedia. Dukungan pengambilan lirik dari sumber eksternal merupakan pengembangan terpisah dan harus memperhatikan izin penggunaan.
Jika metadata tidak lengkap:
- Judul dapat menggunakan nama file tanpa ekstensi sebagai fallback.
- Artis dapat ditampilkan sebagai Unknown Artist jika tidak diketahui.
- Album dapat ditampilkan sebagai Unknown Album jika tidak diketahui.
- Artwork menggunakan fallback artwork.
- Durasi yang tidak berhasil dibaca ditandai sebagai tidak tersedia.
Pemindaian metadata tidak boleh mengubah atau menulis ulang file audio eksternal secara otomatis.

# 31. Playlist dan Favorit

Playlist dipisahkan berdasarkan role.

- Playlist Sakha hanya dimiliki dan ditampilkan pada role Sakha.
- Playlist Aya hanya dimiliki dan ditampilkan pada role Aya.
- Pergantian role tidak boleh mencampur playlist.
- Satu perangkat dapat menyimpan data playlist untuk kedua role.

Favorit merupakan playlist sistem dengan nama tampilan **Favorit**.

Tindakan favorit menggunakan kontrol heart pada item lagu atau Full Player.

Ketika lagu ditambahkan ke Favorit, lagu masuk ke playlist sistem tersebut. Ketika status favorit dinonaktifkan, lagu dikeluarkan dari playlist Favorit tanpa menghapus file audio dari Library.

Playlist menyimpan referensi atau `track_id`, bukan menggandakan file audio.

Untuk lagu eksternal, metadata dan identitas referensi tetap disimpan agar aplikasi dapat mencoba mencocokkan kembali lagu ketika perangkat berganti. Jika file tidak tersedia, pengguna perlu menyediakan kembali file tersebut atau melakukan pengunduhan yang sah.

# 32. Full Player dan Playback Background

## 32.1 Full Player

Full Player dibuka dari mini player melalui shared-element transition.

Komponen dan kontrol yang direncanakan:

- Artwork lagu.
- Judul lagu.
- Nama artis.
- Tombol lirik.
- Previous dan Next.
- Play dan Pause.
- Progress bar.
- Shuffle.
- Favorit.
- Daftar antrean atau playlist yang sedang diputar.
- Repeat mode.
- Sleep Timer.

Lirik dibaca dari metadata lirik yang tertanam pada file audio apabila tersedia. Jika file tidak memiliki lirik, aplikasi menampilkan kondisi lirik tidak tersedia.

## 32.2 Repeat Mode

Repeat menyediakan tiga kondisi:

- Repeat Off: playback berhenti ketika antrean selesai.
- Repeat Track: lagu yang sedang diputar diulang.
- Repeat Playlist: setelah lagu terakhir, playback kembali ke lagu pertama dalam antrean.

Status repeat harus terlihat jelas pada kontrol Full Player.

## 32.3 Sleep Timer

Sleep Timer menyediakan opsi penghentian playback berdasarkan:

- Durasi waktu.
- Setelah lagu yang sedang diputar selesai.
- Setelah sejumlah lagu selesai diputar.

Jumlah lagu dan jumlah pengulangan lagu harus dibedakan. Contohnya, menghentikan playback setelah 10 lagu berbeda bukan berarti mengulang satu lagu sebanyak 10 kali.

## 32.4 Background Playback

Musik harus tetap dapat diputar ketika:

- Pengguna berpindah halaman.
- Pengguna berpindah tab.
- Aplikasi berada di background.
- Layar perangkat dikunci, selama kondisi Android mengizinkan.

Implementasi harus menggunakan arsitektur playback yang sesuai dengan Android, dengan rekomendasi awal:

- AndroidX Media3 ExoPlayer sebagai playback engine.
- MediaSession untuk mengelola sesi playback.
- MediaSessionService atau service yang sesuai untuk playback background.
- MediaStyle notification untuk kontrol playback di notification shade.
- Foreground service bertipe `mediaPlayback` sesuai ketentuan Android.

Detail library dan versi final ditentukan ketika implementasi dimulai.

## 32.5 Playback Notification

Ketika musik sedang diputar di background, Ours harus menampilkan notifikasi media Android.

Notifikasi sekurang-kurangnya menampilkan:

- Artwork.
- Judul lagu.
- Nama artis.
- Previous.
- Play/Pause.
- Next.

Notifikasi terhubung dengan MediaSession sehingga kontrol dari notification shade dan lock screen dapat mengendalikan sesi playback yang sama.

Ketika lagu berubah, informasi notifikasi ikut diperbarui.

Pengelolaan notification permission dan foreground service harus mengikuti ketentuan versi Android yang didukung. Playback tidak boleh bergantung pada Activity yang masih terbuka.

# 33. Pengunduh Musik dan Restore Library

## 33.1 Pengunduh Musik

Pengunduh Musik merupakan halaman untuk mencari lagu dari sumber atau provider yang didukung.

Hasil pencarian menampilkan:

- Artwork.
- Judul lagu.
- Artis.
- Informasi sumber.
- Tindakan untuk memilih atau mengunduh hasil.

Pengunduh Musik menggunakan backend API untuk mengelola pencarian dan integrasi provider.

Integrasi hanya boleh menggunakan API, provider, atau mekanisme pengunduhan yang memiliki izin dan memang mengizinkan penggunaan tersebut. Keberadaan lagu pada layanan streaming tidak otomatis berarti audio mentahnya boleh diunduh.

Daftar provider, metode integrasi, dan batasan hak penggunaan ditetapkan dalam rancangan backend.

## 33.2 Download Manager

Tab Unduhan berfungsi untuk mengelola proses unduhan, bukan sebagai lokasi penyimpanan audio terpisah.

Fungsi yang dibutuhkan:

- Melihat antrean unduhan.
- Melihat progress.
- Pause.
- Resume.
- Cancel.
- Melihat status selesai atau gagal.
- Memulihkan antrean setelah aplikasi ditutup atau proses aplikasi dihentikan.
- Melanjutkan pekerjaan setelah koneksi tersedia kembali.

Unduhan berjalan secara background menggunakan mekanisme Android yang sesuai. Pekerjaan yang memerlukan eksekusi panjang harus mengikuti batasan foreground execution dan background transfer Android.

## 33.3 Restore Music

Restore library menggunakan dua tahap.

**Tahap 1 — Resolve Music**

1. Aplikasi mengambil katalog lagu milik role aktif dari backend.
2. Aplikasi membandingkan katalog dengan file yang tersedia pada perangkat baru.
3. Lagu yang sudah tersedia tidak perlu diunduh ulang.
4. Untuk lagu yang hilang, aplikasi mencari kandidat dari provider yang didukung.
5. Pengguna memilih dan mengonfirmasi kandidat yang sesuai untuk setiap lagu.
6. Identitas provider dan item yang sudah dikonfirmasi disimpan.

Semua kandidat lagu yang hilang harus diselesaikan terlebih dahulu sebelum tahap pengunduhan dimulai.

**Tahap 2 — Download Music**

1. Setelah seluruh kandidat berhasil di-resolve, aplikasi menyiapkan antrean unduhan.
2. Aplikasi memulai pengunduhan sesuai urutan antrean.
3. Pengguna dapat meninggalkan aplikasi.
4. Progress dan status antrean dipertahankan.
5. Pengguna dapat pause, resume, atau cancel.
6. File yang selesai diunduh disimpan ke `/Music/Ours/Library/`.
7. Manifest lokal diperbarui setelah file berhasil diverifikasi.

Identitas provider harus disimpan menggunakan ID atau identitas item yang stabil. Jangan hanya menyimpan temporary download URL karena URL dapat kedaluwarsa. URL unduhan perlu diperbarui ketika unduhan dimulai atau dilanjutkan apabila provider mensyaratkannya.

File audio hasil unduhan Ours harus memiliki metadata internal yang lengkap sejauh informasi tersebut tersedia dan format file mendukungnya.

Sebelum file hasil unduhan dimasukkan ke Library, Ours perlu memproses metadata lagu.

Informasi yang diupayakan untuk tertanam di dalam file:
- Title.
- Artist.
- Album.
- Album Artist.
- Track Number.
- Disc Number.
- Genre.
- Release Year atau tanggal rilis.
- Artwork.
- Lyrics apabila tersedia dan penggunaannya diizinkan.
- Informasi metadata tambahan yang didukung format file.
Alur yang direncanakan:
1. Pengguna memilih kandidat lagu dari hasil Pengunduh Musik.
2. Backend memperoleh metadata yang tersedia dari provider.
3. File audio diunduh menggunakan mekanisme yang diizinkan.
4. Ours memproses file audio dan metadata.
5. Artwork disematkan ke dalam file apabila tersedia.
6. Metadata teks ditulis menggunakan format tag yang sesuai dengan format audio.
7. Lirik disematkan apabila tersedia, format mendukungnya, dan penggunaannya diizinkan.
8. File diperiksa kembali untuk memastikan metadata berhasil ditulis dan dapat dibaca.
9. Durasi dan integritas file divalidasi.
10. File yang berhasil diproses disimpan ke /Music/Ours/Library/.
11. library.json diperbarui menggunakan metadata final hasil verifikasi.
Jika suatu informasi tidak tersedia dari provider atau tidak dapat ditulis ke format file, aplikasi tidak boleh membuat informasi palsu. Field tersebut dibiarkan kosong atau ditandai tidak tersedia.
Metadata internal file dan metadata pada library.json harus konsisten.

Setelah penulisan metadata berhasil, aplikasi membaca kembali metadata file untuk memastikan hasil akhirnya sesuai.

library.json menyimpan metadata yang sudah diverifikasi, termasuk referensi file dan identitas track_id.

Apabila penulisan metadata gagal, aplikasi harus memberikan status yang jelas dan tidak menganggap seluruh proses metadata berhasil.
Penulisan metadata harus mengikuti spesifikasi format audio yang digunakan.

Contoh:
Format	Metadata
MP3	ID3 tags
FLAC	Vorbis Comments dan embedded picture
M4A/MP4	Metadata atoms dan artwork
Format lainnya	Mengikuti dukungan parser dan format terkait
MP3 menjadi prioritas implementasi awal. Format lain dapat ditambahkan secara bertahap.

Penulisan metadata hanya dilakukan pada file yang dikelola atau diunduh oleh Ours, bukan pada file eksternal yang hanya dipindai dan diputar.

# 34. Mini Player dan Playback State

Mini player tetap berada di atas bottom navigation ketika ada sesi lagu yang tersedia.

Ketentuan awal:

- Menampilkan artwork, judul, artis, Previous, Play/Pause, Next, dan progress.
- Tetap mempertahankan sesi playback ketika pengguna berpindah tab.
- Ketika dibuka, berpindah ke Full Player dengan shared-element transition.
- Tidak ditampilkan di halaman Full Player.
- Tidak menampilkan kontrol yang tidak memiliki fungsi ketika tidak ada track atau antrean.
- Perubahan playback harus konsisten antara mini player, Full Player, dan notifikasi Android.

Cakupan halaman yang menampilkan mini player harus konsisten dengan struktur navigasi final. Mini player tidak boleh menutupi konten, bottom navigation, atau kontrol penting lainnya.

# 35. Pemasangan App Icon pada Android Project

App icon Ours menggunakan konsep Interlocking Shapes dan harus diimplementasikan sebagai Android Adaptive Icon.

## 35.1 Konsep dan Struktur File

App icon Ours menggunakan konsep **Interlocking Shapes**, yaitu dua bentuk loop membulat yang saling mengunci.

Karakter visual ikon:

- Loop pertama berwarna biru pastel `#82A5DB`.
- Loop kedua berwarna coral `#F29B82`.
- Background berwarna putih `#FFFFFF`.
- Tidak menggunakan gradient, glow, maupun ornamen tambahan.
- Ukuran visual logo disesuaikan menggunakan transformasi Vector Drawable.
- Skala foreground yang digunakan saat ini adalah 65% dengan titik pusat transformasi `256,256`.

Struktur resource yang digunakan:

```text
app/src/main/res/
├── drawable/
│   └── ic_ours_foreground.xml
│
├── values/
│   └── colors.xml
│
└── mipmap-anydpi-v26/
    └── ic_ours.xml
```

`ic_ours_foreground.xml` berisi Vector Drawable yang menggambarkan kedua loop.

`colors.xml` menyediakan warna background:

```xml
<color name="ours_icon_background">#FFFFFF</color>
```

`ic_ours.xml` menggabungkan foreground dan background sebagai Android Adaptive Icon:

```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">

    <background android:drawable="@color/ours_icon_background" />

    <foreground android:drawable="@drawable/ic_ours_foreground" />

</adaptive-icon>
```

Adaptive Icon memungkinkan launcher Android menerapkan mask sesuai bentuk ikon yang digunakan perangkat. Karena itu, foreground harus memiliki ruang aman yang cukup agar logo tidak terpotong.

## 35.2 Pembuatan Resource melalui Android Studio

Foreground dibuat menggunakan Vector Drawable XML.

Langkah pembuatan:

1. Buka project Ours di Android Studio.
2. Buka `app/src/main/res/drawable/`.
3. Klik kanan folder `drawable`.
4. Pilih **New → Drawable Resource File**.
5. Beri nama `ic_ours_foreground`.
6. Pilih resource type `Drawable` dan root element `vector`.
7. Masukkan kode Vector Drawable logo Ours.

Untuk Adaptive Icon:

1. Pastikan direktori `mipmap-anydpi-v26` tersedia.
2. Jika direktori sudah ada, gunakan direktori tersebut tanpa membuat duplikat.
3. Klik kanan direktori tersebut.
4. Pilih **New → File** apabila opsi Android Resource File tidak tersedia.
5. Buat file bernama `ic_ours.xml`.
6. Masukkan struktur Adaptive Icon yang menghubungkan background dan foreground.

Background ditentukan melalui resource warna `ours_icon_background` di `colors.xml`.

## 35.3 Konfigurasi AndroidManifest

Konfigurasi launcher icon pada `AndroidManifest.xml` harus mengarah ke resource Adaptive Icon:

```xml
<application
    android:icon="@mipmap/ic_ours"
    android:roundIcon="@mipmap/ic_ours"
    ... >
</application>
```

Atribut dan konfigurasi application lainnya harus tetap dipertahankan.

## 35.4 Verifikasi App Icon

Setelah resource selesai dibuat:

- Jalankan Build atau Make Project.
- Pastikan tidak ada resource reference yang gagal ditemukan.
- Install atau perbarui aplikasi pada perangkat pengujian.
- Periksa ikon pada Home Screen.
- Periksa tampilan pada berbagai bentuk mask launcher.
- Periksa ukuran logo ketika ikon ditampilkan dalam ukuran kecil.
- Pastikan jarak logo terhadap batas frame tetap nyaman.
- Pastikan identitas ikon tidak berubah ketika Color Theme diganti.

Skala foreground 65% merupakan konfigurasi visual yang digunakan pada rancangan saat ini dan dapat dievaluasi kembali jika ditemukan masalah clipping pada launcher tertentu.

Dukungan launcher versi lama di luar Adaptive Icon Android 8.0/API 26 ke atas perlu disediakan melalui resource legacy apabila minimum Android SDK yang dipilih membutuhkannya.

---

# 36. Home dan Integrasi Games

## 36.1 Peran Halaman Home

Home merupakan halaman utama Ours yang menjadi pusat akses ke aktivitas dan fitur penting.

Home dapat menampilkan beberapa section yang memberikan akses cepat ke fitur tanpa harus menjadikan setiap fitur sebagai bagian dari bottom navigation.

Konten Home direncanakan mencakup:

- Sapaan personal.
- Informasi hubungan yang relevan.
- Akses cepat ke Jejak dan Signals.
- Akses ke Our Chats.
- Akses ke Our Memories.
- Section Games.
- Informasi atau aktivitas lain yang relevan.
- Notification Center.

Susunan konten harus tetap memperhatikan prioritas informasi, keterbacaan, dan ruang layar.

## 36.2 Games pada Home

Games ditempatkan sebagai salah satu section pada halaman Home.

Games tidak menjadi tab atau item tersendiri pada bottom navigation utama.

Ketentuan:

- Home menampilkan section Games sebagai akses cepat ke permainan.
- Setiap permainan ditampilkan menggunakan komponen visual yang konsisten dengan design system Ours.
- Pengguna dapat memilih permainan langsung dari Home.
- Jika jumlah permainan bertambah, sediakan tindakan untuk membuka halaman katalog atau daftar seluruh permainan.
- Halaman katalog Games dibuka melalui navigasi internal dari section Games, bukan melalui bottom navigation utama.
- Permainan yang belum tersedia atau belum dapat dimainkan tidak boleh ditampilkan seolah-olah sudah aktif.

## 36.3 Struktur dan Pengelolaan Games

Games dikelola sebagai domain fitur tersendiri agar implementasi permainan tidak mencampur tanggung jawab dengan Home.

Home hanya bertanggung jawab menampilkan akses dan informasi ringkas Games. Aturan permainan, sesi permainan, interaksi multiplayer, dan pengelolaan state menjadi tanggung jawab modul Games.

Implementasi Games harus mempertimbangkan:

- Pemisahan state permainan dari state Home.
- Pengelolaan sesi permainan.
- Sinkronisasi state apabila permainan mendukung multiplayer.
- Penanganan koneksi terputus dan pemulihan sesi jika diperlukan.
- Penggunaan resource secara efisien.
- Kemampuan menambahkan permainan baru tanpa mengubah struktur utama Home secara besar-besaran.

Detail aturan permainan, multiplayer, daftar permainan final, dan mekanisme teknis setiap permainan ditetapkan dalam dokumentasi Games tersendiri.

## 36.4 Batasan Navigasi

Games tidak mengubah struktur empat navigasi utama Ours:

1. Home.
2. Jejak (Whereabouts dan Signals).
3. Musik.
4. Settings.

Membuka permainan dari Home tidak boleh menghilangkan atau merusak state navigasi utama yang sedang digunakan.

**Catatan status:** Bagian ini merupakan pembaruan keputusan dan arah implementasi Android. Rekomendasi teknis yang belum dikonfirmasi harus divalidasi saat implementasi. Ketentuan fitur yang sudah ditetapkan tetap mengikuti keputusan proyek Ours.
