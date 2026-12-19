# Land

A Laravel web application for land maintenance management.

## Current Environment

- PHP 7.2.2
- Laravel (legacy version)
- MySQL
- XAMPP (Windows)

> ⚠️ Note: This project currently runs on PHP 7.2.2.
> Upgrades to PHP 7.4 or 8.x are planned.

## Requirements

- PHP >= 7.2
- Composer
- MySQL

## Installation

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan serve
```

## Folder Structure

- `app/` — Application logic
- `routes/` — Application routes
- `resources/` — Views & assets
- `public/` — Public files
- `database/` — Migrations & seeders

## Important Notes

- Do NOT commit the `.env` file
- Do NOT commit the `vendor/` folder
- This is a legacy Laravel project

## Author

Baseer Ahamed — Software Developer, Chennai
