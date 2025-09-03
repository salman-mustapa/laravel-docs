# Setting Database

1. Buka phpMyAdmin di browser:

```bash
http://localhost/phpmyadmin
```

2. Buat database baru, misalnya:

3. Edit file `.env` di Laravel:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=root
DB_PASSWORD=

---

## `docs/tips.md`

```markdown
# Tips & Trik

👉 Agar tidak perlu `/public` di URL:
1. Pindahkan semua file/folder di dalam `public/` ke folder utama Laravel.
2. Edit file `index.php`, ganti path:
   ```php
   require __DIR__.'/../vendor/autoload.php';
   $app = require_once __DIR__.'/../bootstrap/app.php';

```
menjadi
```bash
require __DIR__.'/vendor/autoload.php';
$app = require_once __DIR__.'/bootstrap/app.php';
```


