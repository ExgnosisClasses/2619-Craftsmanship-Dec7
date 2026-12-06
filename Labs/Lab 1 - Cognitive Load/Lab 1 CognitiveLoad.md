# Module I: Craftsmanship Defined
## Lab 1 -- Comparing Two Implementations for Cognitive Load

> **Version:** December 6, 2026 (final)

---

## Overview

In this lab you compare two implementations of the same order pricing feature. Both pass the same test suite, so their behavior is identical. They differ only in structure.

You first read each implementation cold and answer questions about what it does. Then you measure both, with a static analysis tool and with a manual inventory of what a reader has to hold in mind. Next you make the same change request in both and record what the change cost. You finish by separating the essential complexity of the feature from the accidental complexity of each implementation, and by classifying the weaker one as technical debt.

The purpose is to turn the ideas from Module I into evidence you produced yourself. Cognitive load, essential versus accidental complexity, and the two values of software are easy to agree with in the abstract. This lab makes them countable.

By the end of this lab you will be able to:

- Describe cognitive load in concrete, countable terms.
- Distinguish essential complexity (the business rules) from accidental complexity (how the code expresses them).
- Explain the two values of software, behavior and structure, using a change you made yourself.
- Use a shared test suite as a behavior contract so that structural comparisons are fair.
- Classify technical debt using Fowler's quadrant.

You record your observations in a worksheet, `ASSESSMENT.md`. Bring it to the class discussion at the end of the lab.

---

## Before You Start

Open a PowerShell window and confirm the command-line tools:

```powershell
java -version
mvn -v
git --version
```

| Tool | Expected |
|---|---|
| Java JDK | Version 25 |
| Maven | Apache Maven 3.9.x, running on Java 25 |
| Git | Any recent version |

You also need **IntelliJ IDEA**. Start it now. You do all the work in this lab inside IntelliJ, including running commands in its built-in terminal.

You also need a timer for Exercises 1 and 3. The clock on your phone is fine.

---

## Lab Project Setup

**Estimated time:** 10 minutes

### What you are building

The project has three parts. Knowing them before you start makes the setup steps easier to follow.

```text
order-pricing/                                  project folder
  pom.xml                                       build file (provided, Step 2)
  cognitive-load-rules.xml                      PMD settings for Exercise 2 (Step 3)
  ASSESSMENT.md                                 your worksheet (Step 3)
  src/main/java/                                production code
    com/example/orders/                         PART 1: the shared model (Step 4)
      CustomerTier.java                           the customer tiers
      ShippingMethod.java                         the shipping methods
      OrderLine.java                              one line of an order
      Order.java                                  the input to pricing
      PriceBreakdown.java                         the output of pricing
      OrderPricer.java                            the interface both implementations share
      a/OrderPricerA.java                       PART 2: implementation A (Step 5)
      b/OrderPricerB.java                       PART 2: implementation B (Step 5)
  src/test/java/                                test code
    com/example/orders/                         PART 3: the tests (Step 6)
      OrderPricerContractTest.java                the pricing rules as tests, written once
      OrderPricerATest.java                       runs the rules against A
      OrderPricerBTest.java                       runs the rules against B
```

- **Part 1, the shared model**, defines what an order looks like and what pricing returns. Both implementations take the same input and produce the same output.
- **Part 2, the two implementations**, are the code you compare. Each lives in its own package, `a` or `b`, and implements `OrderPricer`.
- **Part 3, the tests**, state the pricing rules once, in an abstract class. Two small subclasses run those rules against each implementation.

