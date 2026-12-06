# Module III: Code Structure
## Lab 3 -- Making a Component Thread Safe

> **Version:** December 6, 2026

---

## Overview

In this lab you take an inventory component that works perfectly in single-threaded tests, show that it fails under concurrent use, and fix it two different ways.

The component reserves stock for orders, the next step after the order pricing in Lab 1 and the order import in Lab 2. Its core rule is simple: never reserve more units than are in stock. The code checks the stock level and then updates it, which is correct with one thread and wrong with several. This check-then-act pattern is the kind of latent race condition behind the AWS outage discussed in Module I.

You will:

- Write a stress test that exposes the race condition, and watch it fail differently on every run.
- Fix the component with a lock.
- Redesign it around an immutable value and a functional core, with a thin shell that swaps in new values atomically.
- Measure both fixes, and compare them on correctness, simplicity and performance.

As in the previous labs, the code is provided and each step explains which idea from Module III it applies. The results of the measurement are not what many people expect, which makes the comparison worth discussing.

By the end of this lab you will be able to:

- Recognize a check-then-act race condition and explain why ordinary tests do not catch it.
- Write a stress test that exposes a race reliably, and explain what makes it reliable.
- Apply the concurrency defense principles: limit shared data, prefer immutability, and keep concurrent code small and separate.
- Separate a functional core from an imperative shell, and test the core without threads.
- Weigh the trade-offs between locking and immutability with measurements rather than slogans.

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

You also need **IntelliJ IDEA**. You do all the work in this lab inside IntelliJ, including running commands in its built-in terminal.

The results of a concurrency test depend on the number of processor cores. Find out how many your machine has, because you will need it in Exercise 1:

```powershell
[Environment]::ProcessorCount
```

---

## Lab Project Setup

**Estimated time:** 8 minutes

### What you are building

By the end of the lab the project holds three versions of the same component, all tested by one shared test suite.

```text
inventory/                                      project folder
  pom.xml                                       build file (Step 2)
  ASSESSMENT.md                                 your worksheet (Step 3)
  src/main/java/com/example/inventory/
    Inventory.java                              the interface all versions implement (Step 4)
    unsafe/
      UnsafeInventory.java                      the starting point, not thread safe (Step 5)
    locked/
      LockedInventory.java                      fixed with a lock (Exercise 2)
    functional/
      StockLevels.java                          the immutable functional core (Exercise 3)
      AtomicInventory.java                      the thin shell around it (Exercise 3)
  src/test/java/com/example/inventory/
    InventoryContractTest.java                  the expected behavior, written once (Step 6, Exercise 1)
    UnsafeInventoryTest.java                    runs it against the unsafe version (Step 6)
    LockedInventoryTest.java                    runs it against the locked version (Exercise 2)
    AtomicInventoryTest.java                    runs it against the functional version (Exercise 3)
    StockLevelsTest.java                        tests the functional core without threads (Exercise 3)
    ThroughputCheck.java                        times the three versions (Exercise 4)
```

