# Lab 1 -- Comparing Two Implementations for Cognitive Load
## Worked Solution

> **Course:** Clean Code: Software Craftsmanship
> **Module:** I. Craftsmanship Defined
> **Version:** December 6, 2026 (final)

---

## How to Use This Solution

- The code below is the finished project at the end of Exercise 3. Files that the lab does not change are included so that you can rebuild the whole project from this file.
- The answers to Exercise 1 have exact values. Check yours against them.
- Many of the other questions involve trade-offs and have no single correct answer. For those, this file gives points to consider. Your own reasoning, supported by your measurements, matters more than agreeing with the points listed here. They are also starting points for the class discussion.
- The PMD scores below were measured with PMD 7.17.0, the version that `maven-pmd-plugin` 3.28.0 runs. Other PMD versions can differ slightly. The comparison between A and B is what matters, not the exact numbers.

---

## Project Structure

```text
order-pricing/
  pom.xml
  cognitive-load-rules.xml
  ASSESSMENT.md
  src/main/java/com/example/orders/
    CustomerTier.java
    ShippingMethod.java
    OrderLine.java
    Order.java
    PriceBreakdown.java
    OrderPricer.java
    a/OrderPricerA.java
    b/OrderPricerB.java
  src/test/java/com/example/orders/
    OrderPricerContractTest.java
    OrderPricerATest.java
    OrderPricerBTest.java
```

---

## Exercise 1 -- Answers

### Implementation A

**A1. SILVER, 2 x $35.00, `SAVE10`, EXPRESS.** Shipping is **$19.99** and the total is **$84.79**.

- `st` = 2 x 3500 = 7000.
- `t` = 1 (SILVER is the second constant), so `PCT[1]` = 5 and `d` = (7000 x 5 + 50) / 100 = 350.
- The promo applies because `st` >= 5000, and 1000 > 350, so `d` becomes 1000.
- `amt` = 7000 - 1000 = 6000.
- The shipping is EXPRESS and `t` != 2, so `sh` = 1999.
- `tx` = (6000 x 8 + 50) / 100 = 480.
- `amt` is reassigned to 6000 + 1999 + 480 = 8479.

**A2. What is `p` for?** Nothing. It is set to `true` when the promo wins but is never read. It is dead code that every reader has to check before they can ignore it. IntelliJ grays `p` out with the inspection "The value assigned is never used". If you noticed that, a tool answered the question for you. That is one reason a good IDE reduces cognitive load, but only for the problems it can recognize.

**A3. Free EXPRESS for GOLD?** Yes. For GOLD (`t` == 2) the `if` is false, so EXPRESS falls through to the STANDARD shipping logic: free when the discounted subtotal is at least $100.00, otherwise $7.99. The comment `// gold gets free shipping` is wrong. GOLD customers pay the standard price for express, which is free only above the threshold.

### Implementation B

**B1. GOLD, 3 x $30.00, `SAVE10`, EXPRESS.** The discount is **$10.00**, shipping is **$7.99** and the total is **$94.39**.

- Subtotal 9000. Tier discount is 10% = 900, the promo discount is 1000, and the larger wins: 1000.
- Discounted subtotal 8000.
- `expressAtStandardPrice(GOLD)` is true, so the order is charged as STANDARD. 8000 is below the 10000 threshold, so shipping is 799.
- Tax = 8% of 8000 = 640. Total = 8000 + 799 + 640 = 9439.

**B2. STANDARD, 1 x $104.00, `SAVE10`, STANDARD.** Shipping is **$7.99**. The promo brings the discounted subtotal to $94.00, and the free shipping threshold applies after the discount. (The total is $109.51, which was not asked.)

**B3. Free EXPRESS for SILVER?** No. `expressAtStandardPrice(SILVER)` is false, so EXPRESS is always $19.99.

### Checkpoint discussion points

1. **What slowed you down in A.** Most people name A1, and specifically one of: working out that `t` is an enum position, decoding `PCT[t]`, the nested promo condition, or tracking `amt`, which changes meaning halfway through the method. Each is a fact the reader must build and hold, not something the code states.
2. **The comment.** It is false. The only way to know is to read the code it describes, which means the comment added work instead of saving it. A wrong comment is worse than none, because a reader who trusts it gets the wrong answer.
3. **Order effect.** Reading B second gave you the domain for free, so B's advantage is overstated. Fairer designs: half the group reads each one first; or different people read each one; or the questions require details that are specific to each implementation. Even with the bias, almost everyone finds that A1 requires more simultaneous facts than B1.

---

## Exercise 2 -- Expected Measurements

### PMD scores (starter code)

| Method | A cognitive | A cyclomatic | B cognitive | B cyclomatic |
|---|---|---|---|---|
| `price` | 14 | 12 | 1 | 2 |
| `subtotal` | | | 3 | 4 |
| `tierDiscount` | | | 0 (not listed) | 4 |
| `promoDiscount` | | | 2 | 2 |
| `shipping` | | | 3 | 6 |
| `expressAtStandardPrice` | | | 0 (not listed) | 4 |
| `percentOf` | | | 0 (not listed) | 1 |
| **Highest** | **14** | **12** | **3** | **6** |
| **Sum** | **14** | **12** | **9** | **23** |

