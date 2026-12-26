# 02 — Setup

## Goal

Java 17+, Maven, the Stripe CLI, and your own Stripe test keys are ready.

## 1. Java 17 or later

Install a JDK, then run:

```powershell
java -version
javac -version
```

Set `JAVA_HOME` if Maven cannot find the JDK.

## 2. Maven

Install [Maven](https://maven.apache.org/download.cgi). Maven Daemon (`mvnd`) also works.

```powershell
mvn -version
```

## 3. Stripe test keys

1. Create an account at [https://stripe.com](https://stripe.com).
2. Open the [Dashboard](https://dashboard.stripe.com) and turn **Test mode** on.
3. Open **Developers → API keys**.

| Key | Prefix | Used by |
| --- | --- | --- |
| Publishable key | `pk_test_` | Browser |
| Secret key | `sk_test_` | Java server |

## 4. Environment variables

Set these in every terminal that runs the lab.

**PowerShell**

```powershell
$env:STRIPE_SECRET_KEY = "sk_test_YOUR_KEY_HERE"
$env:STRIPE_PUBLISHABLE_KEY = "pk_test_YOUR_KEY_HERE"
```

**Windows cmd**

```bat
set STRIPE_SECRET_KEY=sk_test_YOUR_KEY_HERE
set STRIPE_PUBLISHABLE_KEY=pk_test_YOUR_KEY_HERE
```

**macOS / Linux**

```bash
export STRIPE_SECRET_KEY=sk_test_YOUR_KEY_HERE
export STRIPE_PUBLISHABLE_KEY=pk_test_YOUR_KEY_HERE
```

You will set `STRIPE_WEBHOOK_SECRET` in Lab 3.

## 5. Stripe CLI

Install: [https://docs.stripe.com/stripe-cli](https://docs.stripe.com/stripe-cli)

```powershell
stripe --version
stripe login
```

Stay in test mode. You will run `stripe listen` in Lab 3.

## 6. Optional Node.js

Lab 4 includes a single HTML page. If you prefer React, install Node.js 18+ from [https://nodejs.org](https://nodejs.org).

## 7. Labs folder

```powershell
mkdir labs
```

## 8. Test cards

Use these only in test mode. Any future expiry and any 3-digit CVC work.

| Scenario | Card number | CLI PaymentMethod |
| --- | --- | --- |
| Success | `4242 4242 4242 4242` | `pm_card_visa` |
| Decline | `4000 0000 0000 0002` | `pm_card_chargeDeclined` |
| 3D Secure | `4000 0025 0000 3155` | `pm_card_authenticationRequired` |

More cards: [https://docs.stripe.com/testing](https://docs.stripe.com/testing)

## Checkpoint

- [ ] `java -version` shows 17+
- [ ] `mvn -version` works
- [ ] Dashboard is in Test mode
- [ ] `STRIPE_SECRET_KEY` starts with `sk_test_`
- [ ] `stripe login` succeeded

Next: [Lab 1 — Plain Java](03-lab-01-plain-java.md)
