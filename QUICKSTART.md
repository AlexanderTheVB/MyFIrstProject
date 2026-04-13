# 🚀 QUICKSTART GUIDE - Asset Management System

Panduan cepat untuk setup dan menjalankan proyek **Asset Management System** di komputer baru.

---

## 📋 Prerequisites

Sebelum mulai, pastikan Anda sudah install:

- **PHP 8.2 atau lebih tinggi**
  - Download: https://www.php.net/downloads
  - Verifikasi: `php -v`

- **Composer**
  - Download: https://getcomposer.org/download/
  - Verifikasi: `composer --version`

- **Node.js (v16 atau lebih tinggi)**
  - Download: https://nodejs.org/
  - Verifikasi: `node -v` dan `npm -v`

- **MySQL 5.7 atau lebih tinggi** (atau MariaDB)
  - Download: https://www.mysql.com/downloads/
  - Verifikasi: `mysql --version`

---

## ⚙️ Setup Project di Komputer Baru

### Langkah 1: Clone Project
```bash
# Copy folder project ke komputer baru, atau clone dari GitHub jika sudah di-push
git clone <repository-url> AssetAsset
cd AssetAsset
```

### Langkah 2: Copy File Environment
```bash
# Copy .env.example menjadi .env
cp .env.example .env

# Windows (PowerShell):
# Copy-Item .env.example .env
```

### Langkah 3: Generate Application Key
```bash
php artisan key:generate
```

### Langkah 4: Install Dependencies

**Backend (PHP):**
```bash
composer install
```

**Frontend (Node.js):**
```bash
npm install
```

### Langkah 5: Setup Database

Buat database baru di MySQL:
```sql
CREATE DATABASE paket1praukk;
```

Update `.env` dengan konfigurasi database Anda:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=paket1praukk
DB_USERNAME=root
DB_PASSWORD=
```

### Langkah 6: Run Migrations & Seeding
```bash
# Jalankan semua migrations
php artisan migrate

# Seed database dengan data dummy
php artisan db:seed
```

### Langkah 7: Build Frontend Assets
```bash
# Development build dengan watch mode
npm run dev

# Atau production build
npm run build
```

---

## 🏃 Menjalankan Project

### Terminal 1 - Backend Server
```bash
php artisan serve
```
Server berjalan di: `http://localhost:8000`

### Terminal 2 - Frontend Dev Server
```bash
npm run dev
```

Sekarang buka browser dan akses `http://localhost:8000`

---

## 📚 Project Structure

```
/
├── app/                      # Aplikasi logic (Models, Controllers, etc)
│   ├── Models/              # Database models (Equipment, Loan, etc)
│   ├── Http/                # Controllers, Middleware, Requests
│   └── Services/            # Business logic
├── database/
│   ├── migrations/          # Database table schema
│   ├── seeders/             # Data seeding
│   └── factories/           # Model factories untuk test
├── resources/
│   ├── js/                  # React components (TypeScript)
│   ├── css/                 # Tailwind CSS styles
│   └── views/               # Blade templates
├── routes/
│   ├── web.php             # Web routes
│   ├── auth.php            # Auth routes
│   └── console.php         # Console commands
├── tests/                   # Unit & Feature tests
├── config/                  # Configuration files
└── storage/                 # Logs, cache, uploads
```

---

## 🛠️ Common Commands

### Database
```bash
# Jalankan migrations
php artisan migrate

# Rollback migrations (undo)
php artisan migrate:rollback

# Fresh database (danger! reset semua data)
php artisan migrate:fresh --seed

# Seed data
php artisan db:seed
```

### Development
```bash
# Tinker (interactive shell)
php artisan tinker

# Clear cache
php artisan cache:clear
php artisan config:clear

# View logs
php artisan log:tail
```

### Testing
```bash
# Run tests dengan Pest
./vendor/bin/pest

# Run specific test file
./vendor/bin/pest tests/Feature/SomeTest.php

# Generate coverage report
./vendor/bin/pest --coverage
```

### Code Quality
```bash
# Format code dengan Pint
php artisan pint

# Check for errors
php artisan blade:check
```