The highest scores differ sharply: no method of B asks you to follow more than a few decisions at once, while A's single method asks you to follow all of them.

The sums are the central result of Exercise 2. B's cognitive sum is lower than A's, but not by as much as the maximums suggest, and B's cyclomatic sum is almost twice A's. B makes the same decisions as A because the rules require them. Splitting them into seven methods adds a base path of 1 per method, and each switch case counts as a path. A total over a class measures how much logic there is. The highest score per method comes closer to measuring how hard any one piece is to read.

### Manual inventory

| Indicator | A | B |
|---|---|---|
| Names to decode | 10: `o`, `l`, `st`, `t`, `d`, `p`, `amt`, `sh`, `tx`, `PCT` | 0 to 1 (`charged` may need a second look) |
| Unnamed literals with business meaning | About 9: `5000`, `1000` (twice), `10000`, `1999`, `799`, `8`, `2`, `{0, 5, 10}`, `"SAVE10"` | The percentages 0, 5 and 10 and `"SAVE10"`, each written next to the name of what it means; amounts and thresholds are named constants |
| Reassigned local variables | 4: `st`, `d`, `p`, `amt` | 1: `subtotal`, as a loop accumulator |
| Facts not visible in the code | The order of the enum constants drives `PCT` and `t != 2`; `amt` means two different things; `p` is unused | None beyond the rules. The rounding rule is stated in the class comment |
| Wrong or misleading comments | 1 | 0 |

Your counts may differ slightly depending on what you count as "decoding". The size of the gap is what matters.

### Checkpoint discussion points

