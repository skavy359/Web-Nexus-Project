# 11. Technical Deep Dive

## Framework Usage (or Lack Thereof)
Web-Nexus intentionally avoids heavy backend frameworks. By using native procedural PHP, the codebase serves as an excellent foundational learning tool. It exposes the raw mechanics of HTTP requests (`$_POST`), session management (`$_SESSION`), and database interactions (`mysqli`), which are often abstracted away by modern frameworks. 

On the frontend, the use of Tailwind CSS via CDN is a tradeoff. While it avoids the need for a Node.js build step (NPM, Webpack/Vite), making the project incredibly easy to set up (just drag and drop into an Apache `htdocs` folder), it does mean the client browser downloads a larger CSS payload than a purged production build would.

## Important Logic Decisions
### The Dual Nature of the Codebase
The most critical architectural decision is the coexistence of "good" and "bad" code. 
- The `Login_Pages` directory represents the platform's actual security perimeter. It implements rate limiting via JSON, password hashing via `password_hash()`, and logging.
- However, inside the `Vulnerabilities/` directories, best practices are intentionally ignored. 
- *Note on technical debt*: The current `login_register_handler.php` constructs SQL queries using direct variable interpolation (`"SELECT * from users WHERE email = '$email'"`). While it escapes the immediate threat of SQLi if the input doesn't contain quotes, it is technically not using Prepared Statements, which is the industry standard.

### Ephemeral Rate Limiting
The rate limiter (`checkRateLimit`) uses a JSON file (`rate_limits.json`).
- **Why**: It avoids the need for Redis or Memcached, keeping the project dependencies low.
- **Drawback**: Under high concurrency (a real brute force attack), flat-file writes can suffer from race conditions or file locking issues. However, for an educational platform, this tradeoff is acceptable for simplicity.

## Performance Considerations
- **Server-Side Rendering**: Because the HTML is generated on the server, initial page loads are very fast. There is no heavy React/Vue runtime to boot up on the client.
- **Asset Loading**: High-quality GIFs are used extensively for UI thumbnails. These can be heavy. In a production scenario, these would ideally be replaced by CSS animations, SVGs, or WebM videos to reduce bandwidth.

## Scalability Concerns
1. **File-Based Sessions and Logs**: Storing sessions and logs (`auth_log.txt`) on the local disk means this application cannot easily be horizontally scaled behind a load balancer without configuring shared storage or moving sessions/logs to a database/Redis.
2. **Database Connection**: A new database connection is opened for every authentication request. Connection pooling is not implemented.
3. **Monolithic Structure**: While modules are separated by folders, they all run within the same web server context. If the `ssrf_vulnerable.php` script allows an attacker to execute a shell command, the entire web server (and all other modules) is compromised. In a highly secure lab environment, these vulnerable modules would ideally be containerized (Docker) separately from the main application.
