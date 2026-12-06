# Lab 3 -- Making a Component Thread Safe
## Worked Solution

> **Course:** Clean Code: Software Craftsmanship
> **Module:** III. Code Structure
> **Version:** December 6, 2026

---

## How to Use This Solution

- The source files at the end of this document are the finished project after Exercise 4.
- Concurrency results vary from run to run and from machine to machine. The numbers in this file come from a 2-core machine. Yours will differ; the patterns should not.
- Many questions in this lab are trade-offs with no single right answer. For those, this file gives points to consider. Your own reasoning, supported by your measurements, matters more than agreeing with the points listed here. They are also starting points for the class discussion.

---

## Project Structure

```text
inventory/
  pom.xml
  ASSESSMENT.md
  src/main/java/com/example/inventory/
    Inventory.java
    unsafe/
      UnsafeInventory.java
    locked/
      LockedInventory.java
    functional/
      StockLevels.java
      AtomicInventory.java
  src/test/java/com/example/inventory/
    InventoryContractTest.java
    UnsafeInventoryTest.java
    LockedInventoryTest.java
    AtomicInventoryTest.java
    StockLevelsTest.java
    ThroughputCheck.java
```

---

## Exercise 1 -- Exposing the Failure

### Typical results

Five runs of `mvn test -Dtest=UnsafeInventoryTest` on a 2-core machine, all failing in round 1:

| Run | Units reserved (expected 100000) |
|---|---|
| 1 | 200,000 |
| 2 | 105,563 |
| 3 | 198,670 |
| 4 | 200,000 |
| 5 | 147,154 |

With 200,000 reserved, every attempt succeeded: lost updates kept the stored count from ever reaching zero. On machines with more cores the numbers differ, but the test should still fail in an early round. If the test passes on your machine, see the instructor notes for ways to increase contention.

### Checkpoint discussion points

1. **What passing tests prove.** Single-threaded tests prove the logic is right when nothing else happens at the same time. They prove nothing about concurrent use. For concurrent code, a passing suite without a stress test is close to no evidence at all.
2. **A failure in one of twenty runs.** The tempting reaction is to call it flaky and rerun. The module's point is that an occasional failure in concurrent code is usually the real bug, showing itself rarely. The right reaction is to treat it as a reproduction and investigate. Marking it as flaky hides a production defect.
3. **Can `available` go wrong?** Yes. Reading a `HashMap` while another thread writes it is a data race. The reader can see a stale value, because nothing guarantees that one thread's writes become visible to another. For structural changes, such as adding a new key that triggers a resize, a reader can even see the map in an inconsistent state. In this lab the keys never change, so the visible effect is stale values.

---

## Exercise 2 -- Fixing It With a Lock

### Checkpoint discussion points

1. **What a future developer must remember.** Every method that reads or writes `stock` must be `synchronized`, on the same object. If `release` is added without it, the class is broken again, and no single-threaded test will notice. The compiler cannot help: the rule exists only in the developer's head, or in a comment.
2. **Every thread waits.** One lock covers all SKUs, so threads reserving different products still queue behind each other. This becomes a problem under high load with many threads, which is when Exercise 4 shows throughput not improving with more threads. Options include a lock per SKU, or `ConcurrentHashMap.compute`, which locks only the entry for one key.
3. **Shortening the locked section.** The argument check (`quantity <= 0`) does not touch shared state and can move before the lock. The read, the comparison and the write must stay inside it, because they are the check-then-act sequence. With a method-level `synchronized`, moving the check out would mean switching to a `synchronized` block or a `ReentrantLock`. For this small method the gain is negligible, which is itself a useful observation: apply the advice where it matters.

---

## Exercise 3 -- Redesigning Around Immutability

### Checkpoint discussion points

