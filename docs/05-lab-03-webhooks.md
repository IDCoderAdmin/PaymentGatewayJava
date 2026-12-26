# Lab 3 — Local webhooks

## Goal

Stripe notifies your app when a payment succeeds or fails. Your handler verifies the signature, then prints the result.

## Concept

The browser is not a reliable source of truth. Stripe **pushes** events to your webhook URL.

Anyone can POST to that URL, so you must verify the request:

1. Stripe signs the raw body with `whsec_...`
2. The signature is in the `Stripe-Signature` header
3. `Webhook.constructEvent(...)` checks the signature
4. Only then do you trust the event

| Secret | Purpose |
| --- | --- |
| `sk_test_...` | Call Stripe APIs |
| `whsec_...` | Verify incoming webhooks |

Read the body as raw bytes. If JSON is parsed and rewritten, verification fails.

Return **400** for a bad signature. Return **200** after you accept a real event.

## Step 1 — Webhook controller

In `labs/lab02-spring-boot`, create `src/main/java/com/example/stripe/StripeWebhookController.java`:

```java
package com.example.stripe;

import com.stripe.exception.SignatureVerificationException;
import com.stripe.model.Event;
import com.stripe.net.Webhook;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.nio.charset.StandardCharsets;

@RestController
@RequestMapping("/webhook")
public class StripeWebhookController {

    private final String endpointSecret;

    public StripeWebhookController(@Value("${stripe.webhook-secret}") String endpointSecret) {
        this.endpointSecret = endpointSecret;
    }

    @PostMapping
    public ResponseEntity<String> handleWebhook(
            @RequestBody byte[] rawBody,
            @RequestHeader("Stripe-Signature") String sigHeader) {

        if (endpointSecret == null || endpointSecret.isBlank()) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                    .body("STRIPE_WEBHOOK_SECRET is not set");
        }

        String payload = new String(rawBody, StandardCharsets.UTF_8);
        Event event;
        try {
            event = Webhook.constructEvent(payload, sigHeader, endpointSecret);
        } catch (SignatureVerificationException e) {
            return ResponseEntity.badRequest().body("Webhook signature verification failed.");
        }

        switch (event.getType()) {
            case "payment_intent.succeeded" ->
                    System.out.println("Payment succeeded! event=" + event.getId());
            case "payment_intent.payment_failed" ->
                    System.out.println("Payment failed! event=" + event.getId());
            default ->
                    System.out.println("Unhandled event type: " + event.getType());
        }

        return ResponseEntity.ok("");
    }
}
```

## Step 2 — Forward events with the CLI

```powershell
stripe listen --all-snapshot --forward-to localhost:8080/webhook
```

Copy the printed `whsec_...` value.

## Step 3 — Restart the app with the webhook secret

**PowerShell**

```powershell
$env:STRIPE_WEBHOOK_SECRET = "whsec_PASTE_FROM_CLI"
mvn spring-boot:run
```

Keep `stripe listen` running.

## Step 4 — Create and confirm a payment

```powershell
curl.exe -X POST "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=order-2001"
```

The PaymentIntent id is the part of `clientSecret` before `_secret_`.

```powershell
stripe payment_intents confirm pi_REPLACE_ME --payment-method pm_card_visa
```

Spring Boot should print `Payment succeeded!`.

## Step 5 — Failed payment

Create a new intent with `orderId=order-2002`, then confirm with `pm_card_chargeDeclined`. The log should show `Payment failed!`.

## Step 6 — Reject a fake webhook

```powershell
curl.exe -i -X POST http://localhost:8080/webhook -H "Content-Type: application/json" -H "Stripe-Signature: t=1,v1=deadbeef" -d "{\"id\":\"evt_fake\"}"
```

Expected: HTTP 400.

## Checkpoint

- [ ] Success and failure events both print
- [ ] A forged POST is rejected
- [ ] You can explain why `sk_test_` cannot replace `whsec_`

## Common mistakes

| Symptom | Fix |
| --- | --- |
| Signature error | Use the `whsec_` printed by the running `stripe listen` |
| Connection refused | Start Spring Boot on port 8080 |
| 404 | Forward to `/webhook` |

Next: [Lab 4 — Frontend](06-lab-04-frontend.md)
