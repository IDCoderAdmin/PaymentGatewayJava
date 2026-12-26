# 09 — Design topics for payment gateway integration

These notes expand the session’s design guidance and advanced questions. Use them after the labs, or while preparing a design interview.

## Secure integration checklist

| Practice | Why |
| --- | --- |
| Official SDK (`stripe-java`) | Handles auth, retries, and API versioning better than hand-rolled HTTP |
| Secrets in environment / vault | Source control leaks are common and expensive |
| HTTPS everywhere | Tokens and client secrets must not travel in clear text |
| Tokenization / Elements | Keeps PAN off your servers (PCI scope) |
| Webhook signatures | Stops forged “payment succeeded” calls |
| Idempotency keys | Stops double charges on retry |
| Input validation | Amount, currency, order ownership |
| Least data in logs | Log `pi_` ids and order ids, never secrets or card data |
| Pin / record API version | Gateway upgrades should not surprise production |

HTTP mapping used in payment APIs:

- `POST` create intent, refund, capture, subscription
- `GET` retrieve status for polling
- `PATCH`/`POST` update an open intent (for example amount change before confirm)
- `DELETE`/`POST cancel` cancel an uncaptured intent or a subscription

Return useful HTTP statuses: `400` validation, `402` when you choose to surface payment required, `409` conflict on illegal state transitions.

## Fraud detection and risk (Stripe Radar)

Stripe **Radar** scores payments with network-wide signals. You improve it by sending more context and by writing rules.

Signals worth collecting:

- Radar session / device signals from Stripe.js
- IP and coarse geolocation
- Card BIN, issuing country, prepaid vs credit
- Billing vs shipping mismatch
- Velocity: many attempts, many cards, many accounts
- Account age and past chargebacks
- Order metadata: `orderId`, product category, risk tier — never raw PII you do not need

Attach metadata and, when you collect it, the Radar session on PaymentIntent create:

```java
PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
        .setAmount(2000L)
        .setCurrency("usd")
        .putMetadata("order_id", orderId)
        .putMetadata("risk_tier", "standard")
        .setRadarOptions(
                PaymentIntentCreateParams.RadarOptions.builder()
                        .setSession(radarSessionId)
                        .build())
        .build();
```

Operational pattern:

1. Prefer Radar defaults first
2. Add rules (block / review / request 3DS) and **backtest** before blocking live traffic
3. Send mid-risk payments through 3D Secure
4. Put ambiguous payments in a review queue
5. Feed confirmed fraud and chargebacks back into the system
6. High-risk verticals sometimes add a vendor such as Sift; treat that score as another input, not a replacement for webhooks and idempotency

Example decision sketch:

| Radar level | Extra signal | Action |
| --- | --- | --- |
| highest | any | Block |
| elevated | high third-party score | Review + require 3DS |
| elevated | low third-party score | Require 3DS, then allow |
| normal | any | Allow |

3DS is Strong Customer Authentication: the bank challenges the cardholder. If the challenge fails, the intent returns to `requires_payment_method`.

## Multi-currency

Each PaymentIntent has **one** currency. Charge the customer in the currency you displayed.

```java
PaymentIntentCreateParams.builder()
        .setAmount(5000L)   // 50.00 in that currency's minor unit
        .setCurrency("eur")
        .build();
```

Accounting notes:

- Store original amount **and** currency on the order
- If you settle in another currency, Stripe conversion appears on the Balance Transaction (`exchange_rate`, fees)
- Prefer regional price lists (`€50` / `$55`) over live FX on every page view — fewer rounding disputes
- Zero-decimal currencies (JPY) do not use cents
- Webhook handlers must persist `paymentIntent.getCurrency()` with the amount

Do not convert with `double` and hope. If you must convert, use a named rate source, integer minor units, and a documented rounding mode.

## Subscriptions and proration

Recurring billing uses Customer + Price + Subscription:

```java
SubscriptionCreateParams params = SubscriptionCreateParams.builder()
        .setCustomer("cus_REPLACE")
        .addItem(SubscriptionCreateParams.Item.builder()
                .setPrice("price_REPLACE")
                .build())
        .setProrationBehavior(SubscriptionCreateParams.ProrationBehavior.CREATE_PRORATIONS)
        .build();
Subscription subscription = Subscription.create(params);
```

Webhook-driven access:

- `invoice.paid` → grant or extend entitlement
- `invoice.payment_failed` → retry messaging, then revoke after grace period
- `customer.subscription.deleted` → remove access

Proration credits unused time when a customer upgrades mid-cycle. Compute entitlements on the server; do not trust the browser to say “I am on Pro”.

## Scaling payment traffic

Black Friday fails in the **fulfillment** path more often than in Stripe’s create call.

- Keep webhook handlers thin; enqueue work
- Make create and webhook paths idempotent
- Rate-limit your own `/payments/create` per user
- Use a queue (Kafka, RabbitMQ, or even a DB outbox) between “paid” and “ship / email / inventory”
- Reconcile: a cron job retrieves intents that stayed `processing` or orders that stayed `CREATED` after the customer paid
- Monitor Dashboard + your own metrics: create latency, webhook 4xx/5xx, time-to-fulfill

The session’s end-to-end payment architecture places Kafka after the webhook for exactly this reason. Complete this lab first; add the broker when the synchronous path is correct.

## Disputes and chargebacks

A dispute means the cardholder’s bank pulled the payment back for investigation.

1. Listen for `charge.dispute.created`
2. Freeze fulfillment if the goods have not shipped
3. Collect evidence: receipt, delivery proof, customer communication, refund policy
4. Submit evidence through the API or Dashboard before the deadline
5. Listen for `charge.dispute.closed` and update ledger + fraud features

```java
if ("charge.dispute.created".equals(event.getType())) {
    Dispute dispute = (Dispute) event.getDataObjectDeserializer()
            .getObject()
            .orElseThrow();
    // persist dispute.getId(), notify ops, gather evidence
}
```

## Audit trail and PCI logging

Store for each attempt:

- internal order id
- PaymentIntent id
- amount + currency
- status transitions with timestamps
- webhook event ids
- Radar risk level when available

Log with SLF4J. Redact secrets. Ship logs to a searchable stack if you operate at scale. Auditors care that you can reconstruct **who paid what, when, and what you did next**.

## Real-world scenarios from the session

| Scenario | Integration sketch |
| --- | --- |
| Cart checkout | Server prices the cart, creates one intent, clears cart only after webhook success |
| Subscription SaaS | Create customer + subscription; grant access on `invoice.paid` |
| International 3DS | Elements handles `requires_action`; server waits for webhook |
| Returns | Partial `Refund` + `refund` webhook updates order |
| Multi-currency storefront | Detect currency, create intent in that currency, store both |
| High-traffic fraud | Radar + 3DS rules; failed fraud payments do not fulfill |

## Design review questions

1. Where is the source of truth for “paid”: browser, your DB, or Stripe?
2. What happens if the webhook arrives **before** the browser’s confirm call returns?
3. What happens if the webhook arrives twice?
4. Who is allowed to refund, and how is that action audited?
5. How do you reconcile a payment that succeeded at Stripe but your DB still says `CREATED`?

Next: [Interview questions](10-interview-questions.md)
