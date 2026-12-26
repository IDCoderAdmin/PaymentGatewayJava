# Payment Gateway Integration with Java (Stripe)

Hands-on lab for integrating a **payment gateway** into a Java application. You will create payments with the Stripe Java SDK, expose them through Spring Boot, confirm them from a client, and process **webhooks** so your backend learns the true payment outcome.

This repository is a **practice lab**. Follow the documents in order. Each lab has a goal, conceptual notes, exact steps, expected results, and a checkpoint.

> Use **Stripe test mode only**. Never commit secret keys, webhook secrets, or live card data.

## What you will build

By the end of the lab you will have practiced this flow:

```text
Customer / UI  →  Java backend  →  Stripe (create PaymentIntent)
Customer / UI  →  Stripe.js     →  confirm card payment
Stripe         →  Java webhook  →  mark order paid / failed
```

You will also practice production concerns that show up in design interviews: **idempotency**, **webhook signature verification**, **refunds**, **manual capture**, **3D Secure**, and **PCI-safe tokenization**.

## Lab path

| Step | Document | Outcome |
| --- | --- | --- |
| 0 | [How to use this lab](docs/00-how-to-use-this-lab.md) | Know the rules, time box, and success criteria |
| 1 | [Concepts](docs/01-concepts.md) | Understand gateways, PaymentIntents, PCI, and webhooks |
| 2 | [Prerequisites and setup](docs/02-prerequisites-and-setup.md) | Java, Maven, Stripe test keys, Stripe CLI |
| 3 | [Lab 1 — Plain Java PaymentIntent](docs/03-lab-01-plain-java.md) | Create a PaymentIntent from a `main()` method |
| 4 | [Lab 2 — Spring Boot payment API](docs/04-lab-02-spring-boot.md) | `POST /payments/create` returns a `clientSecret` |
| 5 | [Lab 3 — Local webhooks](docs/05-lab-03-webhooks.md) | Stripe CLI forwards events; Java verifies signatures |
| 6 | [Lab 4 — Frontend confirmation](docs/06-lab-04-frontend.md) | Browser collects the card; card data never hits Java |
| 7 | [Lab 5 — Production webhooks and fulfillment](docs/07-lab-05-production-and-fulfillment.md) | Register a live endpoint and fulfill only after webhook success |
| 8 | [Lab 6 — Idempotency, refunds, capture](docs/08-lab-06-idempotency-refunds-capture.md) | Safe retries, partial refunds, hotel-style holds |
| 9 | [Design topics](docs/09-design-topics.md) | Fraud, multi-currency, subscriptions, scaling, disputes |
| 10 | [Interview questions](docs/10-interview-questions.md) | Practice the advanced questions from the session |
| 11 | [Troubleshooting](docs/11-troubleshooting.md) | Fix the failures you are most likely to hit |
| 12 | [Checklist](docs/12-lab-checklist.md) | Confirm you can demo the full lab |

## Suggested time

- Concepts + setup: 45–60 minutes
- Labs 1–3 (core backend): 2–3 hours
- Lab 4 (frontend): 1 hour
- Labs 5–6 + design reading: 1.5–2 hours

## Stack used in this lab

| Piece | Version / choice | Why |
| --- | --- | --- |
| Java | 17 or later | Matches the session and current Spring Boot |
| Build | Maven 3.6.3+ (`mvn` or `mvnd`) | Session used Maven / Maven Daemon |
| Spring Boot | 4.2.1 | Current stable line; Java 17+ |
| Stripe Java SDK | 35.0.0 | Current stable `stripe-java` |
| Gateway | Stripe test mode | Official Java SDK, PaymentIntents, webhooks |
| Local webhooks | Stripe CLI | Forwards Stripe events to `localhost` |

The original classroom notes used Spring Boot 3.2.0 and `stripe-java` 26.2.0. The **flow is the same**. This lab pins current versions so a new machine can resolve dependencies cleanly.

## Safety rules for every lab

1. Stay in **Test mode** in the Stripe Dashboard.
2. Put secrets in **environment variables**, never in source code.
3. Send only the **publishable key** (`pk_test_...`) to the browser.
4. Never send raw card numbers to your Java server.
5. Treat a browser “success” message as a hint. Fulfill the order only after a **verified webhook**.
6. Amounts are in the **smallest currency unit** (`2000` = `$20.00` USD).

## Quick start (after setup)

```powershell
# Lab 1
cd labs\lab01-plain-java
mvn -q compile exec:java

# Lab 2 + 3
cd ..\lab02-spring-boot
mvn spring-boot:run
# in another terminal:
stripe listen --forward-to localhost:8080/webhook
```

Create those folders as you follow Labs 1–3. The documents contain every file you need to type.

## Repository layout you will create while practicing

```text
PaymentGatewayJava/
  README.md
  docs/                  ← start here
  labs/
    lab01-plain-java/
    lab02-spring-boot/
    lab04-frontend/      ← optional HTML or React client
```

## License and keys

Stripe test keys belong to **your** Stripe account. This repo does not ship keys. If a key ever lands in git history, rotate it in the Stripe Dashboard immediately.
