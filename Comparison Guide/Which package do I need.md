# Which package do I need?

Use this quick guide to determine which ZaberDev ecosystem package fits your use case.

## 1. Do you need to prevent race conditions?
*Example: Two users trigger the exact same webhook at the exact same millisecond.*
👉 **Use [Laravel Lock](https://github.com/zaber-dev/laravel-lock)** ([Docs](../Concurrency/Laravel%20Lock/README.md))

## 2. Do you need to limit how often a user can do something?
*Example: A user can only change their username once every 30 days.*
👉 **Use [Laravel Cooldown](https://github.com/zaber-dev/laravel-cooldown)** ([Docs](../Concurrency/Laravel%20Cooldown/README.md))

## 3. Do you need to track usage against a predefined limit?
*Example: A user is on the "Basic" plan and can only create 5 projects per month.*
👉 **Use [Laravel Quota](https://github.com/zaber-dev/laravel-quota)** ([Docs](../Resource%20Management/Laravel%20Quota/README.md))

## 4. Do you need to temporarily hold an item for a user?
*Example: A user puts a limited-edition item in their cart and you want to reserve it for 10 minutes while they check out.*
👉 **Use [Laravel Reservation](https://github.com/zaber-dev/laravel-reservation)** ([Docs](../Resource%20Management/Laravel%20Reservation/README.md))

## 5. Do you need to guide an entity through a multi-step process?
*Example: An order needs to transition from "Draft" to "Paid" to "Shipped", and you need to ensure "Draft" cannot jump straight to "Shipped".*
👉 **Use [Laravel Workflow](https://github.com/zaber-dev/laravel-workflow)** ([Docs](../State%20Management/Laravel%20Workflow/README.md))

---

**Wait, what if I need multiple?**

That's the beauty of the ecosystem! These primitives are designed to compose elegantly. 

*Check out the [Showcase Repository](https://github.com/zaber-dev/laravel-ecosystem-examples/README.md) to see how they work together.*
