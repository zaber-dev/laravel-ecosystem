# [Laravel Lock](https://github.com/zaber-dev/laravel-lock)

**Domain:** Concurrency Control  
**Concept:** Mutual Exclusion

Laravel Lock provides application-level distributed locking. It prevents race conditions and ensures that only one process can execute a critical block of code at a time.

## 🏗 Architecture

```mermaid
sequenceDiagram
    participant Webhook A
    participant Webhook B
    participant Laravel Lock
    
    Webhook A->>Laravel Lock: Acquire Lock ('billing_user_1')
    Laravel Lock-->>Webhook A: Acquired!
    
    Webhook B->>Laravel Lock: Acquire Lock ('billing_user_1')
    Laravel Lock-->>Webhook B: Rejected (Resource Locked)
    
    Webhook A->>Webhook A: Process Billing
    Webhook A->>Laravel Lock: Release Lock ('billing_user_1')
```

## Key Use Cases

* Preventing duplicate payment processing.
* Serializing checkout pipelines.
* Single-instance webhook execution.
* Guaranteeing atomic database writes in high-concurrency environments.

## Quick Example

```php
Lock::for('billing', $user)->block(10, function () use ($user) {
    // This code is guaranteed to only run once at a time for this user
    $user->charge();
});
```

> For full installation and usage instructions, view the official repository: [zaber-dev/laravel-lock](https://github.com/zaber-dev/laravel-lock)
