# 10 — Interview questions

Answer out loud, then check the notes.

## 1. How do you avoid duplicate charges?

Send an idempotency key with create, confirm, refund, and capture. Save the key on the order before calling Stripe. Retry with the same key. Also skip duplicate webhook event ids.

## 2. How do you secure webhooks?

Verify `Stripe-Signature` against the raw body and `whsec_...`. Reject bad signatures with 400. Return 200 quickly. Deduplicate event ids. Use HTTPS in production.

## 3. How do you handle fraud?

Start with Stripe Radar. Send useful metadata. Require 3D Secure for medium risk. Review unclear payments. Still verify webhooks.

## 4. How do you handle multiple currencies?

Create the PaymentIntent in the displayed currency. Store amount and currency. Keep money in integer minor units.

## 5. How do refunds and partial captures work?

Refund with `Refund.create`, optionally for a smaller amount. For a hold, create the intent with manual capture, then capture the final amount later.

## 6. How do subscriptions work?

Use Customer, Price, and Subscription. Change access from invoice webhooks. Use proration when the plan changes mid-cycle.

## 7. How do you stay PCI compliant?

Never store card numbers or CVC. Collect cards with Stripe.js. Store Stripe customer and payment method ids if you need repeat charges.

## 8. How do you scale for a sale event?

Keep APIs stateless, make retries idempotent, queue fulfillment, rate-limit create calls, and reconcile stuck orders.

## 9. How do you handle disputes?

Listen for `charge.dispute.created`, gather evidence, and submit it before the deadline.

## 10. Why is the browser success callback not enough?

The tab can close, the client can lie, and some payments finish later. Only the server should mark the order paid after verifying Stripe.

Next: [Troubleshooting](11-troubleshooting.md)
