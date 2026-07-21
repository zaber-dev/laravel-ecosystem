# [Laravel Quota](https://github.com/zaber-dev/laravel-quota)

**Domain:** Resource Management  
**Concept:** Usage Accounting

Laravel Quota provides usage budgets and allocation quotas. It is designed to track persistent, long-term limits (like SaaS billing tiers).

## 🏗 Architecture

```mermaid
sequenceDiagram
    participant User
    participant Laravel Quota
    participant Database
    
    User->>Laravel Quota: Consume 1 'api_export'
    Laravel Quota->>Database: Check Monthly Quota
    
    alt Quota Exceeded
        Database-->>Laravel Quota: Over limit!
        Laravel Quota-->>User: Rejected (Quota Exceeded)
    else Quota Available
        Database-->>Laravel Quota: Available
        Laravel Quota->>Database: Increment 'api_export' Usage
        Laravel Quota-->>User: Allowed & Consumed
    end
```

## Key Use Cases

* Monthly API export budgets.
* Tiered SaaS subscription usage limits.
* Daily token consumption limits (e.g., AI generation credits).
* Enforcing strict resource caps.

## Quick Example

```php
// Consume 1 quota (throws Exception if exceeded)
$user->quota('monthly_exports')->consume();

// Check remaining
$remaining = $user->quota('monthly_exports')->remaining();
```

> For full installation and usage instructions, view the official repository: [zaber-dev/laravel-quota](https://github.com/zaber-dev/laravel-quota)
