# Employee Leave Management System

A Laravel-based web application for managing employees, leave types, and employee leave requests. The project includes separate admin and employee dashboard flows (based on route/middleware configuration) for handling leave administration and request submission.

## Overview

This application provides a basic leave management workflow:

- Admin-side pages for managing employees and leave types.
- Admin-side review of employee leave requests (approve/deny).
- Employee-side dashboard for viewing leaves and submitting leave requests.

The codebase is built on Laravel 10 with Fortify/Sanctum packages included and uses Eloquent models/enums for leave status handling.

## Features

### Admin (web guard)

- **Employee management (CRUD)**
  - List, create, view, edit, update, and delete employees.
  - Auto-generates an employee username and numeric password on creation (returned in a flash success message).

- **Leave type management (CRUD)**
  - Create and manage leave categories (e.g., named leave types).
  - Supports leave status values (`active`, `archived`) via enum/cast.

- **Leave request review**
  - View submitted employee leave requests.
  - Update request status to accepted/denied.
  - Supports storing a denial reason.

### Employee (employee guard)

- **Employee dashboard**
  - View employee-related leave records.

- **Submit leave request**
  - Select an active leave type.
  - Submit start date and duration (number of days).

- **View submitted leave request details**
  - View a specific leave request record.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP ^8.1, Laravel ^10 |
| Auth / Packages | Laravel Fortify, Laravel Sanctum |
| Frontend Tooling | Vite, Laravel Vite Plugin, Axios |
| Database | MySQL (default `.env.example`) |
| Testing / Dev | PHPUnit, Laravel Pint, Sail, Spatie Ignition |

## Project Structure

```text
management-employee-leave/
├── app/
│   ├── Enum/                       # Leave status enums
│   ├── Http/
│   │   ├── Controllers/            # Admin + employee dashboard controllers
│   │   └── Requests/               # Form request validation classes
│   └── Models/
│       ├── Employee.php            # Employee model (authenticatable)
│       ├── Leave.php               # Leave type model
│       └── EmployeeLeave.php       # Pivot model for leave requests
├── config/
│   └── auth.php                    # web + employee guards/providers
├── database/
│   └── migrations/                 # users, employees, leaves, employee_leave, etc.
├── resources/views/                # Blade views (dashboard, employee, leave, requests)
├── routes/
│   └── web.php                     # Admin and employee dashboard routes
├── composer.json
├── package.json
└── vite.config.js
```

## Database

Main application tables (from migrations):

- `users` (default Laravel users)
- `employees`
  - name, email (unique), username (unique), password
  - gender, address (nullable), birthday (nullable), phone_number (nullable)
- `leaves`
  - name
  - status (`active` / `archived`)
- `employee_leave` (leave requests / pivot)
  - `employee_id`, `leave_id`
  - `status` (`pending`, `accept`, `denied`) with default `pending`
  - `reason` (nullable)
  - `duration_days`
  - `start_date`
  - `send_at`

## Authentication / Guards

`config/auth.php` defines two session guards:

- `web` -> `App\Models\User`
- `employee` -> `App\Models\Employee`

Routes:
- Admin routes are grouped under `/admin/dashboard` with `auth:web` middleware.
- Employee dashboard routes are under `/dashboard/employee` with `auth:employee` middleware.

## Requirements

- PHP >= 8.1
- Composer
- Node.js and npm
- MySQL (or another Laravel-supported database)

## Installation & Setup

1. **Clone the repository and enter the project**

   ```bash
   git clone <repository-url>
   cd management-employee-leave
   ```

2. **Install PHP dependencies**

   ```bash
   composer install
   ```

3. **Install frontend dependencies**

   ```bash
   npm install
   ```

4. **Create environment file and generate app key**

   ```bash
   copy .env.example .env
   php artisan key:generate
   ```

   On macOS/Linux:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Configure `.env` database settings**

   Default values from `.env.example`:

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=management_employee_leave
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. **Run migrations**

   ```bash
   php artisan migrate
   ```

## Running the Application

Start the Laravel server:

```bash
php artisan serve
```

Start Vite in another terminal:

```bash
npm run dev
```

The application is typically available at `http://localhost:8000`.

### Build frontend assets

```bash
npm run build
```

## Usage (Based on Implemented Routes)

### Admin (authenticated `web` user)
- Manage leave types: `/admin/dashboard/leave`
- Manage employees: `/admin/dashboard/employee`
- Review leave requests: `/admin/dashboard/employee/request/leave`

### Employee (authenticated `employee` user)
- Employee dashboard: `/dashboard/employee`
- Create/submit a leave request from the employee dashboard flow

## Route Summary

| Method(s) | Path | Purpose |
|---|---|---|
| GET | `/` | Welcome page |
| Resource | `/admin/dashboard/leave` | Leave type CRUD (admin) |
| Resource | `/admin/dashboard/employee` | Employee CRUD (admin) |
| GET/PUT | `/admin/dashboard/employee/request/leave` (index, update) | Review/update leave requests |
| Resource | `/dashboard/employee` | Employee dashboard / leave request actions |

## Notes / Implementation Details

- Employee creation generates a username based on the current year and sequence logic in `Employee::getUserName()`.
- A random numeric password is generated on employee creation and shown in the success flash message.
- Some controller methods contain placeholder/incomplete logic (visible in source). Review controllers before using this project in production.
- No custom LICENSE file was found in the repository root.

## Testing

Run tests with:

```bash
php artisan test
```

## Contributing

Contributions are welcome. Please open an issue or pull request describing the change and the reason for it.

## License

This repository includes Laravel framework license metadata in `composer.json` (MIT). Add a project-specific LICENSE file if you plan to distribute this project independently.