If you get stuck at any step, every file is also in `Lab 1 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

Fill in the New Project dialog:

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `order-pricing` |
| Location | `C:\labs\lab1` |
| Create Git repository | Leave unchecked. You create the repository at the end of setup. |
| Build system | **Maven** |
| JDK | **25**. If it is not listed, choose **Add JDK** and select the JDK 25 folder. |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `order-pricing` |

Click **Create**. IntelliJ creates the project folder `C:\labs\lab1\order-pricing` with a `pom.xml` and two source folders: `src/main/java` for production code and `src/test/java` for tests. Maven compiles each folder separately and only puts test code on the classpath when it runs tests.

If IntelliJ created a `Main.java` file (some versions do even when **Add sample code** is unchecked), delete it, together with its package `com.example` if that package is then empty: right-click it and choose **Delete**. It is not part of the lab, and it would appear in the measurements in Exercise 2.

### Step 2 -- Replace the POM

Open `pom.xml` in the editor, select all of its content and replace it with the following:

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

Load the change: press **Ctrl+Shift+O**, or click the small Maven icon that appears in the top-right corner of the editor. IntelliJ downloads the dependencies.

What the POM provides:

- **Java 25** as the compiler release.
- **JUnit 6** for the tests. The JUnit BOM in `dependencyManagement` keeps all JUnit artifacts at the same version.
- **The PMD plugin** with a reference to `cognitive-load-rules.xml`, which you create in the next step. PMD measures code complexity in Exercise 2.

### Step 3 -- Add the files at the project root

In the **Project** tool window (**Alt+1**), right-click the top-level `order-pricing` folder and choose **New > File**. Name it `cognitive-load-rules.xml` and paste in:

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

Create a second file at the same level named `ASSESSMENT.md` and paste in the worksheet below. You fill it in as you work through the exercises.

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

### Step 4 -- Create the shared model

Right-click `src/main/java` and choose **New > Package**. Enter `com.example.orders` and press Enter.

Create the six classes below in that package. The quickest way: copy a class from this page, click the `com.example.orders` package in the Project tool window and press **Ctrl+V**. IntelliJ creates a file named after the class. You can also use **New > Java Class** and paste the code over what IntelliJ generates.

`CustomerTier.java`:

```java
package com.example.orders;

public enum CustomerTier { STANDARD, SILVER, GOLD }
```

`ShippingMethod.java`:

```java
package com.example.orders;

public enum ShippingMethod { STANDARD, EXPRESS }
```

`OrderLine.java`:

```java
package com.example.orders;

/** One line of an order. Prices are in cents. */
public record OrderLine(String sku, long unitPriceCents, int quantity) {
}
```

`Order.java`:

```java
package com.example.orders;

import java.util.List;

/** An order to be priced. promoCode may be null. */
public record Order(List<OrderLine> lines, CustomerTier tier, ShippingMethod shipping, String promoCode) {
}
```

`PriceBreakdown.java`:

```java
package com.example.orders;

/** The result of pricing an order. All amounts are in cents. */
public record PriceBreakdown(long subtotalCents, long discountCents, long shippingCents,
                             long taxCents, long totalCents) {
}
```

`OrderPricer.java`:

```java
package com.example.orders;

public interface OrderPricer {

    PriceBreakdown price(Order order);
}
```

Amounts are `long` values in cents throughout, so `5000` means $50.00. Using whole cents avoids floating-point rounding errors.

### Step 5 -- Create the two implementations

Right-click the `com.example.orders` package and choose **New > Package**. Enter `com.example.orders.a`. Create a second package named `com.example.orders.b` the same way.

> **Note:** If IntelliJ shows the packages as one line, `com.example.orders`, instead of a tree, that is the **Compact Middle Packages** display option. It does not affect the code.

Paste `OrderPricerA` into package `a`:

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

Paste `OrderPricerB` into package `b`:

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

Read neither class yet. You read them under time pressure in Exercise 1.

### Step 6 -- Create the tests

Right-click `src/test/java` and choose **New > Package**. Enter `com.example.orders`, the same package name as the production code. The tests live in a different folder but the same package. This is the standard Maven layout.

Paste the three test classes into this package.

> **Note:** The contract test contains the answers to the questions in Exercise 1. Paste it, but do not study it yet.

`OrderPricerContractTest.java`:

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

`OrderPricerATest.java`:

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

`OrderPricerBTest.java`:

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

`OrderPricerContractTest` is abstract. Each test calls `pricer()`, and each subclass supplies a different implementation. Every rule is therefore written once and checked against both A and B.

### Step 7 -- Check the build

Compare your Project tool window with the tree in **What you are building**. Check in particular that there is no `Main.java`, that `OrderPricerA` is in package `a`, `OrderPricerB` is in package `b`, and the three test classes are under `src/test/java`.

Open the IntelliJ terminal with **Alt+F12**. It opens in the project folder. Run the tests:

```powershell
mvn test
```

The end of the output should show:

```text
Tests run: 32, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

