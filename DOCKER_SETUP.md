# Docker Setup untuk Sistem Inventaris Barang

## Konfigurasi Database

File `docker-compose.yml` telah dibuat dengan konfigurasi MySQL yang sesuai dengan environment variables yang diminta:

- **DB_CONNECTION**: mysql
- **DB_HOST**: 127.0.0.1
- **DB_PORT**: 3308
- **DB_DATABASE**: ruang_admin_laravel
- **DB_USERNAME**: ruang_admin_laravel
- **DB_PASSWORD**: password123

## Cara Menjalankan

1. **Start MySQL container:**
   ```bash
   docker-compose up -d
   ```

2. **Stop MySQL container:**
   ```bash
   docker-compose down
   ```

3. **View logs:**
   ```bash
   docker-compose logs mysql
   ```

## Konfigurasi Laravel

Pastikan file `.env` Laravel Anda memiliki konfigurasi database yang sama:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3308
DB_DATABASE=ruang_admin_laravel
DB_USERNAME=ruang_admin_laravel
DB_PASSWORD=password123
```

## Fitur

- MySQL versi terbaru
- Database `ruang_admin_laravel` akan dibuat otomatis
- User `ruang_admin_laravel` dengan password `password123`
- Port 3308 exposed ke host
- Data persisten dengan volume `mysql_data`
- SQL file `ruang_admin_laravel.sql` akan di-import otomatis saat container pertama kali dijalankan

## Catatan

- Container akan restart otomatis kecuali dihentikan manual
- Data MySQL akan tersimpan di volume Docker `mysql_data`
- Jika ingin reset database, jalankan `docker-compose down -v` untuk menghapus volume
