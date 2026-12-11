# Hospital Management System

A PHP and MySQL application for managing hospital appointments and patient records. The project includes patient-facing pages and separate administration and doctor areas, with the original SQL schema and bundled interface assets.

## Technologies
- PHP with MySQLi
- SQL (MySQL)
- HTML
- CSS
- JavaScript
- MySQL

## Features
- Patient registration, login, and profile management
- Browse doctor availability and book appointments
- View appointment history and patient medical history
- Administration pages for doctors, specializations, patients, and appointments
- Doctor-facing appointment and medical-history pages

## Requirements
- Apache with PHP
- MySQL
- PHP MySQLi extension

XAMPP, WAMP, or an equivalent local PHP/MySQL stack can provide these services.

## Installation
1. Copy the `hospital/` directory into your web server's document root.
2. Create a MySQL database named `hms`.
3. Import [`SQL File/hms.sql`](SQL%20File/hms.sql) into that database.
4. Set the database host, username, password, and name in the application's configuration files:
   - `hospital/hms/include/config.php`
   - `hospital/hms/admin/include/config.php`
   - `hospital/hms/doctor/include/config.php`
5. Open `http://localhost/hospital/` in a browser.

Use local development credentials in the configuration files. Do not commit production database credentials or real patient data.