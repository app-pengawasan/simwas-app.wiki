## Development

1. [Architecture](#architecture)
2. [Technology Stack](#technology-stack)
2. [Development Environment](#development-environment)
3. [Development Workflow](#development-workflow)

## Architecture
Aplikasi ini dibangun dengan monolithic dan menggunakan arsitektur MVC (Model-View-Controller). Aplikasi ini menggunakan Laravel sebagai framework PHP.

## Technology Stack
Berikut adalah teknologi yang digunakan dalam pengembangan aplikasi ini:
* PHP 8.2
* Laravel 9.52.16
* Laravel Mix
* Bootstrap 4.6
* MySQL 8.0
* Google Auth & SSO BPS

## Development Environment
Untuk mengembangkan aplikasi ini, dibutuhkan beberapa tools dan software berikut:
* PHP 8.2
* Composer
* Node.js
* NPM
* Git
* MySQL 8.0
* Visual Studio Code

## Development Workflow
Berikut adalah langkah-langkah dalam mengembangkan aplikasi ini:

1. Clone repositori ini ke komputer lokal Anda.

    ```bash
    git clone [url]
    cd [folder]
    ```

2. Copy file `.env.example` menjadi `.env` dan sesuaikan konfigurasi database dan Google Client ID.

    ```bash
    cp .env.example .env
    ```

3. Jalankan script `setup.sh` untuk menginstall dependensi dan mengkonfigurasi aplikasi atau bisa jalankan dengan manual.

    ```bash
    ./setup.sh
    ```
