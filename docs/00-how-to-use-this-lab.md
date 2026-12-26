# How to use this lab

Read the short concept, then type the code. Each lab builds on the previous one.

## Who this is for

Java developers who want to practice payment integration with Spring Boot and Stripe. You should know Java, Maven, HTTP, and environment variables. Stripe experience is not required.

## How each lab is organized

1. **Goal** — what done looks like
2. **Concept** — the idea behind the step
3. **Steps** — files and commands
4. **Expected result** — what you should see
5. **Checkpoint** — confirm you can repeat it

## Working style

Keep each lab in its own folder:

```text
PaymentGatewayJava/
  labs/
    lab01-plain-java/
    lab02-spring-boot/
    lab04-frontend/
```

Stay in Stripe **Test mode**.

## Success looks like this

1. Java creates a PaymentIntent for `2000` USD cents.
2. You pay with test card `4242 4242 4242 4242`.
3. The webhook prints `Payment succeeded!` after signature verification.
4. A declined card produces `Payment failed!`.
5. You can explain why the backend, not the browser, decides that an order is paid.

## Secrets

Replace `sk_test_...`, `pk_test_...`, and `whsec_...` with your own values.

| Value | Used by | Safe in the browser? |
| --- | --- | --- |
| Publishable key `pk_test_...` | Stripe.js | Yes |
| Secret key `sk_test_...` | Java server | No |
| Webhook secret `whsec_...` | Java webhook handler | No |

## Next

Read [Concepts](01-concepts.md), then complete [Setup](02-prerequisites-and-setup.md).
