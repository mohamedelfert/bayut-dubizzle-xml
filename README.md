# Bayut / Dubizzle XML Feed

A **Laravel 12** application that generates an XML property feed for the **Bayut / Dubizzle** real-estate portals. Property data lives in a dedicated `Properties` module (built with [nwidart/laravel-modules](https://github.com/nWidart/laravel-modules)), and the feed is served from a single API endpoint.

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/properties/xml` | Generate the properties XML feed |

The endpoint is handled by `Modules\Properties\Http\Controllers\Api\V1\PropertiesController@generateXml`, backed by the module's `Property` model.

## Project structure

```
Modules/
  Properties/     Property feed module
    app/          Controllers, form requests, Property model, providers
    config/       Module configuration
    database/     Module migrations and seeders
    resources/    Module views/assets
    routes/       api.php (XML feed endpoint) and web.php
    tests/        Module tests
app/              Core application code
routes/           Application routes
```

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2+, Laravel 12 |
| Architecture | nwidart/laravel-modules (modular monolith) |
| Frontend build | Vite, Tailwind CSS 4 |
| Database | MySQL (via Eloquent migrations) |

## Getting started

### Requirements

- PHP 8.2 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/bayut-dubizzle-xml.git
cd bayut-dubizzle-xml

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env`, then run:

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```

Fetch the feed at `http://127.0.0.1:8000/api/v1/properties/xml`.

## Testing

```bash
php artisan test
```
