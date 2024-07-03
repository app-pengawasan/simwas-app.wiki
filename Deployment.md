## Deployment
Deployment is the process of taking a developed application and making it available to users. This can be done in a variety of ways, depending on the type of application and the needs of the users. In this section, we will discuss some common deployment methods, including virtual private servers, Docker, and cPanel. Pleas see [Laravel Deployment](https://laravel.com/docs/9.x/deployment) for more information.
* [Virtual Private Server](#virtual-private-server)
* [Docker](#docker)
* [cPanel](#cpanel)
* [First Time Deployment](#first-time-deployment)
* [Continuous Deployment](#continuous-deployment)
* [Optimizing Deployment](#optimizing-deployment)

## Virtual Private Server

1. Pastikan sudah memiliki VPS yang sudah terinstall OS dan sudah terkoneksi dengan internet.
2. Install web server seperti Apache atau Nginx.
3. Install PHP dan modul-modul yang diperlukan.
4. Install database server MySQL atau MariaDB.
5. Upload aplikasi ke server menggunakan Git.
6. Konfigurasikan web server untuk menjalankan aplikasi.
7. Uji coba aplikasi untuk memastikan bahwa sudah berjalan dengan baik.

## Docker
1. Install Docker di server.
2. Buat Dockerfile untuk aplikasi.
3. Build image dari Dockerfile.
4. Jalankan container dari image yang sudah dibuat.

## cPanel
1. Login ke cPanel.
2. Pilih menu File Manager.
3. Upload file aplikasi ke folder public_html atau menggunakan terminal.
4. Buat index.php dan konfigurasi file .htaccess jika diperlukan.
    ```
    <IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
    #    Options -MultiViews
    </IfModule>

    RewriteEngine On
    RewriteBase /
    # Redirect Trailing Slashes If Not A Folder...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteRule ^(.*)/$ /$1 [L,R=301]

    # Handle Front Controller...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]

    # Handle Authorization Header
    RewriteCond %{HTTP:Authorization} .
    RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
    </IfModule>
    ```
    ```php
    ```

5. Buat symlink public ke folder public_html.
    ```bash
    ln -s {/home/simwaswe/public_html/simwas-app/storage/app/public} /path/to/laravel/public/storage
    ```

## First Time Deployment
1. Pastikan aplikasi sudah diupload ke server.
2. Jalankan perintah `composer install` dan `npm install` untuk menginstall dependency.
3. Copy file `.env.example` menjadi `.env` dan sesuaikan konfigurasi database dan environment lainnya.
4. Generate key aplikasi dengan menjalankan perintah `php artisan key:generate`
5. Jalankan migrasi database dengan perintah
    ```bash
    php artisan migrate
    php artisan db:seed
    ```

## Continuous Deployment
1. Pull code dari repository.
2. Jika terdapat perubahan dependency, jalankan perintah `composer install` dan `npm install`.
3. Jika terdapat perubahan database, jalankan perintah `php artisan migrate`.
4. Hapus cache dengan menjalankan perintah `php artisan optimize:clear`.

## Optimizing Deployment
1. Gunakan fitur caching untuk mempercepat proses deployment.
    ```bash
    composer install --optimize-autoloader --no-dev
    php artisan config:cache
    composer dump-autoload --optimize
    php artisan event:cache
    php artisan route:cache
    ```
