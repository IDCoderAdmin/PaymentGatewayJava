# Lab 2 — Spring Boot API that creates a PaymentIntent

## Goal

Expose `POST /payments/create` on `http://localhost:8080`. The API creates a Stripe PaymentIntent and returns JSON `{ "clientSecret": "..." }` for a frontend to consume.

## Concept

Lab 1 proved the SDK works. A real application wraps that call in an HTTP API:

```text
Client  POST /payments/create?amount=2000&currency=usd
   → Spring Boot
   → Stripe PaymentIntent.create
   ← { clientSecret }
```

Design choices for this lab:

- The **server** decides the amount in a production system (from the cart). Query parameters are acceptable only for this practice API.
- Return **only** `clientSecret`, not the full PaymentIntent JSON. The session’s first draft returned `intent.toJson()`. Prefer the smaller payload so you do not leak extra fields.
- Read the secret key from the environment (or `application.properties` that itself reads the environment). Never commit keys.
- Enable automatic payment methods so Stripe can offer cards and other methods that fit the PaymentIntent. For a first card-only lab, `allow_redirects=never` keeps local testing simple.

## Step 1 — Scaffold the project

```powershell
cd labs
mkdir lab02-spring-boot
cd lab02-spring-boot
mkdir src\main\java\com\example\stripe
mkdir src\main\resources
```

Create `pom.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.2.1</version>
    <relativePath/>
  </parent>

  <groupId>com.example</groupId>
  <artifactId>stripe-java-demo</artifactId>
  <version>1.0.0</version>
  <packaging>jar</packaging>

  <properties>
    <java.version>17</java.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
      <groupId>com.stripe</groupId>
      <artifactId>stripe-java</artifactId>
      <version>35.0.0</version>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

## Step 2 — Configuration

Create `src/main/resources/application.properties`:

```properties
server.port=8080
stripe.secret-key=${STRIPE_SECRET_KEY:}
stripe.webhook-secret=${STRIPE_WEBHOOK_SECRET:}
```

The webhook secret is unused until Lab 3. Wiring it now avoids a second config change.

Create `src/main/java/com/example/stripe/StripeApplication.java`:

```java
package com.example.stripe;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StripeApplication {
    public static void main(String[] args) {
        SpringApplication.run(StripeApplication.class, args);
    }
}
```

Create `src/main/java/com/example/stripe/StripeConfig.java`:

```java
package com.example.stripe;

import com.stripe.Stripe;
import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Configuration;

@Configuration
public class StripeConfig {

    @Value("${stripe.secret-key}")
    private String secretKey;

    @PostConstruct
    public void init() {
        if (secretKey == null || secretKey.isBlank()) {
            throw new IllegalStateException(
                "stripe.secret-key is empty. Set STRIPE_SECRET_KEY.");
        }
        Stripe.apiKey = secretKey;
    }
}
```

Spring Boot 4 uses the `jakarta.*` namespace. If you deliberately stay on Spring Boot 3.x, change that import to `javax.annotation.PostConstruct`.

## Step 3 — Response DTO and controller

Create `src/main/java/com/example/stripe/CreatePaymentResponse.java`:

```java
package com.example.stripe;

public class CreatePaymentResponse {
    private final String clientSecret;

    public CreatePaymentResponse(String clientSecret) {
        this.clientSecret = clientSecret;
    }

    public String getClientSecret() {
        return clientSecret;
    }
}
```

Create `src/main/java/com/example/stripe/PaymentController.java`:

```java
package com.example.stripe;

import com.stripe.exception.StripeException;
import com.stripe.model.PaymentIntent;
import com.stripe.net.RequestOptions;
import com.stripe.param.PaymentIntentCreateParams;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

import java.util.UUID;

@RestController
@RequestMapping("/payments")
public class PaymentController {

    @PostMapping("/create")
    public CreatePaymentResponse createPayment(
            @RequestParam long amount,
            @RequestParam String currency,
            @RequestParam(required = false) String orderId) throws StripeException {

        if (amount <= 0) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "amount must be > 0");
        }
        if (currency == null || currency.isBlank()) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "currency is required");
        }

        String logicalOrderId = (orderId == null || orderId.isBlank())
                ? UUID.randomUUID().toString()
                : orderId;

        PaymentIntentCreateParams params = PaymentIntentCreateParams.builder()
                .setAmount(amount)
                .setCurrency(currency.toLowerCase())
                .putMetadata("orderId", logicalOrderId)
                .setAutomaticPaymentMethods(
                        PaymentIntentCreateParams.AutomaticPaymentMethods.builder()
                                .setEnabled(true)
                                .setAllowRedirects(
                                        PaymentIntentCreateParams.AutomaticPaymentMethods
                                                .AllowRedirects.NEVER)
                                .build())
                .build();

        // Same orderId → same PaymentIntent if the client retries.
        RequestOptions options = RequestOptions.builder()
                .setIdempotencyKey("create-intent-" + logicalOrderId)
                .build();

        PaymentIntent intent = PaymentIntent.create(params, options);
        return new CreatePaymentResponse(intent.getClientSecret());
    }
}
```

Idempotency is introduced here on purpose. Lab 6 studies it in depth. For now: pass the same `orderId` twice and you should get the same PaymentIntent back.

## Step 4 — CORS (needed in Lab 4)

Create `src/main/java/com/example/stripe/WebConfig.java`:

```java
package com.example.stripe;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("http://localhost:5173", "http://localhost:5500", "http://127.0.0.1:5500")
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS", "PATCH")
                .allowedHeaders("*")
                .allowCredentials(true);
    }
}
```

`5173` is the Vite default. `5500` is a common static-file server port for the HTML client.

## Step 5 — Run the API

```powershell
mvn clean spring-boot:run
```

Leave this terminal open. In a second terminal:

```powershell
curl.exe --location --request POST "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=order-1001"
```

PowerShell users can also run:

```powershell
Invoke-RestMethod -Method Post -Uri "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=order-1001"
```

## Expected result

```json
{
  "clientSecret": "pi_..._secret_..."
}
```

Call the same URL again with `orderId=order-1001`. The `clientSecret` should match the first response.

Call with `amount=0`. You should get HTTP 400.

Dashboard: a `$20.00` incomplete PaymentIntent with metadata `orderId=order-1001`.

## Checkpoint

- [ ] App fails fast if `STRIPE_SECRET_KEY` is missing
- [ ] `POST /payments/create` returns `clientSecret`
- [ ] Repeating the same `orderId` does not create a second intent
- [ ] Invalid amount is rejected before calling Stripe

**Stretch:** accept JSON instead of query parameters:

```json
{ "amount": 2000, "currency": "usd", "orderId": "order-1001" }
```

That is closer to the “real-time implementation” controller in the session notes (`POST /create-payment-intent`).

## Common mistakes

| Symptom | Fix |
| --- | --- |
| Port 8080 already in use | Stop the other process or set `server.port` |
| 404 on `/payments/create` | Controller package must be under `com.example.stripe` so component scan finds it |
| CORS error later in Lab 4 | Origin must match exactly (`http://localhost:5173`) |
| New intent on every retry | You omitted `orderId`, so the lab generated a random UUID |

Next: [Lab 3 — Local webhooks](05-lab-03-webhooks.md)
