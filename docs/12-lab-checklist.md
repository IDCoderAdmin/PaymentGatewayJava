# 12 — Lab checklist

Use this as a demo script. Tick each line only after you have seen it work on your machine.

## Setup

- [ ] JDK 17+ and Maven (or `mvnd`) work
- [ ] Stripe Dashboard is in Test mode
- [ ] `STRIPE_SECRET_KEY` is set and starts with `sk_test_`
- [ ] Stripe CLI is installed and `stripe login` succeeded
- [ ] No secret keys are written into `.java` files

## Lab 1 — Plain Java

- [ ] `StripeDemo1` creates a PaymentIntent for 2000 usd
- [ ] Console prints `pi_...` and `requires_payment_method`
- [ ] Dashboard shows the incomplete test payment
- [ ] CLI confirm with `pm_card_visa` succeeds

## Lab 2 — Spring Boot API

- [ ] App refuses to start without `STRIPE_SECRET_KEY`
- [ ] `POST /payments/create?amount=2000&currency=usd&orderId=...` returns `clientSecret`
- [ ] Repeating the same `orderId` returns the same intent
- [ ] `amount=0` returns 400

## Lab 3 — Webhooks

- [ ] `stripe listen --forward-to localhost:8080/webhook` is running
- [ ] App uses the CLI `whsec_` value
- [ ] Successful confirm logs `Payment succeeded!`
- [ ] Declined confirm logs `Payment failed!`
- [ ] Forged POST without a valid signature returns 400

## Lab 4 — Frontend

- [ ] Card entry happens in Stripe Elements / card iframe
- [ ] Requests to Java contain no card number
- [ ] Success, decline, and 3DS test cards behave as documented
- [ ] You still confirm fulfillment from the webhook / backend status

## Lab 5 — Fulfillment

- [ ] You can describe Dashboard webhook registration for production HTTPS
- [ ] Order status stays unpaid until `payment_intent.succeeded` is verified
- [ ] Duplicate event ids do not fulfill twice
- [ ] UI can poll backend order status

## Lab 6 — Money operations

- [ ] Idempotent create returns the same `pi_` id
- [ ] Partial refund works on a succeeded payment
- [ ] Manual capture stays in `requires_capture` until capture
- [ ] Partial capture succeeds for a smaller amount

## Concepts you should be able to explain

- [ ] Gateway vs issuer vs merchant
- [ ] Why PaymentIntents exist (retries + 3DS)
- [ ] `sk_` vs `pk_` vs `client_secret` vs `whsec_`
- [ ] Why amounts are integers
- [ ] Why webhook verification uses the raw body
- [ ] Why idempotency keys belong to a logical order, not to a single HTTP attempt
- [ ] Automatic capture vs manual capture

## Demo script (5 minutes)

1. Show Test mode keys loaded from the environment.
2. Call create API; show `clientSecret`.
3. Pay with `4242...` on the HTML or React page.
4. Show Spring log: payment succeeded; order `PAID`.
5. Pay with the decline card; show failure path.
6. Answer: “Would you mark the order paid from the browser callback?” → No.

When every box is ticked, you have completed the Payment Gateway Java lab.