If you get stuck at any step, every file is also in `Lab 3 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `inventory` |
| Location | `C:\labs\lab3` |
| Create Git repository | Leave unchecked. You create the repository at the end of setup. |
| Build system | **Maven** |
| JDK | **25** |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `inventory` |

Click **Create**. If IntelliJ created a `Main.java` file, delete it, together with its package `com.example` if that package is then empty.

### Step 2 -- Replace the POM

Open `pom.xml`, select all of its content and replace it with the following. Then press **Ctrl+Shift+O** to load the Maven changes.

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

The POM sets Java 25 and adds JUnit 6. Everything else in this lab comes from the Java standard library, including all the concurrency tools. That follows the module's advice to prefer proven library tools such as `java.util.concurrent` over hand-written ones.

### Step 3 -- Add the worksheet

In the **Project** tool window (**Alt+1**), right-click the top-level `inventory` folder, choose **New > File**, name it `ASSESSMENT.md` and paste in:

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

### Step 4 -- Create the interface

Right-click `src/main/java`, choose **New > Package** and enter `com.example.inventory`. Copy the interface below, click the package in the Project tool window and press **Ctrl+V**.

`Inventory.java`:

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

The interface states the invariant that every version must keep: never reserve more units than are in stock. The tests check that invariant, first with one thread and then with many.

### Step 5 -- Create the unsafe version

Right-click the `com.example.inventory` package, choose **New > Package** and enter `com.example.inventory.unsafe`. Paste this class into it:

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

Read `reserve`. It checks how much is available, and then, if there is enough, stores the new amount. With one thread, nothing can happen between the check and the update. Keep that sentence in mind.

### Step 6 -- Create the tests

Right-click `src/test/java`, choose **New > Package** and enter `com.example.inventory`. Paste the two test classes into it.

`InventoryContractTest.java`:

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

`UnsafeInventoryTest.java`:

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

### Step 7 -- Check the build

Open the IntelliJ terminal with **Alt+F12** and run the tests:

```powershell
mvn test
```

The end of the output should show:

```text
Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Every test passes. By the standard of these tests, `UnsafeInventory` is correct. Put the project under version control:

```powershell
git init
git add -A
git commit -m "Starter project"
```

Use the IntelliJ terminal for every command in the rest of the lab.

---

## Exercise 1 -- Exposing the Failure

**Estimated time:** 12 minutes
**Topics covered:** shared mutable state, race conditions, check-then-act, testing concurrent code

### Context

The module calls shared mutable state the root problem of concurrency: data that several threads can both see and change. `UnsafeInventory` has exactly that, a `HashMap` that every thread reads and writes. The single-threaded tests cannot find the problem, because the bug only exists when two threads interleave. To find it, you need a test that makes many threads collide many times.

### Task 1.1 -- Add a stress test

Replace the whole content of `InventoryContractTest.java` with this version. It keeps the five tests and adds a stress test at the end:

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

Each part of the stress test is there to make the race show up reliably, following the module's advice on testing concurrent code:

- **More threads than cores.** Eight threads compete for the processor cores you counted in Before You Start, so the operating system keeps switching between them, often in the middle of `reserve`.
- **Platform threads, not virtual threads.** The executor uses ordinary platform threads, which the operating system can interrupt at any point. Virtual threads are not time-sliced: a virtual thread in a tight loop keeps its carrier thread until it blocks. That makes them excellent for scaling I/O-bound work, and less effective for forcing the interleavings a stress test needs.
- **A common start.** The `CountDownLatch` holds every thread until all of them are ready, so they start reserving at the same moment instead of one after another.
- **Lots of work.** 100,000 units and 200,000 attempts per round keep the threads overlapping long enough for collisions to happen.
- **Many rounds.** One quiet round proves nothing. The test repeats ten times and fails on the first round that oversells.
- **No silent failures.** Calling `get()` on each worker's `Future` rethrows any exception a worker hit. Without it, an exception inside a thread would disappear and the test could pass for the wrong reason.

### Task 1.2 -- Run it

Run only the unsafe version's tests:

```powershell
mvn test -Dtest=UnsafeInventoryTest
```

Expected: the five original tests still pass, and the stress test fails. The failure looks like this, with a different number on every run:

```text
[ERROR] Failures:
[ERROR]   UnsafeInventoryTest>InventoryContractTest.neverReservesMoreThanIsInStock:70 Round 1: units reserved ==> expected: <100000> but was: <147154>
[ERROR] Tests run: 6, Failures: 1, Errors: 0, Skipped: 0
```

The component reserved 147,154 units when only 100,000 existed: about 47,000 units sold that do not exist.

Run the same command two more times. Record the number of units reserved in the Exercise 1 table of `ASSESSMENT.md` for each run. On some runs you may see 200,000: every single attempt succeeded.

### Task 1.3 -- Understand the failure

This is one way two threads, A and B, can interleave when one unit is left:

| Step | Thread A | Thread B | Units in the map |
|---|---|---|---|
| 1 | reads `available` = 1 | | 1 |
| 2 | | reads `available` = 1 | 1 |
| 3 | checks 1 >= 1: enough | | 1 |
| 4 | | checks 1 >= 1: enough | 1 |
| 5 | stores 0, returns true | | 0 |
| 6 | | stores 0, returns true | 0 |

Both threads reserved the last unit. Each step was correct for the thread doing it, but the check and the update are two separate actions, and another thread acted in between. The same thing happens with larger numbers: when A and B both read 500 and both store 499, two units are reserved but the count only drops by one. That is a lost update, and it is why the run can reserve far more than the stock.

The number changes on every run because it depends on how the operating system schedules the threads. This nondeterminism is what makes concurrency bugs so hard: the same code can pass a hundred test runs and fail in production.

### Task 1.4 -- Keep the unsafe version as an exhibit

You want to keep `UnsafeInventory` for comparison, but a build with a known failing test is not useful. Disable its test class with a reason. Replace the content of `UnsafeInventoryTest.java` with:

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

To see the failure again later, remove the `@Disabled` line and run the command from Task 1.2.

```powershell
git add -A
git commit -m "Stress test exposes the race condition"
```

### Checkpoints

1. The five original tests passed on a version that sells stock it does not have. What does that say about what a passing test suite proves for concurrent code?
2. The module says a test that fails only occasionally is often a real concurrency bug, not a flaky test. How would you have reacted if this stress test failed once in twenty runs in a build pipeline?
3. `available` also reads the map without any protection. Can it go wrong too, even though it does not change anything?

---

## Exercise 2 -- Fixing It With a Lock

**Estimated time:** 10 minutes
**Topics covered:** locking, critical sections, visibility

### Context

The direct fix is to make the check and the update one indivisible action, so that no other thread can act in between. In Java, the simplest way is `synchronized`: only one thread at a time can run any synchronized method of the same object.

### Task 2.1 -- The locked version

Create the package `com.example.inventory.locked` under `src/main/java` and paste this class into it:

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

Apart from its package and class name, it differs from `UnsafeInventory` in only two words: `synchronized` on `reserve` and on `available`.

- `synchronized` on `reserve` makes the check and the update one critical section. The interleaving in Task 1.3 can no longer happen.
- `synchronized` on `available` is needed too, even though it only reads. A lock also guarantees visibility: a thread that takes the lock sees every change made by the last thread that released it. Without it, a reader could see a stale value, or read the `HashMap` while another thread is in the middle of changing it.

### Task 2.2 -- Test it

Add the test class for this version to the test package `com.example.inventory`:

`LockedInventoryTest.java`:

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

```powershell
mvn test -Dtest=LockedInventoryTest
```

Expected: `Tests run: 6, Failures: 0, Errors: 0`. The stress test passes in all ten rounds.

```powershell
git add -A
git commit -m "Fix with a lock"
```

### Checkpoints

1. The fix was two words. What does a future developer have to remember when they add a new method, for example `release(sku, quantity)`, to put reserved units back?
2. While one thread is inside `reserve`, every other thread waits, even if it wants a different SKU. When could that become a problem?
3. The module recommends keeping locked sections as short as possible. Is there anything in `reserve` that could safely move outside the lock?

---

## Exercise 3 -- Redesigning Around Immutability

**Estimated time:** 15 minutes
**Topics covered:** immutability, pure functions, functional core and imperative shell, compare-and-set

### Context

Locking protects shared mutable state. The other approach from the module is to remove the mutability: make the state an immutable value that no thread can change, so there is nothing to protect. Changes then produce new values instead of modifying existing ones.

The design has two parts, following "functional core, imperative shell":

- **The functional core**, `StockLevels`, is an immutable snapshot of all stock levels. Its methods are pure functions: reserving stock returns a new snapshot and changes nothing. It contains the business rule and knows nothing about threads.
- **The imperative shell**, `AtomicInventory`, holds a single reference to the current snapshot. The only shared, changing thing in the whole design is that one reference, and it is only ever replaced as a whole, atomically.

