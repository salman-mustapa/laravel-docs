# 📖 Panduan Laravel + XAMPP (MkDocs)

Dokumentasi ini menjelaskan cara paling mudah menjalankan **Laravel** di **Windows** menggunakan **XAMPP**.  
Dibuat menggunakan [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).

---

## 🚀 Fitur
- Panduan step by step untuk pemula
- Menjalankan Laravel tanpa terminal
- Setting database MySQL dengan phpMyAdmin
- Tips & trik agar Laravel lebih rapi di XAMPP
- Bisa langsung di-deploy ke **GitHub Pages**

---

## 📂 Struktur Dokumentasi
```bash
laravel-xampp-docs/
├── docs/
│ ├── index.md # Halaman utama
│ ├── install.md # Instalasi XAMPP, Composer, Laravel
│ ├── setup-xampp.md # Setup XAMPP
│ ├── run-laravel.md # Menjalankan Laravel
│ ├── database.md # Konfigurasi Database
│ └── tips.md # Tips & Trik
└── mkdocs.yml # Konfigurasi MkDocs
```

---

## 🛠️ Cara Menjalankan Lokal
1. Install MkDocs Material:
```bash
pip install mkdocs-material
```

2. Jalankan server lokal:
```bash
mkdocs serve
```

3. Buka di browser:
```bash
http://127.0.0.1:8000
```

##🌍 Deploy ke GitHub Pages

1. Pastikan sudah punya repo GitHub.

2. Commit semua file ke repo.

3. Jalankan:
```bash
mkdocs gh-deploy
```

4. Buka halaman GitHub Pages:
```bash
https://username.github.io/repo-name
```

## 📌 Catatan

1. Laravel bisa langsung diakses lewat:
```bash
http://localhost/laravel-app/public
```

2. Untuk akses tanpa /public, ikuti tips di dokumentasi bagian Tips & Trik.

## 📜 Lisensi

Bebas digunakan untuk belajar dan dokumentasi pribadi.
