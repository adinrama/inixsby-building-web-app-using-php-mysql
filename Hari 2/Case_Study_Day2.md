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
 
Ikuti langkah berikut secara bertahap. Cobalah menyelesaikan sendiri terlebih dahulu sebelum melihat kode referensi di bagian 3.6.
 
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
Gunakan skenario pengujian pada bagian 3.5.

### 3.5 Pengujian
 
Uji aplikasi dengan beberapa skenario berikut, lalu catat hasilnya:
 
| No | Skenario | Input | Hasil yang Diharapkan |
|---|---|---|---|
| 1 | Input valid | NIM: 2023010099, Nama: Rian, Jurusan: TI, Semester: 3 | Data tersimpan, redirect ke `index.php`, muncul di tabel |
| 2 | Field kosong | Nama dikosongkan | Muncul pesan error "Nama tidak boleh kosong" |
| 3 | Semester tidak valid | Semester: 20 | Muncul pesan error rentang semester |
| 4 | NIM duplikat | NIM sama dengan data yang sudah ada | Muncul pesan error "NIM sudah terdaftar" |
| 5 | Cek tampilan | — | Jumlah total mahasiswa pada `index.php` sesuai jumlah data di database |

### 3.6 Kode Referensi (Solusi Lengkap)
 
> Gunakan kode ini sebagai referensi jika mengalami kesulitan, atau untuk mengecek hasil pekerjaan Anda.
 
**`koneksi.php`**
```php
<?php
$host   = "localhost";
$user   = "root";
$pass   = "";
$dbname = "pelatihan_php";
 
$koneksi = new mysqli($host, $user, $pass, $dbname);
 
if ($koneksi->connect_error) {
    die("Koneksi database gagal: " . $koneksi->connect_error);
}
?>
```
 
**`index.php`**
```php
<?php
require 'koneksi.php';
 
$sql    = "SELECT * FROM mahasiswa ORDER BY id DESC";
$result = $koneksi->query($sql);
?>
<!DOCTYPE html>
<html>
<head>
    <title>Data Mahasiswa</title>
</head>
<body>
    <h1>Daftar Mahasiswa</h1>
    <p>Total mahasiswa terdaftar: <?php echo $result->num_rows; ?></p>
    <a href="form_tambah.php">+ Tambah Data Mahasiswa</a>
    <br><br>
    <table border="1" cellpadding="8" cellspacing="0">
        <tr>
            <th>No</th>
            <th>NIM</th>
            <th>Nama</th>
            <th>Jurusan</th>
            <th>Semester</th>
        </tr>
        <?php
        if ($result->num_rows > 0) {
            $no = 1;
            while ($row = $result->fetch_assoc()) {
                echo "<tr>";
                echo "<td>" . $no++ . "</td>";
                echo "<td>" . htmlspecialchars($row['nim']) . "</td>";
                echo "<td>" . htmlspecialchars($row['nama']) . "</td>";
                echo "<td>" . htmlspecialchars($row['jurusan']) . "</td>";
                echo "<td>" . htmlspecialchars($row['semester']) . "</td>";
                echo "</tr>";
            }
        } else {
            echo "<tr><td colspan='5'>Belum ada data mahasiswa.</td></tr>";
        }
        ?>
    </table>
</body>
</html>
```
 
**`form_tambah.php`**
```php
<?php
$errors = [];
if (isset($_GET['error'])) {
    $errors = explode("|", $_GET['error']);
}
?>
<!DOCTYPE html>
<html>
<head>
    <title>Tambah Data Mahasiswa</title>
</head>
<body>
    <h1>Tambah Data Mahasiswa</h1>
 
    <?php if (!empty($errors)): ?>
        <div style="color:red;">
            <?php foreach ($errors as $error): ?>
                <p><?php echo htmlspecialchars($error); ?></p>
            <?php endforeach; ?>
        </div>
    <?php endif; ?>
 
    <form action="proses_tambah.php" method="POST">
        <label>NIM:</label><br>
        <input type="text" name="nim" required><br><br>
 
        <label>Nama Lengkap:</label><br>
        <input type="text" name="nama" required><br><br>
 
        <label>Jurusan:</label><br>
        <input type="text" name="jurusan" required><br><br>
 
        <label>Semester:</label><br>
        <input type="number" name="semester" min="1" max="14" required><br><br>
 
        <button type="submit">Simpan</button>
    </form>
    <br>
    <a href="index.php">Kembali ke Daftar</a>
</body>
</html>
```
 
**`proses_tambah.php`**
```php
<?php
require 'koneksi.php';
 
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $nim      = trim($_POST['nim'] ?? '');
    $nama     = trim($_POST['nama'] ?? '');
    $jurusan  = trim($_POST['jurusan'] ?? '');
    $semester = $_POST['semester'] ?? '';
 
    $errors = [];
 
    if (empty($nim))      $errors[] = "NIM tidak boleh kosong.";
    if (empty($nama))     $errors[] = "Nama tidak boleh kosong.";
    if (empty($jurusan))  $errors[] = "Jurusan tidak boleh kosong.";
    if (!is_numeric($semester) || $semester < 1 || $semester > 14) {
        $errors[] = "Semester harus berupa angka antara 1-14.";
    }
 
    // Cek apakah NIM sudah terdaftar sebelum insert
    if (empty($errors)) {
        $cekStmt = $koneksi->prepare("SELECT id FROM mahasiswa WHERE nim = ?");
        $cekStmt->bind_param("s", $nim);
        $cekStmt->execute();
        $cekResult = $cekStmt->get_result();
 
        if ($cekResult->num_rows > 0) {
            $errors[] = "NIM sudah terdaftar, gunakan NIM lain.";
        }
        $cekStmt->close();
    }
 
    if (!empty($errors)) {
        $pesanError = implode("|", $errors);
        header("Location: form_tambah.php?error=" . urlencode($pesanError));
        exit;
    }
 
    // Simpan data menggunakan prepared statement
    $stmt = $koneksi->prepare("INSERT INTO mahasiswa (nim, nama, jurusan, semester) VALUES (?, ?, ?, ?)");
    $stmt->bind_param("sssi", $nim, $nama, $jurusan, $semester);
 
    if ($stmt->execute()) {
        header("Location: index.php");
        exit;
    } else {
        die("Gagal menyimpan data: " . $stmt->error);
    }
 
    $stmt->close();
} else {
    header("Location: form_tambah.php");
    exit;
}
?>
```
