# STUDI KASUS PROYEK (90 menit)
 
## Proyek: Melengkapi Sistem Data Mahasiswa dengan CRUD Lengkap + Login System
 
### 3.1 Deskripsi Proyek
 
Peserta akan **melanjutkan proyek Sistem Data Mahasiswa dari Hari 2** dengan menambahkan:
1. Fitur **Update** dan **Delete** data mahasiswa.
2. Sistem **Register & Login** menggunakan session.
3. **Proteksi halaman** — seluruh halaman data mahasiswa hanya bisa diakses setelah login.
### 3.2 Spesifikasi Fitur
 
- [ ] Halaman registrasi akun baru (username & password), dengan password ter-*hash*
- [ ] Halaman login yang memverifikasi username & password
- [ ] Session dibuat saat login berhasil, dan dihapus saat logout
- [ ] Seluruh halaman data mahasiswa (`index.php`, `form_tambah.php`, dll.) hanya bisa diakses jika sudah login
- [ ] Fitur Edit data mahasiswa (form terisi data lama, tersimpan setelah disubmit)
- [ ] Fitur Hapus data mahasiswa (dengan konfirmasi sebelum terhapus)
- [ ] Menampilkan nama pengguna yang sedang login beserta link logout
### 3.3 Rancangan Database
 
Tambahkan tabel `users` pada database `pelatihan_php` yang sudah ada:
 
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
 
| Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary Key |
| username | VARCHAR(50) | Unik, wajib diisi |
| password | VARCHAR(255) | Menyimpan **hash** password, bukan password asli |
| created_at | TIMESTAMP | Otomatis terisi saat akun dibuat |
 
### 3.4 Langkah Pengerjaan
 
**Langkah 1 — Buat tabel `users`**
Jalankan query SQL pada bagian 3.3 melalui phpMyAdmin.
 
**Langkah 2 — Tambahkan file autentikasi ke folder proyek**
```
htdocs/pelatihan-php/hari-3/data-mahasiswa/
    ├── koneksi.php          (sudah ada dari Hari 2)
    ├── auth_check.php       (baru)
    ├── register.php         (baru)
    ├── proses_register.php  (baru)
    ├── login.php             (baru)
    ├── proses_login.php     (baru)
    ├── logout.php            (baru)
    ├── index.php             (dimodifikasi)
    ├── form_tambah.php      (sudah ada, tambahkan auth_check)
    ├── proses_tambah.php    (sudah ada, tambahkan auth_check)
    ├── edit_mahasiswa.php   (baru)
    ├── proses_edit.php      (baru)
    └── hapus_mahasiswa.php  (baru)
```
 
**Langkah 3 — Buat `auth_check.php`**
Buat file yang mengecek `$_SESSION['user_id']`, redirect ke `login.php` jika belum login.
 
**Langkah 4 — Buat alur Registrasi**
`register.php` (form) dan `proses_register.php` (validasi, hash password, simpan ke tabel `users`).
 
**Langkah 5 — Buat alur Login & Logout**
`login.php` (form), `proses_login.php` (verifikasi & buat session), `logout.php` (hapus session).
 
**Langkah 6 — Lindungi halaman data mahasiswa**
Tambahkan `require 'auth_check.php';` di baris paling atas pada `index.php`, `form_tambah.php`, dan `proses_tambah.php`.
 
**Langkah 7 — Tambahkan fitur Edit**
Buat `edit_mahasiswa.php` (form terisi data lama) dan `proses_edit.php` (validasi & update data).
 
**Langkah 8 — Tambahkan fitur Delete**
Buat `hapus_mahasiswa.php`, tambahkan link Hapus dengan konfirmasi pada `index.php`.
 
**Langkah 9 — Uji seluruh alur aplikasi**
Gunakan skenario pengujian pada bagian 3.5.
 
### 3.5 Pengujian
 
Uji aplikasi dengan beberapa skenario berikut, lalu catat hasilnya:
 
| No | Skenario | Langkah | Hasil yang Diharapkan |
|---|---|---|---|
| 1 | Akses tanpa login | Buka `index.php` langsung tanpa login | Otomatis redirect ke `login.php` |
| 2 | Registrasi berhasil | Isi form register dengan data valid | Akun tersimpan (password ter-*hash*), redirect ke `login.php` |
| 3 | Password tidak cocok | Isi register dengan password & konfirmasi berbeda | Muncul pesan error konfirmasi password |
| 4 | Login berhasil | Login dengan akun yang baru dibuat | Redirect ke `index.php`, muncul nama pengguna |
| 5 | Login gagal | Login dengan password salah | Muncul pesan "Username atau password salah" |
| 6 | Edit data | Klik Edit pada salah satu data, ubah nama, simpan | Data ter-update dan tampil di tabel |
| 7 | Hapus data | Klik Hapus, konfirmasi | Data hilang dari tabel |
| 8 | Logout | Klik Logout, lalu coba akses `index.php` lagi | Redirect kembali ke `login.php` |
