# Lab 3 -- Making a Component Thread Safe
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** III. Code Structure
> **Version:** December 6, 2026

This file contains every file you create in Lab 3, grouped by setup step and exercise. It is a backup of the code in the lab instructions. Use it if you lose your place or need to reset a file. The finished project, with the same files, is also in `Lab 3 Solution.md`.

---

## Project Structure

```text
inventory/
  pom.xml                                       Setup Step 2
  ASSESSMENT.md                                 Setup Step 3
  src/main/java/com/example/inventory/
    Inventory.java                              Setup Step 4
    unsafe/UnsafeInventory.java                 Setup Step 5
    locked/LockedInventory.java                 Exercise 2
    functional/StockLevels.java                 Exercise 3
    functional/AtomicInventory.java             Exercise 3
  src/test/java/com/example/inventory/
    InventoryContractTest.java                  Setup Step 6, replaced in Exercise 1
    UnsafeInventoryTest.java                    Setup Step 6, replaced in Exercise 1
    LockedInventoryTest.java                    Exercise 2
    StockLevelsTest.java                        Exercise 3
    AtomicInventoryTest.java                    Exercise 3
    ThroughputCheck.java                        Exercise 4
```

## Step 1 -- Create a Maven project

In IntelliJ IDEA, choose **File > New > Project**, select the **Java** generator, and use these settings:

| Field | Value |
|---|---|
| Name | `inventory` |
| Location | `C:\labs\lab3` |
| Create Git repository | Unchecked |
| Build system | Maven |
| JDK | 25 |
| Add sample code | Unchecked |
| GroupId | `com.example` |
| ArtifactId | `inventory` |

If IntelliJ creates a `Main.java` file, delete it and the empty `com.example` package.

---

## Setup Step 2 -- The POM

Replace the generated `pom.xml` with this file, then press **Ctrl+Shift+O** to load the Maven changes.

### `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>inventory</artifactId>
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
        </plugins>
    </build>
</project>
```

## Setup Step 3 -- The worksheet

### `ASSESSMENT.md`

```markdown
# Lab 3 Assessment Worksheet

## Exercise 1 -- The failure

| Run | Units reserved (expected 100000) | Units left (expected 0) |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |

## Exercise 4 -- Throughput

Copy the Reservations/ms and Correct columns from the ThroughputCheck output.

| Version | 1 thread, 1 SKU | 8 threads, 1 SKU | 1 thread, 100 SKUs | 8 threads, 100 SKUs | Any NO in Correct? |
|---|---|---|---|---|---|
| unsafe | | | | | |
| locked | | | | | |
| atomic | | | | | |

## Exercise 5 -- Comparison

| Measure | Locked | Functional core |
|---|---|---|
| Stress test passes | | |
| Lines changed or added compared with the unsafe version | | |
| Places a future developer must remember to protect | | |
| Can the business rule be tested without threads? | | |
| Reservations/ms, 8 threads, 1 SKU | | |
| Reservations/ms, 8 threads, 100 SKUs | | |

Which version would you choose for this component, and why?

What would change your answer?
```

## Setup Step 4 -- The interface

Package `com.example.inventory` under `src/main/java`.

### `src/main/java/com/example/inventory/Inventory.java`

```java
package com.example.inventory;

/**
 * Stock levels for products, identified by SKU. Reserving stock takes units out of
 * what is available. Implementations must never reserve more units than are in stock.
 */
public interface Inventory {

    /**
     * Reserves the given quantity if enough units are available.
     *
     * @return true if the units were reserved, false if there was not enough stock
     * @throws IllegalArgumentException if quantity is not positive
     */
    boolean reserve(String sku, int quantity);

    /** The number of units of the SKU that are still available. Unknown SKUs have none. */
    int available(String sku);
}
```

## Setup Step 5 -- The unsafe version

Package `com.example.inventory.unsafe` under `src/main/java`.

### `src/main/java/com/example/inventory/unsafe/UnsafeInventory.java`

```java
package com.example.inventory.unsafe;

