# Lab 1 -- Comparing Two Implementations for Cognitive Load
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** I. Craftsmanship Defined
> **Version:** December 6, 2026 (final)

This file contains every starter file for Lab 1. It is a backup of the files in the **Lab Project Setup** section of the lab instructions, grouped by the same setup steps. Use it if you lose your place during setup or need to reset a file.

> **Note:** The test files contain the answers to the questions in Exercise 1. Paste them, but do not study them before you finish Exercise 1.

---

## Project Structure

```text
order-pricing/                                  project folder
  pom.xml                                       Step 2
  cognitive-load-rules.xml                      Step 3
  ASSESSMENT.md                                 Step 3
  src/main/java/
    com/example/orders/                         Step 4: shared model
      CustomerTier.java
      ShippingMethod.java
      OrderLine.java
      Order.java
      PriceBreakdown.java
      OrderPricer.java
      a/OrderPricerA.java                       Step 5
      b/OrderPricerB.java                       Step 5
  src/test/java/
    com/example/orders/                         Step 6: tests
      OrderPricerContractTest.java
      OrderPricerATest.java
      OrderPricerBTest.java
```

## Step 1 -- Create a Maven project

In IntelliJ IDEA, choose **File > New > Project**, select the **Java** generator, and use these settings:

| Field | Value |
|---|---|
| Name | `order-pricing` |
| Location | `C:\labs\lab1` |
| Create Git repository | Unchecked |
| Build system | Maven |
| JDK | 25 |
| Add sample code | Unchecked |
| GroupId | `com.example` |
| ArtifactId | `order-pricing` |

If IntelliJ creates a `Main.java` file, delete it and the empty `com.example` package.

---

## Step 2 -- The POM

Replace the generated `pom.xml` with this file, then press **Ctrl+Shift+O** to load the Maven changes.

### `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>order-pricing</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>6.0.0</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.14.0</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.5.3</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-pmd-plugin</artifactId>
                <version>3.28.0</version>
                <configuration>
                    <rulesets>
                        <ruleset>cognitive-load-rules.xml</ruleset>
                    </rulesets>
                    <printFailingErrors>true</printFailingErrors>
                    <failOnViolation>false</failOnViolation>
                    <linkXRef>false</linkXRef>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

---

## Step 3 -- Files at the project root

### `cognitive-load-rules.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ruleset name="Cognitive load metrics"
         xmlns="http://pmd.sourceforge.net/ruleset/2.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://pmd.sourceforge.net/ruleset/2.0.0 https://pmd.sourceforge.io/ruleset_2_0_0.xsd">

    <description>
        Reports complexity metrics for every method. The report levels are set to 1
        so that PMD lists every method, not only the ones above a limit.
    </description>

    <rule ref="category/java/design.xml/CognitiveComplexity">
        <properties>
            <property name="reportLevel" value="1"/>
        </properties>
    </rule>

    <rule ref="category/java/design.xml/CyclomaticComplexity">
        <properties>
            <property name="methodReportLevel" value="1"/>
            <property name="classReportLevel" value="999"/>
        </properties>
    </rule>
</ruleset>
```

> **Note:** IntelliJ marks the schema URL in the `<ruleset>` tag in red with "URI is not registered". This is an editor check only; Maven and PMD are not affected. To clear it, place the cursor on the red URL, press **Alt+Enter** and choose **Fetch external resource**. IntelliJ downloads the PMD schema and then also offers code completion in the file. If the download fails, choose **Ignore external resource** instead.

### `ASSESSMENT.md`

```markdown
# Lab 1 Assessment Worksheet

## Exercise 1 -- First read

| Measure | Implementation A | Implementation B |
|---|---|---|
| Minutes to answer the three questions | | |
| Answers correct (out of 3) | | |
| Confidence in your answers (1 = guessing, 5 = certain) | | |
| Most facts you had to hold in your head at once | | |

## Exercise 2 -- Measurements

| Measure | Implementation A | Implementation B |
|---|---|---|
| Highest cognitive complexity of any method (PMD) | | |
| Sum of cognitive complexity over all methods (PMD) | | |
| Highest cyclomatic complexity of any method (PMD) | | |
| Sum of cyclomatic complexity over all methods (PMD) | | |
| Names you had to decode | | |
| Unnamed literals with business meaning | | |
| Local variables that are reassigned | | |
| Facts you need that are not visible in the code | | |
| Comments that are wrong or misleading | | |

