# Simple LMS - UTS Pemrograman Sisi Server

Ini adalah *backend* untuk sistem manajemen pembelajaran (Simple LMS) yang dibangun menggunakan Python, Django, PostgreSQL, dan Docker. Proyek ini merupakan hasil pengerjaan Ujian Tengah Semester (UTS) mata kuliah Pemrograman Sisi Server.

## 🛠️ Teknologi yang Digunakan
* Python 3.12
* Django 5.x
* PostgreSQL 17
* Docker & Docker Compose

## 🚀 Cara Menjalankan Proyek (Reproducible)

Proyek ini telah di-containerization sepenuhnya. Anda tidak perlu menginstal Python atau PostgreSQL di sistem host Anda.

### 1. Prasyarat
Pastikan Anda telah menginstal [Docker Desktop](https://www.docker.com/products/docker-desktop/) dan menjalankannya di komputer Anda.

### 2. Persiapan Environment
Buat file bernama `.env` di *root directory* proyek (sejajar dengan `compose.yaml`) dan isi dengan konfigurasi database lokal Anda:
```env
DB_NAME=lms_db
DB_USER=lms_user
DB_PASSWORD=lms_password