# [Laravel Reservation](https://github.com/zaber-dev/laravel-reservation)

**Domain:** Resource Management  
**Concept:** Resource Allocation

Laravel Reservation manages the complex lifecycle of temporarily holding a resource before it is either permanently confirmed or released back to the pool.

## 🏗 Architecture

```mermaid
stateDiagram-v2
    [*] --> Held: User starts checkout
    
    Held --> Confirmed: Payment Success
    Held --> Released: Payment Fails
    Held --> Released: 15m Expiration Timeout
    
    Confirmed --> [*]
    Released --> [*]
```

## Key Use Cases

* Seat bookings (holding a specific seat during checkout).
* Inventory checkout holds.
* Temporary appointment slots.
* Ticketing systems.

## Quick Example

```php
// Hold a resource for 15 minutes
$reservation = $user->reserve($ticket)->forMinutes(15);

// Later... user pays successfully
$reservation->confirm();

// Or... user cancels
$reservation->release();
```

> For full installation and usage instructions, view the official repository: [zaber-dev/laravel-reservation](https://github.com/zaber-dev/laravel-reservation)
