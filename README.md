# Payment Gateway Integration with Java

A hands-on lab for accepting online payments in a Java application using **Stripe**. You will create a payment on the server, collect the card in the browser, and confirm the result with a **webhook**.

Follow the documents in order. Each lab has a short concept, the steps, and a checkpoint.

> Use **Stripe test mode** only. Never commit API keys or webhook secrets.

## What you will build

```text
Browser  →  Java API     →  Stripe     create PaymentIntent
Browser  →  Stripe.js    →  Stripe     customer enters card
Stripe   →  Java webhook →  your app   mark order paid or failed
```

You will also practice idempotency, refunds, manual capture, and 3D Secure.

## Lab path

| Step | Document | Outcome |
| --- | --- | --- |
| 0 | [How to use this lab](docs/00-how-to-use-this-lab.md) | Rules and success criteria |
| 1 | [Concepts](docs/01-concepts.md) | Gateways, PaymentIntents, PCI, webhooks |
| 2 | [Setup](docs/02-prerequisites-and-setup.md) | Java, Maven, Stripe keys, Stripe CLI |
| 3 | [Lab 1 — Plain Java](docs/03-lab-01-plain-java.md) | Create a PaymentIntent from `main()` |
| 4 | [Lab 2 — Spring Boot API](docs/04-lab-02-spring-boot.md) | `POST /payments/create` returns `clientSecret` |
| 5 | [Lab 3 — Webhooks](docs/05-lab-03-webhooks.md) | Verify Stripe events locally |
| 6 | [Lab 4 — Frontend](docs/06-lab-04-frontend.md) | Collect the card with the Payment Element |
| 7 | [Lab 5 — Fulfillment](docs/07-lab-05-production-and-fulfillment.md) | Mark the order paid only after a verified webhook |
| 8 | [Lab 6 — Money operations](docs/08-lab-06-idempotency-refunds-capture.md) | Retries, refunds, authorize-then-capture |
| 9 | [Design topics](docs/09-design-topics.md) | Fraud, currency, subscriptions, scale, disputes |
| 10 | [Interview questions](docs/10-interview-questions.md) | Short answers to common design questions |
| 11 | [Troubleshooting](docs/11-troubleshooting.md) | Fixes for common failures |
| 12 | [Checklist](docs/12-lab-checklist.md) | Demo script for the full lab |

## Stack

| Piece | Version |
| --- | --- |
| Java | 17 or later |
| Maven | 3.6.3 or later |
| Spring Boot | 4.2.1 |
| Stripe Java SDK | 35.0.0 |
| Frontend | Stripe.js Payment Element |
| Local webhooks | Stripe CLI |

## Safety rules

1. Stay in Stripe **Test mode**.
2. Keep secret keys in environment variables.
3. Send only the publishable key (`pk_test_...`) to the browser.
4. Never send card numbers to your Java server.
5. Treat a browser success message as a hint. Fulfill the order after a verified webhook.
6. Amounts are integers in the smallest currency unit (`2000` = `$20.00`).

## Quick start after setup

```powershell
cd labs\lab01-plain-java
mvn -q compile exec:java

cd ..\lab02-spring-boot
mvn spring-boot:run

# another terminal
stripe listen --all-snapshot --forward-to localhost:8080/webhook
```

Create the `labs` folders as you follow Labs 1–4. Each document includes the files to type.

## Layout

```text
PaymentGatewayJava/
  README.md
  docs/
  labs/
    lab01-plain-java/
    lab02-spring-boot/
    lab04-frontend/
```

This repository does not include Stripe keys. Use keys from your own Stripe account.