### Frontend
```bash
# Development build (dengan hot reload)
npm run dev

# Production build
npm run build

# Type checking (TypeScript)
npx tsc
```

---

## 🗄️ Database Schema Overview

Project menggunakan database `paket1praukk` dengan tabel-tabel berikut:

| Tabel | Deskripsi |
|-------|-----------|
| `users` | User accounts (admin, staff, etc) |
| `categories` | Kategori equipment |
| `equipments` | Daftar asset/equipment |
| `loans` | Peminjaman equipment |
| `returns` | Pengembalian equipment |
| `activity_logs` | Log setiap aktivitas |

### Seed Data
Project sudah include seeder yang membuat:
- User dummy (username: admin@example.com)
- Kategori equipment
- Equipment samples
- Loan records

---

## 🔧 Konfigurasi Penting

### .env Settings
```env
APP_NAME=Asset Asset              # Nama aplikasi Anda
APP_ENV=local                     # local/production
APP_DEBUG=true                    # true untuk dev, false untuk production
APP_URL=http://localhost:8000     # URL base aplikasi

DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=paket1praukk
DB_USERNAME=root
DB_PASSWORD=                      # Password MySQL Anda
```

### Tailwind CSS
Config di: `tailwind.config.js`

### TypeScript
Config di: `tsconfig.json`

### Vite Build Tool
Config di: `vite.config.js`

---

## ✅ Checklist Setup (Sudah Berhasil?)

- [ ] PHP 8.2+ terinstal
- [ ] Composer terinstal
- [ ] Node.js & npm terinstal
- [ ] MySQL running
- [ ] `.env` sudah dikonfigurasi
- [ ] `php artisan key:generate` berhasil
- [ ] `composer install` berhasil
- [ ] `npm install` berhasil
- [ ] Database sudah dibuat
- [ ] `php artisan migrate` berhasil
- [ ] `php artisan db:seed` berhasil
- [ ] Backend server running (`php artisan serve`)
- [ ] Frontend dev server running (`npm run dev`)
- [ ] Bisa akses di `http://localhost:8000`

---

## 🐛 Troubleshooting

### Error: "No application encryption key has been specified"
**Solusi:**
```bash
php artisan key:generate
```

### Error: "Connection refused" (database tidak connect)
**Solusi:**
- Pastikan MySQL running
- Check `.env` database config
- Pastikan database sudah dibuat di MySQL

### Error: "npm command not found"
**Solusi:**
- Install Node.js dari https://nodejs.org/
- Restart terminal setelah install

### Error: "Class not found"
**Solusi:**
```bash
composer dump-autoload
```

### Port 8000 sudah dipakai
**Solusi:**
```bash
# Gunakan port lain
php artisan serve --port=8001
```

### Build frontend error
**Solusi:**
```bash
# Clear npm cache dan reinstall
rm -rf node_modules
npm install
npm run build
```

---

## 📱 Teknologi Stack

- **Backend:** Laravel 12
- **Frontend:** React 18 + TypeScript
- **Styling:** Tailwind CSS
- **Build Tool:** Vite
- **Database:** MySQL
- **ORM:** Eloquent
- **Testing:** Pest
- **Authentication:** Laravel Sanctum

---

## 💡 Tips & Tricks

### Hot Reload Development
Jalankan di 2 terminal terpisah:
```bash
# Terminal 1: Backend
php artisan serve

# Terminal 2: Frontend (watch mode)
npm run dev
```

### Database Dump (Backup)
```bash
# Export database
mysqldump -u root paket1praukk > backup.sql

# Import database
mysql -u root paket1praukk < backup.sql
```

### Clear Everything (Fresh Start)
```bash
php artisan migrate:fresh --seed  # Reset database
rm -rf node_modules               # Fresh install
npm install                       # Dependencies baru
npm run build                     # Build ulang
```

---

## 📞 Perlu Bantuan?

Jika ada masalah:
1. Cek `.env` file sudah benar
2. Cek PHP, Composer, Node.js versi
3. Cek MySQL running
4. Lihat logs: `storage/logs/laravel.log`
5. Jalankan `php artisan log:tail` untuk live logs

---

**Happy Coding! 🎉**

*Last updated: April 14, 2026*
