# 01 — Payment gateway concepts

Read this before writing code. The labs will make more sense if you can explain each box in the flow.

## What a payment gateway is

A **payment gateway** authorizes and processes payments between a merchant (your application) and the customer’s bank or card issuer. It sits in the middle and handles sensitive financial data so your servers do not have to.

Typical operations:

| Operation | Meaning |
| --- | --- |
| **Authorization** | Ask the issuer: does this customer have funds / is this card valid? Funds may be held. |
| **Capture** | Move the authorized funds to the merchant. |
| **Sale / automatic capture** | Authorize and capture in one step. Common for digital goods and immediate checkout. |
| **Refund** | Return some or all of the captured funds to the customer. |
| **Void / cancel** | Release an authorization that you will not capture. |

Examples of gateways: **Stripe**, PayPal, Braintree, Razorpay, Paytm. They expose APIs and SDKs. Card brands and banks still do the actual money movement.

This lab uses **Stripe** because it has an official Java SDK, a PaymentIntent model that maps cleanly to modern checkout, and a CLI for local webhooks.

## Why your Java app should not touch card numbers

**PCI DSS** (Payment Card Industry Data Security Standard) is the rule set for storing or transmitting card data. If a raw PAN (card number) hits your server, your compliance scope explodes: encryption, audits, network segmentation, logging restrictions.

The safe pattern is **tokenization**:

1. The browser (or mobile SDK) talks to Stripe and receives a token / PaymentMethod id.
2. Your Java backend talks to Stripe with that token or with a PaymentIntent id.
3. Your database stores Stripe ids (`pi_...`, `cus_...`), amount, currency, and status — never the card number or CVC.

Stripe.js, Stripe Elements, and Checkout exist so card fields run in Stripe-controlled iframes.

## High-level payment flow in a Java application

```text
1. Initiation
   User clicks Pay. Frontend calls your Java API with order id / amount context.

2. PaymentIntent creation
   Java calls Stripe with the secret key. Stripe returns a PaymentIntent id
   and a client_secret.

3. Client-side confirmation
   Frontend uses Stripe.js and the client_secret to collect the card
   and confirm the payment. Card data goes to Stripe, not to Java.

4. Webhook / callback
   Stripe notifies Java asynchronously: succeeded, failed, requires action, etc.
   Java verifies the signature, then updates the order.

5. Fulfillment
   On verified success: mark order paid, reduce inventory, send email.

6. After payment
   Refunds, captures, disputes, subscriptions as the business needs.
```

```mermaid
sequenceDiagram
    participant User
    participant UI as Frontend
    participant API as Java / Spring Boot
    participant Stripe
    User->>UI: Click Pay
    UI->>API: POST /payments/create
    API->>Stripe: Create PaymentIntent (secret key)
    Stripe-->>API: id + client_secret
    API-->>UI: client_secret
    UI->>Stripe: Confirm payment (card via Stripe.js)
    Stripe-->>UI: requires_action or succeeded
    Stripe->>API: Webhook payment_intent.succeeded
    API->>API: Verify signature, update order
    UI->>User: Show receipt (after backend confirms)
```

## PaymentIntent — the object you will use all lab

A **PaymentIntent** tracks one payment from creation to completion. It exists because modern payments are not always “charge now and hope”:

- Banks may require **3D Secure** (OTP, bank app, biometric).
- The customer may retry with another card.
- You may authorize now and capture later.

Important fields:

| Field | Role |
| --- | --- |
| `id` (`pi_...`) | Your server-side handle. Store this on the order. |
| `client_secret` | Sent to the browser so Stripe.js can confirm **this** intent. Treat it as sensitive. |
| `amount` | Integer in the smallest currency unit. |
| `currency` | ISO code, lowercase in Stripe (`usd`, `inr`, `eur`). |
| `status` | Lifecycle state (see below). |
| `metadata` | Your order id and other non-sensitive labels. |

