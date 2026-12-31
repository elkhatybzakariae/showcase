# Showcase

A Laravel showcase web application with home, about, category and product routes. It uses the Filament and Livewire libraries.

## Technology stack

PHP ^8.2, Laravel 11, Filament 3, Livewire 3, Vite.

## Getting started

Install PHP with the extensions required by Composer, Composer, Node.js, npm and a local database. From the project root:

```bash
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

On Windows PowerShell, use `Copy-Item .env.example .env` if needed. Set your database configuration in the local `.env` file. Review the project migrations before applying them to a new local database.

```bash
php artisan migrate
npm run dev
```

In a separate terminal, start Laravel with `php artisan serve`. Build assets with `npm run build`.

## Project notes

Configure the database for local testing. Verify available Filament panels using the application’s routes and configuration.

Do not commit passwords, tokens or local `.env` files.

## Status

Development project; installation and automated tests have not yet been verified.
