# 09 — Design topics

Read this after the labs.

## Secure integration

- Use the official Stripe Java SDK.
- Keep secrets in environment variables or a vault.
- Use HTTPS.
- Collect cards with Stripe.js so card numbers never hit your server.
- Verify webhook signatures.
- Use idempotency keys on create, refund, and capture.
- Log payment ids, not secrets or card data.

## Fraud checks

Stripe **Radar** scores payments. You can send extra context such as order metadata and a Radar session from the browser.

A simple policy:

| Risk | Action |
| --- | --- |
| High | Block |
| Medium | Require 3D Secure or review |
| Normal | Allow |

3D Secure asks the cardholder to confirm the payment with the bank.

## Multi-currency

Create the PaymentIntent in the currency you showed the customer. Store amount and currency. Prefer fixed regional prices over live conversion on every page view.

## Subscriptions

Create a Customer, a Price, and a Subscription. Grant access when `invoice.paid` arrives. Remove access after failed payment or cancellation.

Proration credits unused time when a customer changes plan mid-cycle.

## Scale

Payment spikes usually break fulfillment first. Keep webhook handlers short, queue email and inventory work, and run a reconciliation job for orders that stay unpaid after Stripe shows success.

## Disputes

When `charge.dispute.created` arrives, pause fulfillment if needed, collect evidence, and submit it before the deadline.

## What to store

Order id, amount, currency, PaymentIntent id, status, idempotency key, timestamps, and processed webhook ids.

## Review questions

1. What is the source of truth for “paid”?
2. What if the webhook arrives twice?
3. What if Stripe shows success but your order is still unpaid?

Next: [Interview questions](10-interview-questions.md)
