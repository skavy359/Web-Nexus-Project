# 12. Visual Documentation

## Module Flowchart

```mermaid
flowchart TD
    Start((User Visit)) --> Home[index.php Homepage]
    
    Home -->|Scrolls| Grid{Vulnerability Grid}
    
    Grid -->|Click| Mod1[Vulnerabilities/SSRF]
    Grid -->|Click| Mod2[Vulnerabilities/SQLi]
    Grid -->|Click| ModN[Other Modules]
    
    Mod1 -->|Theory| Mod1_Index[index.php]
    Mod1_Index -->|Try Exploit| Mod1_Vuln[ssrf_vulnerable.php]
    Mod1_Index -->|See Patch| Mod1_Sec[ssrf_secure.php]
    
    Mod1_Vuln -->|Form Submit| Mod1_Vuln
    Mod1_Sec -->|Form Submit| Mod1_Sec
```

## Class/Entity Architecture (Logical Representation)

Although PHP procedural code is used, logically the entities interact as follows:

```mermaid
classDiagram
    class User {
        +int id
        +string name
        +string email
        +string password_hash
        +register()
        +login()
    }
    
    class RateLimiter {
        -json rate_limits_file
        +checkLimit(email) boolean
        +incrementAttempt(email)
        +resetAttempt(email)
    }
    
    class Logger {
        -text log_file
        +logEvent(message, timestamp, IP)
    }
    
    class VulnerabilityModule {
        +string title
        +string description
        +renderTheory()
        +executeVulnerableLogic(payload)
        +executeSecureLogic(payload)
    }
    
    User --> RateLimiter : Triggers
    User --> Logger : Logs Action
    User --> VulnerabilityModule : Interacts With
```

## Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS {
        int id PK "Auto Increment"
        varchar(50) name "Not Null"
        varchar(100) email "Not Null, Unique ideally"
        varchar(255) password "Hashed"
    }
    
    RATE_LIMITS {
        string email PK "JSON Key"
        int attempts "Counter"
        timestamp last_attempt
    }
    
    AUTH_LOGS {
        timestamp time
        string IP
        string action_message
    }
    
    USERS ||--o{ RATE_LIMITS : "Triggers limits on"
    USERS ||--o{ AUTH_LOGS : "Generates events in"
```