### Statuses you will actually see

| Status | Meaning | What you do |
| --- | --- | --- |
| `requires_payment_method` | No usable payment method yet, or last attempt failed | Ask the customer to enter a card |
| `requires_confirmation` | Method attached, not confirmed | Confirm |
| `requires_action` | Bank wants 3DS / extra auth | Let Stripe.js run the challenge |
| `processing` | Async method still settling | Wait for webhook |
| `succeeded` | Money captured (automatic capture) | Fulfill after webhook |
| `canceled` | Intent canceled | Do not fulfill |

**Design rule:** the browser can say “Stripe.js returned succeeded”, but inventory and “order paid” must follow a **verified webhook** (or a server-side retrieve of the PaymentIntent). Browsers can be closed, refreshed, or tampered with.

## Client secret vs secret key

- `sk_test_...` authenticates **your server** to Stripe. Full power. Server only.
- `client_secret` (`pi_..._secret_...`) authenticates **one PaymentIntent** on the client. It can complete that payment; it cannot list customers or issue refunds.
- `pk_test_...` identifies your Stripe account in the browser. It cannot create charges by itself.

Never log `client_secret`. Never put it in a URL query string.

## Webhooks — why polling is not enough

After confirmation, several things can still happen later:

- 3DS completes after the customer returns from the bank
- An async method (some bank debits) succeeds minutes later
- A payment fails after the UI already moved on
- A refund or dispute is opened days later

Stripe **pushes** an Event JSON to your HTTPS endpoint. Your handler must:

1. Read the **raw** request body
2. Verify `Stripe-Signature` with the endpoint signing secret (`whsec_...`)
3. Return `2xx` quickly
4. Process the event **idempotently** (Stripe may deliver the same event more than once)

Local development uses the Stripe CLI:

```text
stripe listen --forward-to localhost:8080/webhook
```

The CLI prints a `whsec_...` that is **different** from the Dashboard production secret.

## Idempotency — retries must not double-charge

Networks fail after Stripe created the PaymentIntent but before your server saw the response. The user double-clicks Pay. A load balancer retries.

An **idempotency key** tells Stripe: “if you already did this exact POST, return the original result.”

- One key per **logical** payment attempt (usually your order id or checkout session id)
- Store the key with the order so retries reuse it
- Do not reuse a key for a different amount or a different order
- Stripe v1 keys expire after about 24 hours

## Amounts and currency

Stripe amounts are integers:

| Display | `amount` | `currency` |
| --- | --- | --- |
| $20.00 | `2000` | `usd` |
| ₹499.00 | `49900` | `inr` |
| ¥2000 | `2000` | `jpy` (zero-decimal currency) |

Always persist **both** amount and currency on the order. Never use floating-point money in Java (`double`). Use `long` minor units or `BigDecimal` with an explicit scale.

## Auth vs capture (why hotels care)

Default PaymentIntents use **automatic capture**: success means funds are captured.

For a hold (hotel, car rental, “ship later”):

1. Create the intent with `capture_method=manual`
2. Customer authenticates; status becomes `requires_capture`
3. Later you capture the final amount (full or partial)
4. If the stay is canceled, you cancel the intent and the hold drops

Lab 6 practices this.

## Where this lab stops, and what comes next

This lab is **gateway integration**: create intent, confirm, webhook, refund/capture.

A full e-commerce design also adds order services, inventory, Kafka, notifications, and reconciliation jobs. Practice those after you can complete Labs 1–4 without help.

## Check your understanding

Answer these in your own words before Lab 1:

1. Why does the backend create the PaymentIntent instead of the browser?
2. What is the difference between `sk_test_`, `pk_test_`, and `client_secret`?
3. Why is webhook signature verification mandatory?
4. Why is `2000` the correct amount for twenty dollars?

Next: [02 — Prerequisites and setup](02-prerequisites-and-setup.md)
