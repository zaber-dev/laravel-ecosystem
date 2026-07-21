# Quota vs RateLimiter

Laravel provides a built-in `RateLimiter` component. Why would you use `Laravel Quota`?

## Laravel's RateLimiter

The default `RateLimiter` in Laravel is designed for **high-throughput, short-term HTTP request limiting**. It uses the Cache layer and is incredibly fast.

* **Use Case:** Preventing DDoS attacks, brute-force login attempts, or general API spam.
* **Duration:** Usually measured in seconds or minutes (e.g., 60 requests per minute).
* **State:** Ephemeral (stored in Redis or Memcached). If the cache clears, the limits are reset.

## Laravel Quota (Usage Accounting)

`Laravel Quota` is designed for **long-term business usage accounting and billing**. It uses Eloquent models and persistent database tables to ensure absolute accuracy for user limits.

* **Use Case:** SaaS billing tiers (e.g., "Basic Plan gets 500 API requests per month").
* **Duration:** Usually measured in days, weeks, months, or rolling periods.
* **State:** Persistent (stored in the database). If the cache clears, the quotas remain intact.
* **Features:** Allows checking precise reset times, atomic consumption across distributed systems, and associating limits directly with Eloquent models (`$tenant->quota('monthly_exports')`).

## Summary

* Use Laravel's built-in **RateLimiter** (or `Laravel Cooldown`) for protecting infrastructure (e.g., 60 requests/minute).
* Use **Laravel Quota** for enforcing business logic and billing constraints (e.g., 5,000 requests/month).
