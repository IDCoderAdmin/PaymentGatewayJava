# Lab 3 — Local webhooks with the Stripe CLI

## Goal

Stripe notifies your Spring Boot app when a payment succeeds or fails. Your handler **verifies the signature**, then prints the outcome. You will run the full local loop:

```text
Java app running
stripe listen forwarding to localhost:8080/webhook
create PaymentIntent
confirm with a test PaymentMethod
webhook log: Payment succeeded!
```

## Concept

The frontend is an untrusted reporter. The customer can close the tab after 3DS. Networks drop. Some payment methods settle later.

Stripe therefore **pushes** events to a webhook URL you control. Anyone on the internet can POST JSON to that URL, so you must prove the payload came from Stripe:

1. Stripe signs the raw body with your endpoint secret (`whsec_...`)
2. The signature arrives in the `Stripe-Signature` header
3. `Webhook.constructEvent(payload, sigHeader, secret)` verifies HMAC and timestamp
4. Only then do you trust `event.getType()`

Two secrets are easy to mix up:

| Value | Prefix | Purpose |
| --- | --- | --- |
| API secret key | `sk_test_` | Call Stripe APIs |
| Webhook signing secret | `whsec_` | Verify inbound events |

Using `sk_test_` as the webhook secret will fail verification. The session’s end-to-end notes had this bug in one draft; do not copy it.

Also: verification hashes the **exact bytes** Stripe sent. If a framework re-serializes JSON, the signature breaks. Read the body as `byte[]` or as the raw `String`.

Stripe retries when you return a non-2xx status. Return **400** for a bad signature (do not retry a forgery as if it were a server bug). Return **200** after you have accepted a genuine event, even if you ignore the event type.

The same event can arrive twice. Production handlers store `event.getId()` and skip duplicates. This lab logs that id so you can see it.

## Step 1 — Add the webhook controller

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
            return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                    .body("Webhook signature verification failed.");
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

Restart Spring Boot after adding the class.

## Step 2 — Start the Stripe CLI listener

New terminal:

```powershell
stripe listen --forward-to localhost:8080/webhook
```

The CLI prints something like:

```text
Ready! Your webhook signing secret is whsec_................................
```

Copy **that** value. It is generated for this CLI session / account pairing.

## Step 3 — Give the secret to Spring Boot

Stop the Spring Boot app. In the **same** terminal that will start it again:

**PowerShell:**

```powershell
$env:STRIPE_WEBHOOK_SECRET = "whsec_PASTE_FROM_CLI"
mvn spring-boot:run
```

**cmd:**

```bat
set STRIPE_WEBHOOK_SECRET=whsec_PASTE_FROM_CLI
mvn spring-boot:run
```

Keep `stripe listen` running in its own terminal.

## Step 4 — Create and confirm a payment

Terminal 3:

```powershell
curl.exe --location --request POST "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=order-2001"
```

Copy the PaymentIntent id from the Dashboard, or from Lab 1 style logging if you add it. The create API currently returns only `clientSecret`. The id is the part before `_secret_`:

```text
clientSecret = pi_ABC_secret_XYZ
PaymentIntent id = pi_ABC
```

Confirm success:

```powershell
stripe payment_intents confirm pi_REPLACE_ME --payment-method pm_card_visa
```

Watch two places:

1. Stripe CLI terminal — forwarded events
2. Spring Boot terminal — `Payment succeeded! event=evt_...`

## Step 5 — Simulate a failed payment

Create a new intent (`orderId=order-2002`), then:

```powershell
stripe payment_intents confirm pi_REPLACE_ME --payment-method pm_card_chargeDeclined
```

Spring Boot should print `Payment failed!`.

## Step 6 — Prove signature verification works

With the app still running, POST junk **without** a valid Stripe signature:

```powershell
curl.exe -i -X POST http://localhost:8080/webhook -H "Content-Type: application/json" -H "Stripe-Signature: t=1,v1=deadbeef" -d "{\"id\":\"evt_fake\"}"
```

Expected: HTTP 400 and `Webhook signature verification failed.`

## Expected result (happy path recap)

1. Java app is running with `STRIPE_SECRET_KEY` and `STRIPE_WEBHOOK_SECRET`
2. `stripe listen --forward-to localhost:8080/webhook` is running
3. Create API returns `clientSecret`
4. Confirm with `pm_card_visa`
5. Java log shows `Payment succeeded!`

## Checkpoint

- [ ] Listener is forwarding to `/webhook` (path must match `@RequestMapping`)
- [ ] Success and failure events both print
- [ ] Forged POST is rejected with 400
- [ ] You can explain why `sk_test_` cannot replace `whsec_`

**Stretch:** deserialize the PaymentIntent from the event and print `orderId` from metadata:

```java
PaymentIntent intent = (PaymentIntent) event.getDataObjectDeserializer()
        .getObject()
        .orElse(null);
```

If deserialization is empty (API version mismatch), fall back to `event.getDataObjectDeserializer().getRawJson()` or retrieve the intent by id from Stripe.

## Common mistakes

| Symptom | Fix |
| --- | --- |
| CLI shows 400 signature errors | Spring is using a different `whsec_` than the running `stripe listen` printed. Restart listen, copy the new secret, restart the app |
| CLI shows connection refused | Spring is not running, or the path is not `/webhook` |
| Events arrive but Java prints nothing | You are watching the wrong terminal, or the switch cases do not match `event.getType()` |
| `STRIPE_WEBHOOK_SECRET is not set` | Env var missing in the Spring terminal |
| Signature fails only sometimes | A filter modified the body; keep `@RequestBody byte[]` |

Next: [Lab 4 — Frontend confirmation](06-lab-04-frontend.md)