The 16 tests in `OrderPricerContractTest` run once for each implementation. This is the most important fact about the setup: **A and B have the same behavior**, as far as the tests can tell. Any difference you find in this lab is a difference in structure. That is the distinction Module I draws between the two values of software: behavior is what the code does today, and structure is how easily it can change.

Use the IntelliJ terminal for every command in the rest of the lab.

Put the project under version control so that you can measure your changes in Exercise 3:

```powershell
git init
git add -A
git commit -m "Starter project"
```

---

## Exercise 1 -- First Read

**Estimated time:** 10 minutes
**Topics covered:** cognitive load, recognizing well-crafted code

### Context

Ousterhout describes cognitive load as how much a developer needs to know in order to complete a task. The most direct way to measure it is to attempt a task and notice what you had to hold in your head to do it. In this exercise the task is answering questions about what the code does.

Rules for this exercise:

- Read only the implementation named in the task. Do not open the tests.
- Do not run the code or use a debugger. Work it out by reading.
- Set a timer for 4 minutes per implementation. Stop when it runs out, even if you are not finished.
- Amounts are in cents. `5000` means $50.00.
- IntelliJ may highlight or gray out parts of the code. Use whatever the editor shows you. It is part of the reading experience, and Exercise 2 comes back to it.

Write your answers on paper or in a scratch file, then record the measurements in the Exercise 1 table of `ASSESSMENT.md`.

### Task 1.1 -- Read Implementation A

Open `OrderPricerA.java`. Start the timer and answer:

1. A SILVER customer orders 2 items at $35.00 each, enters the promo code `SAVE10` and chooses EXPRESS shipping. What is the shipping charge, and what is the total?
2. What is the variable `p` for?
3. Can a GOLD customer ever get EXPRESS shipping for free? If so, under what condition?

### Task 1.2 -- Read Implementation B

Open `OrderPricerB.java`. Reset the timer and answer:

1. A GOLD customer orders 3 items at $30.00 each, enters `SAVE10` and chooses EXPRESS shipping. What is the discount, the shipping charge and the total?
2. A STANDARD customer orders 1 item at $104.00, enters `SAVE10` and chooses STANDARD shipping. What is the shipping charge?
3. Can a SILVER customer ever get EXPRESS shipping for free?

### Task 1.3 -- Check your answers

The answers, with the reasoning, are in `Lab 1 Solution.md` under **Exercise 1**. Check them and complete the Exercise 1 table in `ASSESSMENT.md`.

For the row "most facts you had to hold in your head at once", count the facts you were juggling at the hardest moment of each read. For example: "`t` is the tier's position in the enum, and `2` means GOLD, and `amt` is currently the discounted subtotal."

> **Note:** You read A before B, so by the time you reached B you already understood the domain. That makes B look easier than it is. Your instructor may ask half the room to read B first so the class can compare.

### Checkpoints

1. Which question about A took you longest, and what specifically slowed you down?
2. The comment in A says `// gold gets free shipping`. Is it true? How did you decide whether to trust it?
3. How much of B's apparent ease came from reading it second? How would you design a fairer comparison?

---

## Exercise 2 -- Measuring Cognitive Load

**Estimated time:** 12 minutes
**Topics covered:** complexity metrics, cognitive load indicators, essential versus accidental complexity

### Context

Your impressions from Exercise 1 are evidence, but weak evidence: they depend on reading order, experience and mood. In this exercise you add two stronger kinds of evidence. A static analysis tool computes standard complexity metrics. A manual inventory counts the things a reader must decode or remember, which tools do not see.

Two metrics are reported:

- **Cyclomatic complexity** (McCabe) counts the independent paths through a method. It approximates how many test cases a method needs.
- **Cognitive complexity** (SonarSource) counts breaks in the linear flow of the code (branches, loops, boolean operator sequences) and adds a penalty for nesting. It approximates how hard a method is to read.

### Task 2.1 -- Run the metrics

