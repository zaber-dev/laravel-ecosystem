# When to use Lock vs Cooldown

While both `Laravel Lock` and `Laravel Cooldown` deal with controlling when an action can happen, they solve fundamentally different problems.

## Laravel Lock (Concurrency Control)

**Use a Lock when you need to prevent race conditions or simultaneous execution.**

A lock ensures that only **one process** can execute a block of code at a time. It is a mutex (mutual exclusion).
If two users double-click a "Submit Order" button at the exact same millisecond, you want the first request to acquire the lock and process the order, while the second request is rejected (or waits).

* **Concept:** Mutual Exclusion.
* **Duration:** Typically short-lived (only lasts as long as the code takes to execute).
* **Release:** Released immediately when the action finishes (or fails).
* **Example:** `Lock::for('billing', $user)->block(10, fn() => ...)`

## Laravel Cooldown (Temporal Constraints)

**Use a Cooldown when you need to enforce a mandatory waiting period between actions.**

A cooldown ensures that once an action happens, it cannot happen again until a specific amount of time has passed.
Even if a process has finished executing, a cooldown will block the next attempt if the time constraint hasn't expired.

* **Concept:** Time-based Rate Limiting (1 action per X seconds).
* **Duration:** Fixed time duration (e.g., 5 minutes).
* **Release:** Released only when the timer expires.
* **Example:** `$user->cooldown('smite')->for(Minutes::from(5))`

## Summary

* If you want to stop two things from happening **at the exact same time**, use **Lock**.
* If you want to stop a thing from happening **too frequently**, use **Cooldown**.