1. **Higher sum, easier to read.** Summed metrics measure how much logic a class contains, and splitting a method into well-named pieces raises the cyclomatic sum even though it makes the code easier to understand. Cognitive load depends on how much you must hold *at once*, not on the total. A quality gate should therefore limit the score per method (both SonarQube and PMD work this way), not the sum per class. B's decisions are each behind a name that says what they decide, so you can read `price` as a summary and look at one detail at a time. In A, every decision sits in the same scope with shared mutable variables, so understanding any line requires the state built up by all the lines before it.
2. **What PMD cannot see.** Names, the meaning of literals, the dependency on enum order, the unused variable `p` (IntelliJ's inspections and other PMD rules do catch this one), the change of meaning of `amt`, and the wrong comment. Several of the costliest problems in A are invisible to complexity metrics. Tools support judgment; they do not replace it.
3. **Deep or shallow.** Points to consider:
   - `subtotal`, `tierDiscount`, `promoDiscount` and `shipping` each hide a rule behind a simple interface. They are reasonably deep for their size.
   - `percentOf` is tiny, but it hides the rounding rule and is used twice, which justifies it.
   - `expressAtStandardPrice` is shallow: its body is barely more than its name. Ousterhout might inline it. The counter-argument is that it names a business rule and, as an exhaustive switch, makes the compiler flag it when a tier is added. Exercise 3 shows that benefit.
   - Martin might split `shipping` further. Doing so would add interfaces without hiding much more.
   - Either school would agree that A's single method is the wrong extreme.

---

## Exercise 3 -- The Change Request

### What changes

| | Implementation A | Implementation B |
|---|---|---|
| Discount | Extend `PCT` to `{0, 5, 10, 15}` | Add `case PLATINUM -> 15` (flagged by the compiler) |
| EXPRESS at standard price | Change `t != 2` to `t < 2` | Add `PLATINUM` to the `GOLD` case (flagged by the compiler) |
| Always-free STANDARD shipping | Add `\|\| t == 3` to the threshold test | Add `standardShippingAlwaysFree` as an exhaustive switch and use it in `shipping` |
| How the places were found | Crash in a test, then two assertion failures | Two compiler errors, then the new rule from the change request |
| Typical test runs to green | 3 or more | 1 or 2 |

### Typical results

- **Time.** The lab gives you the code for B, so B's time mostly measures typing. The time for A is the interesting one: it is usually longer than the change itself justifies, even though A is the second change and you already know the rules. Most of that time goes to finding `t != 2` after fixing the array.
- **Lines changed.** `git diff --stat` usually shows more lines for B than for A, because B gains a new method. A's change is three small edits.

### Checkpoint discussion points

1. **Without tests.** The array crash would still be found quickly, because every PLATINUM order would fail. The two shipping errors would not: PLATINUM customers would be silently overcharged, $7.99 for standard shipping and $19.99 for express. The first people to notice would be customers or the support team. That is the difference between a visible failure and an unknown unknown.
2. **Lines are a poor measure.** B's diff is larger because it adds a named rule that the compiler can check. Better measures of change cost: the number of places you had to *find* (not edit), whether the tools told you where they were, the time to green, the number of failed attempts, and the risk of missing one. By those measures B is cheaper.
3. **A after the change.** It is harder to read: `t < 2` and `t == 3` are new magic numbers, and the misleading comment is now even further from the truth. Each change made in A's style adds to its accidental complexity. Structure that is never valued decays with every behavior change, which is why the structural value of software is the one that tends to be lost.

---

## Exercise 4 -- Points to Consider

### Accidental complexity in A

Every item below is unrelated to any of the nine rules:

- Abbreviated names (`o`, `st`, `t`, `d`, `p`, `amt`, `sh`, `tx`, `PCT`).
- Using the enum's position (`ordinal()`) as a data key, which couples `OrderPricerA` to the order of the constants in `CustomerTier`.
- Discount percentages stored in a parallel array instead of next to the tier they belong to.
- The unused flag `p`.
- `amt` reused for two different quantities.
- Literals for every amount, threshold and rate.
- The misleading comment.
- The nested `if` inside `else` for shipping, where one condition per shipping rule would do.
- The empty-order check placed after `st` is declared, which separates the declaration from its use.

Everything else in A, the arithmetic and the comparisons, implements rules 1 to 9. B contains the same essential parts.

### The technical debt quadrant

Points to consider:

- **Reckless and inadvertent** is the most common reading. The style suggests a developer who did not see the cost of what they were writing, not one who weighed it.
- **Reckless and deliberate** fits if A was written by someone who knew better and skipped the design to meet a deadline.
- **Prudent and deliberate** is hard to argue. A is not faster to write than B, so it is difficult to name what was gained in exchange for the debt.
- **Prudent and inadvertent** would describe code written well with the knowledge available at the time and outgrown later. Nothing in A depended on knowledge that arrived later.
- The code alone cannot settle the question. You would need to know who wrote it, under what pressure, and whether they knew the alternatives. The quadrant classifies decisions, not code.

### Checkpoint discussion points

1. **Simpler than B.** Only modestly in code. Some might use a map instead of switch expressions, or merge the two tier switches into one tier-benefits table. Those are differences of taste. A substantially simpler implementation would need simpler rules, for example a single discount mechanism instead of tier-or-promo, or one shipping rule. A craftsman sometimes contributes most by questioning accidental complexity in the requirements themselves, as long as it is accidental for the business too.
2. **When to refactor A.** A common professional answer is "when the next change arrives", under the protection of the contract tests that already exist: refactor first, then make the change. Arguments for now: pricing is business-critical, A will keep changing, and its unknown unknowns turn into incorrect charges. Arguments for never: if A never changes again, its structure costs nothing. Structure has value only in proportion to the expected change. Module VI returns to this with the tidy-first question.

---

## Final Reflection Points

1. **At scale.** The costs compound. In a large code base, unknown unknowns such as ordinal coupling cross class and team boundaries, where no test suite covers every combination. Reading time dominates development time, so a constant overhead on every read adds up to a large share of total effort. That is the economic argument for craftsmanship in Module I.
2. **A measured definition.** Many forms are good. For example: "Well-crafted code lets a reader answer a question about its behavior without reconstructing hidden facts, and lets a developer find every place a change must be made with the help of the compiler and tests rather than by searching."

---

## Source Files

The files below are the finished project. Files marked *(changed in Exercise 3)* differ from the starter code.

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

### `src/main/java/com/example/orders/CustomerTier.java` *(changed in Exercise 3)*

```java
package com.example.orders;

public enum CustomerTier { STANDARD, SILVER, GOLD, PLATINUM }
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

### `src/main/java/com/example/orders/a/OrderPricerA.java` *(changed in Exercise 3)*

This is a minimal change in A's existing style, as Task 3.3 asks. It is not a recommended design.

```java
package com.example.orders.a;

import com.example.orders.Order;
import com.example.orders.OrderLine;
import com.example.orders.OrderPricer;
import com.example.orders.PriceBreakdown;
import com.example.orders.ShippingMethod;

public class OrderPricerA implements OrderPricer {

    private static final int[] PCT = {0, 5, 10, 15};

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
        if (o.shipping() == ShippingMethod.EXPRESS && t < 2) {
            sh = 1999;
        } else {
            if (amt >= 10000 || t == 3) {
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

### `src/main/java/com/example/orders/b/OrderPricerB.java` *(changed in Exercise 3)*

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
            case PLATINUM -> 15;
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
            case STANDARD -> discountedSubtotal >= FREE_SHIPPING_THRESHOLD || standardShippingAlwaysFree(tier)
                    ? 0
                    : STANDARD_SHIPPING;
        };
    }

    private static boolean expressAtStandardPrice(CustomerTier tier) {
        return switch (tier) {
            case STANDARD, SILVER -> false;
            case GOLD, PLATINUM -> true;
        };
    }

    private static boolean standardShippingAlwaysFree(CustomerTier tier) {
        return switch (tier) {
            case STANDARD, SILVER, GOLD -> false;
            case PLATINUM -> true;
        };
    }

    private static long percentOf(long cents, int percent) {
        return (cents * percent + 50) / 100;
    }
}
```

### `src/test/java/com/example/orders/OrderPricerContractTest.java` *(changed in Exercise 3)*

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
