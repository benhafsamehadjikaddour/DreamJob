# DreamJob

**Discover Opportunities. Build Your Future.**

DreamJob is a PHP and MySQL job portal that connects candidates with employers. It includes job discovery, candidate profiles, employer job management, applications, saved jobs, and an administration area.

**Project owner:** Benhafsa Mehadji Kaddour

## Features

- Candidate and employer registration and authentication
- Candidate profile and CV management
- Employer job posting and management
- Job search and category browsing
- Job applications and saved jobs
- Admin dashboard for jobs, categories, administrators, messages, and company logos
- Responsive interface for desktop, tablet, and mobile

## Technology stack

- PHP 8+
- MySQL / MariaDB
- HTML5, CSS3, JavaScript
- Bootstrap and jQuery

## Screenshots

These are genuine screenshots captured from the running DreamJob application.

### Job search
![DreamJob job search](screenshots/job-search.jpg)

### Candidate registration
![DreamJob candidate registration](screenshots/candidate-registration.jpg)

### Login
![DreamJob login](screenshots/login.jpg)

### Admin dashboard
![DreamJob admin dashboard](screenshots/admin-dashboard.jpg)

### Admin management
![DreamJob admin management](screenshots/admin-management.jpg)

### Admin categories
![DreamJob admin categories](screenshots/admin-categories.jpg)

### Admin jobs
![DreamJob admin jobs](screenshots/admin-jobs.jpg)

### Admin messages
![DreamJob admin messages](screenshots/admin-messages.jpg)

### Company logos management
![DreamJob company logos management](screenshots/admin-company-logos.jpg)

## Run locally with XAMPP

1. Install XAMPP and start **Apache** and **MySQL**.
2. Copy the `DreamJob` folder into `C:\xampp\htdocs\jobboard`.
3. Open phpMyAdmin and create a database named `jobboard`.
4. Import `SQL_FILE/jobboard.sql` into the `jobboard` database.
5. Open PowerShell in `C:\xampp\htdocs\jobboard` and create/reset the local admin account:

   ```powershell
   $env:DREAMJOB_ADMIN_EMAIL = "admin001@dreamjob.example"
   $env:DREAMJOB_ADMIN_PASSWORD = "Choose-A-Strong-Password-2026!"
   C:\xampp\php\php.exe .\scripts\reset-admin-password.php
   Remove-Item Env:\DREAMJOB_ADMIN_EMAIL
   Remove-Item Env:\DREAMJOB_ADMIN_PASSWORD
   ```

   Choose your own strong password with at least 12 characters. The setup script runs only from the command line and hashes the password before saving it.

6. Open `http://localhost/jobboard`.

The default local database settings are `localhost`, database `jobboard`, user `root`, and an empty password, matching a typical fresh XAMPP installation. For other environments, configure these environment variables instead of adding credentials to source files:

- `DREAMJOB_DB_HOST`
- `DREAMJOB_DB_NAME`
- `DREAMJOB_DB_USER`
- `DREAMJOB_DB_PASSWORD`
- `DREAMJOB_APP_URL` (optional)
- `DREAMJOB_ADMIN_URL` (optional)

## Demo data and accounts

The SQL seed contains fictional demo identities and sample job content. Passwords in the seed are intentionally unusable. Create an admin password using the CLI instructions above. Register new candidate and employer accounts through the application.

Do not use the demo database as production data.

## Security and deployment notes

- Do not commit passwords, API keys, local environment files, or real user uploads.
- Uploaded CVs, profile images, and company logos are runtime data and are excluded from source control.
- Review server configuration and HTTPS settings before deploying publicly.
- Change all local/demo credentials before any production deployment.
- Back up the database before applying any data-cleanup or migration SQL.

## Verification status

The package was checked for PHP syntax and JavaScript syntax. This does **not** prove that all browser workflows or database operations work. Run the application locally with MySQL and verify registration, login, job posting, applications, uploads, and admin actions before treating it as production-ready.
