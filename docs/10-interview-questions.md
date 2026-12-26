# 10 — Interview questions

Practice answering out loud. Then check the notes. These match the advanced questions from the payment-gateway session.

## 1. How would you handle idempotency to avoid duplicate charges?

**Answer sketch**

Retries and double-clicks are expected. Give Stripe an `Idempotency-Key` on create/confirm/refund/capture. Persist that key with the order **before** the call. On timeout, retry with the **same** key. Stripe returns the original PaymentIntent instead of creating another.

Also make the webhook handler idempotent with `event.id`, because delivery retries are a separate problem.

Do not generate a new UUID on every HTTP retry of the same checkout. That defeats the key.

## 2. How do you design secure webhook handling?

**Answer sketch**

- Public HTTPS endpoint
- Verify `Stripe-Signature` with `whsec_...` against the **raw** body
- Reject bad signatures with 400
- Return 200 quickly; enqueue heavy work
- Deduplicate `event.id`
- Do not trust event JSON that failed verification
- Separate CLI signing secret (dev) from Dashboard secret (prod)
- Subscribe only to events you handle

## 3. How would you implement fraud detection?

**Answer sketch**

Start with the gateway’s engine (Stripe Radar). Send device/Radar session, metadata, and customer context. Use rules for velocity, BIN, and amount. Require 3DS on elevated risk. Review ambiguous payments. Log risk outcomes for disputes. Add a specialist vendor only if the vertical needs it. Never skip webhook verification because Radar “already checked”.

## 4. How would you handle multi-currency payments?

**Answer sketch**

Create the PaymentIntent in the currency you showed the customer. Amounts in minor units. Persist amount + currency. Display with regional prices or a controlled FX source. Record Stripe’s settlement conversion for accounting. Test with more than one currency in test mode.

## 5. How do you manage refunds and partial captures?

**Answer sketch**

Refunds: `Refund.create` against the PaymentIntent, optional partial `amount`, idempotency key per return request, order state follows refund webhooks.

Partial capture: create with `capture_method=manual`, confirm to `requires_capture`, later `capture` with `amount_to_capture` for the final bill, cancel if the booking dies.

## 6. How would you implement subscription billing with proration?

**Answer sketch**

Stripe Billing: Customer, Price, Subscription. Set proration behavior on plan change. Entitlements change on `invoice.paid` / failure / cancellation webhooks. Server computes access; client only displays it.

## 7. How do you handle PCI compliance and card storage?

**Answer sketch**

Do not store PAN or CVC. Collect cards with Stripe.js / Elements / Checkout. Store Stripe Customer and PaymentMethod ids if you need repeat charges. Use SetupIntents to save a card without charging it. Reduce PCI scope to SAQ A when the gateway hosts the card fields.

## 8. How would you scale payment processing for a sale event?

**Answer sketch**

Stateless API nodes, idempotent creates, thin webhooks, queue for fulfillment, rate limits, timeouts, reconciliation job, dashboards for webhook failures. Stripe can take the payment spike; your inventory and email systems usually cannot unless they are async.

## 9. How do you manage disputes?

**Answer sketch**

Webhook on `charge.dispute.created`, gather evidence, submit before the deadline, account for the debit in the ledger, feed the outcome into fraud rules.

## 10. Why is the browser success callback not enough?

**Answer sketch**

The tab can close during 3DS. The client can lie. Async methods finish later. Only your server, after verifying Stripe, should mark the order paid.

## 11. What do you store in your database?

**Answer sketch**

Order id, user id, amount, currency, PaymentIntent id, status, idempotency key, timestamps, processed webhook ids. Not card numbers, not `sk_`, not webhook secrets, not client secrets in logs.

## 12. Walk through a failed 3DS payment

**Answer sketch**

Intent created → customer confirms → status `requires_action` → challenge fails or is abandoned → status `requires_payment_method` → webhook `payment_intent.payment_failed` (or the intent simply never succeeds) → order stays unpaid → customer may retry with another card on the **same** intent.

## Self-check

If you can whiteboard the sequence diagram from [01 — Concepts](01-concepts.md) and answer questions 1, 2, and 10 without notes, you are ready to demo the lab.

Next: [Troubleshooting](11-troubleshooting.md)