```powershell
mvn compile pmd:check
```

`pmd:check` prints its results in the terminal, one line per method per rule, each starting with `PMD Failure`. The word "failure" only means the method is above the reporting threshold, which `cognitive-load-rules.xml` sets to 1 so that every method is listed. The build still succeeds.

Each line names a rule (`CognitiveComplexity` or `CyclomaticComplexity`), a method and its score. If the console output is hard to read, open `target/pmd.xml` instead. Ignore the entry for the `OrderPricer` interface, which has no code.

In the Exercise 2 table of `ASSESSMENT.md`, record for each implementation, and for each of the two rules:

- The highest score of any single method.
- The sum of the scores over all methods.

PMD lists every method for `CyclomaticComplexity`. For `CognitiveComplexity` it omits methods that score 0. For example, PMD does not count a `switch` expression toward cognitive complexity, so a method that contains only a switch scores 0.

### Task 2.2 -- Take a manual inventory

Go through each implementation and count the items below. Record the counts in `ASSESSMENT.md`.

| Indicator | What to count | Why it adds load |
|---|---|---|
| Names you had to decode | Identifiers whose meaning you had to work out from how they are used | Every decoded name is a fact the reader carries |
| Unnamed literals with business meaning | Numbers or strings that encode a rule, with no name saying which rule | The reader must reverse-engineer the rule from the arithmetic |
| Reassigned local variables | Locals that get a new value after their first assignment | The reader must track which value a variable holds at each line |
| Facts not visible in the code | Things you must know from somewhere else to read the code correctly | These are what Ousterhout calls unknown unknowns |
| Wrong or misleading comments | Comments that disagree with the code | A wrong comment costs more than no comment |

### Task 2.3 -- Compare with the rules

Now read the business rules that both implementations implement. These are the essential complexity of the feature: any correct implementation must express all of them.

1. The subtotal is the sum of unit price times quantity. Every quantity must be positive.
2. An order with no lines costs nothing.
3. Tier discount: STANDARD 0%, SILVER 5%, GOLD 10% of the subtotal.
4. Promo code `SAVE10`, in any letter case, takes $10.00 off when the subtotal is at least $50.00.
5. Discounts never stack. The customer gets the larger of the tier discount and the promo discount.
6. STANDARD shipping costs $7.99 and is free when the discounted subtotal is at least $100.00.
7. EXPRESS shipping costs $19.99. GOLD customers pay the STANDARD shipping price for EXPRESS.
8. Tax is 8% of the discounted subtotal. Shipping is not taxed.
9. Percentages round half up to the nearest cent. The total is the discounted subtotal plus shipping plus tax.

Now compare the numbers you recorded in Task 2.1. The highest scores show a large gap between A and B. The sums tell a more mixed story, and the cyclomatic sum for B is probably higher than for A. Every method starts with a cyclomatic score of 1, and every `case` in a switch counts as a path, so splitting code into methods and using switches raises the total.

Both implementations make the same decisions, because the rules require them. B has not removed those decisions. It has divided them into named pieces, each of which you can understand without holding the others in your head. Cognitive load depends on how much you must hold at once, not on the total amount there is to know. That is why the highest score per method tells you more about readability than the sum does.

### Checkpoints

1. B's cyclomatic sum is higher than A's, yet B is easier to read. What does that tell you about adding up complexity metrics across a class? Which number would you put in a quality gate?
2. Which of your manual counts in Task 2.2 can PMD not detect at all?
3. B has seven methods and A has one. *Clean Code* favors small methods; *A Philosophy of Software Design* warns against shallow methods whose interface is as complex as their body. Which of B's methods are deep, which are shallow, and would you inline any of them?

---

## Exercise 3 -- The Change Request

**Estimated time:** 20 minutes
**Topics covered:** the two values of software, change amplification, unknown unknowns

### Context

Exercises 1 and 2 measured the cost of reading the code. This exercise measures the cost of changing it, which is where the structural value of software is paid or lost. You make the same change in both implementations and record what it took.

The change request:

