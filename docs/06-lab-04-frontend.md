# Lab 4 — Frontend confirmation with Stripe.js

## Goal

A browser page asks your Java API for a `clientSecret`, collects a test card with **Stripe Elements**, and confirms the PaymentIntent. Card data never reaches Spring Boot. After confirmation, Lab 3’s webhook still fires.

You can complete this lab with a **single HTML file** (no Node) or with the React + Vite path from the session.

## Concept

The browser is allowed to know:

- your **publishable** key `pk_test_...`
- the **client secret** for this one PaymentIntent

The browser is not allowed to know `sk_test_...`.

Flow:

```text
1. Page loads Stripe.js with pk_test_
2. Page calls POST http://localhost:8080/payments/create
3. Page mounts card UI (Elements)
4. User enters 4242...
5. stripe.confirmCardPayment(clientSecret, { payment_method: { card } })
6. If status is requires_action, Stripe.js runs 3DS
7. Page shows a provisional result
8. Your backend still waits for the webhook before fulfillment
```

`confirmCardPayment` is the classic Elements API used in the session notes. Stripe’s newer Payment Element uses `stripe.confirmPayment`. Either is valid; this lab follows the session’s card-element flow so the Java backend stays unchanged.

## Option A — Single HTML page (fastest)

Keep Lab 2/3 Spring Boot and `stripe listen` running.

Create `labs/lab04-frontend/pay.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Payment Gateway Lab</title>
  <script src="https://js.stripe.com/v3/"></script>
  <style>
    body { font-family: sans-serif; max-width: 420px; margin: 40px auto; }
    #card-element { border: 1px solid #ccc; padding: 12px; border-radius: 6px; }
    button { margin-top: 16px; padding: 10px 16px; }
    #message { margin-top: 16px; white-space: pre-wrap; }
  </style>
</head>
<body>
  <h1>Pay $20.00</h1>
  <p>Test card: 4242 4242 4242 4242 · any future expiry · any CVC</p>
  <div id="card-element"></div>
  <button id="pay">Pay</button>
  <div id="message"></div>

  <script>
    const stripe = Stripe("pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY");
    const elements = stripe.elements();
    const card = elements.create("card");
    card.mount("#card-element");

    const message = document.getElementById("message");

    document.getElementById("pay").addEventListener("click", async () => {
      message.textContent = "Creating PaymentIntent...";

      const orderId = "order-html-" + Date.now();
      const response = await fetch(
        "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=" + orderId,
        { method: "POST" }
      );
      if (!response.ok) {
        message.textContent = "Backend error: " + response.status;
        return;
      }
      const { clientSecret } = await response.json();

      message.textContent = "Confirming card...";
      const result = await stripe.confirmCardPayment(clientSecret, {
        payment_method: { card }
      });

      if (result.error) {
        message.textContent = "Payment failed: " + result.error.message;
      } else {
        message.textContent =
          "Stripe.js status: " + result.paymentIntent.status +
          "\nCheck the Spring Boot log for the webhook. Do not fulfill from this page alone.";
      }
    });
  </script>
</body>
</html>
```

Replace the publishable key. Serve the file (opening `file://` often breaks `fetch` CORS):

```powershell
cd labs\lab04-frontend
python -m http.server 5500
```

Open [http://localhost:5500/pay.html](http://localhost:5500/pay.html).

If you have no Python, from the same folder:

```powershell
npx --yes serve -l 5500
```

`WebConfig` in Lab 2 already allows `http://localhost:5500`.

### Try these cards

| Card | What you should see |
| --- | --- |
| `4242 4242 4242 4242` | `succeeded` + webhook `Payment succeeded!` |
| `4000 0000 0000 0002` | Error / decline + webhook `Payment failed!` |
| `4000 0025 0000 3155` | 3DS challenge modal, then success if you complete it |

## Option B — React + Vite (session path)

```powershell
cd labs
npm create vite@latest lab04-frontend -- --template react
cd lab04-frontend
npm install
npm install @stripe/stripe-js @stripe/react-stripe-js
```

Create `.env` in the React project root (do not commit it):

```properties
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY
VITE_API_BASE=http://localhost:8080
```

Vite only exposes variables that start with `VITE_`. Restart `npm run dev` after editing `.env`.

A minimal `src/App.jsx`:

```jsx
import { useMemo, useState } from "react";
import { loadStripe } from "@stripe/stripe-js";
import {
  Elements,
  CardElement,
  useStripe,
  useElements
} from "@stripe/react-stripe-js";

const stripePromise = loadStripe(import.meta.env.VITE_STRIPE_PUBLISHABLE_KEY);
const apiBase = import.meta.env.VITE_API_BASE;

function CheckoutForm() {
  const stripe = useStripe();
  const elements = useElements();
  const [message, setMessage] = useState("");

  async function handlePay(event) {
    event.preventDefault();
    if (!stripe || !elements) return;

    setMessage("Creating PaymentIntent...");
    const orderId = "order-react-" + Date.now();
    const response = await fetch(
      `${apiBase}/payments/create?amount=2000&currency=usd&orderId=${orderId}`,
      { method: "POST" }
    );
    const { clientSecret } = await response.json();

    const result = await stripe.confirmCardPayment(clientSecret, {
      payment_method: { card: elements.getElement(CardElement) }
    });

    if (result.error) {
      setMessage(result.error.message);
    } else {
      setMessage(
        `Stripe.js status: ${result.paymentIntent.status}. Confirm fulfillment from the webhook, not from this UI.`
      );
    }
  }

  return (
    <form onSubmit={handlePay}>
      <CardElement />
      <button type="submit" disabled={!stripe}>Pay $20.00</button>
      <p>{message}</p>
    </form>
  );
}

export default function App() {
  const options = useMemo(() => ({}), []);
  return (
    <Elements stripe={stripePromise} options={options}>
      <h1>Payment Gateway Lab</h1>
      <CheckoutForm />
    </Elements>
  );
}
```

```powershell
npm run dev
```

Open the Vite URL (usually [http://localhost:5173](http://localhost:5173)). Lab 2 CORS already allows that origin.

## What not to do after Stripe.js returns success

The session’s teaching snippet posted to `/payment-success` from the browser. That is useful as a UX hint (“show a spinner, then poll”). It is **not** proof of payment. A user can call `/payment-success` without paying.

Correct fulfillment:

1. UI shows “processing”
2. Webhook handler verifies `payment_intent.succeeded`
3. Backend marks the order paid
4. UI polls `GET /orders/{id}` or listens on SSE/WebSocket until status is `PAID`

You will sketch that status endpoint in Lab 5.

## Checkpoint

- [ ] Browser Network tab shows `POST /payments/create` returning `clientSecret`
- [ ] Card number is **not** present in any request to `localhost:8080`
- [ ] Success card produces a webhook log
- [ ] Decline card shows an error in the UI
- [ ] 3DS card opens a challenge

## Common mistakes

| Symptom | Fix |
| --- | --- |
| `Stripe is not defined` | Stripe.js script tag missing or blocked |
| CORS error | Page origin not listed in `WebConfig`; do not open the HTML as `file://` |
| `Invalid API Key provided: pk_test_REPLACE...` | Publishable key not substituted |
| Payment succeeds in UI, no webhook | `stripe listen` not running, or webhook secret mismatch |
| Elements mount error | `#card-element` missing, or Elements created twice in React Strict Mode without care |

Next: [Lab 5 — Production webhooks and fulfillment](07-lab-05-production-and-fulfillment.md)
