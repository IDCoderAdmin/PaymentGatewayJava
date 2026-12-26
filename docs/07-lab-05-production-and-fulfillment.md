# Lab 5 — Production webhooks and fulfillment

## Goal

Know how webhook registration changes when you leave localhost, and extend the Spring app so an order is fulfilled **once**, only after a verified `payment_intent.succeeded` event.

## Concept

`stripe listen` is a **development** tunnel. In production Stripe must reach a public HTTPS URL:

```text
https://yourdomain.com/webhook
```

You register that URL in the Dashboard, copy the **Dashboard** signing secret (`whsec_...`), and store it on the server. That secret is not the CLI secret.

Fulfillment rules:

- Verify signature first
- Look up the order from PaymentIntent metadata (`orderId`)
- If this `event.id` was already processed, return 200 and stop
- Mark the order paid in the same unit of work as recording the event id
- Do the slow work (email, invoice PDF) **after** you have accepted the event — queue it
- Return 200 quickly so Stripe does not retry a success as a failure

```mermaid
sequenceDiagram
    participant Stripe
    participant WH as Webhook controller
    participant Store as Order store
    participant Q as Async worker
    Stripe->>WH: payment_intent.succeeded
    WH->>WH: Verify whsec signature
    WH->>Store: Insert event id if new
    WH->>Store: Mark order PAID
    WH-->>Stripe: 200 OK
    WH->>Q: send receipt / reduce stock
```

## Part A — Register a webhook in production

1. Choose the public URL, for example `https://payments.example.com/webhook`.
2. Stripe Dashboard → **Developers → Webhooks** (or Workbench → Webhooks) → **Add endpoint**.
3. Set the URL.
4. Subscribe at least to:
   - `payment_intent.succeeded`
   - `payment_intent.payment_failed`
   - optionally `checkout.session.completed` if you later use Checkout
   - later: `charge.refunded`, `charge.dispute.created`, `invoice.paid`
5. Save. Reveal the signing secret.
6. On the server:

```powershell
# Linux example
export STRIPE_WEBHOOK_SECRET=whsec_FROM_DASHBOARD
```

7. Confirm the Java controller still reads `stripe.webhook-secret` from the environment.

Local HTTPS alternative: a tunnel such as ngrok can expose localhost, but the CLI is enough for this course lab.

## Part B — In-memory order store (practice only)

This lab uses memory so you can see the state machine without installing a database. Production uses a real database and a unique constraint on `event_id`.

Create `src/main/java/com/example/stripe/OrderRecord.java`:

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

Create `src/main/java/com/example/stripe/OrderStore.java`:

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

    /** @return true if this event id is new */
    public boolean markEventProcessed(String eventId) {
        return processedEventIds.add(eventId);
    }
}
```

## Part C — Record the order when creating the intent

In `PaymentController.createPayment`, after you resolve `logicalOrderId`, add:

```java
OrderRecord order = orderStore.getOrCreate(logicalOrderId);
```

Inject `OrderStore` through the constructor. After `PaymentIntent.create`, store the intent id:

```java
order.setPaymentIntentId(intent.getId());
```

Add a status endpoint so the UI can poll:

```java
@GetMapping("/orders/{orderId}")
public OrderRecord getOrder(@PathVariable String orderId) {
    OrderRecord order = orderStore.get(orderId);
    if (order == null) {
        throw new ResponseStatusException(HttpStatus.NOT_FOUND, "unknown order");
    }
    return order;
}
```

Put this on a new `@RestController` or on `PaymentController`. If you keep `/payments` as the class mapping, use a separate controller at `/orders`.

## Part D — Fulfill inside the webhook

Replace the print-only switch with store updates. Inject `OrderStore`. After a successful `constructEvent`:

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

Helper:

```java
private void handleIntent(Event event, OrderRecord.Status status) {
    PaymentIntent intent = (PaymentIntent) event.getDataObjectDeserializer()
            .getObject()
            .orElse(null);
    if (intent == null) {
        System.out.println("Could not deserialize PaymentIntent for " + event.getId());
        return;
    }
    String orderId = intent.getMetadata() != null ? intent.getMetadata().get("orderId") : null;
    if (orderId == null) {
        System.out.println("PaymentIntent missing orderId metadata: " + intent.getId());
        return;
    }
    OrderRecord order = orderStore.getOrCreate(orderId);
    order.setPaymentIntentId(intent.getId());
    order.setStatus(status);
    System.out.println("Order " + orderId + " -> " + status);
}
```

Add the missing imports (`PaymentIntent`, `Event` already present).

## Part E — Practice the loop

1. Restart Spring Boot with both secrets set.
2. Keep `stripe listen` running.
3. Create an intent with `orderId=order-5001`.
4. `GET http://localhost:8080/orders/order-5001` → `CREATED`.
5. Confirm with `pm_card_visa`.
6. Poll the order again → `PAID`.
7. Replay is harder locally; you can temporarily log duplicate event ids. In Dashboard you can resend an event to a production endpoint.

## Why the UI should poll

After Lab 4 the page can:

```javascript
async function waitUntilPaid(orderId) {
  for (let i = 0; i < 20; i++) {
    const res = await fetch("http://localhost:8080/orders/" + orderId);
    const order = await res.json();
    if (order.status === "PAID") return order;
    if (order.status === "FAILED") throw new Error("Payment failed");
    await new Promise(r => setTimeout(r, 500));
  }
  throw new Error("Timed out waiting for webhook");
}
```

Polling is enough for a lab. Production often uses SSE or WebSocket so the receipt appears without a loop. Either way, the **status comes from your backend**.

## Checkpoint

- [ ] You can list the Dashboard steps to register a production webhook
- [ ] CLI secret and Dashboard secret are treated as different values
- [ ] Order stays `CREATED` until the webhook runs
- [ ] Duplicate event ids do not fulfill twice
- [ ] You can explain why email sending should not block the 200 response

## Common mistakes

| Symptom | Fix |
| --- | --- |
| Production endpoint never called | URL not HTTPS, firewall, or wrong path |
| Works with CLI, fails in production | App still has the CLI `whsec_` |
| Order never becomes PAID | Metadata `orderId` missing on the PaymentIntent |
| Order PAID twice | No event-id store; webhook retries look like new payments |

Next: [Lab 6 — Idempotency, refunds, and capture](08-lab-06-idempotency-refunds-capture.md)