> Add a PLATINUM customer tier.
> - PLATINUM customers get a 15% discount. As before, discounts never stack.
> - STANDARD shipping is always free for PLATINUM customers, whatever the order amount.
> - Like GOLD customers, PLATINUM customers pay the STANDARD shipping price for EXPRESS. For PLATINUM, that means EXPRESS is free too.

### Task 3.1 -- Add the tier and its tests

Add `PLATINUM` to the end of `CustomerTier`:

```java
package com.example.orders;

public enum CustomerTier { STANDARD, SILVER, GOLD, PLATINUM }
```

Add these four tests to `OrderPricerContractTest`, directly above the `price` helper method:

```java
    @Test
    void platinumGetsFifteenPercentOff() {
        assertEquals(new PriceBreakdown(4000, 600, 0, 272, 3672),
                price(CustomerTier.PLATINUM, ShippingMethod.STANDARD, null, line(4000, 1)));
    }

    @Test
    void platinumStandardShippingIsAlwaysFree() {
        assertEquals(new PriceBreakdown(2000, 300, 0, 136, 1836),
                price(CustomerTier.PLATINUM, ShippingMethod.STANDARD, null, line(2000, 1)));
    }

    @Test
    void platinumPaysStandardShippingPriceForExpress() {
        assertEquals(new PriceBreakdown(4000, 600, 0, 272, 3672),
                price(CustomerTier.PLATINUM, ShippingMethod.EXPRESS, null, line(4000, 1)));
    }

    @Test
    void largerPromoDiscountWinsOverPlatinum() {
        assertEquals(new PriceBreakdown(6000, 1000, 0, 400, 5400),
                price(CustomerTier.PLATINUM, ShippingMethod.STANDARD, "SAVE10", line(6000, 1)));
    }
```

Before you compile, open `OrderPricerB` in the editor. IntelliJ has already underlined both `switch (tier)` expressions in red. Open `OrderPricerA`: nothing is underlined.

Now compile with Maven to see the same result from the build:

```powershell
mvn compile
```

The build fails with two errors, both in `OrderPricerB`:

```text
OrderPricerB.java:[50,23] the switch expression does not cover all possible input values
OrderPricerB.java:[74,16] the switch expression does not cover all possible input values
```

There are no errors in `OrderPricerA`. B uses switch expressions over the enum with no `default` branch, so the compiler requires every constant to be handled and points to each place a new tier needs a decision. A compiles cleanly. Keep that in mind for Task 3.3.

Commit the shared change, so that the next two commits each contain the change to one implementation only:

```powershell
git add -A
git commit -m "Add PLATINUM tier and its tests"
```

### Task 3.2 -- Change Implementation B

Start the timer. B needs three changes. The compiler found the first two for you. The third is a new rule, so no tool can point to it: you find it by reading the change request.

**Change 1: the PLATINUM discount (compiler error at line 50).** In `tierDiscount`, add a case for PLATINUM. The method becomes:

```java
    private static long tierDiscount(CustomerTier tier, long subtotal) {
        int percent = switch (tier) {
            case STANDARD -> 0;
            case SILVER -> 5;
            case GOLD -> 10;
            case PLATINUM -> 15;
        };
        return percentOf(subtotal, percent);
    }
```

**Change 2: EXPRESS at the standard price (compiler error at line 74).** In `expressAtStandardPrice`, add PLATINUM to the GOLD case. The method becomes:

```java
    private static boolean expressAtStandardPrice(CustomerTier tier) {
        return switch (tier) {
            case STANDARD, SILVER -> false;
            case GOLD, PLATINUM -> true;
        };
    }
```

Both compiler errors are now fixed. Run `mvn compile` to confirm that the build succeeds.

**Change 3: always-free STANDARD shipping (new rule).** Add this method directly below `expressAtStandardPrice`:

```java
    private static boolean standardShippingAlwaysFree(CustomerTier tier) {
        return switch (tier) {
            case STANDARD, SILVER, GOLD -> false;
            case PLATINUM -> true;
        };
    }
```

Then use it in `shipping`. Replace the `case STANDARD` line so that the method becomes:

