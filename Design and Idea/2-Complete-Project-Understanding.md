# 2. Complete Project Understanding

## High-Level Project Overview
Web-Nexus is a monolithic web application built primarily with PHP, HTML, Tailwind CSS, and vanilla JavaScript. It is designed to act as an educational sandbox focusing on web security. The application presents users with a sleek frontend interface leading to various isolated modules, each representing one of the OWASP Top 10 vulnerabilities.

## Architecture Explanation
The architecture follows a classic Client-Server model with a strong emphasis on a modular file structure rather than an MVC framework.
- **Frontend**: Rendered server-side via PHP but heavily styled with Tailwind CSS via CDN. It utilizes JavaScript for interactive UI components (like GSAP animations and Highlight.js for code formatting).
- **Backend**: Native PHP scripts handle routing, business logic, user authentication, and the simulated vulnerable endpoints.
- **Database**: A MySQL database (`register_db`) is used for user authentication, managed through raw SQL queries in the `Login_Pages` module.
- **Data Handling**: Some internal tracking, such as rate limiting for logins, is handled via flat JSON files (`rate_limits.json`), while session state is managed via native PHP `$_SESSION`.

## Full Workflow of the Application
1. **Entry Point**: The user accesses `index.php`, which initializes the PHP session and serves the homepage UI.
2. **Authentication Flow**:
   - The user clicks "Log In" or "Register".
   - They are redirected to `Login_Pages/login_page.php`.
   - Form submissions go to `login_register_handler.php`.
   - The handler validates inputs, checks rate limits against `rate_limits.json`, interacts with the MySQL database via `config.php`, logs the attempt in `auth_log.txt`, and establishes a session.
3. **Vulnerability Module Interaction**:
   - The user selects a vulnerability (e.g., `Vulnerabilities/SSRF/index.php`).
   - The specific module loads, presenting the educational content.
   - The module contains specialized PHP scripts (e.g., `ssrf_vulnerable.php` and `ssrf_secure.php`) which act as mini-applications.
   - The user interacts with HTML forms within these modules. The forms submit to the respective vulnerable or secure PHP backends to demonstrate the exploit or the mitigation.

## Data Flow Through the System
- **Client to Server**: User inputs (login credentials, exploit payloads) are sent via HTTP GET/POST requests.
- **Server Processing**: PHP processes the request. Depending on the endpoint, it may intentionally execute vulnerable logic (e.g., passing unsanitized input to a system shell or database query) or secure logic.
- **Server to Database**: For authentication, PHP connects to MySQL using `mysqli`. For SQL injection modules, it interacts with a dummy database context to demonstrate the flaw.
- **Server to Client**: PHP generates the HTML response, dynamically injecting the results of the user's action (e.g., the output of a successful SSRF attack) and serves it back to the browser.

## Main Execution Lifecycle
1. **Bootstrap**: `session_start()` is called at the top of the entry point.
2. **Routing**: Handled implicitly by the web server (Apache/Nginx) based on directory paths.
3. **Controller Logic**: Procedural PHP code at the top of requested files handles logic (e.g., processing a form submission).
4. **View Rendering**: The lower half of the PHP files contain the HTML and UI, intermixed with PHP tags to echo dynamic data or error messages.
5. **Termination**: The script finishes execution and the HTTP response is sent.