import java.util.HashMap;
import java.util.Map;

import com.example.inventory.Inventory;

public class UnsafeInventory implements Inventory {

    private final Map<String, Integer> stock = new HashMap<>();

    public UnsafeInventory(Map<String, Integer> initialStock) {
        stock.putAll(initialStock);
    }

    @Override
    public boolean reserve(String sku, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive: " + quantity);
        }
        int available = stock.getOrDefault(sku, 0);
        if (available < quantity) {
            return false;
        }
        stock.put(sku, available - quantity);
        return true;
    }

    @Override
    public int available(String sku) {
        return stock.getOrDefault(sku, 0);
    }
}
```

## Setup Step 6 -- Tests

Package `com.example.inventory` under `src/test/java`. These are the versions before Exercise 1.

### `src/test/java/com/example/inventory/InventoryContractTest.java`

```java
package com.example.inventory;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.Map;

import org.junit.jupiter.api.Test;

/**
 * The behavior every Inventory must have, written once and run against each version.
 */
abstract class InventoryContractTest {

    protected abstract Inventory create(Map<String, Integer> initialStock);

    @Test
    void reservesStockWhenEnoughIsAvailable() {
        Inventory inventory = create(Map.of("SKU-1", 10));
        assertTrue(inventory.reserve("SKU-1", 3));
        assertEquals(7, inventory.available("SKU-1"));
    }

    @Test
    void refusesWhenNotEnoughStockAndLeavesStockUnchanged() {
        Inventory inventory = create(Map.of("SKU-1", 2));
        assertFalse(inventory.reserve("SKU-1", 3));
        assertEquals(2, inventory.available("SKU-1"));
    }

    @Test
    void canReserveTheLastUnitButNotMore() {
        Inventory inventory = create(Map.of("SKU-1", 1));
        assertTrue(inventory.reserve("SKU-1", 1));
        assertFalse(inventory.reserve("SKU-1", 1));
        assertEquals(0, inventory.available("SKU-1"));
    }

    @Test
    void unknownSkuHasNoStock() {
        Inventory inventory = create(Map.of("SKU-1", 5));
        assertEquals(0, inventory.available("SKU-2"));
        assertFalse(inventory.reserve("SKU-2", 1));
    }

    @Test
    void rejectsQuantitiesThatAreNotPositive() {
        Inventory inventory = create(Map.of("SKU-1", 5));
        assertThrows(IllegalArgumentException.class, () -> inventory.reserve("SKU-1", 0));
    }
}
```

### `src/test/java/com/example/inventory/UnsafeInventoryTest.java`

```java
package com.example.inventory;

import java.util.Map;

import com.example.inventory.unsafe.UnsafeInventory;

class UnsafeInventoryTest extends InventoryContractTest {

    @Override
    protected Inventory create(Map<String, Integer> initialStock) {
        return new UnsafeInventory(initialStock);
    }
}
```

## Setup Step 7 -- Check the build

```powershell
mvn test
```

Expected: `Tests run: 5, Failures: 0, Errors: 0, Skipped: 0`. Then:

```powershell
git init
git add -A
git commit -m "Starter project"
```

---

## Exercise 1 -- The stress test

These replace the two test classes from Setup Step 6.

### `src/test/java/com/example/inventory/InventoryContractTest.java`

```java
package com.example.inventory;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.concurrent.atomic.AtomicInteger;

import org.junit.jupiter.api.Test;

/**
 * The behavior every Inventory must have, written once and run against each version.
 */
abstract class InventoryContractTest {

    private static final int THREADS = 8;
    private static final int STOCK = 100_000;
    private static final int ROUNDS = 10;

    protected abstract Inventory create(Map<String, Integer> initialStock);

    @Test
    void reservesStockWhenEnoughIsAvailable() {
        Inventory inventory = create(Map.of("SKU-1", 10));
        assertTrue(inventory.reserve("SKU-1", 3));
        assertEquals(7, inventory.available("SKU-1"));
    }