```java
    private static long shipping(ShippingMethod requested, CustomerTier tier, long discountedSubtotal) {
        ShippingMethod charged = requested == ShippingMethod.EXPRESS && expressAtStandardPrice(tier)
                ? ShippingMethod.STANDARD
                : requested;
        return switch (charged) {
            case EXPRESS -> EXPRESS_SHIPPING;
            case STANDARD -> discountedSubtotal >= FREE_SHIPPING_THRESHOLD || standardShippingAlwaysFree(tier)
                    ? 0
                    : STANDARD_SHIPPING;
        };
    }
```

Why a new method with a switch, and not `|| tier == CustomerTier.PLATINUM`? A switch expression with no `default` must handle every tier. When someone adds the next tier, the compiler flags this method, exactly as it flagged changes 1 and 2 for you. A direct comparison with PLATINUM would compile without complaint, and the next developer would have to find it by reading. The new method costs a few more lines now, in exchange for the next change being found by the compiler.

Run only B's tests:

```powershell
mvn test -Dtest=OrderPricerBTest
```

All 20 tests pass. Stop the timer.

Record the results in the Exercise 3 table of `ASSESSMENT.md`: B needed 3 changes, the compiler found 2 of them and the change request supplied the third. Because the code was given to you, your time for B mostly measures typing. The rows that matter most for the comparison are the number of places and how you found them.

See what you changed, then commit:

```powershell
git diff --stat
git add -A
git commit -m "Support PLATINUM in implementation B"
```

### Task 3.3 -- Change Implementation A

Unlike Task 3.2, this task gives you no code. Finding the places to change in A is what this task measures. Hints are provided below if you get stuck.

Reset and start the timer. First, run A's tests as they are:

```powershell
mvn test -Dtest=OrderPricerATest
```

Expected result: the 16 original tests pass, and the 4 PLATINUM tests fail with an error, not a failed assertion:

```text
[ERROR] Tests run: 20, Failures: 0, Errors: 4, Skipped: 0
...
java.lang.ArrayIndexOutOfBoundsException: Index 3 out of bounds for length 3
        at com.example.orders.a.OrderPricerA.price(OrderPricerA.java:26)
```

This is the starting point, not a mistake in your setup. A compiled without complaint after you added PLATINUM, and the problem only shows up when the code runs.

Now make A handle PLATINUM, using the three rules in the change request. Keep the existing style of A: this exercise measures what the change costs in A as written, not what a rewrite would cost. After each edit, rerun the command above and count the runs.

Continue until all 20 of A's tests pass, then stop the timer.

<details>
<summary>Hint 1: the crash</summary>

Line 26 is `long d = (st * PCT[t] + 50) / 100;`. `t` is the tier's position in the `CustomerTier` enum, and PLATINUM is in position 3. `PCT` has only three entries, for positions 0 to 2. Add the PLATINUM discount percentage to the end of the array.

After this change, run the tests again. All four PLATINUM tests still fail, but now with wrong shipping amounts: the tests expect `shippingCents=0`.

</details>

<details>
<summary>Hint 2: the express rule</summary>

Look at the `if` on line 37 and ignore the comment above it. What does `t != 2` mean in terms of tiers? For which tiers should EXPRESS be charged at the full $19.99 now that PLATINUM exists?

</details>

<details>
<summary>Hint 3: the new rule</summary>

PLATINUM customers get STANDARD shipping free whatever the order amount. The free-shipping decision is the `if (amt >= 10000)` on line 40. It needs a second condition that is true for PLATINUM.

</details>

<details>
<summary>Hint 4: all three changes</summary>

1. Line 11: `private static final int[] PCT = {0, 5, 10, 15};`
2. Line 37: change `t != 2` to `t < 2`, so that only STANDARD and SILVER pay full price for EXPRESS.
3. Line 40: change the condition to `amt >= 10000 || t == 3`.

</details>

Record the same measurements as for B in the Exercise 3 table of `ASSESSMENT.md`: the time, the number of places you changed, how you found each place (compiler, test failure, reading or a hint), and the number of test runs.

See what you changed, then commit:

```powershell
git diff --stat
git add -A
git commit -m "Support PLATINUM in implementation A"
```

### Task 3.4 -- Confirm and compare

