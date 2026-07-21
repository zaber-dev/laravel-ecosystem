# Reservation vs Lock

At first glance, reserving a resource and locking a resource seem identical. However, in the ZaberDev Ecosystem, they serve different phases of a transaction lifecycle.

## Laravel Lock (Mutual Exclusion)

**Locks are for instantaneous operations.**
When a process acquires a lock, it is saying, *"I am modifying this data right now. No one else can touch it until I'm finished (which will be in a few milliseconds)."*

* **Lifespan:** Milliseconds to Seconds.
* **Failure State:** If the process crashes, the lock typically expires quickly to prevent deadlocks.
* **State:** A lock is a simple binary state (Locked / Unlocked).

## Laravel Reservation (Lifecycle Management)

**Reservations are for temporary allocations that span user interactions.**
When a system makes a reservation, it is saying, *"Hold this resource for this user. They might confirm it, or they might abandon it."*

For example, when buying concert tickets, the system **reserves** a seat for 15 minutes. The user has 15 minutes to enter their payment details.
* **Lifespan:** Minutes to Hours.
* **Failure State:** If the user abandons the checkout, a scheduled job releases the reservation after 15 minutes, making the seat available again.
* **State:** A reservation has a lifecycle (`Held` -> `Confirmed` / `Released`).

## Summary

* Use a **Lock** when your server is processing data and needs to prevent race conditions.
* Use a **Reservation** when a user claims an item, but the final confirmation requires an asynchronous step (like a payment gateway redirect or user input) that takes time.
