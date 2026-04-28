# 3. Folder & File Structure Documentation

## Entire Folder Hierarchy

```text
Web-Nexus-Project/
├── .git/
├── About Us/
│   └── contact us.php
├── Assets/
│   ├── Animations/
│   │   └── HomePageAnimation/
│   │       └── homepage_animation.js
│   ├── Images/
│   │   ├── logo.svg
│   │   ├── lake_side.gif
│   │   ├── cursor_01.png
│   │   ├── cursor_02.png
│   │   └── ... (various UI assets and gifs)
├── Design and Idea/
│   └── (Documentation Files)
├── Login_Pages/
│   ├── auth_log.txt
│   ├── config.php
│   ├── login_page.php
│   ├── login_register_handler.php
│   ├── logout.php
│   └── rate_limits.json
├── Vulnerabilities/
│   ├── Broken Access Control/
│   ├── Cryptographic Failures/
│   ├── Deserialisation/
│   ├── Insecure Design/
│   ├── Misconfig/
│   ├── SQL Injection/
│   ├── SSRF/
│   │   ├── index.php
│   │   ├── ssrf_secure.php
│   │   └── ssrf_vulnerable.php
│   ├── Secutity_Logging_and_Monitoring_Failure/
│   ├── Vulnerable_and_Outdated_Components/
│   └── Xss/
├── LICENSE
├── README.md
├── Sql_Database.sql
└── index.php
```

## Purpose of Every Folder

- **`About Us/`**: Contains static or semi-static pages providing information about the project team and contact details.
- **`Assets/`**: The central repository for all static media.
  - **`Animations/`**: Contains custom JavaScript files defining UI animations (e.g., GSAP logic).
  - **`Images/`**: Stores all graphics, GIFs used for module thumbnails, custom cursors, and logos.
- **`Design and Idea/`**: Contains all project documentation, architectural guidelines, and structural blueprints.
- **`Login_Pages/`**: Encapsulates the entire authentication and user management sub-system.
- **`Vulnerabilities/`**: The core application payload. It contains subdirectories for each of the OWASP Top 10 vulnerabilities. Each subdirectory is an independent learning module.

## Purpose of Important Files

- **`index.php`**: The root entry point and homepage. It handles the main landing UI, module navigation grid, and session initialization.
- **`README.md`**: The standard repository overview, setup instructions, and feature list.
- **`Sql_Database.sql`**: The database schema definition required to initialize the project's authentication system.
- **`Login_Pages/login_register_handler.php`**: The backend logic processor for all authentication requests. It handles hashing, database queries, and rate limiting.
- **`Login_Pages/config.php`**: Contains the database connection string and credentials.
- **`Login_Pages/rate_limits.json`**: A flat-file database used by the login handler to track and limit brute-force attempts.
- **`Vulnerabilities/SSRF/index.php`** (Example Module): The landing page for a specific vulnerability, explaining the theory.
- **`Vulnerabilities/SSRF/ssrf_vulnerable.php`** (Example Module): The actual executable script containing intentionally flawed code for users to exploit.

## Relationships Between Files
- `index.php` links to all module `index.php` files inside the `Vulnerabilities/` folder.
- `login_page.php` submits its forms directly to `login_register_handler.php`.
- `login_register_handler.php` depends on `config.php` for database access and reads/writes to `rate_limits.json` and `auth_log.txt`.
- Module frontend files (e.g., inside `Vulnerabilities/SSRF/`) rely on assets loaded from the root `Assets/` directory.

## Dependency Connections
- **Tailwind CSS**: Loaded via external CDN scripts in the `<head>` of HTML files.
- **GSAP**: Loaded via external CDN scripts for scroll and timeline animations.
- **Highlight.js**: Loaded via external CDN scripts to provide syntax highlighting for the secure/vulnerable code blocks.
- **MySQL**: Required as a running background service for `config.php` to connect successfully.