Do this task only after A's 20 tests pass in Task 3.3. If you run the whole suite while A is unchanged, B's 20 tests pass and A's 4 PLATINUM tests fail with `ArrayIndexOutOfBoundsException`. In that case, go back to Task 3.3.

Run the whole suite:

```powershell
mvn test
```

Expected:

```text
Tests run: 40, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Compare your two rows in the Exercise 3 table.

### What happened in A

Read this after you finish Task 3.3.

- **The crash.** `PCT[t]` indexes an array with the enum's position. Adding a fourth constant made the index 3, past the end of the array. Nothing in `CustomerTier` tells you that another class depends on the order of its constants.
- **The hidden express rule.** `t != 2` means "not GOLD". It does not mention GOLD, and the comment above it describes a different rule. Extending the array fixes the crash, but PLATINUM customers are then still charged $19.99 for EXPRESS. Only a failing test reveals this.
- **The new shipping rule** has no obvious home in A. It ends up as another literal comparison, such as `|| t == 3`.

These are the symptoms of complexity that Ousterhout names: *change amplification* (one conceptual change requires edits in several places), *cognitive load*, and *unknown unknowns* (it is not obvious what must change). In B, the compiler found two of the three places for you. In A, the tests found them, and only because the tests existed.

### Checkpoints

1. Suppose A had no tests. Which PLATINUM rules would have been wrong in production, and who would have found out first?
2. `git diff --stat` probably shows more lines changed in B than in A. Does that mean the change cost more in B? What is a better measure of change cost?
3. Is A easier or harder to read after your change than before? What does that say about what happens to structure when only behavior is valued?

---

## Exercise 4 -- Essential Complexity, Accidental Complexity and Debt

**Estimated time:** 8 minutes
**Topics covered:** essential and accidental complexity (Brooks), Fowler's technical debt quadrant, the economics of craftsmanship

### Context

Brooks separates the complexity that is inherent in the problem (essential) from the complexity we add in how we solve it (accidental). The nine rules in Task 2.3 are the essential complexity of order pricing. Everything else in the code is accidental. It may still be necessary, but it is a choice.

### Task 4.1 -- Separate essential from accidental in A

Go through `OrderPricerA` line by line. For each line or group of lines, note the rule number it implements, or "accidental" if it serves no rule. List the accidental items in the Exercise 4 section of `ASSESSMENT.md`.

### Task 4.2 -- Place A in the technical debt quadrant

Fowler classifies technical debt on two axes:

| | Reckless | Prudent |
|---|---|---|
| **Deliberate** | "We don't have time for design." | "We must ship now and deal with the consequences." |
| **Inadvertent** | "What's layering?" | "Now we know how we should have done it." |

Decide where A belongs and write one or two sentences of justification in `ASSESSMENT.md`. There is no single correct answer. Note what you would need to know about how A was written in order to be sure.

### Task 4.3 -- Write your conclusion

Complete the last line of the worksheet: which implementation would you rather maintain, and what is your main piece of evidence? Use a measurement from this lab, not a general principle.

### Checkpoints

1. Could any correct implementation of the nine rules be much simpler than B? If you wanted the code to be simpler still, what would have to change: the code or the rules?
2. If A were in a code base you worked on, would you refactor it now, when the next change request arrives, or never? What would justify the cost?

---

## Summary and Reflection

You compared two implementations with identical behavior and measured the difference in their structure.

| Exercise | Topic | Key Insight |
|---|---|---|
| 1 -- First read | Cognitive load | You can measure cognitive load by attempting a task and noting what you had to hold in mind. |
| 2 -- Measurement | Metrics and manual inventory | Good structure divides essential decisions into pieces you can understand one at a time; it does not make the decisions disappear. Several of the costliest problems are invisible to tools. |
| 3 -- Change request | Two values of software | Structure determines what a change costs and whether the code itself tells you where to make it. |
| 4 -- Debt | Essential versus accidental complexity | Most of A's difficulty is accidental, so it can be removed without changing a single rule. |

### Final Reflection Questions

1. Your measurements came from one small class. How would the gap between A and B grow in a code base of hundreds of classes written in A's style?
2. Write a one-sentence definition of well-crafted code that uses only things you measured in this lab.

---

*End of Lab 1*
