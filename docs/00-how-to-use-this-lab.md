# How to use this lab

This lab is written so you can practice **payment gateway integration in Java** without the original classroom recording. Read a concept section, then type the code yourself. Copy-paste is allowed after you understand the step, but typing the first PaymentIntent and the first webhook handler is worth it.

## Who this is for

- Java developers learning system design for payments
- Anyone who needs a local Stripe + Spring Boot practice loop
- Interview preparation for idempotency, webhooks, PCI, and refunds

You should already be comfortable with:

- Java classes, Maven `pom.xml`, and running a JAR
- HTTP POST/GET and JSON
- Environment variables on your OS

You do **not** need prior Stripe experience.

## How each lab document is organized

1. **Goal** — what “done” looks like
2. **Concept** — the design idea behind the step
3. **Steps** — commands and files to create
4. **Expected result** — what you should see
5. **Checkpoint** — questions or a small extra task
6. **Common mistakes** — traps from real integrations

## Working style

Create a `labs` folder as you go. Keep each lab in its own directory so Lab 1 stays runnable after you start Lab 2.

```text
PaymentGatewayJava/
  labs/
    lab01-plain-java/
    lab02-spring-boot/
    lab04-frontend/
```

Use **test mode**. In the Stripe Dashboard the mode toggle must say Test.

## What “success” means

You can demo this sequence without looking at notes:

1. Java creates a PaymentIntent for `2000` USD cents.
2. You confirm it with Stripe test card `4242 4242 4242 4242` (or `pm_card_visa` from the CLI).
3. Your webhook prints `Payment succeeded!` after signature verification.
4. A declined test card produces `Payment failed!`.
5. You can explain why the backend, not the browser, is the source of truth.

## Secrets

When a document shows `sk_test_...`, `pk_test_...`, or `whsec_...`, substitute **your** values.

| Secret | Where it is used | Safe to put in frontend? |
| --- | --- | --- |
| Publishable key `pk_test_...` | Stripe.js / React | Yes |
| Secret key `sk_test_...` | Java server only | **No** |
| Webhook signing secret `whsec_...` | Java webhook verifier only | **No** |

If you accidentally paste a secret key into a `.java` file, remove it before any commit.

## Next

Read [01 — Concepts](01-concepts.md), then complete [02 — Prerequisites and setup](02-prerequisites-and-setup.md).
