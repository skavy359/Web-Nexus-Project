# 5. Backend Documentation

## API Architecture
The application does not use a traditional RESTful or GraphQL API. Instead, it utilizes a form-based submission model where HTML forms POST data directly to PHP scripts acting as controller handlers (e.g., `login_register_handler.php` or `ssrf_vulnerable.php`).

## Business Logic Flow
The backend logic is primarily procedural and focused on two areas:
1. **User Authentication**: Validating credentials, managing sessions, and enforcing security controls like rate limiting.
2. **Vulnerability Simulation**: Taking user input and intentionally processing it insecurely (or securely) to demonstrate concepts.

## Request-Response Lifecycle
1. **Request Reception**: A PHP script receives an HTTP POST/GET request.
2. **Session Check**: `session_start()` initiates or resumes the session context.
3. **Routing Check**: The script checks which action was requested (e.g., `if (isset($_POST['login']))`).
4. **Input Processing**: Data is extracted from `$_POST` or `$_GET`.
5. **Execution**:
   - For auth: Validate, query DB, set session vars.
   - For vulnerabilities: Execute the intentionally flawed code (e.g., `curl_exec` for SSRF, raw `mysqli_query` for SQLi).
6. **Response Generation**: The script echoes HTML back to the client, embedding success messages, error states, or the result of the exploit payload.

## Database Interaction
- **Driver**: `mysqli` extension is used for MySQL interactions.
- **Connection**: Managed centrally via `Login_Pages/config.php`.
- **Query Style**: 
  - The authentication module uses standard queries (note: current implementation in `login_register_handler.php` constructs queries using string interpolation `'$email'`, which is an insecure practice unless heavily validated, ironically demonstrating a vulnerability within the platform's own auth system).

## Authentication System
- **Login/Register Handler**: `login_register_handler.php` manages both flows.
- **Password Storage**: Uses native PHP `password_hash()` and `password_verify()` with `PASSWORD_DEFAULT` (bcrypt).
- **Session Management**: Successful login sets `$_SESSION['loggedin'] = true` along with user details. `logout.php` destroys the session.
- **Rate Limiting**: Implemented using a flat JSON file (`rate_limits.json`). It tracks failed attempts by email, locking out the user after 5 attempts for 15 minutes.
- **Logging**: Authentication events (success, failure, rate limit triggers) are written to a flat text file (`auth_log.txt`).

## Services and Controllers
There is no distinct layer of services or controllers. Controller logic is embedded at the top of the view files or in dedicated handler files.

## Models and Entities
There are no formal Object-Oriented models or entities (e.g., no `User` class). Data is passed around as associative arrays returned from `mysqli` queries.

## Data Validation & Security Flow
- **Authentication Validation**: The auth handler performs basic validation: checking for empty fields, enforcing minimum password lengths, and using `filter_var` for email validation.
- **Vulnerability Endpoints**: In the vulnerable scripts, validation is intentionally absent or flawed. In the secure scripts, proper sanitization, parameterized queries, and output encoding (like `htmlspecialchars`) are implemented to demonstrate the fix.