1. **Where the concurrency lives.** In one field (`current`) and one loop in `reserve`, about ten lines. `StockLevels` has no concurrency at all: it cannot change, so it is safe to share. To review the locked version you must check every method of the class, and every method added later. This is the module's principle "keep concurrent code separate and small" in practice.
2. **Adding `release`.** Write the rule as a pure method on `StockLevels`, for example `StockLevels release(String sku, int quantity)`, and test it in `StockLevelsTest`. Then add a method to `AtomicInventory` that uses the same read, compute, compare-and-set loop. A future developer could forget the loop and write `current.set(current.get().release(...))`, which has the same lost-update race as the unsafe version. Extracting the loop into one private helper, `update(Function<StockLevels, Optional<StockLevels>>)`, removes that risk: every operation passes a pure function to the same helper.
3. **What `StockLevelsTest` can and cannot prove.** It proves the business rule is correct and that the snapshot really is immutable. It cannot prove that the shell uses the snapshot correctly under concurrency; that is what the stress test in the contract test is for. This is the division the module recommends: test the logic in pure, single-threaded code, and keep the concurrent part small enough that a few stress tests cover it.

---

## Exercise 4 -- Measuring

### Typical results (2-core machine)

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

### Checkpoint discussion points

1. **Choosing by load.**
   - With 10,000 SKUs and a few reservations per second, throughput does not matter. Either version is fast enough, so choose on clarity and safety of future changes. Many would pick the functional version for its small concurrent surface and its pure, easily tested rules. Note, though, that each reservation would copy 10,000 entries, which is wasteful even if it is fast enough.
   - With 10 SKUs and thousands of reservations per second, the locked version is the safer choice for throughput. The functional version could match it with a structure that does not copy the whole state, such as a persistent map or one atomic reference per SKU.
2. **Why the locked version did not speed up.** All threads compete for one lock, so the work is effectively serialized. Adding threads adds waiting and the cost of handing the lock between threads, not useful work. This is contention, and it is why "more threads" is not the same as "faster".
3. **Expectations.** Many developers expect lock-free code to be faster than locking. Here it was not, because the cost of copying the state outweighed the cost of the lock. Going by expectation would have produced a design that is roughly 3 to 60 times slower in this workload. This is the module's point about using concurrency, and choosing its design, on measured need.

---

## Exercise 5 -- Comparing the Two Fixes

### Expected comparison

| Measure | Locked | Functional core |
|---|---|---|
| Stress test passes | Yes | Yes |
| Lines changed or added compared with the unsafe version | 2 words (`synchronized` twice) | 2 new classes, 66 non-blank lines |
| Places a future developer must remember to protect | Every method that touches `stock` must be `synchronized` | Every operation that changes stock must use the compare-and-set loop (one place, if extracted into a helper) |
| Can the business rule be tested without threads? | Only by creating the class and calling it from one thread; the rule and the locking are in the same methods | Yes: `StockLevels` is pure and tested directly |
| Reservations/ms, 8 threads, 1 SKU | About 13,000 | About 5,000 |
| Reservations/ms, 8 threads, 100 SKUs | About 15,000 | About 250 |

### Checkpoint discussion points

1. **Which principles each version follows.**
   - Locked: uses a proven library mechanism (`synchronized`). It does not limit shared data or use immutability, and its concurrent code is the whole class. The locked sections are short.
   - Functional: limits shared data to one reference, prefers immutability, keeps concurrent code separate and small, and uses a proven library tool (`AtomicReference`). It has no locks at all.
2. **What should drive the choice.**
   - Size of the state, and how much a change would have to copy.
   - Rate of change and number of threads competing.
   - How often the code will change, and by whom: the more future operations, the more the functional version's small concurrent surface pays off.
   - Whether the rules are complex enough to benefit from pure, thread-free tests.
   - Familiarity on the team: a plain `synchronized` class is understood by every Java developer.

   A pragmatic third option is worth naming. `ConcurrentHashMap.compute(sku, ...)` performs the check and the update atomically for one key, with locking per entry handled by the library. For this component it would likely be both simple and fast, and it follows the principle "use proven library tools instead of writing your own".

---

## Final Reflection Points

1. **A measured need for concurrency.** For an inventory, the need would come from concurrent requests: several order handlers reserving stock at the same time. The measurement is request volume and latency under realistic load. If one thread can serve the load, the simplest design is single-threaded access, for example one queue of reservation requests processed in order.
2. **The AWS race condition.** A latent race in automation code is exactly what this lab's techniques target. A stress test with contention and many rounds could have exposed it before release. A design in which the shared state is replaced atomically, and only if it has not changed since it was read, makes the "two writers each acting on stale data" failure impossible by construction. That second approach prevents the bug instead of only detecting it.

---

## Source Files

The files below are the finished project.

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
