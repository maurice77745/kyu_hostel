# Kyambogo Student Hostels MVC Application

A complete PHP/MySQL/Chart.js MVC web application for a Kyambogo Student Hostels scenario: spatial room allocation, rent tracking, and repair workflow management.

## Stack

- Frontend: HTML5, CSS3, Vanilla JavaScript
- Backend: PHP 8 MVC architecture
- Database: MySQL
- Data visualization: Chart.js
- Security: password hashing, PDO prepared statements, CSRF tokens, session hardening, role checks, input validation, security headers

## Main Features

- Secure login for warden, bursar, maintenance, admin, and student users
- Dashboard with hostel occupancy, outstanding rent, active repair counts, and spatial room map
- Spatial room allocation recommendations using room capacity, gender block, accessibility, floor preference, and active repair status
- Rent ledger with billed, paid, and balance amounts
- Bursar payment recording workflow
- Repair ticket creation and status workflow: open, assigned, resolved
- Chart.js rent collection and repair status charts

## Folder Structure

```text
app/
  Controllers/   Request handlers
  Core/          Router, database, auth, base controller/model
  Models/        Data access and business rules
  Views/         PHP templates
config/          App and database configuration
database/        MySQL schema and seed data
public/          Web root, CSS, JS, front controller
```

## Demo Accounts

All demo accounts use this password:

```text
password
```

| Role | Email |
| --- | --- |
| Warden | warden@kyu.ac.ug |
| Bursar | bursar@kyu.ac.ug |
| Maintenance | maintenance@kyu.ac.ug |
| Admin | admin@kyu.ac.ug |
| Student | student@kyu.ac.ug |

## Local Setup With XAMPP, WAMP, Laragon, or MAMP

1. Create/import the database:

```bash
mysql -u root -p < database/schema.sql
```

2. Update database credentials in `config/config.php` if your MySQL user/password is different.

3. Start PHP's local server from the project root:

```bash
php -S localhost:8000 -t public
```

4. Open:

```text
http://localhost:8000
```

## Security Notes

- Uses `password_verify()` with bcrypt password hashes.
- Uses PDO prepared statements for database access.
- Uses CSRF tokens on every state-changing form.
- Uses `HttpOnly`, `SameSite=Lax`, and production-ready secure cookie settings.
- Uses role-based access checks for allocation, rent payment, and repair status updates.
- Sends defensive headers for clickjacking, MIME sniffing, referrer policy, and content security.
- Escapes output with `htmlspecialchars()` via the `e()` helper.

## Deployment Notes

For shared hosting:

- Point the web root/document root to the `public` directory.
- Keep `app`, `config`, and `database` outside the public web root when possible.
- Create the MySQL database using `database/schema.sql`.
- Set production credentials using environment variables: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`, `APP_ENV=production`, and `APP_URL`.

For Render/Railway-style PHP hosting:

- Use a PHP runtime image or buildpack.
- Use a managed MySQL service.
- Set the same environment variables listed above.
- Start command: `php -S 0.0.0.0:$PORT -t public`.

## Note About This Build Environment

The current Codex environment does not have PHP installed, so runtime execution and PHP linting could not be performed here. The project is written as a standard PHP/MySQL app and is ready to run in a local PHP stack such as XAMPP, WAMP, Laragon, MAMP, or a PHP-enabled hosting environment.

## Hosting Deployment Notes

Localhost execution has been verified using XAMPP, MySQL, and PHP's local development server.

Cloud deployment notes and configuration files have been added:

```text
DEPLOYMENT.md
Dockerfile
.dockerignore
render.yaml
```

Recommended cloud approach:

- Host the PHP/Apache application on Render using Docker.
- Host the MySQL database on a managed MySQL provider.
- Configure production database values using environment variables: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`, `APP_ENV`, and `APP_URL`.

Vercel was evaluated, but Render Docker deployment is more suitable for this traditional PHP/MySQL MVC application.

## RBAC Upgrade

The system now includes a centralized RBAC policy with separate responsibilities for System Administrator, Bursar, Warden, and Student roles. See `RBAC_POLICY.md` for the full permission matrix.
