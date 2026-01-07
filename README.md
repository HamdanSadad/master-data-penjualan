# Sumberjaya - Aplikasi Manajemen Penjualan

Aplikasi web sederhana untuk manajemen penjualan barang, pengguna, dan detail penjualan menggunakan PHP, MySQL, dan Bootstrap.

## Struktur Folder

```
sumberjaya/
├── .env                    # File konfigurasi environment
├── .htaccess               # Konfigurasi Apache
├── composer.json           # Dependensi Composer
├── composer.lock           # Lock file Composer
├── index.php               # Halaman utama (redirect berdasarkan role)
├── login.php               # Halaman login
├── logout.php              # Halaman logout
├── register.php            # Halaman registrasi
├── test.php                # File test koneksi database
├── admin/
│   └── index.php           # Dashboard admin
├── assets/
│   └── default/
│       ├── images/         # Gambar-gambar
│       └── css/
│           └── style.css   # File CSS
│       └── js/
│           └── app.js      # File JavaScript
├── barang/
│   ├── add.php             # Tambah barang
│   ├── delete.php          # Hapus barang
│   ├── edit.php            # Edit barang
│   └── index.php           # List barang
├── config/
│   ├── database.php        # Konfigurasi database
│   └── menu.json           # Konfigurasi menu dan role
├── lib/
│   ├── auth.php            # Fungsi autentikasi
│   └── functions.php       # Fungsi helper
├── penjualan/
│   ├── add.php             # Tambah penjualan
│   ├── delete.php          # Hapus penjualan
│   ├── detail.php          # Detail penjualan
│   ├── detailadd.php       # Tambah detail penjualan
│   ├── detaildelete.php    # Hapus detail penjualan
│   ├── edit.php            # Edit penjualan
│   └── index.php           # List penjualan
├── penjualan_detail/
│   ├── add.php             # Tambah detail penjualan
│   ├── delete.php          # Hapus detail penjualan
│   ├── edit.php            # Edit detail penjualan
│   └── index.php           # List detail penjualan
├── users/
│   ├── add.php             # Tambah user
│   ├── delete.php          # Hapus user
│   ├── edit.php            # Edit user
│   └── index.php           # List user
├── vendor/                 # Dependensi Composer (autoload, dll.)
│   ├── autoload.php
│   ├── composer/
│   ├── graham-campbell/
│   ├── phpoption/
│   ├── symfony/
│   └── vlucas/
└── views/
    └── default/
        ├── admin_content.php    # Konten admin
        ├── breadcrumb.php       # Breadcrumb
        ├── footer.php           # Footer
        ├── header.php           # Header
        ├── lower_block.php      # Blok bawah
        ├── sidebar.php          # Sidebar navigasi
        ├── topnav.php           # Top navigation
        └── upper_block.php      # Blok atas
```

## Instalasi

1. **Clone atau download project** ke folder `htdocs` di XAMPP (misal: `C:\xampp\htdocs\sumberjaya`).

2. **Install dependensi Composer**:
   ```
   composer install
   ```

3. **Konfigurasi environment**:
   - Copy atau edit file `.env` dengan setting database Anda:
     ```
     DB_HOST=localhost
     DB_USER=root
     DB_PASSWORD=  # Kosongkan jika tidak ada password
     DB_NAME=sumberjaya
     DB_PORT=3306
     BASE_PATH=/sumberjaya
     THEME=default
     ```

4. **Buat database**:
   - Buka phpMyAdmin (http://localhost/phpmyadmin).
   - Buat database baru bernama `sumberjaya`.
   - Import tabel-tabel jika ada file SQL (jika tidak ada, buat tabel manual sesuai kebutuhan aplikasi).

5. **Jalankan XAMPP**:
   - Start Apache dan MySQL di XAMPP Control Panel.

6. **Akses aplikasi**:
   - Buka browser dan akses `http://localhost/sumberjaya`.
   - Login dengan akun yang sudah terdaftar.

## Fitur

- **Autentikasi**: Login, logout, registrasi.
- **Manajemen User**: Tambah, edit, hapus user (hanya admin).
- **Manajemen Barang**: CRUD untuk barang.
- **Manajemen Penjualan**: CRUD untuk penjualan dan detail penjualan.
- **Dashboard**: Tampilan utama untuk admin.
- **Responsive UI**: Menggunakan Bootstrap untuk tampilan yang responsif.

## Teknologi

- **Backend**: PHP 7+
- **Database**: MySQL
- **Frontend**: HTML, CSS (Bootstrap), JavaScript
- **Dependensi**: Composer (Dotenv, dll.)
- **Server**: XAMPP (Apache, MySQL)

## Catatan

- Pastikan PHP versi 7+ dan MySQL running.
- Untuk production, ubah `session.cookie_secure` ke 1 dan gunakan HTTPS.
- Jika ada error, cek log Apache atau error PHP.

## Lisensi

Project ini untuk keperluan pembelajaran. Gunakan dengan bijak.