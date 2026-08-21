# Studi Kasus Peserta Hari Ke-4
## Sistem Data Buku Perpustakaan

---

### Tujuan / Kompetensi yang Dilatih

Melalui studi kasus ini, Anda akan berlatih:

1. Merancang dan membuat struktur database untuk kebutuhan aplikasi nyata.
2. Membangun sistem autentikasi (register, login, logout) menggunakan session.
3. Melindungi halaman aplikasi agar hanya dapat diakses pengguna yang sudah login.
4. Mengimplementasikan operasi CRUD (Create, Read, Update, Delete) secara lengkap.
5. Menerapkan praktik keamanan dasar: *prepared statement*, `password_hash()`, dan pencegahan XSS.

---

## Deskripsi Proyek

Sebuah perpustakaan kampus membutuhkan sistem sederhana berbasis web untuk mengelola data koleksi buku mereka. Sistem ini **hanya boleh diakses oleh petugas yang terdaftar** (login), dan petugas yang sudah login harus dapat menambah, melihat, mengubah, dan menghapus data buku dengan aman.

Anda ditugaskan untuk membangun sistem tersebut dari awal, menerapkan seluruh konsep yang telah dipelajari sejak Hari 1 hingga sesi Konsep & Demonstrasi Hari 3 ini.

> **Catatan:** Studi kasus ini menggunakan domain data yang berbeda dari contoh Sistem Data Mahasiswa yang telah dipraktikkan bersama instruktur. Pola dan struktur kode yang perlu Anda terapkan **sepenuhnya sama** — hanya nama tabel dan field yang berbeda. Gunakan kembali pola tersebut sebagai acuan.

---

## Spesifikasi Fitur

Gunakan checklist berikut untuk memastikan seluruh fitur telah diimplementasikan:

- [ ] Halaman registrasi akun petugas baru
- [ ] Password disimpan dalam bentuk **hash**, bukan teks asli
- [ ] Halaman login yang memverifikasi username & password
- [ ] Session dibuat setelah login berhasil
- [ ] Seluruh halaman data buku **hanya dapat diakses setelah login** (redirect otomatis ke halaman login jika belum login)
- [ ] Halaman yang menampilkan seluruh data buku dalam bentuk tabel
- [ ] Fitur tambah data buku baru, dengan validasi input
- [ ] Fitur edit data buku (form terisi data lama sebagai nilai awal)
- [ ] Fitur hapus data buku (dengan konfirmasi sebelum data benar-benar terhapus)
- [ ] Tombol logout yang menghapus session
- [ ] Seluruh input tervalidasi di sisi server (bukan hanya validasi HTML)
- [ ] Seluruh query database menggunakan *prepared statement*
- [ ] Seluruh data yang berasal dari input pengguna ditampilkan menggunakan `htmlspecialchars()`

---

## Rancangan Database

Buat database bernama `perpustakaan` dengan dua tabel berikut:

```sql
CREATE DATABASE IF NOT EXISTS perpustakaan;
USE perpustakaan;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE buku (
    id INT AUTO_INCREMENT PRIMARY KEY,
    judul VARCHAR(150) NOT NULL,
    penulis VARCHAR(100) NOT NULL,
    penerbit VARCHAR(100),
    tahun_terbit INT,
    kategori VARCHAR(50),
    stok INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

| Tabel | Kolom | Keterangan |
|---|---|---|
| `users` | `id`, `username`, `password`, `created_at` | Menyimpan akun petugas; `password` menyimpan **hash**, bukan teks asli |
| `buku` | `id`, `judul`, `penulis`, `penerbit`, `tahun_terbit`, `kategori`, `stok`, `created_at` | Menyimpan data koleksi buku |

---

## Struktur File yang Disarankan

```
studi-kasus-perpustakaan/
    ├── koneksi.php
    ├── auth_check.php
    ├── register.php
    ├── proses_register.php
    ├── login.php
    ├── proses_login.php
    ├── logout.php
    ├── index.php
    ├── form_tambah.php
    ├── proses_tambah.php
    ├── edit_buku.php
    ├── proses_edit.php
    └── hapus_buku.php
