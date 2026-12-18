<div align="center">

# 🌐 WAD — Web Application Development

**Kumpulan Proyek & Studi Kasus Praktikum Pengembangan Aplikasi Web (EAD Laboratory)**

[![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

</div>

---

## 📖 Tentang Repositori

Repositori ini berisi rangkaian tugas dan studi kasus praktikum mata kuliah **Web Application Development (WAD)** di **EAD Laboratory**. Setiap modul dirancang secara bertahap untuk membangun fondasi pengembangan aplikasi web dinamis berbasis **PHP Native** — mulai dari pemrosesan formulir *server-side* hingga aplikasi manajemen data berbasis database relasional (**MySQLi CRUD**) dengan antarmuka responsif **Bootstrap 5**.

---

## 📚 Daftar Modul & Studi Kasus

| Modul | Folder / Berkas | Topik Utama | Ringkasan |
| :---: | :--- | :--- | :--- |
| **Modul 1** | `[REG] STUDIKASUS_TP MODUL1/` | PHP Form Handling & Validation | Formulir pendaftaran keanggotaan **EAD Laboratory** dengan validasi input `POST` dan tampilan ringkasan data pendaftar. |
| **Modul 2** | `[REG] STUDIKASUS TP MODUL 2/` | PHP Native + MySQLi CRUD | Aplikasi web **Perpustakaan Cerdas** untuk mengelola katalog buku lengkap dengan pencarian, relasi kategori, tambah, ubah, detail, dan hapus data. |
| **Modul 4** | `Jurnal-WAD-Modul-4-main.zip` | Jurnal Praktikum Modul 4 | Arsip materi dan studi kasus praktikum lanjutan WAD Modul 4. |

---

## ✨ Highlight Tiap Modul

### 1️⃣ Modul 1 — Form Pendaftaran Keanggotaan Lab (EAD Laboratory)
Aplikasi formulir web berbasis PHP & CSS kustom untuk menerima pendaftaran calon anggota laboratorium.
- **Field yang dikumpulkan:** `nama`, `email`, `nim`, `jurusan` (*Sistem Informasi*, *Informatika*, *Teknik Industri*), dan `alasan`.
- **Konsep yang dipelajari:** Pengiriman data via metode `POST`, sanitasi & validasi input di sisi server, serta penyajian hasil pendaftaran dalam tabel terstruktur.

### 2️⃣ Modul 2 — Perpustakaan Cerdas (Aplikasi CRUD Buku)
Aplikasi katalog perpustakaan digital berbasis **PHP + MySQLi** dan **Bootstrap 5.3** dengan arsitektur halaman modular.
- 🏠 **Beranda (`index.php`)** & navigasi terpusat (`navbar.php`).
- 📋 **Daftar & Pencarian Buku (`list_books.php`)** — Menampilkan koleksi buku beserta kategorinya.
- ➕ **Tambah Buku (`form_create_book.php`, `create.php`)** — Input data buku baru ke database.
- 🔍 **Detail Buku (`form_detail_book.php`)** — Menampilkan informasi lengkap tiap judul buku.
- ✏️ **Perbarui Buku (`form_update_book.php`, `update.php`)** — Mengedit judul, kategori, penulis, dan stok buku.
- 🗑️ **Hapus Buku (`delete.php`)** — Menghapus entri buku dari database.

---

## 🗄️ Skema Database (Modul 2)

Database `db_tp_modul2` terdiri dari dua tabel relasional untuk memisahkan data kategori dan katalog buku:

```mermaid
erDiagram
    CATEGORIES ||--o{ BOOKS : "memiliki"

    CATEGORIES {
        int id PK
        varchar category_name "Fiction, Non-Fiction, Technology, Education, History"
    }

    BOOKS {
        int id PK
        varchar title
        int category_id FK
        varchar author
        int stock
    }
```

---

## 📂 Struktur Repositori

```text
WAD/
├── [REG] STUDIKASUS_TP MODUL1/
│   ├── EAD.png
│   ├── index.php
│   └── styles.css
├── [REG] STUDIKASUS TP MODUL 2/
│   ├── connect.php
│   ├── create.php
│   ├── db_tp_modul2.sql
│   ├── delete.php
│   ├── form_create_book.php
│   ├── form_detail_book.php
│   ├── form_update_book.php
│   ├── index.php
│   ├── list_books.php
│   ├── logo-ead.png
│   ├── navbar.php
│   └── update.php
├── Jurnal-WAD-Modul-4-main.zip
└── README.md
```

---

## 🚀 Cara Menjalankan secara Lokal

### Prasyarat
- **Web Server & PHP 8.x** (disarankan menggunakan **Laragon** atau **XAMPP**).
- **MySQL / MariaDB** (untuk Modul 2).

### Langkah-langkah

1. **Clone repositori** ke direktori web server lokal (misal `C:\laragon\www\` atau `C:\xampp\htdocs\`):
   ```bash
   git clone https://github.com/alvinhibatullah/WAD.git
   ```

2. **Menjalankan Modul 1:**
   - Nyalakan Apache/Nginx di Laragon atau XAMPP.
   - Buka browser dan akses folder `[REG] STUDIKASUS_TP MODUL1/index.php` melalui `http://localhost/...`.

3. **Menjalankan Modul 2 (Perpustakaan Cerdas):**
   - Buat database baru bernama `db_tp_modul2` di phpMyAdmin / MySQL client.
   - Import berkas `[REG] STUDIKASUS TP MODUL 2/db_tp_modul2.sql`.
   - Sesuaikan kredensial koneksi (`$host`, `$username`, `$password`, `$db`, `$port`) pada berkas `connect.php` sesuai konfigurasi MySQL lokal Anda *(dump bawaan menggunakan port `3308`)*.
   - Akses `[REG] STUDIKASUS TP MODUL 2/index.php` melalui browser.

> [!NOTE]
> Beberapa berkas pada Modul 1 dan Modul 2 memuat penanda `TODO` bawaan modul praktikum (*starter template*) yang digunakan sebagai latihan implementasi logika PHP dan query MySQLi.

---

## 🛠️ Tech Stack

| Kategori | Teknologi |
| :--- | :--- |
| **Backend** | PHP Native (8.x), MySQLi |
| **Frontend** | HTML5, CSS3, Bootstrap 5.3 (CDN) |
| **Database** | MySQL 8.0 / MariaDB |
| **Environment** | Laragon / XAMPP |
