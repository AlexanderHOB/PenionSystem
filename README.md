# PenionSystem

Restaurant point-of-sale and management system: a Vue.js single-page app on top of a Laravel REST API, built for the restaurant EL PEÑON E.I.R.L.

![Vue.js](https://img.shields.io/badge/Vue.js-2.6-4FC08D?logo=vuedotjs&logoColor=white)
![Vuetify](https://img.shields.io/badge/Vuetify-2.0-1867C0?logo=vuetify&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-5.8-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-7.1+-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-database-4479A1?logo=mysql&logoColor=white)

## The problem

A restaurant needs one place where waiters take orders at the table, the cashier manages open tables, reservations and events, and the administrator maintains the menu, the dining room and the staff. PenionSystem covers those three roles with separate areas of one web app.

## Features

**Admin (`/admin`)**
- Manage tables, dish categories and dishes (create, update, activate/deactivate).
- Manage employees and system users with roles.
- Staff payroll records: salary advances, discounts and payments history.

**Waiter (`/mozo`)**
- View free and occupied tables, and the tables assigned to the waiter.
- Open an order for a table from the menu, then add items to it later.

**Cashier (`/caja`)**
- View free and occupied tables.
- Create, search and update orders: mark as special, change number of guests (pax), issue a pre-bill, cancel, reduce or remove items.
- Move order items from one order to another (split).
- Register reservations and close them.
- Create and list events.

**Platform**
- Token authentication with Laravel Passport (`/api/auth/login`, `/api/auth/logout`).
- Role-based navigation after login (admin, waiter, cashier areas).
- Database seeders with sample tables, dishes, staff, orders, reservations and events.

## Tech stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vue 2, Vuetify 2, Vue Router, Vuex, Axios, Sass |
| Backend | PHP 7.1+, Laravel 5.8, Laravel Passport |
| Database | MySQL (Laravel migrations and seeders) |
| Tooling | Vue CLI 3, Composer, ESLint / Standard |

## Project structure

```
PenionSystem/
├── backend/                 Laravel REST API
│   ├── app/                 Eloquent models (Pedido, Mesa, Platillo, Reserva, Evento...)
│   ├── app/Http/Controllers one controller per resource
│   ├── database/migrations  schema: tables, dishes, orders, order details, staff,
│   │                        transactions, diners, reservations, events, receipts
│   ├── database/seeds       sample data
│   └── routes/api.php       all API endpoints
└── frontend/                Vue CLI single-page app
    ├── src/views/Admin      admin area
    ├── src/views/Mozo       waiter area
    ├── src/views/Caja       cashier area
    ├── src/services         API clients per area
    ├── src/router.js        routes per role
    └── src/store.js         Vuex store (auth, API base URL)
```

The frontend talks to the backend only through the JSON API under `/api`. The database entity-relationship model is included as a MySQL Workbench file: `backend/base-datos-modelo-e-r.mwb`.

## Getting started

### Requirements

- PHP 7.1+ and Composer
- Node.js and npm (a Node version compatible with Vue CLI 3 and `node-sass` 4)
- MySQL

### Backend

```bash
cd backend
composer install
cp .env.example .env        # then set the DB_* variables
php artisan key:generate
php artisan migrate --seed
php artisan passport:install
php artisan serve
```

Main environment variables: `APP_KEY`, `APP_URL`, `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`.

### Frontend

```bash
cd frontend
npm install
npm run serve     # development server
npm run build     # production build
```

The frontend reads `VUE_APP_API_URL` (base URL of the Laravel API) and `VUE_APP_APIKEY` from `frontend/.env`. Create it from the template with `cp .env.example .env` and fill in your values.

## Context

This project was built in 2019 as a sales and operations system for EL PEÑON E.I.R.L, a restaurant client. The code is in Spanish (domain names such as `pedido` = order, `mesa` = table, `platillo` = dish, `mozo` = waiter, `caja` = cashier).