## Exercise 3 -- Change request

| Measure | Implementation A | Implementation B |
|---|---|---|
| Minutes to make all tests pass | | |
| Places in the code you had to change | | |
| How you found each place (compiler, test failure, reading) | | |
| Test runs needed to reach green | | |
| Was the code easier or harder to read after your change? | | |

## Exercise 4 -- Conclusions

Accidental complexity in A (list):

Technical debt quadrant for A, and why:

Which implementation would you rather maintain, and what is your main evidence?
```

---

## Step 4 -- Shared model

Package `com.example.orders` under `src/main/java`.

### `src/main/java/com/example/orders/CustomerTier.java`

```java
package com.example.orders;

public enum CustomerTier { STANDARD, SILVER, GOLD }
```

### `src/main/java/com/example/orders/ShippingMethod.java`

```java
package com.example.orders;

public enum ShippingMethod { STANDARD, EXPRESS }
```

### `src/main/java/com/example/orders/OrderLine.java`

```java
package com.example.orders;

/** One line of an order. Prices are in cents. */
public record OrderLine(String sku, long unitPriceCents, int quantity) {
}
```

### `src/main/java/com/example/orders/Order.java`

```java
package com.example.orders;

import java.util.List;

/** An order to be priced. promoCode may be null. */
public record Order(List<OrderLine> lines, CustomerTier tier, ShippingMethod shipping, String promoCode) {
}
```

### `src/main/java/com/example/orders/PriceBreakdown.java`

```java
package com.example.orders;

/** The result of pricing an order. All amounts are in cents. */
public record PriceBreakdown(long subtotalCents, long discountCents, long shippingCents,
                             long taxCents, long totalCents) {
}
```

### `src/main/java/com/example/orders/OrderPricer.java`

```java
package com.example.orders;

public interface OrderPricer {

    PriceBreakdown price(Order order);
}
```

---

## Step 5 -- The two implementations

Packages `com.example.orders.a` and `com.example.orders.b` under `src/main/java`.

### `src/main/java/com/example/orders/a/OrderPricerA.java`

```java
package com.example.orders.a;

import com.example.orders.Order;
import com.example.orders.OrderLine;
import com.example.orders.OrderPricer;
import com.example.orders.PriceBreakdown;
import com.example.orders.ShippingMethod;

public class OrderPricerA implements OrderPricer {

    private static final int[] PCT = {0, 5, 10};

    @Override
    public PriceBreakdown price(Order o) {
        long st = 0;
        if (o.lines().isEmpty()) {
            return new PriceBreakdown(0, 0, 0, 0, 0);
        }
        for (OrderLine l : o.lines()) {
            if (l.quantity() <= 0) {
                throw new IllegalArgumentException("bad qty " + l.sku());
            }
            st += l.unitPriceCents() * l.quantity();
        }
        int t = o.tier().ordinal();
        long d = (st * PCT[t] + 50) / 100;
        boolean p = false;
        if (o.promoCode() != null && o.promoCode().equalsIgnoreCase("SAVE10") && st >= 5000) {
            if (1000 > d) {
                d = 1000;
                p = true;
            }
        }
        long amt = st - d;
        long sh;
        // gold gets free shipping
        if (o.shipping() == ShippingMethod.EXPRESS && t != 2) {
            sh = 1999;
        } else {
            if (amt >= 10000) {
                sh = 0;
            } else {
                sh = 799;
            }
        }
        long tx = (amt * 8 + 50) / 100;
        amt = amt + sh + tx;
        return new PriceBreakdown(st, d, sh, tx, amt);
    }
}
```

### `src/main/java/com/example/orders/b/OrderPricerB.java`

```java
package com.example.orders.b;

import java.util.List;

import com.example.orders.CustomerTier;
import com.example.orders.Order;
import com.example.orders.OrderLine;
import com.example.orders.OrderPricer;
import com.example.orders.PriceBreakdown;
import com.example.orders.ShippingMethod;

/**
 * Prices an order. Amounts are in cents. Percentages round half up to the nearest cent.
 * Discounts never stack: the customer gets the larger of the tier discount and the promo discount.
 */
