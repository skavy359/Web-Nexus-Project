# 14. Frontend Backend Connection

## Complete Guide: How the Client Communicates with the Server

In Web-Nexus, there is no separate "Frontend Application" (like a React app on port 3000) and "Backend API" (like a Node server on port 8000). The frontend and backend are tightly coupled within the same PHP files. Here is exactly how data flows between them.

### Concept 1: The Request
When you open a browser and navigate to `http://localhost/Web-Nexus-Project/Login_Pages/login_page.php`, the browser sends an **HTTP GET Request**.

### Concept 2: Server-Side Rendering (SSR)
The Apache web server sees the `.php` extension. Instead of just sending the file text back to the browser, it hands the file to the PHP Engine.
PHP reads the file from top to bottom.
- Any code inside `<?php ... ?>` tags is executed on the server.
- Any HTML outside those tags is simply printed out.
The final result is pure HTML sent over the network to the browser. The browser never sees the PHP code.

### The Connection: HTML Forms and `$_POST`
The primary way the frontend sends data back to the backend in this project is via HTML Forms.

Let's look at the Login process:

#### 1. The Frontend Form (`login_page.php`)
Inside the HTML, there is a form:
```html
<form action="login_register_handler.php" method="POST">
    <input type="email" name="email" required>
    <input type="password" name="password" required>
    <button type="submit" name="login">Log In</button>
</form>
```
- **`action="login_register_handler.php"`**: This tells the browser *where* to send the data.
- **`method="POST"`**: This tells the browser *how* to send the data (securely enclosed in the HTTP Request Body, not in the URL).
- **`name="email"`**: This is crucial. This assigns a variable name to the input data.

#### 2. The Network Transmission
When the user clicks "Log In", the browser packages the email and password and sends an HTTP POST request to `login_register_handler.php`.

#### 3. The Backend Reception (`login_register_handler.php`)
The server receives the request and runs the handler file. PHP automatically takes the data from the HTTP POST body and populates a superglobal associative array called `$_POST`.

The PHP code checks if the form was submitted:
```php
if (isset($_POST['login'])) { // Checks if the button with name="login" was clicked
    $email = trim($_POST['email']);       // Extracts the email
    $password = $_POST['password'];       // Extracts the password
    
    // ... Database logic to verify user ...
}
```

#### 4. The Response and State (`$_SESSION`)
If the database verifies the user, how does the frontend "remember" that the user is logged in as they navigate between pages? HTTP is stateless.

PHP solves this using `session_start()`.
1. The backend sets `$_SESSION['loggedin'] = true;`.
2. PHP automatically sends a special Cookie (`PHPSESSID`) back to the browser in the HTTP Response Headers.
3. The backend then issues a redirect instruction: `header("Location: ../index.php");`.

#### 5. Frontend UI Update (`index.php`)
The browser follows the redirect and requests `index.php`. It automatically attaches the `PHPSESSID` cookie to this new request.
PHP starts, sees the cookie, and restores the `$_SESSION` array.

At the top of `index.php`:
```php
<?php session_start();
$logged_in = isset($_SESSION['loggedin']) && $_SESSION['loggedin'] === true;
?>
```

Further down in the HTML, the frontend uses PHP to conditionally render the UI:
```html
<?php if ($logged_in): ?>
    <span>Log Out</span>
<?php else: ?>
    <span>Log In</span>
<?php endif; ?>
```

### Summary of the Flow
1. **HTML Form** collects data.
2. **Browser** sends an HTTP POST request.
3. **PHP `$_POST`** receives the data.
4. **PHP Logic** queries the database.
5. **PHP `$_SESSION`** stores the authenticated state.
6. **PHP `header()`** redirects the browser.
7. **HTML + embedded PHP** renders the updated UI based on the Session.