```

---

## Langkah Pengerjaan

Kerjakan secara bertahap. Cobalah menyelesaikan setiap tahap secara mandiri terlebih dahulu. Kode referensi lengkap tersedia di bagian akhir dokumen ini — gunakan **hanya jika mengalami kesulitan** atau untuk mengecek hasil pekerjaan Anda setelah selesai.

**Tahap 1 — Persiapan Database**
Jalankan skema pada bagian *Rancangan Database* melalui phpMyAdmin.

**Tahap 2 — Koneksi & Proteksi Halaman**
1. Buat `koneksi.php` untuk menghubungkan PHP ke database `perpustakaan`.
2. Buat `auth_check.php` yang mengecek keberadaan session login (`$_SESSION['user_id']`), dan me-*redirect* ke `login.php` jika belum login.

**Tahap 3 — Modul Registrasi & Login**
1. Buat `register.php` (form) dan `proses_register.php` (validasi input, cek username duplikat, hash password dengan `password_hash()`, simpan ke tabel `users`).
2. Buat `login.php` (form) dan `proses_login.php` (cari username, verifikasi password dengan `password_verify()`, buat session jika berhasil).
3. Buat `logout.php` yang menghapus session (`session_unset()` dan `session_destroy()`).

**Tahap 4 — Modul CRUD Data Buku**
1. Buat `index.php` — lindungi dengan `auth_check.php`, tampilkan seluruh data buku dalam tabel, sediakan link Tambah, Edit, dan Hapus.
2. Buat `form_tambah.php` dan `proses_tambah.php` — validasi input, simpan data baru menggunakan *prepared statement*.
3. Buat `edit_buku.php` dan `proses_edit.php` — tampilkan data lama pada form, validasi input, perbarui data menggunakan *prepared statement*.
4. Buat `hapus_buku.php` — hapus data berdasarkan `id` menggunakan *prepared statement*, sertakan konfirmasi sebelum penghapusan pada sisi tampilan (`onclick="return confirm(...)"`).

**Tahap 5 — Pengujian Akhir**
Uji seluruh alur aplikasi menggunakan skenario pengujian pada bagian berikutnya.

### Petunjuk Teknis (Hints)

Jika mengalami kesulitan pada tahap tertentu, perhatikan poin-poin berikut:

- Field **kategori** pada form sebaiknya menggunakan `<select>` (dropdown) agar data lebih konsisten — contoh pilihan: Fiksi, Non-Fiksi, Referensi, Lainnya.
- Field **tahun_terbit** dan **stok** wajib divalidasi dengan `is_numeric()` sebelum disimpan.
- Gunakan pola pesan error yang sudah dipelajari: kumpulkan error ke dalam array, gabungkan dengan `implode("|", $errors)`, kirim melalui parameter URL (`?error=...`), lalu pecah kembali dengan `explode("|", ...)` di halaman form.
- Ingat bahwa `auth_check.php` harus di-*require* di **baris paling atas** setiap halaman yang perlu dilindungi — termasuk file proses (mis. `proses_tambah.php`), bukan hanya halaman form-nya.

---

## Skenario Pengujian

Setelah aplikasi selesai dibangun, uji dengan skenario berikut dan catat hasilnya:

| No | Skenario | Langkah | Hasil yang Diharapkan |
|---|---|---|---|
| 1 | Akses tanpa login | Buka `index.php` langsung tanpa login | Otomatis redirect ke `login.php` |
| 2 | Registrasi berhasil | Isi form register dengan data valid | Akun tersimpan (password ter-*hash*), redirect ke `login.php` |
| 3 | Registrasi gagal | Isi konfirmasi password berbeda dari password | Muncul pesan error konfirmasi password |
| 4 | Login berhasil | Login dengan akun yang baru dibuat | Redirect ke `index.php`, muncul nama pengguna yang login |
| 5 | Login gagal | Login dengan password salah | Muncul pesan "Username atau password salah" |
| 6 | Tambah data | Tambahkan satu data buku baru | Data tersimpan dan tampil di daftar |
| 7 | Validasi tambah data | Kosongkan judul buku, submit form | Muncul pesan error, data tidak tersimpan |
| 8 | Edit data | Ubah data buku yang sudah ada | Data ter-update dan tampil sesuai perubahan |
| 9 | Hapus data | Hapus salah satu data buku | Muncul konfirmasi, data hilang dari daftar setelah dikonfirmasi |
| 10 | Logout | Klik logout, lalu coba akses `index.php` kembali | Redirect kembali ke `login.php` |

---

## Lembar Refleksi Peserta

Setelah menyelesaikan studi kasus ini, jawab secara singkat:

1. Bagian mana yang paling menantang untuk Anda kerjakan? Mengapa?
2. Apakah ada fitur yang belum sempat Anda selesaikan? Jika ya, sebutkan.
3. Apa satu hal baru yang Anda pahami lebih dalam melalui studi kasus ini dibandingkan saat mengerjakan studi kasus Data Mahasiswa sebelumnya?

---

**Selamat mengerjakan!** Jika mengalami kendala teknis, jangan ragu untuk bertanya kepada instruktur.
