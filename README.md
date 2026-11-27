# IT0049 TSA3 Cayabyab

Laravel 12 Tasks for Today Management System for IT0049 Technical Summative Assessment 3.

## Features

- Welcome dashboard: `/` showing only today's tasks
- Full Task List page: `/tasks` ordered by date
- Demo Profile page: `/profile`
- Developer About page: `/about`
- `Task` and `User` Eloquent models
- Eloquent `today()` query scope
- Laravel migrations and a database seeder with eight tasks across four dates

## Requirements

- PHP 8.2 or newer
- Composer

## Setup

1. Clone or download this repository.
2. Run `composer install`.
3. Copy `.env.example` to `.env` if needed.
4. Start the application with `php artisan serve`.
5. Open `http://127.0.0.1:8000/`.

Run `php artisan migrate:fresh --seed` to create the schema and seed the required records.
