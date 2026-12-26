# 11 — Troubleshooting

Most failures are missing environment variables, the wrong webhook secret, or the wrong amount unit.

## Java and Maven

| What you see | What to try |
| --- | --- |
| `java` not found | Install JDK 17+ and reopen the terminal |
| Wrong Java version | Check `JAVA_HOME` and `mvn -version` |
| `package com.stripe does not exist` | Run Maven from the folder that contains `pom.xml` |

## Stripe keys

| What you see | What to try |
| --- | --- |
| `No API key provided` | Set `STRIPE_SECRET_KEY` in the same terminal |
| `Invalid API Key` | Remove spaces; use a test key from the same account |

## Amounts

| What you see | What to try |
| --- | --- |
| Charged `$0.20` instead of `$20` | Send `2000`, not `20` |
| Invalid currency | Use lowercase codes such as `usd` |

## API

| What you see | What to try |
| --- | --- |
| Connection refused | Start Spring Boot |
| 404 | Call `POST /payments/create` |
| 400 | Send `amount` greater than 0 |

## Webhooks

| What you see | What to try |
| --- | --- |
| Signature error | Copy the `whsec_` from the current `stripe listen` |
| Connection refused | Start the app on port 8080 |
| 404 | Forward to `/webhook` |
| No Java log | Start the listener before confirming the payment |

Use:

```powershell
stripe listen --all-snapshot --forward-to localhost:8080/webhook
```

## Frontend

| What you see | What to try |
| --- | --- |
| CORS error | Open the page from `http://localhost:5500` or `http://localhost:5173` |
| Payment Element missing | Create the PaymentIntent first, then mount with `clientSecret` |
| UI success, order unpaid | Wait for the webhook |

## When stuck

1. Confirm Test mode.
2. Read the PaymentIntent status in the Dashboard.
3. Read the Spring stack trace.
4. Read the `stripe listen` HTTP status.

Next: [Checklist](12-lab-checklist.md)
