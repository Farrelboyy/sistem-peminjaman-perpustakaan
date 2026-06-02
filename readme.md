# 📚 Sistem Manajemen Perpustakaan Digital

Sistem manajemen perpustakaan berbasis web yang memungkinkan pengelolaan koleksi buku, anggota, dan transaksi peminjaman secara digital.

## ✨ Fitur Utama

- **Katalog Buku**: Pencarian dan browsing koleksi buku dengan filter kategori, penulis, dan tahun
- **Manajemen Anggota**: Registrasi dan pengelolaan data anggota perpustakaan
- **Peminjaman & Pengembalian**: Sistem tracking peminjaman dan pengembalian buku
- **Dashboard Admin**: Dashboard untuk Admin mengelola anggota, peminjaman, serta data buku
- **Dashboard Anggota**: Dashboard untuk Anggota melakukan peminjaman, pengembalian dan melihat katalog buku
- **Data Statistik**: Grafik statistik peminjaman dan pengembalian

## 🛠️ Teknologi yang Digunakan

**Frontend:**
- HTML5
- Tailwind CSS

**Backend:**
- PHP 8.1+
- MySQL 8.0+
- Javascript
- Ajax

## 👤 Pengembang

- **Farrel Athallah Kurniawan** — [github.com/Farrelboyy](https://github.com/Farrelboyy)

## 🚀 Cara Menjalankan Aplikasi (Lokal dengan XAMPP)

### Prasyarat

- [XAMPP](https://www.apachefriends.org/) (sudah include Apache + MySQL + PHP)
- Browser modern (Chrome, Firefox, Edge)

### Langkah 1 — Clone Repository

```bash
git clone https://github.com/Farrelboyy/FinalExam.git
```

### Langkah 2 — Pindahkan ke htdocs

Copy atau pindahkan folder hasil clone ke direktori XAMPP:

```
C:\xampp\htdocs\FinalExam
```

### Langkah 3 — Jalankan XAMPP

1. Buka **XAMPP Control Panel**
2. Klik **Start** pada **Apache**
3. Klik **Start** pada **MySQL**

### Langkah 4 — Buat Database

1. Buka browser, akses **`http://localhost/phpmyadmin`**
2. Klik **"New"** di sidebar kiri
3. Beri nama database: **`perpustakaan`**
4. Klik **"Create"**

### Langkah 5 — Import Database

1. Klik database **`perpustakaan`** di sidebar kiri
2. Klik tab **"Import"**
3. Pilih file **`perpustakaan.sql`** dari folder project (jika tersedia)
4. Klik **"Go"**

> Jika tidak ada file `.sql`, buat tabel secara manual atau minta file backup dari pengembang.

### Langkah 6 — Konfigurasi Koneksi Database

Buka file `konek.php` di root project, pastikan isinya seperti ini:

```php
<?php
$host = "localhost";
$user = "root";
$pass = "";       // isi jika MySQL kamu pakai password
$db   = "perpustakaan";

$conn = mysqli_connect($host, $user, $pass, $db);

if(!$conn) {
    die("Koneksi database gagal! " . mysqli_connect_error());
}
?>
```

### Langkah 7 — Jalankan Aplikasi

Buka browser dan akses salah satu URL berikut:

| Halaman | URL |
|--------|-----|
| Beranda | `http://localhost/FinalExam` |
| Login Admin | `http://localhost/FinalExam/Admin/loginAdmin.php` |
| Login Anggota | `http://localhost/FinalExam/Anggota/loginAnggota.php` |

### Langkah 8 — Compile Tailwind CSS (Opsional)

Jika ingin mengubah styling dan meng-compile ulang Tailwind CSS:

```bash
npm install
npm run dev
```

> Tailwind hanya perlu di-compile ulang jika kamu mengubah class CSS di file HTML/PHP. Untuk sekadar menjalankan aplikasi, langkah ini **tidak wajib**.

## 📁 Struktur Project

```
FinalExam/
├── Admin/          # Halaman & logika untuk admin
├── Anggota/        # Halaman & logika untuk anggota
├── images/         # Asset gambar
├── src/            # Source Tailwind CSS
├── uploads/        # File upload (foto buku, dll)
├── choose.php      # Halaman pilih role (admin/anggota)
├── home.php        # Beranda utama
├── index.php       # Entry point
├── konek.php       # Konfigurasi koneksi database
└── readme.md       # Dokumentasi ini
```

## ⚠️ Troubleshooting

| Masalah | Solusi |
|--------|--------|
| Error koneksi database | Pastikan MySQL di XAMPP sudah **Start** dan nama DB adalah `perpustakaan` |
| Halaman tidak ditemukan | Pastikan folder ada di `C:\xampp\htdocs\FinalExam` |
| CSS tidak tampil | Jalankan `npm install && npm run dev` di folder project |
| Upload gagal | Pastikan folder `uploads/` memiliki permission write |