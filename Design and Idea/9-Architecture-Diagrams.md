# 9. Architecture Diagrams

## System Architecture Diagram

```mermaid
graph TD
    Client[Client Browser]
    
    subgraph Web Server
        Router[Directory Routing]
        PHP_Engine[PHP Engine]
        
        subgraph Modules
            Auth[Authentication Logic]
            Vuln[Vulnerability Simulators]
        end
    end
    
    subgraph Storage
        MySQL[(MySQL Database)]
        RateLimit[rate_limits.json]
        AuthLog[auth_log.txt]
    end
    
    Client -- HTTP GET/POST --> Router
    Router --> PHP_Engine
    PHP_Engine --> Auth
    PHP_Engine --> Vuln
    
    Auth -- Read/Write --> MySQL
    Auth -- Update --> RateLimit
    Auth -- Append --> AuthLog
    
    Vuln -. Insecure Query .-> MySQL
```

## Request Lifecycle Diagram (Authentication)

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant login_handler.php
    participant rate_limits.json
    participant MySQL
    
    User->>Browser: Enters Credentials & Clicks Login
    Browser->>login_handler.php: POST /Login_Pages/login_register_handler.php
    
    login_handler.php->>rate_limits.json: Check Email Attempts
    rate_limits.json-->>login_handler.php: Return Limit Status
    
    alt Rate Limit Exceeded
        login_handler.php-->>Browser: Redirect with Error
    else Within Limits
        login_handler.php->>MySQL: SELECT * FROM users WHERE email
        MySQL-->>login_handler.php: Return User Record
        
        alt Password Match
            login_handler.php->>login_handler.php: session_start(), set $_SESSION variables
            login_handler.php-->>Browser: 302 Redirect to index.php
        else Password Mismatch
            login_handler.php->>rate_limits.json: Increment Attempt Counter
            login_handler.php-->>Browser: Redirect back to login with Error
        end
    end
```

## Module Interaction Chart (e.g., SSRF)

```mermaid
graph LR
    User[User] -->|Selects SSRF| Index[Vulnerabilities/SSRF/index.php]
    Index -->|Reads Theory| User
    Index -->|Navigates| VulnApp[ssrf_vulnerable.php]
    
    VulnApp -->|Inputs Target URL| VulnLogic[Unsanitized curl_exec()]
    VulnLogic -->|Fetches| InternalServer[Internal/External Network Resource]
    InternalServer -->|Returns Data| VulnLogic
    VulnLogic -->|Renders Data to Screen| User
    
    User -->|Toggles View| SecApp[ssrf_secure.php]
    SecApp -->|Inputs Target URL| SecLogic[URL Validation & Whitelisting]
    
    alt Valid URL
        SecLogic --> SafeFetch[Secure curl_exec()]
        SafeFetch --> User
    else Invalid URL
        SecLogic --> Block[Reject Request]
        Block --> User
    end
```
