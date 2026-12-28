# Laravel admin authentication

**Laravel 10 · PHP 8.1+ · Blade · Vite**

A focused example of how Laravel separates an administrator’s sign-in page from a protected dashboard. The [route definitions](routes/web.php) use two middleware aliases registered in the [HTTP kernel](app/Http/Kernel.php).

## Request flow

~~~mermaid
flowchart TD
    A[Admin request] --> B{Route group}
    B -->|Login and authentication| C[admin.guest]
    B -->|Dashboard and logout| D[admin.auth]
    C --> E[Admin login controller]
    D --> F{Admin authenticated?}
    F -->|Yes| G[Protected action]
    F -->|No| H[Prevent dashboard access]
~~~

| Method | Path | Middleware | Purpose |
| --- | --- | --- | --- |
| GET | /admin/login | admin.guest | Display the sign-in form. |
| POST | /admin/authenticate | admin.guest | Submit credentials. |
| GET | /admin/dashboard | admin.auth | Open the admin workspace. |
| GET | /admin/logout | admin.auth | End the admin session. |

The [guest middleware](app/Http/Middleware/AdminRedirectIfAuthenticated.php) handles requests from already authenticated admins. The [authentication middleware](app/Http/Middleware/AdminAuthenticate.php) checks access to protected routes. The [Composer manifest](composer.json) includes Spatie Laravel Permission. The routes shown here demonstrate the admin session boundary. They do not establish a full per-permission access matrix.

## Local setup

Use PHP 8.1+, Composer, Node.js and npm. Start with an empty local database and run these commands from the repository root.

~~~bash
composer install
cp .env.example .env
php artisan key:generate
~~~

Set the database connection in **.env** before migrating. Use local credentials and keep the file out of version control.

~~~bash
php artisan migrate
npm install
npm run build
php artisan serve
~~~

Open [the admin login page](http://127.0.0.1:8000/admin/login). The [default seeder](database/seeders/DatabaseSeeder.php) does not create an admin account. Use a locally provisioned admin for the authenticated checks.

## Verify access boundaries

~~~bash
php artisan route:list --path=admin -v
~~~

1. In a private browser window, request the dashboard without signing in. Protected content should stay inaccessible.
2. Try invalid credentials and confirm that the dashboard remains protected.
3. Sign in with a valid test account and open the dashboard.
4. Log out and request the dashboard again to verify that access has ended.

The current logout route uses GET. For a production implementation, prefer a CSRF-protected POST action.

## License


The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
