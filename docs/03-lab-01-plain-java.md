# Lab 1 — Create a PaymentIntent with plain Java

## Goal

Run a `main()` program that authenticates to Stripe with your test secret key and creates a PaymentIntent for **$20.00 USD**. You will print the PaymentIntent id and status.

This lab isolates the SDK. No Spring, no HTTP server, no frontend.

## Concept

Your merchant server is the only place that should hold `sk_test_...`. Creating a PaymentIntent is a server-side POST to Stripe:

```text
Java  --(secret key)-->  Stripe API  -->  PaymentIntent { id, amount, currency, status, client_secret }
```

At this moment no card has been charged. Status is typically `requires_payment_method`. That is expected.

Amount `2000` with currency `usd` means twenty dollars. Stripe uses the smallest currency unit so you never send `20.00` as a floating-point number.

## Step 1 — Create the Maven project

```powershell
cd labs
mkdir lab01-plain-java
cd lab01-plain-java
mkdir src\main\java\com\example
```

Create `pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.example</groupId>
  <artifactId>stripe-java-demo</artifactId>
  <version>1.0-SNAPSHOT</version>

  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <dependency>
      <groupId>com.stripe</groupId>
      <artifactId>stripe-java</artifactId>
      <version>35.0.0</version>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.5.0</version>
        <configuration>
          <mainClass>com.example.StripeDemo1</mainClass>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

The session notes used `stripe-java` 26.2.0. This lab uses 35.0.0. The `PaymentIntent.create` call is the same idea.

## Step 2 — Write `StripeDemo1.java`

Create `src/main/java/com/example/StripeDemo1.java`:

```java
package com.example;

import com.stripe.Stripe;
import com.stripe.exception.StripeException;
import com.stripe.model.PaymentIntent;
import com.stripe.param.PaymentIntentCreateParams;

public class StripeDemo1 {
    public static void main(String[] args) throws StripeException {
        String apiKey = System.getenv("STRIPE_SECRET_KEY");
        if (apiKey == null || apiKey.isBlank()) {
            throw new IllegalStateException(
                "Set STRIPE_SECRET_KEY to your sk_test_... key before running.");
        }

        Stripe.apiKey = apiKey;

        PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
                .setAmount(2000L)   // $20.00 USD, in cents
                .setCurrency("usd")
                .putMetadata("lab", "lab01-plain-java")
                .build();

        PaymentIntent intent = PaymentIntent.create(params);

        System.out.println("PaymentIntent id : " + intent.getId());
        System.out.println("Status           : " + intent.getStatus());
        System.out.println("Amount           : " + intent.getAmount());
        System.out.println("Currency         : " + intent.getCurrency());
        System.out.println("Client secret    : " + intent.getClientSecret());
    }
}
```

Notice what this program does **not** do:

- It does not hardcode the secret key
- It does not accept a card number
- It does not mark any order as paid

## Step 3 — Compile and run

Confirm the environment variable is set in **this** terminal, then:

```powershell
mvn clean compile exec:java
```

With Maven Daemon:

```powershell
mvnd clean compile exec:java -Dexec.mainClass="com.example.StripeDemo1"
```

## Expected result

Console output similar to:

```text
PaymentIntent id : pi_3Qxxxxxxxxxxxxxxxxxx
Status           : requires_payment_method
Amount           : 2000
Currency         : usd
Client secret    : pi_3Qxxxxxxxxxxxxxxxxxx_secret_xxxxxxxx
```

In the Stripe Dashboard (Test mode) open **Payments** or **PaymentIntents**. You should see a `$20.00` incomplete payment.

The client secret is printed here only so you can see it exists. In a real app you return it to the paying customer’s browser over HTTPS and you do not write it to logs.

## Step 4 — Confirm the intent from the CLI (optional but useful)

Copy the `pi_...` id from the console:

```powershell
stripe payment_intents confirm pi_REPLACE_ME --payment-method pm_card_visa
```

Retrieve it:

```powershell
stripe payment_intents retrieve pi_REPLACE_ME
```

Status should become `succeeded`. Dashboard should show a successful test payment.

To see a failure, create a **new** intent (run the Java program again) and confirm with:

```powershell
stripe payment_intents confirm pi_REPLACE_ME --payment-method pm_card_chargeDeclined
```

## Checkpoint

- [ ] Program refuses to start when `STRIPE_SECRET_KEY` is missing
- [ ] A new PaymentIntent appears in the Dashboard
- [ ] You can explain why status starts as `requires_payment_method`
- [ ] CLI confirm with `pm_card_visa` moves the intent to `succeeded`

**Stretch:** change the program to accept amount and currency as command-line arguments. Reject amounts `<= 0`.

## Common mistakes

| Symptom | Fix |
| --- | --- |
| `IllegalStateException: Set STRIPE_SECRET_KEY` | Set the env var in the same terminal that runs Maven |
| `No API key provided` | `Stripe.apiKey` was never assigned |
| Amount shows as `$0.20` or `$2000` | You passed dollars instead of cents, or cents instead of dollars |
| `Received unknown parameter` | Typo in builder method; check SDK version vs docs |
| Intent succeeded without a webhook | CLI confirm talks to Stripe directly. Your app still needs webhooks in later labs |

Next: [Lab 2 — Spring Boot payment API](04-lab-02-spring-boot.md)
