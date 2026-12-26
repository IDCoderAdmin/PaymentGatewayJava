# Lab 6 — Idempotency, refunds, and capture

## Goal

Practice retries, refunds, and authorize-then-capture.

## 1. Idempotency

A retry must not create a second payment. Send the same idempotency key for the same order.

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
        PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
                .setAmount(2000L)
                .setCurrency("usd")
                .putMetadata("orderId", orderId)
                .build();

        RequestOptions options = RequestOptions.builder()
                .setIdempotencyKey("create-intent-" + orderId)
                .build();

        PaymentIntent first = PaymentIntent.create(params, options);
        PaymentIntent retry = PaymentIntent.create(params, options);

        System.out.println(first.getId());
        System.out.println(retry.getId());
    }
}
```

Both calls print the same `pi_...` id. If you change the amount and reuse the key, Stripe rejects the call.

Webhook handling needs its own idempotency: store `event.getId()` and skip repeats.

## 2. Refunds

Confirm a payment first. Then refund part of it:

```java
import com.stripe.model.Refund;
import com.stripe.net.RequestOptions;
import com.stripe.param.RefundCreateParams;

RefundCreateParams params = RefundCreateParams.builder()
        .setPaymentIntent("pi_REPLACE_ME")
        .setAmount(1000L)
        .build();

Refund refund = Refund.create(
        params,
        RequestOptions.builder().setIdempotencyKey("refund-order-6001").build());
```

Omit `setAmount` to refund the remaining captured amount. Update order status from the refund result or from a refund webhook.

## 3. Manual capture

Use automatic capture when you deliver immediately. Use manual capture when the final amount is known later, such as a hotel stay.

```java
PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
        .setAmount(2000L)
        .setCurrency("usd")
        .setCaptureMethod(PaymentIntentCreateParams.CaptureMethod.MANUAL)
        .build();
PaymentIntent intent = PaymentIntent.create(params);
```

Confirm with `pm_card_visa`. Status becomes `requires_capture`.

Capture `$15.00`:

```java
PaymentIntent intent = PaymentIntent.retrieve("pi_REPLACE_ME");
PaymentIntent captured = intent.capture(
        PaymentIntentCaptureParams.builder().setAmountToCapture(1500L).build());
```

Cancel a hold you will not capture:

```java
PaymentIntent.retrieve("pi_REPLACE_ME").cancel();
```

Holds expire, often in about 7 days. Capture before expiry.

## 4. Save a card for later

Do not store card numbers. Create a Customer and a SetupIntent, then store the PaymentMethod id.

```java
SetupIntent setupIntent = SetupIntent.create(
        SetupIntentCreateParams.builder()
                .setCustomer("cus_REPLACE_ME")
                .addPaymentMethodType("card")
                .build());
```

The browser confirms the SetupIntent with its client secret.

## Checkpoint

- [ ] The same idempotency key returns one PaymentIntent id
- [ ] A partial refund succeeds
- [ ] A manual-capture payment stays in `requires_capture` until capture

Next: [Design topics](09-design-topics.md)