public class OrderPricerB implements OrderPricer {

    private static final long SAVE10_AMOUNT = 10_00;
    private static final long SAVE10_MINIMUM_SUBTOTAL = 50_00;
    private static final long STANDARD_SHIPPING = 7_99;
    private static final long EXPRESS_SHIPPING = 19_99;
    private static final long FREE_SHIPPING_THRESHOLD = 100_00;
    private static final int TAX_PERCENT = 8;

    @Override
    public PriceBreakdown price(Order order) {
        if (order.lines().isEmpty()) {
            return new PriceBreakdown(0, 0, 0, 0, 0);
        }
        long subtotal = subtotal(order.lines());
        long discount = Math.max(tierDiscount(order.tier(), subtotal), promoDiscount(order.promoCode(), subtotal));
        long discountedSubtotal = subtotal - discount;
        long shipping = shipping(order.shipping(), order.tier(), discountedSubtotal);
        long tax = percentOf(discountedSubtotal, TAX_PERCENT);
        return new PriceBreakdown(subtotal, discount, shipping, tax, discountedSubtotal + shipping + tax);
    }

    private static long subtotal(List<OrderLine> lines) {
        long subtotal = 0;
        for (OrderLine line : lines) {
            if (line.quantity() <= 0) {
                throw new IllegalArgumentException("Quantity must be positive for SKU " + line.sku());
            }
            subtotal += line.unitPriceCents() * line.quantity();
        }
        return subtotal;
    }

    private static long tierDiscount(CustomerTier tier, long subtotal) {
        int percent = switch (tier) {
            case STANDARD -> 0;
            case SILVER -> 5;
            case GOLD -> 10;
        };
        return percentOf(subtotal, percent);
    }

    private static long promoDiscount(String promoCode, long subtotal) {
        boolean save10Applies = "SAVE10".equalsIgnoreCase(promoCode) && subtotal >= SAVE10_MINIMUM_SUBTOTAL;
        return save10Applies ? SAVE10_AMOUNT : 0;
    }

    private static long shipping(ShippingMethod requested, CustomerTier tier, long discountedSubtotal) {
        ShippingMethod charged = requested == ShippingMethod.EXPRESS && expressAtStandardPrice(tier)
                ? ShippingMethod.STANDARD
                : requested;
        return switch (charged) {
            case EXPRESS -> EXPRESS_SHIPPING;
            case STANDARD -> discountedSubtotal >= FREE_SHIPPING_THRESHOLD ? 0 : STANDARD_SHIPPING;
        };
    }

    private static boolean expressAtStandardPrice(CustomerTier tier) {
        return switch (tier) {
            case STANDARD, SILVER -> false;
            case GOLD -> true;
        };
    }

    private static long percentOf(long cents, int percent) {
        return (cents * percent + 50) / 100;
    }
}
```

---

## Step 6 -- Tests

Package `com.example.orders` under `src/test/java`.

### `src/test/java/com/example/orders/OrderPricerContractTest.java`

```java
package com.example.orders;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import java.util.List;

import org.junit.jupiter.api.Test;

/**
 * The pricing rules, written once and run against both implementations.
 * Expected values are PriceBreakdown(subtotal, discount, shipping, tax, total) in cents.
 */
abstract class OrderPricerContractTest {

    protected abstract OrderPricer pricer();

