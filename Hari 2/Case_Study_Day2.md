STUDI KASUS PROYEK HARI 2 (90 menit)
 
## Proyek: Sistem Data Mahasiswa (Create & Read)
 
### 3.1 Deskripsi Proyek
 
Peserta akan membangun aplikasi web untuk mengelola data mahasiswa, di mana pengguna dapat **menambahkan data mahasiswa baru** melalui form dan **melihat seluruh data** yang tersimpan di database dalam bentuk tabel. Fitur Update & Delete akan ditambahkan pada Hari 3.
 
### 3.2 Spesifikasi Fitur
 
- [ ] Form tambah data mahasiswa (NIM, Nama, Jurusan, Semester)
- [ ] Validasi: seluruh field wajib diisi, semester harus angka 1–14, NIM tidak boleh duplikat
- [ ] Data disimpan ke database menggunakan *prepared statement*
- [ ] Halaman utama menampilkan seluruh data mahasiswa dalam bentuk tabel
- [ ] Menampilkan jumlah total mahasiswa yang terdaftar
### 3.3 Rancangan Database
 
Gunakan tabel `mahasiswa` yang telah dibuat pada sesi demonstrasi:
 
| Kolom | Tipe Data | Keterangan |
|---|---|---|
| id | INT, AUTO_INCREMENT | Primary Key |
| nim | VARCHAR(20) | Unik, wajib diisi |
| nama | VARCHAR(100) | Wajib diisi |
| jurusan | VARCHAR(50) | Wajib diisi |
| semester | INT | Wajib diisi, 1–14 |
| created_at | TIMESTAMP | Otomatis terisi saat data dibuat |
 
### 3.4 Langkah Pengerjaan
 
Ikuti langkah berikut secara bertahap. Cobalah menyelesaikan sendiri terlebih dahulu sebelum melihat kode referensi di bagian 3.5.
 
**Langkah 1 — Siapkan struktur folder proyek**
```
htdocs/pelatihan-php/hari-2/data-mahasiswa/
    ├── koneksi.php
    ├── index.php
    ├── form_tambah.php
    └── proses_tambah.php
```
 
**Langkah 2 — Buat `koneksi.php`**
Salin file koneksi yang telah dibuat pada sesi demonstrasi.
 
**Langkah 3 — Buat `form_tambah.php`**
Buat form dengan 4 input (NIM, Nama, Jurusan, Semester), method `POST`, action ke `proses_tambah.php`. Siapkan juga area untuk menampilkan pesan error jika validasi gagal.
 
**Langkah 4 — Buat `proses_tambah.php`**
- Ambil data dari `$_POST`
- Validasi seluruh field
- Cek apakah NIM sudah terdaftar (query `SELECT` sebelum insert)
- Jika valid, simpan menggunakan *prepared statement*, lalu redirect ke `index.php`
- Jika tidak valid, redirect kembali ke form dengan membawa pesan error

**Langkah 5 — Buat `index.php`**
Ambil seluruh data dengan `SELECT * FROM mahasiswa`, tampilkan dalam tabel HTML, serta tampilkan link menuju form tambah data.
 
**Langkah 6 — Uji aplikasi secara menyeluruh**
Gunakan skenario pengujian pada bagian 3.6.

### 3.5 Pengujian
 
Uji aplikasi dengan beberapa skenario berikut, lalu catat hasilnya:
 
| No | Skenario | Input | Hasil yang Diharapkan |
|---|---|---|---|
| 1 | Input valid | NIM: 2023010099, Nama: Rian, Jurusan: TI, Semester: 3 | Data tersimpan, redirect ke `index.php`, muncul di tabel |
| 2 | Field kosong | Nama dikosongkan | Muncul pesan error "Nama tidak boleh kosong" |
| 3 | Semester tidak valid | Semester: 20 | Muncul pesan error rentang semester |
| 4 | NIM duplikat | NIM sama dengan data yang sudah ada | Muncul pesan error "NIM sudah terdaftar" |
| 5 | Cek tampilan | — | Jumlah total mahasiswa pada `index.php` sesuai jumlah data di database |