    @Test
    void refusesWhenNotEnoughStockAndLeavesStockUnchanged() {
        Inventory inventory = create(Map.of("SKU-1", 2));
        assertFalse(inventory.reserve("SKU-1", 3));
        assertEquals(2, inventory.available("SKU-1"));
    }

    @Test
    void canReserveTheLastUnitButNotMore() {
        Inventory inventory = create(Map.of("SKU-1", 1));
        assertTrue(inventory.reserve("SKU-1", 1));
        assertFalse(inventory.reserve("SKU-1", 1));
        assertEquals(0, inventory.available("SKU-1"));
    }

    @Test
    void unknownSkuHasNoStock() {
        Inventory inventory = create(Map.of("SKU-1", 5));
        assertEquals(0, inventory.available("SKU-2"));
        assertFalse(inventory.reserve("SKU-2", 1));
    }

    @Test
    void rejectsQuantitiesThatAreNotPositive() {
        Inventory inventory = create(Map.of("SKU-1", 5));
        assertThrows(IllegalArgumentException.class, () -> inventory.reserve("SKU-1", 0));
    }

    @Test
    void neverReservesMoreThanIsInStock() throws Exception {
        for (int round = 1; round <= ROUNDS; round++) {
            Inventory inventory = create(Map.of("SKU-1", STOCK));
            int reserved = reserveOneUnitAtATimeConcurrently(inventory, "SKU-1", STOCK * 2);
            assertEquals(STOCK, reserved, "Round " + round + ": units reserved");
            assertEquals(0, inventory.available("SKU-1"), "Round " + round + ": units left");
        }
    }

    /**
     * Starts THREADS threads at the same moment. Together they make the given number of
     * attempts to reserve one unit. Returns how many attempts succeeded.
     */
    private int reserveOneUnitAtATimeConcurrently(Inventory inventory, String sku, int attempts)
            throws Exception {
        CountDownLatch startTogether = new CountDownLatch(1);
        AtomicInteger reserved = new AtomicInteger();
        List<Future<?>> workers = new ArrayList<>();
        try (ExecutorService executor = Executors.newFixedThreadPool(THREADS)) {
            for (int t = 0; t < THREADS; t++) {
                workers.add(executor.submit(() -> {
                    startTogether.await();
                    for (int i = 0; i < attempts / THREADS; i++) {
                        if (inventory.reserve(sku, 1)) {
                            reserved.incrementAndGet();
                        }
                    }
                    return null;
                }));
            }
            startTogether.countDown();
        }
        for (Future<?> worker : workers) {
            worker.get();
        }
        return reserved.get();
    }
}
```

### `src/test/java/com/example/inventory/UnsafeInventoryTest.java`

```java
package com.example.inventory;

import java.util.Map;

import org.junit.jupiter.api.Disabled;

import com.example.inventory.unsafe.UnsafeInventory;

@Disabled("Not thread safe: fails neverReservesMoreThanIsInStock. Kept to show the race condition.")
class UnsafeInventoryTest extends InventoryContractTest {

    @Override
    protected Inventory create(Map<String, Integer> initialStock) {
        return new UnsafeInventory(initialStock);
    }
}
```

---

## Exercise 2 -- The locked version

### `src/main/java/com/example/inventory/locked/LockedInventory.java`

```java
package com.example.inventory.locked;

import java.util.HashMap;
import java.util.Map;

import com.example.inventory.Inventory;

public class LockedInventory implements Inventory {

    private final Map<String, Integer> stock = new HashMap<>();

    public LockedInventory(Map<String, Integer> initialStock) {
        stock.putAll(initialStock);
    }

    @Override
    public synchronized boolean reserve(String sku, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive: " + quantity);
        }
        int available = stock.getOrDefault(sku, 0);
        if (available < quantity) {
            return false;
        }
        stock.put(sku, available - quantity);
        return true;
    }

    @Override
    public synchronized int available(String sku) {
        return stock.getOrDefault(sku, 0);
    }
}
```

### `src/test/java/com/example/inventory/LockedInventoryTest.java`

```java
package com.example.inventory;

