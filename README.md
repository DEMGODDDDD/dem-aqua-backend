# Dem Aqua Backend

Standalone Laravel API for the Dem Aqua frontend in `../dem-aqua-frontend`.
This is a source-only copy: no local database, `.env`, uploaded customer files, or credentials were copied.

## Requirements

- PHP 8.2+
- Composer
- SQLite support enabled in PHP

## First-time setup (Windows PowerShell)

Run these commands from the main `dem-aqua` project folder:

```powershell
Set-Location .\dem-aqua-backend
composer install
Copy-Item .env.example .env
php artisan key:generate
if (-not (Test-Path .\database\database.sqlite)) { New-Item -ItemType File .\database\database.sqlite | Out-Null }
php artisan migrate
php artisan storage:link
```

Start the API:

```powershell
php artisan serve --host=127.0.0.1 --port=8000
```

The frontend's local Vite proxy expects this address. Keep the backend running while using the frontend.

## Administrator account

To create an administrator, set `ADMIN_USERNAME`, `ADMIN_EMAIL`, and a strong `ADMIN_PASSWORD` in this backend's local `.env`, then run:

```powershell
php artisan db:seed --class=AdminUserSeeder
```

Choose your own credentials and never copy `.env` into the frontend or commit it. The database starts empty; run migrations before creating or managing products. Uploaded product images are stored under `storage/app/public` and exposed through `/storage` after `storage:link`.

## Tests

```powershell
php artisan test
```