    @Test
    void emptyOrderCostsNothing() {
        assertEquals(new PriceBreakdown(0, 0, 0, 0, 0),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, null));
    }

    @Test
    void addsUpMultipleLines() {
        assertEquals(new PriceBreakdown(1975, 0, 799, 158, 2932),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, null, line(250, 3), line(1225, 1)));
    }

    @Test
    void standardCustomerPaysShippingAndTax() {
        assertEquals(new PriceBreakdown(2000, 0, 799, 160, 2959),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, null, line(2000, 1)));
    }

    @Test
    void silverGetsFivePercentOff() {
        assertEquals(new PriceBreakdown(6000, 300, 799, 456, 6955),
                price(CustomerTier.SILVER, ShippingMethod.STANDARD, null, line(3000, 2)));
    }

    @Test
    void goldGetsTenPercentOffRoundedHalfUp() {
        assertEquals(new PriceBreakdown(4555, 456, 799, 328, 5226),
                price(CustomerTier.GOLD, ShippingMethod.STANDARD, null, line(4555, 1)));
    }

    @Test
    void save10TakesTenDollarsOffAtFiftyDollars() {
        assertEquals(new PriceBreakdown(5000, 1000, 799, 320, 5119),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, "SAVE10", line(5000, 1)));
    }

    @Test
    void save10IsIgnoredBelowFiftyDollars() {
        assertEquals(new PriceBreakdown(4999, 0, 799, 400, 6198),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, "SAVE10", line(4999, 1)));
    }

    @Test
    void promoCodeIsCaseInsensitive() {
        assertEquals(new PriceBreakdown(5000, 1000, 799, 320, 5119),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, "save10", line(5000, 1)));
    }

    @Test
    void largerTierDiscountWinsOverPromo() {
        assertEquals(new PriceBreakdown(15000, 1500, 0, 1080, 14580),
                price(CustomerTier.GOLD, ShippingMethod.STANDARD, "SAVE10", line(15000, 1)));
    }

    @Test
    void largerPromoDiscountWinsOverTier() {
        assertEquals(new PriceBreakdown(6000, 1000, 799, 400, 6199),
                price(CustomerTier.SILVER, ShippingMethod.STANDARD, "SAVE10", line(3000, 2)));
    }

    @Test
    void standardShippingIsFreeAtOneHundredDollars() {
        assertEquals(new PriceBreakdown(10000, 0, 0, 800, 10800),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, null, line(10000, 1)));
    }

    @Test
    void freeShippingThresholdAppliesAfterDiscount() {
        assertEquals(new PriceBreakdown(10500, 1000, 799, 760, 11059),
                price(CustomerTier.STANDARD, ShippingMethod.STANDARD, "SAVE10", line(10500, 1)));
    }

    @Test
    void expressIsNeverFreeForStandardCustomers() {
        assertEquals(new PriceBreakdown(15000, 0, 1999, 1200, 18199),
                price(CustomerTier.STANDARD, ShippingMethod.EXPRESS, null, line(15000, 1)));
    }

    @Test
    void goldPaysStandardShippingPriceForExpress() {
        assertEquals(new PriceBreakdown(4000, 400, 799, 288, 4687),
                price(CustomerTier.GOLD, ShippingMethod.EXPRESS, null, line(4000, 1)));
    }

    @Test
    void goldExpressIsFreeOverOneHundredDollars() {
        assertEquals(new PriceBreakdown(12000, 1200, 0, 864, 11664),
                price(CustomerTier.GOLD, ShippingMethod.EXPRESS, null, line(12000, 1)));
    }

    @Test
    void rejectsNonPositiveQuantity() {
        assertThrows(IllegalArgumentException.class,
                () -> price(CustomerTier.STANDARD, ShippingMethod.STANDARD, null, line(1000, 0)));
    }

    protected PriceBreakdown price(CustomerTier tier, ShippingMethod shipping, String promoCode,
                                   OrderLine... lines) {
        return pricer().price(new Order(List.of(lines), tier, shipping, promoCode));
    }

    protected static OrderLine line(long unitPriceCents, int quantity) {
        return new OrderLine("SKU-" + unitPriceCents, unitPriceCents, quantity);
    }
}
```

### `src/test/java/com/example/orders/OrderPricerATest.java`

```java
package com.example.orders;

import com.example.orders.a.OrderPricerA;

class OrderPricerATest extends OrderPricerContractTest {

    @Override
    protected OrderPricer pricer() {
        return new OrderPricerA();
    }
}
```

### `src/test/java/com/example/orders/OrderPricerBTest.java`

```java
package com.example.orders;

import com.example.orders.b.OrderPricerB;

class OrderPricerBTest extends OrderPricerContractTest {

    @Override
    protected OrderPricer pricer() {
        return new OrderPricerB();
    }
}
```

---

## Step 7 -- Check the build

In the IntelliJ terminal (**Alt+F12**):

```powershell
mvn test
```

Expected:

```text
Tests run: 32, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Then create the repository:

```powershell
git init
git add -A
git commit -m "Starter project"
```
