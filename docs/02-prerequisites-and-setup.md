# 02 — Prerequisites and setup

Complete this once. Later labs assume these tools work.

## Goal

You can run Java 17+, Maven, the Stripe CLI, and you have **your own** Stripe test keys stored in environment variables.

## 1. Install Java 17 or later

Download a JDK from [Oracle](https://www.oracle.com/in/java/technologies/downloads/) or use a distribution such as Temurin.

Verify:

```powershell
java -version
javac -version
```

You should see version `17` or higher.

Set `JAVA_HOME` if Maven cannot find the JDK.

## 2. Install Maven (or Maven Daemon)

The session used **Maven Daemon** (`mvnd`). Standard Maven (`mvn`) is equivalent for this lab.

- Maven: [https://maven.apache.org/download.cgi](https://maven.apache.org/download.cgi)
- Maven Daemon: [https://maven.apache.org/tools/mvnd.html](https://maven.apache.org/tools/mvnd.html)

Verify:

```powershell
mvn -version
# or
mvnd -version
```

If you use `mvnd`, substitute it for `mvn` in every later command.

## 3. Create a Stripe account and switch to Test mode

1. Sign up at [https://stripe.com](https://stripe.com).
2. Open the [Dashboard](https://dashboard.stripe.com).
3. Turn **Test mode** on (toggle in the Dashboard).
4. Open **Developers → API keys**.

Copy:

| Key | Prefix | Used by |
| --- | --- | --- |
| Publishable key | `pk_test_` | Frontend (Lab 4) |
| Secret key | `sk_test_` | Java backend (Labs 1–6) |

These keys talk to Stripe’s sandbox. No real money moves.

## 4. Store keys in environment variables

Do this in **every terminal** you use for the lab, or persist them in your user environment.

**PowerShell (current session):**

```powershell
$env:STRIPE_SECRET_KEY = "sk_test_YOUR_KEY_HERE"
$env:STRIPE_PUBLISHABLE_KEY = "pk_test_YOUR_KEY_HERE"
```

**Windows cmd:**

```bat
set STRIPE_SECRET_KEY=sk_test_YOUR_KEY_HERE
set STRIPE_PUBLISHABLE_KEY=pk_test_YOUR_KEY_HERE
```

**macOS / Linux:**

```bash
export STRIPE_SECRET_KEY=sk_test_YOUR_KEY_HERE
export STRIPE_PUBLISHABLE_KEY=pk_test_YOUR_KEY_HERE
```

Confirm the secret key is visible to the process (print only the prefix):

```powershell
$env:STRIPE_SECRET_KEY.Substring(0,8)
```

Expected: `sk_test_`

You will set `STRIPE_WEBHOOK_SECRET` in Lab 3, after the Stripe CLI prints it.

## 5. Install the Stripe CLI

Windows instructions: [Stripe CLI install](https://docs.stripe.com/stripe-cli/install?install-method=windows)

Other OS: [https://docs.stripe.com/stripe-cli](https://docs.stripe.com/stripe-cli)

Verify and log in:

```powershell
stripe --version
stripe login
```

`stripe login` opens a browser and pairs the CLI with your Stripe account. Stay in test mode.

You do **not** need `stripe listen` until Lab 3.

## 6. Optional: Node.js (Lab 4 frontend)

If you will build the React client:

- Node.js 18+ from [https://nodejs.org](https://nodejs.org)
- Verify: `node -v` and `npm -v`

Lab 4 also includes a single HTML file that needs no Node install.

## 7. Create the labs folder

From the repository root:

```powershell
mkdir labs
cd labs
```

## 8. Stripe test cards you will use

Use these only in **test mode**. Any future expiry and any 3-digit CVC work unless a row says otherwise.

| Scenario | Card number | PaymentMethod id (CLI / server tests) |
| --- | --- | --- |
| Success | `4242 4242 4242 4242` | `pm_card_visa` |
| Generic decline | `4000 0000 0000 0002` | `pm_card_chargeDeclined` |
| 3D Secure required | `4000 0025 0000 3155` | `pm_card_authenticationRequired` |

Official list: [https://docs.stripe.com/testing](https://docs.stripe.com/testing)

Stripe recommends **PaymentMethod ids** in server-side test code, not raw card numbers.

## Checkpoint

- [ ] `java -version` shows 17+
- [ ] `mvn -version` or `mvnd -version` works
- [ ] Dashboard is in Test mode
- [ ] `STRIPE_SECRET_KEY` starts with `sk_test_`
- [ ] `stripe login` succeeded

## Common mistakes

| Symptom | Likely cause |
| --- | --- |
| `java` not found | JDK not installed or not on `PATH` |
| Maven uses Java 8/11 | `JAVA_HOME` points at an old JDK |
| Stripe API “Invalid API Key” | Live key mixed with test, extra space, or key from another account |
| CLI login fails | Browser blocked, or you are not signed into the same Stripe account |

Next: [Lab 1 — Plain Java PaymentIntent](03-lab-01-plain-java.md)
