# Lab 5 — Production webhooks and fulfillment

## Goal

Register a public webhook, and update an order only after a verified `payment_intent.succeeded` event.

## Concept

`stripe listen` is for local development. In production, Stripe calls a public HTTPS URL such as `https://yourdomain.com/webhook`.

Fulfillment rules:

- Verify the signature first
- Find the order from PaymentIntent metadata
- Ignore a repeated `event.id`
- Mark the order paid
- Do slow work such as email after you return `200`

```mermaid
sequenceDiagram
    participant Stripe
    participant WH as Webhook
    participant Store as Order store
    Stripe->>WH: payment_intent.succeeded
    WH->>WH: Verify signature
    WH->>Store: Save event id and mark PAID
    WH-->>Stripe: 200 OK
```

## Part A — Register a production webhook

1. Open Stripe Workbench → **Webhooks** → create an event destination.
2. Choose snapshot events and a webhook endpoint.
3. Set the URL to `https://yourdomain.com/webhook`.
4. Subscribe to `payment_intent.succeeded` and `payment_intent.payment_failed`.
5. Copy the Dashboard signing secret and set `STRIPE_WEBHOOK_SECRET` on the server.

The Dashboard secret is different from the CLI secret.

## Part B — In-memory order store

This lab uses memory so you can see the states without a database. Production should use a database and a unique constraint on event id.

`OrderRecord.java`:

```java
package com.example.stripe;

public class OrderRecord {
    public enum Status { CREATED, PAID, FAILED }

    private final String orderId;
    private volatile Status status = Status.CREATED;
    private volatile String paymentIntentId;

    public OrderRecord(String orderId) {
        this.orderId = orderId;
    }

    public String getOrderId() { return orderId; }
    public Status getStatus() { return status; }
    public String getPaymentIntentId() { return paymentIntentId; }
    public void setStatus(Status status) { this.status = status; }
    public void setPaymentIntentId(String paymentIntentId) {
        this.paymentIntentId = paymentIntentId;
    }
}
```

`OrderStore.java`:

```java
package com.example.stripe;

import org.springframework.stereotype.Component;

import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

@Component
public class OrderStore {
    private final Map<String, OrderRecord> orders = new ConcurrentHashMap<>();
    private final Set<String> processedEventIds = ConcurrentHashMap.newKeySet();

    public OrderRecord getOrCreate(String orderId) {
        return orders.computeIfAbsent(orderId, OrderRecord::new);
    }

    public OrderRecord get(String orderId) {
        return orders.get(orderId);
    }

    public boolean markEventProcessed(String eventId) {
        return processedEventIds.add(eventId);
    }
}
```

## Part C — Save the order and expose status

Inject `OrderStore` into `PaymentController`. After you resolve `logicalOrderId`:

```java
OrderRecord order = orderStore.getOrCreate(logicalOrderId);
```

After `PaymentIntent.create`:

```java
order.setPaymentIntentId(intent.getId());
```

Create `OrderController.java`:

```java
package com.example.stripe;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
public class OrderController {
    private final OrderStore orderStore;

    public OrderController(OrderStore orderStore) {
        this.orderStore = orderStore;
    }

    @GetMapping("/orders/{orderId}")
    public OrderRecord getOrder(@PathVariable String orderId) {
        OrderRecord order = orderStore.get(orderId);
        if (order == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "unknown order");
        }
        return order;
    }
}
```

## Part D — Update the order in the webhook

Inject `OrderStore` into `StripeWebhookController`. After a successful signature check:

```java
if (!orderStore.markEventProcessed(event.getId())) {
    return ResponseEntity.ok("duplicate ignored");
}

switch (event.getType()) {
    case "payment_intent.succeeded" -> handleIntent(event, OrderRecord.Status.PAID);
    case "payment_intent.payment_failed" -> handleIntent(event, OrderRecord.Status.FAILED);
    default -> System.out.println("Unhandled event type: " + event.getType());
}
```

```java
private void handleIntent(Event event, OrderRecord.Status status) {
    PaymentIntent intent = (PaymentIntent) event.getDataObjectDeserializer()
            .getObject()
            .orElse(null);
    if (intent == null || intent.getMetadata() == null) {
        return;
    }
    String orderId = intent.getMetadata().get("orderId");
    if (orderId == null) {
        return;
    }
    OrderRecord order = orderStore.getOrCreate(orderId);
    order.setPaymentIntentId(intent.getId());
    order.setStatus(status);
    System.out.println("Order " + orderId + " -> " + status);
}
```

Add `import com.stripe.model.PaymentIntent;`.

## Part E — Practice

1. Restart the app with both secrets set.
2. Keep `stripe listen --all-snapshot --forward-to localhost:8080/webhook` running.
3. Create an intent with `orderId=order-5001`.
4. `GET /orders/order-5001` should show `CREATED`.
5. Confirm with `pm_card_visa`.
6. The same GET should show `PAID`.

The UI can poll:

```javascript
async function waitUntilPaid(orderId) {
  for (let i = 0; i < 20; i++) {
    const order = await fetch("http://localhost:8080/orders/" + orderId).then(r => r.json());
    if (order.status === "PAID") return order;
    if (order.status === "FAILED") throw new Error("Payment failed");
    await new Promise(r => setTimeout(r, 500));
  }
  throw new Error("Timed out");
}
```

## Checkpoint

- [ ] CLI secret and Dashboard secret are treated as different values
- [ ] The order stays `CREATED` until the webhook runs
- [ ] A duplicate event does not fulfill twice

Next: [Lab 6 — Money operations](08-lab-06-idempotency-refunds-capture.md)
