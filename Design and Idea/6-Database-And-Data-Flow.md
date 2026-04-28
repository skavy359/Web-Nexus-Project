# 6. Database & Data Flow

## Database Structure
The application utilizes a lightweight relational database architecture, primarily to manage user accounts and demonstrate SQL vulnerabilities. The primary database is named `register_db`.

## Tables and Collections
Currently, there is one primary table handling user data:

### `users` Table
| Column Name | Data Type    | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `int(11)` | PRIMARY KEY, AUTO_INCREMENT, NOT NULL | Unique identifier for each user |
| `name` | `varchar(50)` | NOT NULL | User's display or full name |
| `email` | `varchar(100)`| NOT NULL | User's email address (used for login) |
| `password`| `varchar(255)`| NOT NULL | Bcrypt hashed password string |

## Data Storage Logic
- **MySQL Database**: Stores persistent, structured user credential data.
- **File System (JSON/TXT)**: 
  - `rate_limits.json`: Used as an ephemeral key-value store to track failed login attempts by email address and timestamp.
  - `auth_log.txt`: An append-only text file used for auditing login successes, failures, and registrations.
- **Session State**: Native PHP session data stored on the server's temp directory, mapping a session ID (stored in the user's browser cookie) to their authenticated state (`$_SESSION['loggedin']`, `$_SESSION['email']`).

## Data Lifecycle and CRUD Flow
1. **Create (Registration)**: 
   - User submits the registration form.
   - PHP hashes the password.
   - An `INSERT INTO users` query writes the new record.
2. **Read (Login)**: 
   - User submits the login form.
   - PHP queries `SELECT * FROM users WHERE email = '$email'`.
   - The hashed password from the DB is compared against the input.
3. **Update/Delete**: Currently, the platform does not expose user profile editing or account deletion features in the standard flow.

## Query Behavior
- **Authentication Queries**: The queries in `login_register_handler.php` are simple string interpolations.
- **Vulnerability Queries (SQLi Module)**: In the SQL Injection module, queries are specifically designed to concatenate raw user input to demonstrate how attackers can bypass authentication or extract data by altering the SQL syntax structure.

## Data Mapping
Data mapping is straightforward and manual. Rows fetched via `$result->fetch_assoc()` return associative arrays mapping database column names directly to array keys (e.g., `$user['password']`). There is no Object-Relational Mapper (ORM) abstracting this process.