import java.util.Map;

import com.example.inventory.locked.LockedInventory;

class LockedInventoryTest extends InventoryContractTest {

    @Override
    protected Inventory create(Map<String, Integer> initialStock) {
        return new LockedInventory(initialStock);
    }
}
```

---

## Exercise 3 -- The functional version

### `src/main/java/com/example/inventory/functional/StockLevels.java`

```java
package com.example.inventory.functional;

import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

/**
 * An immutable snapshot of stock levels. Nothing in this class changes after construction:
 * reserving stock returns a new snapshot. Every method is a pure function of its inputs.
 */
public record StockLevels(Map<String, Integer> quantities) {

    public StockLevels {
        quantities = Map.copyOf(quantities);
    }

    public int available(String sku) {
        return quantities.getOrDefault(sku, 0);
    }

    /**
     * The stock levels after reserving the given quantity, or empty if there is not enough stock.
     *
     * @throws IllegalArgumentException if quantity is not positive
     */
    public Optional<StockLevels> reserve(String sku, int quantity) {
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be positive: " + quantity);
        }
        int available = available(sku);
        if (available < quantity) {
            return Optional.empty();
        }
        Map<String, Integer> next = new HashMap<>(quantities);
        next.put(sku, available - quantity);
        return Optional.of(new StockLevels(next));
    }
}
```

### `src/main/java/com/example/inventory/functional/AtomicInventory.java`

```java
package com.example.inventory.functional;

import java.util.Map;
import java.util.Optional;
import java.util.concurrent.atomic.AtomicReference;

import com.example.inventory.Inventory;

/**
 * The imperative shell around StockLevels. The only shared, changing thing is one reference
 * to the current snapshot, and it is only ever replaced as a whole, atomically.
 */
public class AtomicInventory implements Inventory {

    private final AtomicReference<StockLevels> current;

    public AtomicInventory(Map<String, Integer> initialStock) {
        current = new AtomicReference<>(new StockLevels(initialStock));
    }

    @Override
    public boolean reserve(String sku, int quantity) {
        while (true) {
            StockLevels before = current.get();
            Optional<StockLevels> after = before.reserve(sku, quantity);
            if (after.isEmpty()) {
                return false;
            }
            if (current.compareAndSet(before, after.get())) {
                return true;
            }
            // Another thread replaced the snapshot after we read it. Try again with the new one.
        }
    }

    @Override
    public int available(String sku) {
        return current.get().available(sku);
    }
}
```

### `src/test/java/com/example/inventory/StockLevelsTest.java`

```java
package com.example.inventory;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

import org.junit.jupiter.api.Test;

import com.example.inventory.functional.StockLevels;

/**
 * Tests for the functional core. No threads, no timing, no setup: pure inputs and outputs.
 */
class StockLevelsTest {

    @Test
    void reservingReturnsNewLevelsAndLeavesTheOriginalUnchanged() {
        StockLevels before = new StockLevels(Map.of("SKU-1", 10));
        StockLevels after = before.reserve("SKU-1", 3).orElseThrow();
        assertEquals(7, after.available("SKU-1"));
        assertEquals(10, before.available("SKU-1"));
    }

    @Test
    void notEnoughStockGivesNoNewLevels() {
        StockLevels levels = new StockLevels(Map.of("SKU-1", 2));
        assertEquals(Optional.empty(), levels.reserve("SKU-1", 3));
    }

    @Test
    void changingTheInputMapLaterHasNoEffect() {
        Map<String, Integer> input = new HashMap<>(Map.of("SKU-1", 10));
        StockLevels levels = new StockLevels(input);
        input.put("SKU-1", 0);
        assertEquals(10, levels.available("SKU-1"));
    }

