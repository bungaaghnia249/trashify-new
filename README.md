# ♻️ Trashify-New — Sistem Manajemen Sampah (Laravel)

[![Laravel Version](https://img.shields.io/badge/Laravel-11.x-red.svg)](https://laravel.com)
[![PHP Version](https://img.shields.io/badge/PHP-8.2%2B-blue.svg)](https://php.net)

**Trashify** adalah platform digital untuk mengelola setoran sampah masyarakat secara efisien menggunakan framework Laravel. Project ini dibangun untuk menjembatani pengepul dengan masyarakat sekitar.

---

## 📝 Deskripsi Aplikasi

Trashify memungkinkan pengguna atau admin untuk mencatat setiap setoran sampah yang masuk. Aplikasi ini mengimplementasikan fitur CRUD lengkap untuk pengelolaan data yang terstruktur.

### Fitur Utama:
* **Pencatatan Setoran:** Input data sampah berdasarkan jenis dan berat.
* **Riwayat Transaksi:** Melihat list data sampah yang sudah masuk.
* **Manajemen User:** Pengelolaan data nasabah atau pengguna aplikasi.

---

## 🚀 Tech Stack

| Layer | Teknologi |
| :--- | :--- |
| **Framework** | Laravel 11 |
| **Bahasa** | PHP 8.2+ |
| **Database** | MySQL / SQLite |
| **ORM** | Eloquent |
| **Templating** | Blade Engine |
| **Frontend** | HTML, CSS, JavaScript |

---

## 🏗️ Arsitektur & Konsep Laravel yang Digunakan

Struktur folder utama dalam project ini mengikuti pola **MVC (Model-View-Controller)**:

* `app/Http/Controllers/` — Logika aplikasi (Contoh: `SetorSampahController.php`)
* `app/Models/` — Definisi tabel & relasi database (Contoh: `Setorsampah.php`)
* `database/migrations/` — Skema tabel database.
* `resources/views/` — Tampilan antarmuka pengguna (Blade templates).
* `routes/web.php` — Pengaturan URL aplikasi.

---

## ✅ Konsep Laravel yang Diterapkan

* [x] **MVC Architecture** — Model, View, Controller terpisah dengan jelas.
* [x] **Eloquent ORM** — Query database menggunakan Model.
* [x] **Blade Templating** — Menggunakan `@extends`, `@section`, dan `@yield`.
* [x] **Database Migration** — Skema tabel didefinisikan lewat kode.
* [x] **Resource Controller** — Pengelolaan 7 method CRUD secara otomatis.

---

## 👨‍💻 Informasi Pengembang

* **Nama:** Bunga Aghnia Miftahuddina
* **NPM:** 24082010249
* **Mata Kuliah:** Pemrograman Web
* **Kelas:** 4-F

