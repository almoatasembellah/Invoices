English | [العربية](README.ar.md)

# Invoices

An invoices management system (work in progress) built on the Valex admin template. The sections module is complete; the invoices module has its table and pages started.

## Features

- Sign in (laravel/ui) and an admin layout based on the Valex template.
- Sections: add, edit and delete sections (name, description, created by) with form validation.
- Invoices: a table for invoice number, invoice date, due date, product, section, discount, VAT rate and value, status, notes and user (with soft deletes); the invoices page is started.
- Still to do: complete the invoices module (create, edit, payments and reports).

## Tech stack

- **Stack:** Laravel 10 · PHP 8.1 · laravel/ui · Blade · Bootstrap (Valex template) · MySQL
- **Pattern:** MVC (Laravel controllers + Blade views)
- **Main tables:** `users`, `sections`, `invoices`

## Run locally

Requirements: PHP, Composer, MySQL, Node.js.

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and put its name and login in the `DB_*` keys of `.env`, then:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

Then open http://127.0.0.1:8000.
