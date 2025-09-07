# Intro
Sistem inventaris berbasis website, bebas digunakan untuk kebutuhan apa saja

## Admin credentials
**username:** admin
**password:** admin123

## 🔐 Troubleshooting Login Issues

Jika kamu tidak bisa login sebagai admin, kemungkinan besar kamu sedang mencoba login tapi lupa password atau ada masalah dengan data user di database.

### ✅ Solusi 1: Reset Password secara Manual (Rekomendasi!)

Kamu bisa mengganti password admin langsung di database dengan bcrypt hash yang sudah kamu buat.

**Contoh: ingin ganti jadi password123**

Gunakan perintah SQL berikut di MySQL:

```sql
UPDATE users 
SET password = '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi' 
WHERE username = 'admin';
```

> **Hash di atas adalah bcrypt dari password123.**  
> 🔗 Bisa cek: https://bcrypt-generator.com (website aman)

Setelah di-update, kamu bisa login pakai **password123**.

### ✅ Solusi 2: Gunakan Laravel Artisan (Lebih Aman dan "Clean")

Jika kamu bisa menjalankan Laravel di terminal, jalankan:

```bash
php artisan tinker
```

Kemudian ketik:

```php
$user = App\Models\User::where('username', 'admin')->first();
$user->password = bcrypt('password123');
$user->save();
```

Ini akan mengganti password admin menjadi **password123**.

### 🚫 Jangan Lakukan Ini:
- Jangan coba crack hash dengan tools – mahal, butuh waktu, dan tidak etis jika bukan untuk tujuan legal
- Jangan cari tahu password asli dari hash — karena memang tidak mungkin secara teknis

## 📊 Test Coverage

Aplikasi ini memiliki test coverage yang komprehensif dengan 45 test cases yang mencakup semua fitur utama:

### Test Results
- **Total Tests**: 45 tests passed ✅
- **Assertions**: 63 assertions
- **Execution Time**: 4.4 seconds
- **Status**: 100% PASSED

### Code Coverage Summary
- **Classes**: 34.88% (15/43)
- **Methods**: 54.46% (61/112) 
- **Lines**: 48.81% (185/379)

### Menjalankan Tests
```bash
# Jalankan semua tests
php artisan test

# Jalankan tests dengan coverage
php -d xdebug.mode=coverage vendor/bin/phpunit --coverage-text

# Generate HTML coverage report
php -d xdebug.mode=coverage vendor/bin/phpunit --coverage-html=coverage
```

### Coverage Report
HTML coverage report tersedia di direktori `coverage/` dan dapat dibuka di browser untuk melihat detail coverage per file.

## Tech Stack

**Client:** [ruangAdmin](https://github.com/indrijunanda/RuangAdmin), Bootstrap, Jquery, filePond

**Server:** PHP 7.4.x, Laravel 8.x

  
## Menu

- Dashboard
- Daftar petugas (admin, staff gudang/barang)
- Daftar barang
- Daftar gudang
- Daftar supplier
- Barang masuk
- Barang keluar
- Laporan
- Profile (ganti pp & password)
  
## Installation 

You can fork or clone this project

```
composer install
cp .env.example .env <-- edit db config
php artisan install
```

## Running Tests

To run tests, run the following command

```
php artisan test
```

```
Tests:  44 passed
Time:   20.30s
```

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT). 
