<div align="center">

# TrashRoute — Backend

### PHP backend for a smart waste collection and recycling coordination platform.

![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%2FMariaDB-Database-4479A1?logo=mysql&logoColor=white)
![Composer](https://img.shields.io/badge/Composer-Dependencies-885630?logo=composer&logoColor=white)
![PHPMailer](https://img.shields.io/badge/PHPMailer-Email-0078D4)

</div>

---

## Overview

TrashRoute is a waste collection and recycling coordination system that connects customers who need waste collected with registered waste management companies. This repository contains the PHP backend used by the web application.

The backend handles customer, company, and administrator accounts; pickup requests; route creation and mapping; pickup verification using OTP; notifications; feedback; payments; and administrative management. It uses PHP with PDO database access and a MySQL/MariaDB relational database.

## Key Features

- **Multi-role Authentication:** Login and session handling for customers, companies, and administrators.
- **Customer Registration:** Validates customer details, stores password hashes, and supports OTP-based registration verification.
- **Company Registration:** Company registration and OTP verification workflows.
- **Pickup Requests:** Create, view, track, and cancel customer waste pickup requests.
- **Waste Categories:** Supports waste types including plastic, paper, glass, and metal.
- **Location-aware Requests:** Stores latitude and longitude for pickup locations.
- **Route Management:** Allows companies and administrators to manage collection routes and map pickup requests to routes.
- **Route Completion:** Supports route completion workflows and related notification updates.
- **OTP Pickup Verification:** Uses OTP verification as part of pickup confirmation.
- **Notifications:** Stores and retrieves notifications for relevant users and actions.
- **Feedback & Ratings:** Supports customer feedback and company feedback, including ratings and comments.
- **Payments:** Includes payment-related functionality for company route activation.
- **Admin Management:** Provides administration pages and functionality for customers, companies, requests, routes, reports, notifications, and contact messages.
- **Email Delivery:** Uses PHPMailer for email-related workflows.
- **Report Generation:** Includes monthly report functionality and PDF generation dependencies.

## Technology Stack

| Technology | Purpose |
|---|---|
| PHP | Server-side application logic |
| MySQL / MariaDB | Relational database |
| PDO | Database access and prepared statements |
| Composer | PHP dependency management |
| PHPMailer | Email sending |
| Dompdf | PDF generation |
| JSON | Data exchange between frontend and backend |
| Sessions & JWT utilities | Authentication and session handling |
| Apache / XAMPP | Local PHP development environment |

## Application Modules

| Module | Responsibility |
|---|---|
| `Customer/` | Customer pickup requests, tracking, history, feedback, and pickup verification |
| `Company/` | Company route access, route maps, payments, preferences, and feedback |
| `admin/` | Admin dashboard, user management, routes, requests, reports, and notifications |
| `api/` | Authentication, OTP, profile, notification, contact, and route-related endpoints |
| `classes/` | User, customer, company, admin, route, payment, pickup request, and notification logic |
| `config/` | Database and email configuration |
| `utils/` | Validation, helpers, and session authentication middleware |
| `PHPMailer/` | Email library source |

## Database

The repository includes `database.sql`, which contains the database schema and sample records for the `trashroute` database.

The schema includes tables such as:

- `registered_users`
- `admins`
- `customers`
- `companies`
- `pickup_requests`
- `routes`
- `route_request_mapping`
- `notifications`
- `otp`
- `payments`
- `customer_feedback`
- `company_feedback`
- `contact_us`

The SQL dump was generated using MariaDB 10.4.32 and phpMyAdmin 5.2.1. Review the SQL file before importing it into a different database version.

## Project Structure

```text
TrashRouteBackend/
├── admin/                  # Admin pages and management functions
├── api/                    # API endpoints and authentication
│   └── auth/
├── classes/                # PHP classes for core entities
├── config/                 # Database and email configuration
├── Customer/               # Customer-side backend operations
├── Company/                # Company-side backend operations
├── utils/                  # Helpers, validation, authentication
├── PHPMailer/               # Email library
├── database.sql            # Database schema and sample data
├── composer.json           # PHP dependencies
├── composer.lock
└── .htaccess
```

## Getting Started

### Prerequisites

- PHP 8.2 or compatible version
- Apache web server
- MySQL or MariaDB
- Composer
- XAMPP, WAMP, or another PHP development environment

### 1. Clone the repository

```bash
git clone https://github.com/Mathu2103/TrashRouteBackend.git
```

Place the project inside your web server's document root. For XAMPP on macOS, this is commonly the `htdocs` directory.

### 2. Install PHP dependencies

Open a terminal in the backend project directory and run:

```bash
composer install
```

The Composer configuration declares Dompdf and PHPMailer dependencies.

### 3. Create the database

1. Start Apache and MySQL/MariaDB.
2. Open phpMyAdmin.
3. Create a database named `trashroute`.
4. Import the repository's `database.sql` file.

Alternatively, import it from the terminal:

```bash
mysql -u root -p trashroute < database.sql
```

Adjust the database name and credentials to match your local setup.

### 4. Configure the database connection

Open:

```text
config/database.php
```

Set the database host, database name, username, and password for your local environment.

**Security:** Do not commit production database passwords or other secrets. Move credentials into environment variables or a private configuration file excluded from version control before deployment.

### 5. Configure email

Review:

```text
config/email_config.php
```

Configure the SMTP details required by the email workflows. Do not commit real SMTP passwords, application passwords, or API credentials.

### 6. Configure the frontend origin

Some PHP endpoints define allowed local frontend origins, including `http://localhost:5173` and `http://localhost:5175`. If your frontend uses a different origin, review the CORS settings in the relevant endpoint files and update them consistently.

### 7. Run the application

For an XAMPP setup, start Apache and MySQL, then open the backend through the local server URL matching your folder name. For example:

```text
http://localhost/TrashRouteBackend/
```

The frontend repository contains the API paths currently configured by the application. Update those paths if your local folder structure or server URL differs.

## Frontend Integration

The companion React frontend is maintained separately:

[TrashRoute Frontend](https://github.com/Mathu2103/TrashRouteFrontend)

The frontend currently references a local backend path similar to:

```text
http://localhost/Trashroutefinal1/Trashroutefinal/TrashRouteBackend
```

Update the API base paths in the frontend source to match the location where you install this backend.

## Security Notes

- Do not publish database credentials, SMTP credentials, secret keys, or production configuration.
- Review the authentication and authorization checks for every endpoint before deployment.
- Use HTTPS in production and configure secure session cookies.
- Restrict CORS to trusted frontend origins.
- Avoid exposing detailed PHP errors to end users in production.
- Review the sample records in `database.sql` before using the dump outside a local development environment.
- The repository contains payment-related code and database fields; review the implementation and use a compliant payment provider before accepting real payments.

## Credits

This repository is maintained as a fork/continuation for learning and further development. Please preserve attribution to the original project contributors and follow the original repository's license when reusing or distributing the code.

---

<div align="center">

**TrashRoute — Backend**

</div>
