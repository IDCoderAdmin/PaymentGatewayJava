# Lab 4 — Frontend with the Payment Element

## Goal

A web page asks your API for a client secret, collects a test card with Stripe’s **Payment Element**, and confirms the payment. Card data never reaches Spring Boot.

## Concept

The browser may know the publishable key and the client secret. It must not know `sk_test_...`.

```text
1. Create a PaymentIntent on the server
2. Mount the Payment Element with the client secret
3. Call stripe.confirmPayment()
4. Show a provisional result
5. Let the webhook decide fulfillment
```

## Option A — HTML page

Keep Spring Boot and `stripe listen` running.

Create `labs/lab04-frontend/pay.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Pay</title>
  <script src="https://js.stripe.com/v3/"></script>
  <style>
    body { font-family: sans-serif; max-width: 420px; margin: 40px auto; }
    button { margin-top: 16px; padding: 10px 16px; }
    #message { margin-top: 16px; white-space: pre-wrap; }
  </style>
</head>
<body>
  <h1>Pay $20.00</h1>
  <p>Test card: 4242 4242 4242 4242</p>
  <form id="payment-form">
    <div id="payment-element"></div>
    <button id="submit">Pay</button>
  </form>
  <div id="message"></div>

  <script>
    const stripe = Stripe("pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY");
    const message = document.getElementById("message");
    const orderId = "order-html-" + Date.now();

    async function start() {
      const response = await fetch(
        "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=" + orderId,
        { method: "POST" }
      );
      const { clientSecret } = await response.json();
      const elements = stripe.elements({ clientSecret });
      elements.create("payment").mount("#payment-element");

      document.getElementById("payment-form").addEventListener("submit", async (event) => {
        event.preventDefault();
        const result = await stripe.confirmPayment({
          elements,
          confirmParams: { return_url: window.location.href },
          redirect: "if_required"
        });

        if (result.error) {
          message.textContent = result.error.message;
        } else {
          message.textContent =
            "Stripe status: " + result.paymentIntent.status +
            ". Check the webhook log before treating the order as paid.";
        }
      });
    }

    start();
  </script>
</body>
</html>
```

Replace the publishable key. Serve the file over HTTP:

```powershell
cd labs\lab04-frontend
python -m http.server 5500
```

Open [http://localhost:5500/pay.html](http://localhost:5500/pay.html).

| Card | Result |
| --- | --- |
| `4242 4242 4242 4242` | Success and webhook `Payment succeeded!` |
| `4000 0000 0000 0002` | Decline |
| `4000 0025 0000 3155` | 3D Secure challenge |

## Option B — React

```powershell
cd labs
npm create vite@latest lab04-frontend -- --template react
cd lab04-frontend
npm install
npm install @stripe/stripe-js @stripe/react-stripe-js
```

Create `.env` (do not commit it):

```properties
VITE_STRIPE_PUBLISHABLE_KEY=pk_test_REPLACE_WITH_YOUR_PUBLISHABLE_KEY
VITE_API_BASE=http://localhost:8080
```

`src/App.jsx`:

```jsx
import { useEffect, useState } from "react";
import { loadStripe } from "@stripe/stripe-js";
import {
  Elements,
  PaymentElement,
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

    const result = await stripe.confirmPayment({
      elements,
      confirmParams: { return_url: window.location.href },
      redirect: "if_required"
    });

    setMessage(
      result.error
        ? result.error.message
        : `Stripe status: ${result.paymentIntent.status}. Confirm fulfillment from the webhook.`
    );
  }

  return (
    <form onSubmit={handlePay}>
      <PaymentElement />
      <button type="submit" disabled={!stripe}>Pay $20.00</button>
      <p>{message}</p>
    </form>
  );
}

export default function App() {
  const [clientSecret, setClientSecret] = useState("");

  useEffect(() => {
    const orderId = "order-react-" + Date.now();
    fetch(`${apiBase}/payments/create?amount=2000&currency=usd&orderId=${orderId}`, {
      method: "POST"
    })
      .then((res) => res.json())
      .then((data) => setClientSecret(data.clientSecret));
  }, []);

  if (!clientSecret) return <p>Loading...</p>;

  return (
    <Elements stripe={stripePromise} options={{ clientSecret }}>
      <h1>Pay</h1>
      <CheckoutForm />
    </Elements>
  );
}
```

```powershell
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## After the browser reports success

Do not mark the order paid from the page alone. A user can fake a success call. Lab 5 stores order status on the server and lets the UI read that status.

## Checkpoint

- [ ] `POST /payments/create` returns `clientSecret`
- [ ] No card number is sent to `localhost:8080`
- [ ] Success, decline, and 3DS cards behave as expected

## Common mistakes

| Symptom | Fix |
| --- | --- |
| CORS error | Serve the page over HTTP, not `file://` |
| Payment Element missing | Create the PaymentIntent first, then mount the element with `clientSecret` |
| UI success, no webhook | Start `stripe listen` and set `STRIPE_WEBHOOK_SECRET` |

Next: [Lab 5 — Fulfillment](07-lab-05-production-and-fulfillment.md)
