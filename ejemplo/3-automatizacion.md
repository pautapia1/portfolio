<div align="center">

[🏠 Inicio](../README.md) · [1️⃣ Análisis](1-analisis.md) · [2️⃣ Generación con Claude](2-claude.md) · **3️⃣ Automatización** · [4️⃣ Regresión](4-regresion.md) · [5️⃣ Jenkins y Xray](5-jenkins-xray.md)

</div>

---

# 3️⃣ Automatización
<sub>🇬🇧 Automation · 🇫🇷 Automatisation</sub>

## Estructura
<sub>🇬🇧 Structure · 🇫🇷 Structure</sub>

```text
CLAUDE.md
Jenkinsfile
info.json
pom.xml
src/test/java/examples/CouponRunnerTest.java
src/test/resources/
├── karate-config.js
├── data/carts.json
└── features/coupons/apply-coupon.feature
```

## Script generado con Claude y revisado
<sub>🇬🇧 Script generated with Claude and reviewed · 🇫🇷 Script généré avec Claude et relu</sub>

```gherkin
@coupon
Feature: Coupon API - Apply coupon

  Background:
    * url baseUrl
    * def carts = read('classpath:data/carts.json')

  @smoke @regression @TEST_QA-101
  Scenario: TC-001 Apply a valid coupon
    Given path 'coupons', 'SUMMER2026', 'apply'
    And request carts.total100
    When method post
    Then status 200
    And match response == { applied: true, discount: 10, finalAmount: 90 }

  @negative @regression @TEST_QA-102
  Scenario: TC-002 Reject an expired coupon
    Given path 'coupons', 'EXPIRED2026', 'apply'
    And request carts.total100
    When method post
    Then status 400
    And match response == { applied: false, errorCode: 'COUPON_EXPIRED' }

  @negative @regression @TEST_QA-103
  Scenario: TC-003 Reject a cart below the minimum
    Given path 'coupons', 'SUMMER2026', 'apply'
    And request carts.total49_99
    When method post
    Then status 400
    And match response == { applied: false, errorCode: 'COUPON_MIN_NOT_MET' }

  @regression @TEST_QA-104
  Scenario: TC-004 Accept a cart at the minimum
    Given path 'coupons', 'SUMMER2026', 'apply'
    And request carts.total50
    When method post
    Then status 200
    And match response == { applied: true, discount: 5, finalAmount: 45 }
```

`data/carts.json`

```json
{
  "total100":   { "cartId": "CART-100",  "userId": "USER-001" },
  "total49_99": { "cartId": "CART-4999", "userId": "USER-001" },
  "total50":    { "cartId": "CART-50",   "userId": "USER-001" }
}
```

`karate-config.js`

```javascript
function fn() {
  return { baseUrl: karate.properties['baseUrl'] || 'http://localhost:8080' };
}
```

`CouponRunnerTest.java`

```java
package examples;

import com.intuit.karate.Results;
import com.intuit.karate.Runner;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class CouponRunnerTest {

    @Test
    void runCouponTests() {
        Results results = Runner.path("classpath:features")
                .outputCucumberJson(true)
                .parallel(5);
        assertEquals(0, results.getFailCount(), results.getErrorMessages());
    }
}
```

`pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>examples</groupId>
  <artifactId>coupon-api-tests</artifactId>
  <version>1.0.0</version>

  <properties>
    <maven.compiler.release>11</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>
    <dependency>
      <groupId>io.karatelabs</groupId>
      <artifactId>karate-junit5</artifactId>
      <version>1.4.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.2.5</version>
      </plugin>
    </plugins>
  </build>
</project>
```

## Ejecutar
<sub>🇬🇧 Run · 🇫🇷 Exécuter</sub>

```bash
mvn test -DbaseUrl=http://localhost:8080
```

Requiere Java 11 o superior, Maven y una API que cumpla el contrato.<br>
<sub>🇬🇧 <i>Requires Java 11 or later, Maven and an API that follows the contract.</i></sub><br>
<sub>🇫🇷 <i>Nécessite Java 11 ou plus, Maven et une API respectant le contrat.</i></sub>

---

<div align="center">

[⬅️ Generación con Claude](2-claude.md) · [Regresión ➡️](4-regresion.md)

</div>