Create the package `com.example.inventory.functional` under `src/main/java`. Both classes in this exercise go into it.

### Task 3.1 -- The functional core

`StockLevels.java`:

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

Three details make it immutable:

- It is a record, so its field is final and set once.
- The compact constructor stores `Map.copyOf(quantities)`, an unmodifiable copy. Changing the map the caller passed in afterwards has no effect, and nobody can change the copy.
- `reserve` builds a new map and a new `StockLevels`. The original is never touched.

Because `StockLevels` is pure, you can test the business rule without threads, timing or setup. Add this class to the test package:

`StockLevelsTest.java`:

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

```powershell
mvn test -Dtest=StockLevelsTest
```

Expected: `Tests run: 5, Failures: 0, Errors: 0`.

### Task 3.2 -- The imperative shell

`AtomicInventory.java`:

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

`reserve` follows a standard lock-free pattern:

1. Read the current snapshot.
2. Compute the next snapshot with the pure function. If there is not enough stock, stop.
3. Replace the current snapshot with the next one, but only if no other thread replaced it in the meantime. `compareAndSet` does this check and the replacement as one atomic hardware operation.
4. If another thread got there first, go back to step 1 with its snapshot.

This is still check-then-act, but the "act" now fails safely when the world changed after the check. Nothing waits for a lock; a thread that loses a race simply retries with fresh data. Reading is trivial: `available` reads one snapshot, which can never change underneath it.

### Task 3.3 -- Test it

Add the test class to the test package:

`AtomicInventoryTest.java`:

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

Run the whole suite:

```powershell
mvn test
```

Expected: no failures or errors. `LockedInventoryTest` and `AtomicInventoryTest` each run 6 tests and `StockLevelsTest` runs 5. `UnsafeInventoryTest` is reported as skipped.

```powershell
git add -A
git commit -m "Redesign around an immutable functional core"
```

### Checkpoints

1. Where does the concurrency live in the functional version? How many lines of it would you need to review to convince yourself the class is thread safe, compared with the locked version?
2. To add `release(sku, quantity)` to the functional version, what would you write, and where? What could a future developer forget?
3. `StockLevelsTest` has no threads in it, yet it tests the same business rule as the stress test. What can it prove, and what can it not?

---

## Exercise 4 -- Measuring

**Estimated time:** 10 minutes
**Topics covered:** performance trade-offs, contention, the cost of immutability

### Context

Both fixes pass the stress test. The module says to choose concurrency designs by measured need, so in this exercise you measure how fast each version is.

### Task 4.1 -- Add the throughput check

Add this class to the test package `com.example.inventory`:

`ThroughputCheck.java`:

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

It stocks exactly one million units, has 1 or 8 threads reserve them one at a time until all should be gone, and reports the time and whether any stock was left over. It does this with all stock in 1 SKU, and spread over 100 SKUs.

### Task 4.2 -- Run it

Open `ThroughputCheck.java` and click the green arrow next to `public static void main`, and choose **Run 'ThroughputCheck.main()'**. The run takes about ten to thirty seconds. The output appears in the Run tool window and looks like this; your numbers will differ:

```text
Version   Threads   SKUs  Time (ms)  Reservations/ms  Correct
unsafe          1      1          9           111111      yes
locked          1      1         20            50000      yes
atomic          1      1        241             4149      yes
unsafe          8      1         23            43478       NO
locked          8      1         75            13333      yes
atomic          8      1        196             5102      yes

unsafe          1    100         16            62500      yes
locked          1    100         21            47619      yes
atomic          1    100       3194              313      yes
unsafe          8    100         18            55555      yes
locked          8    100         64            15625      yes
atomic          8    100       4079              245      yes
```

Record the Reservations/ms and Correct columns in the Exercise 4 table of `ASSESSMENT.md`. Run it a second time and note how much the numbers move.

