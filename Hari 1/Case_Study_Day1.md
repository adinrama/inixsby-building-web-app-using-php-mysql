# STUDI KASUS PROYEK HARI 1 (90 menit)
 
## Proyek: Kalkulator BMI (Body Mass Index) Berbasis Web
 
### 3.1 Deskripsi Proyek
 
Peserta akan membangun aplikasi web sederhana yang menerima input **berat badan** dan **tinggi badan** dari pengguna, kemudian menghitung dan menampilkan nilai **BMI** beserta kategorinya (kurus, normal, gemuk, obesitas).
 
Proyek ini menggabungkan seluruh materi yang telah dipelajari hari ini:
- Form HTML + PHP (POST)
- Variabel, tipe data, dan operator aritmatika
- Struktur kontrol (if-elseif-else)
- Validasi input dasar
### 3.2 Spesifikasi Fitur
 
- [ ] Form input berat badan (kg) dan tinggi badan (cm)
- [ ] Validasi: input tidak boleh kosong dan harus berupa angka positif
- [ ] Menghitung BMI menggunakan rumus: `BMI = berat (kg) / (tinggi (m) × tinggi (m))`
- [ ] Menampilkan hasil BMI (dibulatkan 2 angka desimal) beserta kategorinya
- [ ] Tombol untuk kembali ke form dan menghitung ulang
### 3.3 Rumus & Kategori BMI
 
| Kategori BMI | Rentang Nilai |
|---|---|
| Kekurangan Berat Badan (Underweight) | < 18.5 |
| Normal | 18.5 – 24.9 |
| Kelebihan Berat Badan (Overweight) | 25 – 29.9 |
| Obesitas | ≥ 30 |
 
### 3.4 Langkah Pengerjaan
 
Ikuti langkah berikut secara bertahap. Cobalah menyelesaikan sendiri terlebih dahulu sebelum melihat kode referensi di bagian 3.5.
 
**Langkah 1 — Buat struktur folder proyek**
```
htdocs/pelatihan-php/hari-1/bmi-calculator/
    ├── bmi_form.html
    └── hitung_bmi.php
```
 
**Langkah 2 — Buat halaman form (`bmi_form.html`)**
Buat form dengan dua input: berat badan (kg) dan tinggi badan (cm), method `POST`, action mengarah ke `hitung_bmi.php`.
 
**Langkah 3 — Ambil data dari form di `hitung_bmi.php`**
Gunakan `$_POST` untuk mengambil nilai berat dan tinggi.
 
**Langkah 4 — Validasi input**
Pastikan nilai berat dan tinggi terisi, berupa angka (`is_numeric()`), dan bernilai positif.
 
**Langkah 5 — Hitung BMI**
Konversi tinggi dari cm ke meter, lalu terapkan rumus BMI.
 
**Langkah 6 — Tentukan kategori BMI**
Gunakan struktur `if-elseif-else` untuk menentukan kategori berdasarkan tabel di atas.
 
**Langkah 7 — Tampilkan hasil**
Tampilkan berat, tinggi, nilai BMI, dan kategori dalam halaman HTML yang rapi.

### 3.5 Pengujian
 
Uji aplikasi dengan beberapa skenario berikut, lalu catat hasilnya:
 
| No | Berat (kg) | Tinggi (cm) | Hasil BMI yang Diharapkan | Kategori yang Diharapkan |
|---|---|---|---|---|
| 1 | 50 | 170 | 17.30 | Underweight |
| 2 | 65 | 170 | 22.49 | Normal |
| 3 | 80 | 170 | 27.68 | Overweight |
| 4 | 100 | 170 | 34.60 | Obesitas |
| 5 | (kosong) | 170 | — | Pesan error validasi muncul |
