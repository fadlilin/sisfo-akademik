# SISFO Akademik

A Laravel web application for managing core academic records, including students, teachers, classes, subjects, and student grades.

## Overview

SISFO Akademik provides a central place for school staff to maintain academic data. Its dashboard summarizes student, teacher, class, and subject totals and shows recent student and grade records. Management pages support creating, viewing, updating, and deleting records where the application provides those actions.

The application is useful for maintaining class rosters and teacher and subject information, as well as recording student scores and checking outcomes against each subject's KKM (minimum competency criterion).

## Features

- **Dashboard:** Shows totals for students, teachers, classes, and subjects, plus recent students and grades.
- **Class management:** Create, list, edit, and delete classes. A class cannot be deleted while students still reference it.
- **Student management:** Create, list, view, edit, and delete student records, including class assignment and related grades.
- **Teacher management:** Create, list, edit, and delete teacher records.
- **Subject management:** Create, list, edit, and delete subjects with a KKM score. A subject cannot be deleted while grade records use it.
- **Grade management:** Create, list, edit, and delete student grades. The final score is calculated as 30% assignment, 30% midterm, and 40% final exam; the result is compared with the subject's KKM.
- **Authentication:** Laravel UI authentication routes include registration, login, password reset, and email verification.
- **Pagination and validation:** Management lists are paginated, and submitted records are validated by their controllers.

## Screenshots

![Dashboard](public/img/Screenshot%202026-12-21%20055652.png)

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | PHP 8.3 or later; Laravel 13; Laravel UI 4 |
| Frontend | Blade templates, Bootstrap 5, Sass, JavaScript, Vite 8, Tailwind CSS 4 (Vite integration is configured) |
| Database | SQLite by default; Laravel configuration also defines MySQL, MariaDB, PostgreSQL, and SQL Server connections |
| Testing and code quality | PHPUnit 12, Laravel Pint |
| Development support | Composer, npm, Laravel Boost, Laravel Pail |

## Project Structure

```text
app/
  Http/Controllers/     Dashboard, academic record, and authentication controllers
  Models/               User and academic domain models
  Providers/            Application service providers
bootstrap/              Application bootstrap and provider registration
config/                 Laravel configuration, including database and services
database/
  factories/             Model factories
  migrations/            Users, classes, students, teachers, subjects, grades, and framework tables
  seeders/               Sample academic records
public/
  css/ js/ img/          Public stylesheets, scripts, and image assets
resources/
  views/                 Blade pages for dashboard, authentication, and academic records
  css/ js/ sass/         Frontend source assets
routes/
  web.php                Browser routes, resource routes, and authentication routes
  console.php            Console route definitions
storage/                 Logs, cache, sessions, and application files
tests/                   PHPUnit feature and unit tests
artisan                 Laravel command-line entry point
composer.json           PHP dependencies and Composer scripts
package.json            JavaScript dependencies and npm scripts
vite.config.js          Vite configuration
.env.example            Environment variable template
```

## Prerequisites

- PHP 8.3 or later with the extensions required by Laravel and PDO SQLite enabled for the default database setup.
- Composer.
- Node.js and npm.
- Git.

For a non-SQLite database, install and configure the corresponding PHP PDO driver and database server.

## Installation and Setup

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/fadlilin/sisfo-akademik.git
   cd sisfo-akademik
   ```

2. Install PHP dependencies:

   ```bash
   composer install
   ```

3. Create the local environment file and application key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed.

4. Configure the database. The example environment uses SQLite. Create the database file if it does not exist:

   ```bash
   touch database/database.sqlite
   ```

   On Windows PowerShell, use `New-Item -ItemType File database/database.sqlite` if needed. Then run migrations:

   ```bash
   php artisan migrate
   ```

   To use another supported database, set the `DB_*` variables in `.env` and create the database before migrating.

5. Install frontend dependencies and build the assets:

   ```bash
   npm install
   npm run build
   ```

6. Start the Laravel development server:

   ```bash
   php artisan serve
   ```

   Open the local URL printed by Artisan, usually `http://127.0.0.1:8000`. During frontend development, run `npm run dev` in a second terminal for Vite's development server.

To load the sample academic records, run `php artisan db:seed`. The seeder also creates a local administrator account; inspect `database/seeders/DatabaseSeeder.php` and change/remove the seeded credentials before using seeded data in any shared or deployed environment.

## Environment Variables

Copy `.env.example` to `.env` as described above. The application key is generated locally and must not be committed. Do not commit `.env` or real credentials.

The main configuration variables used for local setup are:

| Variable(s) | Purpose |
| --- | --- |
| `APP_NAME`, `APP_ENV`, `APP_DEBUG`, `APP_URL` | Application identity, runtime mode, debug behavior, and base URL |
| `APP_KEY` | Application encryption key; generate with `php artisan key:generate` |
| `DB_CONNECTION`, `DB_DATABASE` | Database driver and database path/name; SQLite is the example default |
| `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD` | Connection details when using a server database |
| `SESSION_*`, `CACHE_STORE`, `QUEUE_CONNECTION` | Session, cache, and queue configuration |
| `MAIL_*` | Mail transport settings; the example uses the log mailer |
| `VITE_APP_NAME` | Frontend application name exposed to Vite |

`.env.example` also contains optional settings for logging, Redis, broadcasting, filesystem storage, and AWS-compatible storage. Configure those only when the corresponding service is used.

## Usage

After starting the server, open the local application URL. Use the navigation to open **Kelas**, **Siswa**, **Guru**, **Mapel**, or **Nilai**. Use each section's available actions to maintain records. The dashboard at `/` summarizes academic data; `/home` also points to the dashboard.

Authentication routes are provided by Laravel UI. The current web route definitions do not add middleware to the academic resource routes, so authentication should not be assumed to protect those pages.

## API Documentation

This repository defines browser-oriented routes in `routes/web.php` and does not contain a dedicated `routes/api.php` file or a JSON API. The main route groups are:

| Method(s) | Path | Purpose |
| --- | --- | --- |
| `GET` | `/`, `/home` | Dashboard |
| `GET`, `POST`, `PUT/PATCH`, `DELETE` | `/kelas` and `/kelas/{kela}` | Class resource actions (excluding show) |
| `GET`, `POST`, `PUT/PATCH`, `DELETE` | `/siswa` and `/siswa/{siswa}` | Student resource actions, including show |
| `GET`, `POST`, `PUT/PATCH`, `DELETE` | `/guru` and `/guru/{guru}` | Teacher resource actions (excluding show) |
| `GET`, `POST`, `PUT/PATCH`, `DELETE` | `/mapel` and `/mapel/{mapel}` | Subject resource actions (excluding show) |
| `GET`, `POST`, `PUT/PATCH`, `DELETE` | `/nilai` and `/nilai/{nilai}` | Grade resource actions (excluding show) |
| Various | `/login`, `/register`, `/password/*`, `/email/*` | Authentication routes registered by Laravel UI |

Resource routes also include the corresponding `create` and `edit` browser pages. These endpoints return web responses and are not documented as a programmatic API.

## Contributing

1. Create a branch for your change.
2. Keep changes focused and follow the existing Laravel and project conventions.
3. Describe the change and include relevant verification results in your pull request.

## License

The project metadata in `composer.json` declares the MIT license.

## Author

Fadli (from the repository's latest Git commit metadata).
