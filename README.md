# ZaberDev Laravel Ecosystem

[![Ecosystem Status](https://img.shields.io/badge/ecosystem-5%20packages-blue.svg?style=flat-square)](https://github.com/zaber-dev/laravel-ecosystem)
[![PHP Version](https://img.shields.io/badge/php-8.2%2B-8892BF.svg?style=flat-square)](https://php.net)
[![Laravel Version](https://img.shields.io/badge/laravel-11.x%20%7C%2012.x%20%7C%2013.x-FF2D20.svg?style=flat-square)](https://laravel.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=flat-square)](LICENSE.md)

Welcome to the **ZaberDev Laravel Ecosystem**. 

We build high-level, expressive **application primitives** designed to solve complex concurrency, resource allocation, and usage accounting challenges across enterprise Laravel architectures. 

Every package elevates complex patterns into first-class, entity-scoped Eloquent abstractions with owner tracking, middleware, immutable DTOs, and persistent database cleanup.

---

## 🏛 Ecosystem Architecture

The ecosystem is divided into specific domains to provide the exact primitives you need.

```mermaid
graph TD
    A[Laravel Ecosystem] --> B(Concurrency Control)
    A --> C(Resource Management)
    A --> H(State Management)
    
    B --> D[Laravel Lock]
    B --> E[Laravel Cooldown]
    
    C --> F[Laravel Quota]
    C --> G[Laravel Reservation]
    
    H --> I[Laravel Workflow]
```

## 📦 The Packages

Our ecosystem focuses on mapping core primitives to distinct problem domains:

| Package | Domain | Purpose |
| :--- | :--- | :--- |
| **[Laravel Cooldown](https://github.com/zaber-dev/laravel-cooldown)** ([Docs](Concurrency/Laravel%20Cooldown/README.md)) | **Temporal Constraints** | Time-based action cooldowns (`$user->cooldown('smite')`). |
| **[Laravel Lock](https://github.com/zaber-dev/laravel-lock)** ([Docs](Concurrency/Laravel%20Lock/README.md)) | **Concurrency Control** | Application-level distributed locking (`Lock::for('billing', $user)->block()`). |
| **[Laravel Quota](https://github.com/zaber-dev/laravel-quota)** ([Docs](Resource%20Management/Laravel%20Quota/README.md)) | **Usage Accounting** | Usage budgets and allocation quotas (`->perMonth()`, `->rolling(14)`). |
| **[Laravel Reservation](https://github.com/zaber-dev/laravel-reservation)** ([Docs](Resource%20Management/Laravel%20Reservation/README.md)) | **Resource Allocation** | Temporary resource holds & bookings (`held` ➔ `confirmed` / `released`). |
| **[Laravel Workflow](https://github.com/zaber-dev/laravel-workflow)** ([Docs](State%20Management/Laravel%20Workflow/README.md)) | **Process Orchestration** | Stateful business process workflows and transitions. |

---

## 📚 Documentation & Guides

Dive deeper into our official guides to master the ecosystem:

* 📖 **[Learning Guide (LEARN.md)](LEARN.md)** - A structured path to learning the packages.
* ⚖️ **[Comparison Guide](Comparison%20Guide/Which%20package%20do%20I%20need.md)** - Don't know which package to use? Start here.
* 🚀 **[Showcase Repository](https://github.com/zaber-dev/laravel-ecosystem-examples/README.md)** - See full SaaS billing, AI credits, and booking systems built with multiple packages.

---

## 🏗 Architectural Philosophy

Every package across the toolkit adheres to five core design principles:

1. **First-Class Eloquent Integration**: Attach lightweight traits directly to your models to manage state cleanly.
2. **Interchangeable Storage Backends**: Seamlessly swap between fast in-memory cache stores for high-throughput API endpoints and persistent database storage for durable business records without changing a single line of business logic.
3. **Automatic Owner & Token Verification**: Never worry about background worker collisions or race conditions where one process accidentally releases another process's state token.
4. **Declarative Route Middleware**: Protect routes effortlessly with automatic HTTP `429 Too Many Requests` enforcement and safe `finally` block releases.
5. **Zero Dependency Bloat**: Engineered exclusively with clean `illuminate/*` contracts (`^11.0|^12.0|^13.0`) and PHP 8.2+ strict type features.

---

## 🤝 Contributing & Support

Each package in the ecosystem is fully covered by an exhaustive PHPUnit test suite. When submitting bug fixes or feature requests to individual repositories, please ensure any pull requests include corresponding integration and unit tests.

---

## 📄 License

All packages in the ZaberDev Laravel Ecosystem are open-sourced software licensed under the [MIT license](LICENSE.md).

---

<p align="center">
    <b>Built with ❤️ as part of the ZaberDev Laravel Ecosystem.</b>
</p>
