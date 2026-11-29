# Sinar Akademia

Sistem informasi akademik berbasis web untuk pengelolaan jadwal perkuliahan, ruang kelas, dan persetujuan akademik di lingkungan fakultas.

Dibuat sebagai proyek mata kuliah Informatika, Universitas Diponegoro.

## Peran Pengguna

Aplikasi ini memisahkan akses berdasarkan lima peran:

| Peran | Akses utama |
|-------|-------------|
| Mahasiswa | Lihat jadwal, status akademik, dan pengisian IRS |
| Pembimbing Akademik | Perwalian dan verifikasi IRS mahasiswa bimbingan |
| Kaprodi | Pengelolaan mata kuliah dan pengajuan jadwal |
| Bagian Akademik | Pengelolaan ruang dan sesi perkuliahan |
| Dekan | Persetujuan jadwal dan persetujuan penggunaan ruangan |

## Fitur

- Pengelolaan mata kuliah dan sesi perkuliahan
- Pengelolaan daftar ruang kelas
- Penyusunan jadwal kuliah dengan alur persetujuan bertingkat
- Verifikasi IRS oleh pembimbing akademik
- Status akademik mahasiswa
- Autentikasi dengan pembatasan akses per peran

## Teknologi

- Laravel 11 (PHP)
- MySQL
- Blade + Tailwind CSS
- Vite

## Menjalankan Project

1. Install dependency

   ```bash
   composer install
   npm install
   ```

2. Siapkan konfigurasi

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   Sesuaikan `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` di `.env`.

3. Jalankan migrasi

   ```bash
   php artisan migrate
   ```

4. Jalankan aplikasi

   ```bash
   npm run dev
   php artisan serve
   ```

   Buka http://localhost:8000

## Struktur Folder

| Folder | Isi |
|--------|-----|
| `app/Models/` | Model Eloquent (Jadwal, MataKuliah, Ruang, User) |
| `app/Http/Controllers/` | Controller per peran dan per entitas |
| `resources/views/` | Tampilan Blade, dikelompokkan per peran |
| `database/migrations/` | Skema tabel |
| `routes/web.php` | Definisi route |
