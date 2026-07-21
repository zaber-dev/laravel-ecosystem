# [Laravel Cooldown](https://github.com/zaber-dev/laravel-cooldown)

**Domain:** Temporal Constraints  
**Concept:** Time-based Rate Limiting

Laravel Cooldown provides driver-based time constraints. It prevents an action from happening too frequently over a given period of time.

## 🏗 Architecture

```mermaid
sequenceDiagram
    participant User
    participant Laravel Cooldown
    
    User->>Laravel Cooldown: Perform Action ('smite')
    Laravel Cooldown-->>User: Allowed (Starts 5m Cooldown)
    
    User->>Laravel Cooldown: Perform Action ('smite') 1 minute later
    Laravel Cooldown-->>User: Rejected (4m remaining)
    
    Note over User,Laravel Cooldown: Waits 4 minutes...
    
    User->>Laravel Cooldown: Perform Action ('smite')
    Laravel Cooldown-->>User: Allowed (Starts new 5m Cooldown)
```

## Key Use Cases

* Preventing API spam.
* Managing user skill/action cooldowns in game-like apps.
* Limiting high-frequency action buttons (e.g., "Resend Email").
* Restricting notification frequencies.

## Quick Example

```php
if ($user->cooldown('smite')->isNotReady()) {
    abort(429, "You must wait before using smite again.");
}

// Perform smite action
$user->cooldown('smite')->for(Minutes::from(5));
```

> For full installation and usage instructions, view the official repository: [zaber-dev/laravel-cooldown](https://github.com/zaber-dev/laravel-cooldown)
