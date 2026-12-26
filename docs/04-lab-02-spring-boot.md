# Lab 2 — Spring Boot payment API

## Goal

Expose `POST /payments/create` on port `8080`. The API returns `{ "clientSecret": "..." }`.

## Concept

The browser asks your API to start a payment. Your API calls Stripe with the secret key and returns only the client secret.

In a real shop, the server calculates the amount from the cart. Query parameters are fine for this lab.

## Step 1 — Project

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

`src/main/resources/application.properties`:

```properties
server.port=8080
stripe.secret-key=${STRIPE_SECRET_KEY:}
stripe.webhook-secret=${STRIPE_WEBHOOK_SECRET:}
```

`src/main/java/com/example/stripe/StripeApplication.java`:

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

`src/main/java/com/example/stripe/StripeConfig.java`:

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
            throw new IllegalStateException("Set STRIPE_SECRET_KEY.");
        }
        Stripe.apiKey = secretKey;
    }
}
```

## Step 3 — API

`src/main/java/com/example/stripe/CreatePaymentResponse.java`:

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

`src/main/java/com/example/stripe/PaymentController.java`:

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
                                .build())
                .build();

        RequestOptions options = RequestOptions.builder()
                .setIdempotencyKey("create-intent-" + logicalOrderId)
                .build();

        PaymentIntent intent = PaymentIntent.create(params, options);
        return new CreatePaymentResponse(intent.getClientSecret());
    }
}
```

The same `orderId` reuses the same PaymentIntent if the client retries.

## Step 4 — CORS for Lab 4

`src/main/java/com/example/stripe/WebConfig.java`:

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
                .allowedOrigins(
                        "http://localhost:5173",
                        "http://localhost:5500",
                        "http://127.0.0.1:5500")
                .allowedMethods("GET", "POST", "OPTIONS")
                .allowedHeaders("*");
    }
}
```

## Step 5 — Run

```powershell
mvn spring-boot:run
```

In another terminal:

```powershell
curl.exe -X POST "http://localhost:8080/payments/create?amount=2000&currency=usd&orderId=order-1001"
```

## Expected result

```json
{ "clientSecret": "pi_..._secret_..." }
```

The same `orderId` returns the same client secret. `amount=0` returns HTTP 400.

## Checkpoint

- [ ] The app fails to start without `STRIPE_SECRET_KEY`
- [ ] Create returns `clientSecret`
- [ ] Retrying the same `orderId` does not create a second intent

Next: [Lab 3 — Webhooks](05-lab-03-webhooks.md)
