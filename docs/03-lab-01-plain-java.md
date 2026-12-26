# Lab 1 — Create a PaymentIntent with plain Java

## Goal

Run a `main()` program that creates a PaymentIntent for **$20.00**.

## Concept

Only the server holds `sk_test_...`. Creating a PaymentIntent does not charge a card yet. Status starts as `requires_payment_method`.

`2000` with currency `usd` means twenty dollars.

## Step 1 — Project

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

## Step 2 — `StripeDemo1.java`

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
            throw new IllegalStateException("Set STRIPE_SECRET_KEY before running.");
        }

        Stripe.apiKey = apiKey;

        PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
                .setAmount(2000L)
                .setCurrency("usd")
                .putMetadata("lab", "lab01")
                .build();

        PaymentIntent intent = PaymentIntent.create(params);

        System.out.println("id       : " + intent.getId());
        System.out.println("status   : " + intent.getStatus());
        System.out.println("amount   : " + intent.getAmount());
        System.out.println("currency : " + intent.getCurrency());
    }
}
```

The secret key comes from the environment. The program never asks for a card number.

## Step 3 — Run

```powershell
mvn clean compile exec:java
```

## Expected result

```text
id       : pi_...
status   : requires_payment_method
amount   : 2000
currency : usd
```

The Dashboard shows an incomplete `$20.00` payment.

## Step 4 — Confirm from the CLI

```powershell
stripe payment_intents confirm pi_REPLACE_ME --payment-method pm_card_visa
stripe payment_intents retrieve pi_REPLACE_ME
```

Status should be `succeeded`.

To see a decline, create a new intent and confirm with `pm_card_chargeDeclined`.

## Checkpoint

- [ ] The program stops if `STRIPE_SECRET_KEY` is missing
- [ ] A PaymentIntent appears in the Dashboard
- [ ] CLI confirm with `pm_card_visa` succeeds

## Common mistakes

| Symptom | Fix |
| --- | --- |
| Missing `STRIPE_SECRET_KEY` | Set it in the same terminal that runs Maven |
| Amount looks wrong | Use cents: `2000` for `$20.00` |
| No webhook yet | CLI confirm talks to Stripe directly. Webhooks start in Lab 3 |

Next: [Lab 2 — Spring Boot API](04-lab-02-spring-boot.md)
