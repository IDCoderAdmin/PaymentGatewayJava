# Lab 6 — Idempotency, refunds, and manual capture

## Goal

Practice three operations that show up as soon as payments leave the happy path:

1. Retry PaymentIntent creation without creating a second charge
2. Refund all or part of a succeeded payment
3. Authorize now and capture later (hotel / “ship when ready”)

Use the Lab 2 Spring project or a small `main()` class. The snippets below are plain Java so you can run them from Lab 1’s project after adding methods.

## 1. Idempotency

### Concept

Retries are normal: timeouts, user double-clicks, gateway 500s. Without idempotency, each retry can create a new PaymentIntent and, after confirmation, a second charge.

Stripe stores the first completed POST result for an idempotency key (v1: about 24 hours). A retry with the **same key and same parameters** returns the original object. A retry with the same key and **different** parameters is an error — that protects you from accidental reuse.

Rules:

- One key per logical checkout (`order-1001-create-intent`)
- Persist the key on the order **before** calling Stripe
- Never put email addresses or card data in the key
- Webhook handling needs its **own** idempotency (`event.id`), because Stripe retries deliveries separately from your API retries

### Practice

```java
package com.example;

import com.stripe.Stripe;
import com.stripe.model.PaymentIntent;
import com.stripe.net.RequestOptions;
import com.stripe.param.PaymentIntentCreateParams;

public class IdempotentPaymentExample {
    public static void main(String[] args) throws Exception {
        Stripe.apiKey = System.getenv("STRIPE_SECRET_KEY");

        String orderId = "order-6001";
        String idempotencyKey = "create-intent-" + orderId;

        PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
                .setAmount(2000L)
                .setCurrency("usd")
                .putMetadata("orderId", orderId)
                .build();

        RequestOptions options = RequestOptions.builder()
                .setIdempotencyKey(idempotencyKey)
                .build();

        PaymentIntent first = PaymentIntent.create(params, options);
        PaymentIntent retry = PaymentIntent.create(params, options);

        System.out.println("first : " + first.getId());
        System.out.println("retry : " + retry.getId());
        System.out.println("same? : " + first.getId().equals(retry.getId()));
    }
}
```

Expected: both lines print the **same** `pi_...` id.

Now change the amount on the retry but keep the key. Stripe should reject the call. That is the API telling you the key was reused for a different operation.

Lab 2 already sends `create-intent-` + `orderId`. Re-read that controller and confirm you understand each line.

## 2. Refunds and partial refunds

### Concept

A refund returns captured funds. You can refund the full PaymentIntent or a smaller `amount` (partial refund) when one item in a multi-item order is returned.

Refunds are also retried, so pass an idempotency key such as `refund-` + returnRequestId.

Listen for `charge.refunded` or `refund.updated` if your order state must follow Stripe rather than the HTTP response of `Refund.create`.

### Practice

Confirm a payment first so there is something to refund (`pm_card_visa`). Then:

```java
import com.stripe.model.Refund;
import com.stripe.net.RequestOptions;
import com.stripe.param.RefundCreateParams;

RefundCreateParams params = RefundCreateParams.builder()
        .setPaymentIntent("pi_REPLACE_ME")
        .setAmount(1000L) // partial refund of $10.00
        .build();

RequestOptions options = RequestOptions.builder()
        .setIdempotencyKey("refund-order-6001-line-2")
        .build();

Refund refund = Refund.create(params, options);
System.out.println(refund.getId() + " status=" + refund.getStatus());
```

Omit `setAmount` to refund the remaining captured amount.

Dashboard: the payment shows a refund. Your order service should move to `PARTIALLY_REFUNDED` or `REFUNDED` only after you trust the refund result / webhook.

**Design note from the session:** returns systems often enqueue refund commands (queue + worker) so inventory updates and money movement stay coordinated. The worker still uses idempotency keys.

## 3. Manual capture (authorize now, capture later)

### Concept

Automatic capture is right when you deliver immediately. Manual capture is right when the final amount is unknown or delivery happens later:

| Moment | Hotel example |
| --- | --- |
| Booking | Authorize ₹20,000 (`capture_method=manual`) |
| Checkout | Capture ₹17,400 actual bill (partial capture) |
| Cancel | Cancel the PaymentIntent; hold drops |

After a successful manual-capture confirmation, PaymentIntent status is `requires_capture`, not `succeeded`. Fulfillment rules change: you reserved funds, you have not taken them yet.

Authorization holds expire (card-network dependent, often about 7 days). Capture before expiry or re-authorize.

### Practice

Create:

```java
PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
        .setAmount(2000L)
        .setCurrency("usd")
        .setCaptureMethod(PaymentIntentCreateParams.CaptureMethod.MANUAL)
        .putMetadata("orderId", "order-hotel-1")
        .build();

PaymentIntent intent = PaymentIntent.create(params);
System.out.println(intent.getId() + " " + intent.getStatus());
```

Confirm:

```powershell
stripe payment_intents confirm pi_REPLACE_ME --payment-method pm_card_visa
stripe payment_intents retrieve pi_REPLACE_ME
```

Status should be `requires_capture`.

Partial capture of $15.00:

```java
import com.stripe.param.PaymentIntentCaptureParams;

PaymentIntent intent = PaymentIntent.retrieve("pi_REPLACE_ME");
PaymentIntentCaptureParams captureParams = PaymentIntentCaptureParams.builder()
        .setAmountToCapture(1500L)
        .build();
PaymentIntent captured = intent.capture(captureParams);
System.out.println(captured.getStatus()); // succeeded
```

The uncaptured remainder is released.

To abandon the hold:

```java
PaymentIntent.retrieve("pi_REPLACE_ME").cancel();
```

## 4. Saving a card for later (PCI reminder)

Do not store PANs. For one-click repurchase, create a Stripe **Customer**, then a **SetupIntent**. After the customer confirms it, store `payment_method` id and `customer` id.

```java
import com.stripe.model.SetupIntent;
import com.stripe.param.SetupIntentCreateParams;

SetupIntentCreateParams params = SetupIntentCreateParams.builder()
        .setCustomer("cus_REPLACE_ME")
        .addPaymentMethodType("card")
        .build();
SetupIntent setupIntent = SetupIntent.create(params);
```

The frontend confirms the SetupIntent with the client secret, same PCI pattern as payments.

## Checkpoint

- [ ] Two creates with the same idempotency key return one PaymentIntent id
- [ ] Partial refund of 1000 leaves a remaining refundable balance
- [ ] Manual capture intent sits in `requires_capture` until you capture
- [ ] You can explain automatic vs manual capture in one sentence each

## Common mistakes

| Symptom | Fix |
| --- | --- |
| Retry created a second `pi_` | Idempotency key missing or different on each call |
| Refund fails | Intent never succeeded, or you already refunded the full amount |
| Capture fails | Intent is not `requires_capture` (you used automatic capture) |
| `amount_to_capture` rejected | Amount larger than the authorized amount |

Next: [Design topics](09-design-topics.md)