    @Test
    void theQuantitiesCannotBeModified() {
        StockLevels levels = new StockLevels(Map.of("SKU-1", 10));
        assertThrows(UnsupportedOperationException.class, () -> levels.quantities().put("SKU-1", 0));
    }

    @Test
    void sameInputGivesEqualResults() {
        StockLevels levels = new StockLevels(Map.of("SKU-1", 10));
        assertEquals(levels.reserve("SKU-1", 4), levels.reserve("SKU-1", 4));
        assertTrue(levels.reserve("SKU-1", 4).isPresent());
    }
}
```

### `src/test/java/com/example/inventory/AtomicInventoryTest.java`

```java
package com.example.inventory;

import java.util.Map;

import com.example.inventory.functional.AtomicInventory;

class AtomicInventoryTest extends InventoryContractTest {

    @Override
    protected Inventory create(Map<String, Integer> initialStock) {
        return new AtomicInventory(initialStock);
    }
}
```

---

## Exercise 4 -- The throughput check

### `src/test/java/com/example/inventory/ThroughputCheck.java`

```java
package com.example.inventory;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

import com.example.inventory.functional.AtomicInventory;
import com.example.inventory.locked.LockedInventory;
import com.example.inventory.unsafe.UnsafeInventory;

/**
 * A simple timed comparison of the three versions. Not a rigorous benchmark: see the lab
 * instructions for its limits. Run it from IntelliJ with the green arrow next to main.
 */
public class ThroughputCheck {

    private static final int RESERVATIONS = 1_000_000;

    public static void main(String[] args) throws Exception {
        Map<String, Function<Map<String, Integer>, Inventory>> versions = new LinkedHashMap<>();
        versions.put("unsafe", UnsafeInventory::new);
        versions.put("locked", LockedInventory::new);
        versions.put("atomic", AtomicInventory::new);

        System.out.println("Warming up...");
        for (int i = 0; i < 3; i++) {
            for (var factory : versions.values()) {
                run(factory, 4, 10);
            }
        }

        System.out.printf("%n%-8s %8s %6s %10s %16s %8s%n",
                "Version", "Threads", "SKUs", "Time (ms)", "Reservations/ms", "Correct");
        for (int skus : List.of(1, 100)) {
            for (int threads : List.of(1, 8)) {
                for (var version : versions.entrySet()) {
                    Result result = run(version.getValue(), threads, skus);
                    System.out.printf("%-8s %8d %6d %10d %16d %8s%n",
                            version.getKey(), threads, skus, result.millis(),
                            RESERVATIONS / Math.max(1, result.millis()), result.correct() ? "yes" : "NO");
                }
            }
            System.out.println();
        }
    }

    private record Result(long millis, boolean correct) {
    }

    /**
     * Stocks exactly RESERVATIONS units spread over the given number of SKUs, then has the
     * threads reserve one unit at a time until every unit should be gone.
     */
    private static Result run(Function<Map<String, Integer>, Inventory> factory, int threads, int skus)
            throws InterruptedException {
        List<String> skuNames = IntStream.range(0, skus).mapToObj(i -> "SKU-" + i).toList();
        Map<String, Integer> stock = skuNames.stream()
                .collect(Collectors.toMap(sku -> sku, sku -> RESERVATIONS / skus));
        Inventory inventory = factory.apply(stock);

        CountDownLatch startTogether = new CountDownLatch(1);
        long start;
        try (ExecutorService executor = Executors.newFixedThreadPool(threads)) {
            for (int t = 0; t < threads; t++) {
                int first = t;
                executor.submit(() -> {
                    startTogether.await();
                    for (int i = first; i < RESERVATIONS; i += threads) {
                        inventory.reserve(skuNames.get(i % skus), 1);
                    }
                    return null;
                });
            }
            start = System.nanoTime();
            startTogether.countDown();
        }
        long millis = (System.nanoTime() - start) / 1_000_000;

        int unitsLeft = skuNames.stream().mapToInt(inventory::available).sum();
        return new Result(millis, unitsLeft == 0);
    }
}
```
