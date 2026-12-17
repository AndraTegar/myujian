# MyUjian - Aplikasi Ujian Online (CBT) berbasis PHP

**MyUjian** adalah aplikasi web *Computer Based Test* (CBT) sederhana yang dibangun menggunakan arsitektur **PHP MVC (Model-View-Controller)** dan menerapkan konsep **Pemrograman Berorientasi Objek (OOP)**. Aplikasi ini dirancang untuk memudahkan pengelolaan mata kuliah, bank soal, jadwal ujian, hingga rekap nilai secara otomatis.

## Fitur Utama

### 1. Autentikasi & Multi-Role
- Sistem Login dan Register dengan manajemen Session.
- Pembagian hak akses berdasarkan peran: **Admin**, **Dosen**, dan **Mahasiswa**.

### 2. Dashboard Dosen
- Melihat daftar mata kuliah yang diampu beserta ringkasan statistik.
- **Kelola Bank Soal:** Tambah, ubah, dan hapus soal pilihan ganda (A–E) lengkap dengan kunci jawaban.
- **Atur Jadwal Ujian:** Menentukan nama ujian, waktu mulai, waktu selesai, dan durasi pengerjaan (menit).
- **Rekap Nilai:** Memantau hasil ujian mahasiswa secara otomatis (jumlah benar, salah, nilai akhir, dan status).

### 3. Dashboard & Ujian Mahasiswa
- **Jadwal Ujian Tersedia:** Menampilkan ujian yang sedang aktif dan belum dikerjakan (filter otomatis jika waktu habis/expired).
- **Acak Urutan Soal:** Menggunakan fungsi `shuffle()` PHP di awal sesi agar setiap mahasiswa mendapatkan urutan soal yang berbeda, dan disimpan di dalam `SESSION` agar urutan tetap konsisten saat berpindah nomor atau refresh halaman.
- **Simpan Jawaban Otomatis:** Jawaban sementara disimpan ke dalam `SESSION` tanpa me-refresh halaman untuk mengurangi beban database.
- **Penilaian Otomatis:** Menghitung skor akhir skala 100 saat ujian diselesaikan dan langsung menyimpannya ke tabel riwayat.
- **Riwayat Ujian:** Menampilkan daftar ujian yang telah selesai beserta skor akhir dan status kelulusan (**LULUS** / **REMIDI**).

## Teknologi yang Digunakan
- **Backend:** PHP (MVC Pattern)
- **Database:** MySQL / MariaDB
- **Frontend:** HTML5, CSS3, JavaScript (AJAX), [Bootstrap 5.3](https://getbootstrap.com/)
- **Icons:** [FontAwesome 6](https://fontawesome.com/)

## Struktur Folder (MVC)
```text
myujian/
├── app/
│   ├── config/
│   │   └── config.php          # Konfigurasi BASEURL & Database
│   ├── controllers/            # Logika alur aplikasi (Auth, Dosen, Mahasiswa, Ujian, dll)
│   ├── core/                   # Inti MVC (App, Controller, Database)
│   ├── models/                 # Interaksi database (SoalModel, HomeModel, dll)
│   └── views/                  # Tampilan antarmuka (templates, auth, dosen, mahasiswa, ujian)
├── public/
│   ├── css/                    # File CSS kustom
│   └── img/                    # Aset gambar & ilustrasi
├── .htaccess                   # URL rewriting
├── .gitignore                  # Mengabaikan file sensitif saat push ke GitHub
└── index.php                   # Entry point aplikasi
