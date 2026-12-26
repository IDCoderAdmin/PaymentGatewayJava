# 01 — Concepts

## Payment gateway

A **payment gateway** sits between your application and the customer’s bank. It authorizes the card, captures funds, and can refund them later. Stripe, PayPal, and Razorpay are examples.

This lab uses Stripe because it has an official Java SDK, a clear payment object, and a CLI for local testing.

| Operation | Meaning |
| --- | --- |
| Authorize | Check that the card can pay. Funds may be held. |
| Capture | Move the held funds to the merchant. |
| Automatic capture | Authorize and capture in one step. Default for checkout. |
| Refund | Return some or all of the captured money. |
| Cancel | Release a hold you will not capture. |

## Keep card numbers off your server

**PCI DSS** is the security standard for card data. If a card number reaches your Java server, your compliance work grows quickly.

The safe pattern is **tokenization**:

1. The browser talks to Stripe and collects the card.
2. Your Java server talks to Stripe with API keys and payment ids.
3. Your database stores ids such as `pi_...`, plus amount, currency, and status.

Stripe.js and the **Payment Element** keep card fields inside Stripe-controlled UI.

## Payment flow

```text
1. User clicks Pay. The browser calls your Java API.
2. Java creates a PaymentIntent and returns a client secret.
3. The browser confirms the payment with Stripe.js.
4. Stripe sends a webhook to Java with the final result.
5. Java verifies the webhook and updates the order.
```

```mermaid
sequenceDiagram
    participant User
    participant UI as Browser
    participant API as Spring Boot
    participant Stripe
    User->>UI: Click Pay
    UI->>API: POST /payments/create
    API->>Stripe: Create PaymentIntent
    Stripe-->>API: id + client_secret
    API-->>UI: clientSecret
    UI->>Stripe: Confirm with Payment Element
    Stripe->>API: Webhook payment_intent.succeeded
    API->>API: Verify signature, update order
    UI->>API: Read order status
    UI->>User: Show receipt
```

## PaymentIntent

A **PaymentIntent** tracks one payment from start to finish. It can wait for a card, ask the bank for extra authentication, succeed, or fail.

| Field | Role |
| --- | --- |
| `id` (`pi_...`) | Store this on the order. |
| `client_secret` | Give this to the browser so it can confirm this payment. |
| `amount` | Integer in the smallest currency unit. |
| `currency` | Lowercase code such as `usd` or `inr`. |
| `status` | Current state of the payment. |
| `metadata` | Your labels, such as `orderId`. Do not put secrets here. |

| Status | Meaning |
| --- | --- |
| `requires_payment_method` | Waiting for a card, or the last attempt failed. |
| `requires_action` | The bank wants 3D Secure. |
| `processing` | The payment is still settling. |
| `requires_capture` | Authorized, not captured yet. |
| `succeeded` | Payment completed. |
| `canceled` | Payment canceled. |

The browser can report success, but the order is paid only after your server verifies Stripe.

## Keys

- `sk_test_...` — server secret. Full API access.
- `pk_test_...` — browser key. Identifies your account.
- `client_secret` — confirms one PaymentIntent.
- `whsec_...` — verifies that a webhook came from Stripe.

## Webhooks

Some results arrive after the browser has moved on: 3D Secure, slow bank methods, refunds, disputes. Stripe **pushes** those events to your HTTPS endpoint.

Your handler must:

1. Read the raw request body
2. Verify the `Stripe-Signature` header with `whsec_...`
3. Return `200` quickly
4. Ignore duplicate event ids

On localhost, the Stripe CLI forwards events:

```text
stripe listen --all-snapshot --forward-to localhost:8080/webhook
```

The CLI signing secret is different from the Dashboard production secret.

## Idempotency

A timeout or double-click can retry the same create call. An **idempotency key** tells Stripe to return the first result instead of creating a second payment. Use one key per order, and reuse that same key on retry.

## Amounts

| Display | `amount` | `currency` |
| --- | --- | --- |
| $20.00 | `2000` | `usd` |
| ₹499.00 | `49900` | `inr` |
| ¥2000 | `2000` | `jpy` |

Store amount and currency together. In Java, use `long` minor units. Do not use `double` for money.

## Check your understanding

1. Why does the server create the PaymentIntent?
2. How are `sk_test_`, `pk_test_`, and `client_secret` different?
3. Why must a webhook signature be verified?
4. Why is `2000` the amount for twenty dollars?

Next: [Setup](02-prerequisites-and-setup.md)
