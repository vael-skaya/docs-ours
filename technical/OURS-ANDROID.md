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
- Detail strategi cache data fitur.
- Detail konflik sinkronisasi preferensi pada kondisi perubahan lokal dan remote secara bersamaan.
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

## Catatan Pemeliharaan

Dokumen ini menjelaskan rancangan teknis sisi Android. Perubahan pada teknologi, struktur aplikasi, atau keputusan implementasi harus dibahas dan diselaraskan dengan dokumen arsitektur, API, keamanan, serta spesifikasi fitur terkait.

Jangan mengubah status TBD menjadi keputusan final tanpa pembahasan dan persetujuan.