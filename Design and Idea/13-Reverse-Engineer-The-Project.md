# 13. Reverse Engineer The Project

## How the Project Was Built
Web-Nexus was built with an "outside-in" approach, prioritizing UI/UX first to ensure an engaging educational experience, followed by the backend logic.
1. **The Shell**: The homepage (`index.php`) and overall layout were constructed using HTML and Tailwind CSS. The design heavily leans on custom fonts (`Press Start 2P`, `Lexend`) and GIF assets to establish the hacker theme.
2. **The Authentication Core**: A basic login/registration system was built (`login_page.php`, `login_register_handler.php`) interacting with a MySQL database. Rate limiting and logging were added via file-system writes (`json`/`txt`) to keep dependencies strictly to PHP.
3. **The Modules**: The OWASP Top 10 vulnerabilities were built out sequentially into isolated folders. Each folder contains the educational content (`index.php`) and two contrasting interactive scripts (`_vulnerable.php` and `_secure.php`).

## Why Certain Design Decisions Exist
- **No JS Framework (React/Vue)**: The goal is to teach backend vulnerabilities (like SQLi, SSRF). A heavy frontend SPA architecture often masks how standard HTTP POST requests and form submissions work, which are fundamental to understanding these exploits. Server-side rendering with PHP keeps the request/response cycle transparent.
- **Tailwind via CDN**: To ensure the project is instantly deployable. Users downloading this project only need a PHP server (like XAMPP/MAMP). They don't need to run `npm install` or `npm run build`.
- **Flat-File Logging/Rate Limiting**: Using `.txt` and `.json` files instead of a database table or Redis cache for rate limiting keeps the database schema incredibly simple (just one `users` table) and lowers the barrier to entry for setting up the project locally.

## Hidden Relationships
- **Session Dependency**: The global navigation header relies on `$_SESSION['loggedin']` to determine whether to show "Log In" or "Log Out". If the session configuration in `php.ini` is broken (e.g., cannot write to the tmp directory), the entire UI state of the header will break, even though it seems like a purely frontend component.
- **CSS Class Interdependency**: Because Tailwind is used, there are no separate CSS files (other than `Highlight.js` themes). The layout is entirely dependent on the exact sequence of utility classes. Removing a single utility like `relative` on a button container completely breaks the 3D button effect constructed by the `absolute` child element.

## Execution Dependencies
1. **PHP**: Specifically requiring the `mysqli` extension to be active.
2. **MySQL Database**: Must be running, and the credentials in `Login_Pages/config.php` must be correct. The `Sql_Database.sql` file must have been imported.
3. **File Permissions**: The web server user (e.g., `www-data`) MUST have write permissions to the `Login_Pages` directory to update `rate_limits.json` and `auth_log.txt`. If permissions are restricted, the login flow will crash with a fatal PHP error.

## Internal Mechanics
The most interesting internal mechanic is the rate limiter in `login_register_handler.php`:
```php
if (file_exists($rate_file)) {
    $limits = json_decode(file_get_contents($rate_file), true);
} else {
    $limits = [];
}
```
It dynamically creates the JSON state if it doesn't exist. It loops through all records on every request to clear out expired lockouts (`$current_time - $data['timestamp'] > $lockout_time`). This acts as a rudimentary, self-cleaning garbage collector attached to the login request cycle itself, rather than relying on an external cron job.
