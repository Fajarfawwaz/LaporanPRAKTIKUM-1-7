# 📰 Portal Berita Fajar - Sistem Manajemen Konten Berbasis Web

Selamat datang di repositori **Portal Berita Fajar**. Proyek ini adalah aplikasi web dinamis yang dibangun menggunakan **CodeIgniter 4**, dirancang untuk mengelola publikasi artikel berita secara efisien, terorganisir, dan aman.

## 👤 IDENTITAS PEMBUAT
* **Nama:** Fajar Fawwaz Atallah
* **NIM:** 312410357
* **Kelas:** TI.24.A4
* **Program Studi:** Teknik Informatika
* **Instansi:** Universitas Pelita Bangsa

---

## 🚀 Gambaran Umum Proyek
Aplikasi ini merupakan hasil dari serangkaian praktikum mata kuliah **Pemrograman Web 2**. Fokus utamanya adalah mengimplementasikan arsitektur **MVC (Model-View-Controller)** untuk membangun fitur CRUD (Create, Read, Update, Delete) yang kompleks, manajemen database relasional, hingga aspek keamanan aplikasi web.

### Stack Teknologi:
* **Backend:** PHP 8.1+ dengan Framework CodeIgniter 4.
* **Database:** MySQL (Relasional).
* **Frontend:** HTML5, CSS3, JavaScript, dan Bootstrap 5 untuk desain responsif.
* **Tools:** XAMPP, Visual Studio Code, Git, dan Composer.

---

## 🛠️ Riwayat Pengembangan (Modul 1 - 7)

### Fase 1: Arsitektur dan Dasar (Modul 1 - 3)
* **Modul 1:** Inisialisasi proyek menggunakan Composer, pengaturan konfigurasi `.env`, dan pembersihan struktur bawaan framework untuk memulai pengembangan.
* **Modul 2:** Implementasi *Template Inheritance*. Saya memisahkan bagian Header, Footer, dan Sidebar ke dalam file tersendiri agar tampilan web konsisten di setiap halaman dan mudah dikelola.
* **Modul 3:** Perancangan skema database. Membuat tabel `artikel` dan menghubungkannya ke aplikasi melalui Model khusus untuk manajemen data berita.

### Fase 2: Logika Bisnis dan Interaksi (Modul 4 - 5)
* **Modul 4:** Pengembangan fitur CRUD utama. Pengguna dapat menambah berita baru, melihat daftar berita, mengubah isi berita, dan menghapus berita yang sudah tidak relevan.
* **Modul 5:** Optimasi antarmuka. Saya menambahkan **Pagination** agar halaman tidak berat saat memuat ratusan data, serta fitur **Pencarian** menggunakan kata kunci judul artikel untuk mempermudah navigasi pengguna.

### Fase 3: Relasi dan Media (Modul 6 - 7)
* **Modul 6:** Normalisasi Database. Saya menambahkan tabel `kategori` dan menerapkan relasi *One-to-Many*. Di sisi kode, saya menggunakan fungsi `join()` pada Query Builder untuk menggabungkan data tabel artikel dan kategori secara *real-time*.
* **Modul 7:** Manajemen File. Implementasi fitur unggah gambar (*cover* artikel). Fitur ini dilengkapi dengan validasi file (ekstensi .jpg/.png) untuk menjaga integritas server.

---

## 🛡️ Analisis Keamanan & Eksperimen UTS
Sebagai bagian dari tugas UTS, proyek ini diuji terhadap serangan **SQL Injection**. 

### 1. Masalah (Vulnerabilitas)
Tanpa pengamanan, input pencarian sangat rentan disisipi kode berbahaya seperti `' OR '1'='1` yang dapat menyebabkan kebocoran data seluruh database.

### 2. Solusi & Bukti Teknis
Aplikasi ini menerapkan perlindungan otomatis melalui **Query Builder CodeIgniter 4**. Fitur ini memisahkan antara perintah SQL dan data input pengguna (*Parameter Binding*), sehingga input berbahaya tidak akan pernah dieksekusi sebagai perintah database.

**Cuplikan Kode Pengaman (di `app/Controllers/Artikel.php`):**

<img width="1174" height="632" alt="Screenshot 2026-04-25 131249" src="https://github.com/user-attachments/assets/c11e7f1b-add2-4f06-9d02-29d731ea88bb" />


### 3. Hasil Pengecekan Plagiasi

Artikel publikasi terkait eksperimen ini telah melalui uji orisinalitas dengan hasil 0% Plagiarism (100% Unique), membuktikan bahwa seluruh penjelasan dan hasil analisis adalah karya orisinal.

### 4. BERIKUT ADALAH LINK ARTIKEL YANG SUDAH DI PUBLIKASI KE PLATFORM MEDIUM : https://medium.com/@fajarfawwaz350/eksperimen-keamanan-web-mengamankan-portal-berita-dari-serangan-sql-injection-afd6f4b0bfd5

## ⚙️ Instalasi Lokal (Setup)

1. INSTAL FOLDER lab11_ci Pada File Yang Sudah Saya Upload Di File Github

2. EXTRACK FILE NYA DAN DI LETAKAN PADA FILE XAMPP/HTDOCS

3. Konfigurasi Database:

Buat database portal_berita di phpMyAdmin.
Salin file ```env``` menjadi ```.env``` dan sesuaikan pengaturan database Anda.

4. Jalankan Aplikasi:
```
Bash
php spark serve
```

5. Buka di browser: http://localhost:8080

--- 

UNTUK SALINAN CODE PHP.INI SAYA SUDAH MENGUPLOAD PADA GOOGLE DRIVE SILAHKAN DI CEK SAJA DAN TINGGAL PAKAI : 
https://drive.google.com/drive/folders/1Ykv6ji9g2z9rLGGT300JYbav39uYaoRM?usp=sharing

DAN UNTUK PENJELASAN LEBIH DETAIL DARI MODUL 1 - 5 DI GITHUB BERIKUT : https://github.com/Fajarfawwaz/Praktikum1-5.git

UNTUK PENJELASAN MODUL 6 DI GITHUB BERIKUT : https://github.com/Fajarfawwaz/LaporanPraktikum_6.git

UNTUK PENJELASAN MODUL 7 DI GITHUB BERIKUT : https://github.com/Fajarfawwaz/LaporanModul-7.git
