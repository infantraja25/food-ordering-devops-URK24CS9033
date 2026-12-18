# Routing a checkout request

The API gateway gives web and mobile clients one entry point. It checks the caller’s identity, limits excessive requests and routes each request to the service that owns the operation. Each service still checks access to its own records.

| Client request | Destination | Result |
|---|---|---|
| GET /restaurants/1/menu | Menu service | Available dishes and current prices |
| POST /cart/items | Cart service | Updated quantities |
| POST /orders | Order service | An order number and initial status |
| GET /orders/42 | Order service | Status for the authorised customer |

When a customer taps Place order, the gateway forwards the request and a unique request key. The Order service checks the cart and menu prices, creates a pending order and asks Payment to process the amount. A repeated request with the same key returns the same order. After payment succeeds, Delivery receives a dispatch request and Notification sends an update. If payment fails, the order stays unpaid and dispatch does not start.

## Five microservice practices

1. **Single responsibility.** Menu owns prices and availability. Payment owns payment attempts and outcomes.
2. **Loose coupling.** Delivery consumes an OrderPaid event instead of reading payment tables directly. Services exchange versioned messages.
3. **Independent deployment.** Test the Menu API against its consumers before releasing a change to that service alone.
4. **Fault isolation.** Queue notifications for retry when the messaging provider fails. A delayed message must not undo an accepted order.
5. **Independent scaling.** Increase Menu service replicas during lunch when browsing traffic rises faster than checkout traffic.
