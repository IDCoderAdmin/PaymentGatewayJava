# 12 — Checklist

Tick each line after you have seen it work.

## Setup

- [ ] JDK 17+ and Maven work
- [ ] Stripe is in Test mode
- [ ] `STRIPE_SECRET_KEY` starts with `sk_test_`
- [ ] `stripe login` succeeded
- [ ] No secret keys are in `.java` files

## Labs

- [ ] Lab 1 creates a PaymentIntent for `2000` usd
- [ ] Lab 2 returns `clientSecret` and rejects `amount=0`
- [ ] Lab 3 prints success and failure after signature verification
- [ ] Lab 4 collects the card in the Payment Element
- [ ] Lab 5 marks the order `PAID` only after the webhook
- [ ] Lab 6 shows idempotent create, partial refund, and manual capture

## Explain these

- [ ] Why the server creates the PaymentIntent
- [ ] `sk_`, `pk_`, `client_secret`, and `whsec_`
- [ ] Why amounts are integers
- [ ] Why webhook verification uses the raw body
- [ ] Why the browser success message is not enough

## Five-minute demo

1. Create a payment from the API.
2. Pay with `4242 4242 4242 4242`.
3. Show the webhook log and order status `PAID`.
4. Repeat with the decline card.
5. Answer: should the browser mark the order paid? No.