> **Note:** This is a simple timed run, not a rigorous benchmark. Results are affected by the just-in-time compiler, garbage collection, other programs on the machine and the number of cores. The warm-up loop reduces, but does not remove, these effects. For decisions that matter, use a benchmarking tool such as JMH, which handles warm-up, repetition and statistics properly. The differences in this lab are large enough to see without one.

### Task 4.3 -- Read the results

- **The unsafe version is the fastest and sometimes wrong.** Speed without correctness is worthless. Note also that it may report `yes` with 100 SKUs: with the load spread across many SKUs, threads rarely collide on the same one, so the race seldom shows. A race that hides under light contention is exactly the kind that passes testing and fails in production.
- **The locked version is fast and correct.** With 8 threads it is slower than with 1, because threads queue for the single lock. More threads did not mean more throughput.
- **The functional version is correct and much slower, and gets slower as the number of SKUs grows.** Every reservation copies the entire map of stock levels, twice: once to build the new map and once in `Map.copyOf`. With 100 SKUs, each one-unit reservation copies 100 entries. Immutability made the design easy to reason about and lock-free, but this simple implementation pays for every change in proportion to the size of the state.

Real systems keep the benefits of immutability without this cost. Persistent data structures, as in Clojure, Scala or libraries such as Vavr for Java, share most of their structure between versions, so a change copies only a small part. Another option is to narrow what is swapped: one atomic reference per SKU instead of one for the whole inventory. The design principle stays the same; the data structure changes.

### Checkpoints

1. If this inventory held 10,000 SKUs and handled a few reservations per second, which version would you choose? What if it held 10 SKUs and handled thousands of reservations per second?
2. The locked version did not get faster with more threads. What does that tell you about where the time goes?
3. Before you ran the check, which version did you expect to be fastest? What would you have built if you had gone with your expectation instead of measuring?

---

## Exercise 5 -- Comparing the Two Fixes

**Estimated time:** 5 minutes
**Topics covered:** concurrency defense principles, trade-offs

### Task 5.1 -- Complete the comparison

Fill in the Exercise 5 table of `ASSESSMENT.md`:

- **Lines changed or added:** the locked version changed two words. The functional version added two classes; count their non-blank lines.
- **Places to remember:** in each version, what must a developer remember to do correctly when adding a new operation that changes stock?
- **Tested without threads:** can the business rule of each version be tested by a plain single-threaded unit test?
- **Throughput:** copy the two figures from Exercise 4.

Then answer the last two questions in the worksheet: which version you would choose for this component, and what would change your answer.

### Checkpoints

1. The module's concurrency defense principles are: limit shared data, prefer immutability, keep concurrent code separate and small, use proven library tools, and keep locked sections short. Which principles does each version follow?
2. Neither fix is the obvious winner. Which properties of a component should drive the choice between them?

---

## Summary and Reflection

You exposed a race condition that ordinary tests could not see, and fixed it two ways.

| Exercise | Topic | Key Insight |
|---|---|---|
| 1 -- Exposing the failure | Race conditions, stress testing | Code that passes every single-threaded test can still be wrong; a reliable stress test needs contention, a common start and many rounds. |
| 2 -- Locking | Critical sections, visibility | A lock fixes the race in two words, but every future change to the state must remember to use it. |
| 3 -- Immutability | Functional core, imperative shell | Removing mutability leaves one small, atomic point of sharing, and the business rule becomes testable without threads. |
| 4 -- Measuring | Performance trade-offs | Immutability has a cost proportional to what you copy; measure before deciding, and choose data structures to fit. |
| 5 -- Comparing | Concurrency defense principles | The right fix depends on the size of the state, the rate of change and who will maintain the code. |

### Final Reflection Questions

1. The module's first advice on concurrency is to use it only when there is a measured need. For the inventory, what would that measured need look like?
2. Look back at the AWS outage from Module I. Which of the techniques in this lab would have been most likely to catch, or prevent, a latent race condition in automation code?

---

*End of Lab 3*
