# 10. Developer Understanding Guide

## How this Project Works Internally
Web-Nexus is a straightforward PHP application. It doesn't use complex frameworks like Laravel or Symfony. Instead, it relies on the web server (like Apache) to map URLs directly to files on disk. 

When a user visits `index.php`, the PHP engine executes the code top-to-bottom. If there is backend logic (like processing a form), it happens at the top of the file before any HTML is sent. The HTML itself is styled using Tailwind CSS classes directly within the tags.

## Critical Files to Understand First
1. **`index.php`**: Look here to understand how the main UI is constructed and how sessions (`$logged_in = isset($_SESSION['loggedin'])`) change the UI state.
2. **`Login_Pages/login_register_handler.php`**: This is the most complex piece of standard backend logic. It handles rate limiting, database connections, password hashing, and session creation.
3. **`Vulnerabilities/SSRF/ssrf_vulnerable.php` (or similar)**: Read one of these files to understand the pattern of the educational modules. Notice how PHP processes the POST request and intentionally leaves the input unsanitized.

## How to Extend It / Add New Features
To add a new vulnerability module (e.g., CSRF):
1. **Create the Directory**: Make a new folder in `Vulnerabilities/` called `CSRF/`.
2. **Create the Theory Page**: Add an `index.php` in that folder explaining CSRF.
3. **Create the Vulnerable App**: Create `csrf_vulnerable.php`. Write PHP/HTML that contains a form susceptible to Cross-Site Request Forgery.
4. **Create the Secure App**: Create `csrf_secure.php`. Copy the vulnerable code, but add CSRF tokens to patch the vulnerability. Use `Highlight.js` to display the patched code.
5. **Update the Homepage**: Go to the root `index.php`, find the "Explore and Learn" grid, and add a new `<a>` tag block pointing to your new `Vulnerabilities/CSRF/index.php`.

## How Modules Connect
Modules are entirely independent. They do not share state or data (other than the global PHP session indicating if the user is logged in). This makes the project highly resilient; if one module breaks, the others are unaffected.

## How to Debug It
1. **PHP Errors**: Enable `display_errors` in your `php.ini` to see syntax or execution errors directly on the screen.
2. **Logs**: Check `Login_Pages/auth_log.txt` if you are having issues logging in.
3. **Database**: Use a tool like phpMyAdmin or the MySQL CLI to verify that records are being inserted into `register_db` correctly.
4. **Network Tab**: Use your browser's Developer Tools (F12) -> Network tab to inspect the form payloads being sent to the server.
