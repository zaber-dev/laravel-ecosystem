# Learning the ZaberDev Laravel Ecosystem

Welcome to the structured learning path for the ZaberDev Laravel Ecosystem. Because these packages map to distinct computer science and architectural primitives, learning them in order will help you architect more robust Laravel applications.

## Path 1: Concurrency Control (Temporal Constraints & Locking)

When dealing with high-throughput applications, you need to prevent race conditions and limit the frequency of actions.

1. **[Laravel Cooldown](https://github.com/zaber-dev/laravel-cooldown)** ([Docs](Concurrency/Laravel%20Cooldown/README.md))
   * **Concept:** Temporal Constraints.
   * **Goal:** Learn how to limit the frequency of an action over time (e.g., "A user can only use the smite action once every 5 minutes").
   * **Why it matters:** Prevents spam and abuse of actions.

2. **[Laravel Lock](https://github.com/zaber-dev/laravel-lock)** ([Docs](Concurrency/Laravel%20Lock/README.md))
   * **Concept:** Concurrency Control & Mutual Exclusion.
   * **Goal:** Learn how to prevent race conditions (e.g., "Prevent a user's billing process from running twice simultaneously").
   * **Why it matters:** Ensures data integrity when multiple processes or webhooks try to access the same resource at the exact same time.

## Path 2: Resource Allocation (Quotas & Holds)

When managing finite resources (like API credits, monthly subscriptions, or event tickets), you need to account for usage and handle temporary bookings.

3. **[Laravel Quota](https://github.com/zaber-dev/laravel-quota)** ([Docs](Resource%20Management/Laravel%20Quota/README.md))
   * **Concept:** Usage Accounting & Budgeting.
   * **Goal:** Learn how to track and limit resource consumption over a specific period (e.g., "A user is allowed 500 API calls per month").
   * **Why it matters:** Essential for SaaS billing, tier limits, and fair-use enforcement.

4. **[Laravel Reservation](https://github.com/zaber-dev/laravel-reservation)** ([Docs](Resource%20Management/Laravel%20Reservation/README.md))
   * **Concept:** Resource Allocation & Lifecycle Management.
   * **Goal:** Learn how to place a temporary hold on a resource and later confirm or release it (e.g., "Hold this concert ticket for 15 minutes while the user checks out").
   * **Why it matters:** Prevents double-booking and manages the complex lifecycle of finite inventory.

## Path 3: State Management (Process Orchestration)

When an entity requires a strict, multi-step lifecycle (like an order that goes from Draft -> Paid -> Shipped), you need process orchestration.

5. **[Laravel Workflow](https://github.com/zaber-dev/laravel-workflow)** ([Docs](State%20Management/Laravel%20Workflow/README.md))
   * **Concept:** Stateful Process Orchestration.
   * **Goal:** Learn how to define states, transitions, and prerequisites for complex business processes.
   * **Why it matters:** Eliminates spaghetti code `if/else` checks for model states and guarantees valid transitions.

---

## 🧭 Next Steps

Once you understand these four core primitives, we recommend exploring the [Comparison Guide](Comparison%20Guide/Which%20package%20do%20I%20need.md) to solidify when to use one primitive over another. 

Then, check out the [Showcase Repository](https://github.com/zaber-dev/laravel-ecosystem-examples/README.md) to see how these packages combine to form robust architectures for SaaS billing, booking systems, and more.
