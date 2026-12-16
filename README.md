# FoundU — Lost & Found UNSOED

FoundU adalah aplikasi **Lost & Found** untuk membantu civitas Universitas Jenderal Soedirman melaporkan, mencari, dan mengelola barang temuan di lingkungan kampus.

## Anggota Kelompok

| Nama | NIM |
| --- | --- |
| Atika Cinta Khaerunnisa | H1D024109 |
| Jovita Fashya Islami | H1D024125 |
| Aisyah Nur Sabrina | H1D024128 |
| Nayla Octavia Ramadhani | H1D024115 |

## Fitur

### Mahasiswa

- Melihat daftar barang temuan tanpa harus masuk terlebih dahulu.
- Mencari barang serta menyaring daftar berdasarkan kategori dan status.
- Melihat detail barang, foto, lokasi ditemukan, titik pengambilan, dan email pelapor.
- Membuat laporan barang temuan dengan foto opsional.
- Menghubungi pelapor melalui email kampus.
- Mengajukan klaim barang. Klaim hanya dapat dilakukan oleh akun yang melaporkan barang tersebut.
- Mengirim keluhan atas informasi barang untuk ditinjau admin.
- Mengelola informasi profil.

### Admin

- Melihat ringkasan jumlah barang, barang tersedia, barang terklaim, dan laporan aktif.
- Melihat seluruh barang serta mengubah status atau menghapus data.
- Mengelola kategori dan titik pengambilan.
- Meninjau keluhan pengguna melalui halaman moderasi.

## Teknologi

- Flutter dan Dart untuk aplikasi lintas platform.
- GetX untuk navigasi, dependency injection, dan state reaktif.
- Hive untuk penyimpanan data lokal.
- `image_picker` untuk memilih foto barang.
- `url_launcher` untuk membuka tautan email kampus.

## Struktur proyek

```text
lib/
├── main.dart
└── app/
    ├── bindings/       # Inisialisasi dependency aplikasi
    ├── controllers/    # State dan logika aplikasi
    ├── models/         # Model barang dan titik pengambilan
    ├── routes/         # Daftar route dan pemetaan halaman
    ├── services/       # Penyimpanan Hive dan autentikasi demo
    ├── theme/          # Tema dan warna aplikasi
    └── views/          # Halaman mahasiswa, admin, dan widget bersama
```

## Persyaratan

- Flutter SDK yang menyertakan Dart SDK sesuai batas versi di `pubspec.yaml` (`^3.13.5`).
- Android Studio dan Android SDK jika ingin menjalankan aplikasi di Android.
- Google Chrome jika ingin menjalankan aplikasi versi web.

Periksa instalasi Flutter dengan:

```bash
flutter --version
flutter doctor
```

## Menjalankan aplikasi

Clone repository dan pasang dependency:

```bash
git clone https://github.com/jovitafashya/ProyekAkhir_PemmobC_Kelompok5_Foundu.git
cd ProyekAkhir_PemmobC_Kelompok5_Foundu
flutter pub get
```

Jalankan di perangkat atau emulator yang terdeteksi:

```bash
flutter devices
flutter run
```

Untuk menjalankan versi web di Chrome:

```bash
flutter run -d chrome
```

Untuk Android, sambungkan perangkat dengan USB debugging aktif atau nyalakan emulator dari Android Studio. Flutter akan membuat konfigurasi lokal seperti `android/local.properties` saat proyek dijalankan; file tersebut tidak perlu disalin dari komputer lain.

## Akun demo

### Admin

```text
Email: admin@foundu.ac.id
Password: admin123
```

### Mahasiswa

Gunakan alamat email dengan akhiran `@mhs.unsoed.ac.id` dan password minimal enam karakter. Pada mode demo, akun mahasiswa tidak diverifikasi oleh server; email dan password hanya melewati validasi aplikasi.

## Penyimpanan dan batasan demo

Data aplikasi disimpan secara lokal pada perangkat menggunakan Hive. Data yang dibuat di satu laptop atau ponsel **tidak otomatis tersinkron ke perangkat lain**. Data contoh barang Pin dimuat saat aplikasi pertama kali dijalankan untuk membantu demonstrasi.

Autentikasi admin pada versi ini menggunakan kredensial demo di aplikasi. Gunakan autentikasi backend dan aturan akses yang sesuai sebelum aplikasi dipakai untuk layanan nyata.
