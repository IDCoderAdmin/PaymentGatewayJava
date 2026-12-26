# 11 — Troubleshooting

Work top to bottom. Most lab failures are environment variables, webhook secrets, or amount units.

## Java and Maven

| What you see | What to try |
| --- | --- |
| `java` is not recognized | Install JDK 17+, reopen the terminal, check `PATH` |
| Maven compiles with the wrong JDK | `echo $env:JAVA_HOME` (PowerShell) and `mvn -version` |
| `package com.stripe does not exist` | `pom.xml` dependency missing; run from the directory that contains `pom.xml`; check network access to Maven Central |
| Spring Boot fails on `jakarta.annotation` | You mixed Boot 3 (`javax`) and Boot 4 (`jakarta`) imports |

## Stripe authentication

| What you see | What to try |
| --- | --- |
| `No API key provided` | `Stripe.apiKey` never set; `STRIPE_SECRET_KEY` empty in **that** process |
| `Invalid API Key provided` | Extra quotes/spaces, live key in test code, key from another account |
| App starts then every call fails | Config class not scanned; wrong property name |

Print only a prefix when debugging:

```powershell
$env:STRIPE_SECRET_KEY.Substring(0,8)
```

## Amount and currency

| What you see | What to try |
| --- | --- |
| Charged $0.20 instead of $20 | You sent `20` instead of `2000` |
| Charged $2,000 | You sent cents as if they were dollars in the Dashboard view — check the integer you posted |
| `Invalid currency` | Use lowercase ISO codes: `usd`, `inr`, `eur` |

## Spring HTTP API

| What you see | What to try |
| --- | --- |
| Connection refused on 8080 | App not running; look at the Spring terminal for a startup exception |
| 404 | Path is `/payments/create`, method is POST |
| 400 amount must be > 0 | Lab 2 validation; send a positive integer |
| 500 on create | Read the stack trace: usually Stripe auth or a null env var |

Useful create call:

```powershell
curl.exe -i -X POST "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=debug-1"
```

## Stripe CLI and webhooks

| What you see | What to try |
| --- | --- |
| `stripe` not recognized | Reinstall CLI; reopen terminal |
| `stripe listen` asks for login | `stripe login` |
| Forwarded request connection refused | Spring not listening on 8080 |
| Forwarded request 404 | Forward URL path must be `/webhook` |
| Forwarded request 400 signature | Restart app with the `whsec_` printed by **this** `stripe listen` |
| Forwarded request 500 secret not set | `STRIPE_WEBHOOK_SECRET` missing |
| Payment succeeded in Dashboard, no Java log | Listener not running, or confirm happened before listen started |

Restart order that avoids most webhook pain:

1. Start Spring Boot **without** caring about webhook secret yet — or start it after you have the secret
2. Start `stripe listen --forward-to localhost:8080/webhook`
3. Copy the printed `whsec_`
4. Restart Spring Boot with that secret
5. Create and confirm a payment

## Frontend

| What you see | What to try |
| --- | --- |
| CORS error | Serve the page over HTTP; add that exact origin to `WebConfig` |
| Stripe publishable key error | `.env` / HTML still has the placeholder; Vite needs `VITE_` prefix and a restart |
| Card element does not appear | DOM node missing; Stripe.js blocked by an extension |
| UI success, order not paid | Expected until the webhook runs; check Lab 3/5 |

## Idempotency surprises

| What you see | What to try |
| --- | --- |
| Same orderId returns the old amount | You changed amount but reused the key; use a new checkout id or wait for key expiry in test |
| Retry created a new PaymentIntent | Key not sent, or a new random orderId was generated |

## When you are stuck

1. Confirm Test mode in the Dashboard.
2. Find the PaymentIntent id and read its `status`.
3. Read the Spring stack trace, not only the HTTP code.
4. Read the `stripe listen` terminal for HTTP status codes.
5. Re-run the checkpoint list in [12 — Lab checklist](12-lab-checklist.md).

Next: [Lab checklist](12-lab-checklist.md)
