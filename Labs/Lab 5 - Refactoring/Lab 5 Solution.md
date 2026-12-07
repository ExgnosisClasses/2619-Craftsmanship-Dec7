# Lab 5 -- Refactoring a Legacy Module
## Worked Solution

> **Course:** Clean Code: Software Craftsmanship
> **Module:** VI. Refactoring and Tidying
> **Version:** December 6, 2026

---

## How to Use This Solution

- The code after every refactoring step is in the lab instructions, at the end of each step. This file gives the finished project, the expected results and the checkpoint answers.
- Many checkpoint questions are about judgment. For those, this file gives points to consider. Your own reasoning matters more than agreeing with the points listed here. They are also starting points for the class discussion.
- The approved golden master file is generated, not typed. It is not reproduced here: if your code matches the files below, the golden master test produces it.

---

## Project Structure

```text
gilded-rose/
  pom.xml
  .gitignore
  ASSESSMENT.md
  src/main/java/com/gildedrose/
    Item.java
    GildedRose.java
  src/test/java/com/gildedrose/
    GoldenMasterTest.java
    ConjuredItemTest.java
  src/test/resources/
    golden-master-approved.txt
```

---

## Exercise 1 -- Characterization Tests

### Expected results

| Deliberate change | Did the golden master fail? |
|---|---|
| Line 14: `> 0` to `> 1` | Yes. The second `+5 Dexterity Vest` (5 days, quality 1) should drop to 0 on day 1 and does not. |
| Line 25: `< 50` to `< 49` | Yes. The `Backstage passes` with 8 days and quality 48 should reach 50 and stops at 49. |
| Line 30: `< 6` to `< 5` | Yes. Every backstage pass with exactly 5 days left gains 2 instead of 3. |

The fixture was checked with a mutation sweep: 54 small changes to the operators, constants and conditions of the legacy `updateQuality`, each run against the golden master. All 54 were detected. Without the two extra items, the first two changes above survived.

### Checkpoint discussion points

1. **Bugs in the approved output.** It is the point. A characterization test protects current behavior, because users and other systems may depend on it, bugs included. Fixing a bug is a behavior change: do it deliberately, in its own commit, and update the approved output as part of that change, as you did for the Conjured feature.
2. **Choosing inputs.** Cover every kind of input the code distinguishes (here, every item name), values on both sides of every comparison you can see in the code (0 and 1 for quality, 49 and 50, sell-by dates of 0, 5, 6, 10 and 11), and run long enough for every item to pass its boundaries. Then check the inputs with deliberate changes or mutation testing, as Task 1.4 does. Coverage tools can also show which lines the golden master never reaches.
3. **A poor test to keep.** A golden master is coarse: when it fails, it says that something changed, not which rule broke. It also has to be re-approved for every intended behavior change. Once the rules are clear in the code, as after Exercise 3, many teams replace it, gradually, with focused tests per rule, such as `ConjuredItemTest`, and keep the golden master only as long as it adds confidence.

---

## Exercise 2 -- SonarQube for IDE

### Typical findings and priorities

| Issue | Where | Fix now, later or never? | Why |
|---|---|---|---|
| Cognitive complexity too high | `updateQuality` | Now | It is why every change is risky, and the next feature touches exactly this method |
| Duplicated string literals | Item names in `updateQuality` | Now | Cheap to fix with Introduce Constant, and names the concepts the next feature needs |
| Collapsible if statements | Several nested `if`s | Now, indirectly | Disappears when the method is restructured; merging the `if`s first would be wasted work |
| Identical expressions on both sides of `-` | Line 52 | Now | Cheap tidying that makes the intent visible |
| Public fields | `Item` | Never | The class belongs to another team and other code depends on it; the constraint outweighs the smell |

The exact list and count depend on the plugin version. After Exercise 3, `GildedRose.java` usually shows no issues, or only minor ones; `Item.java` keeps its public-field issue.

### Checkpoint discussion points

1. **Never fixing `Item`.** The smell is real, but the fix would break other teams' code and violate an agreement about ownership. The module's advice is that context decides: here the cost of the fix is high and the benefit to this change is zero. Record the decision, for example as an accepted issue in SonarQube, so the next person does not have to rediscover it.
2. **The finding that helps most.** Cognitive complexity of `updateQuality`. It is the symptom of mixing all item kinds in one set of nested conditions, which is exactly what makes adding a new kind of item risky.

---

## Exercise 3 -- Refactoring in Small Steps

### Expected refactoring log

| Step | Refactoring | How | Golden master passed? | Commit message |
|---|---|---|---|---|
| 3.1 | Replace indexed loop with enhanced for | Alt+Enter intention | Yes | `tidy: use an enhanced for loop` |
| 3.2 | Extract Function | Ctrl+Alt+M | Yes | `refactor: extract updateItem` |
| 3.3 | Replace Magic Literal (Introduce Constant), three times | Ctrl+Alt+C | Yes | `tidy: name the item types` |
| 3.4 | Explaining tidying | Edit one line | Yes | `tidy: set backstage pass quality to zero after the concert` |
| 3.5 | Substitute Algorithm, Replace Conditional with a switch, Extract Function | Replace the file | Yes | `refactor: one update method per kind of item` |

A mutation sweep on the code after Task 3.5 (32 changes) was also fully detected by the golden master, so the refactored code is as well protected as the original.

### Checkpoint discussion points

1. **IDE steps and typed steps.** Steps 3.1 to 3.3 were automated; 3.4 and 3.5 were typed. Automated refactorings are based on the compiler's understanding of the code, so they are much safer than hand edits, which is why the module calls them the safest small steps. Without tests, you could reasonably trust the automated ones; you should not trust 3.5 without the golden master.
2. **Why the large step was acceptable.** The golden master compares 558 lines of output covering every rule and boundary, and was itself checked against mutants. The step was also easy to undo: one `git checkout` returns to the last commit. A large step is risky when a failure is hard to diagnose or hard to undo; here neither was true. If the golden master had failed, the right move would have been to undo and take smaller steps, for example one kind of item at a time.
3. **Reviewing the commits.** Yes. Each commit has one purpose in its message, and each is a pure structure change that the golden master confirmed. A reviewer needs to check that the code is clearer and that nothing in the commit claims to change behavior. They do not need to reason about the rules, which is what makes structure-only commits fast to review.

---

## Exercise 4 -- Making the Easy Change

### Expected results

| Measure | Value |
|---|---|
| Lines of production code added | 12: one constant, one `case` line, and a 9-line method with its blank line |
| Lines that changed in the golden master output | 4, all for `Conjured Mana Cake` |
| All expected? | Yes |

The four changed lines, as `git diff --no-index` shows them:

```text
-Conjured Mana Cake, 2, 5
+Conjured Mana Cake, 2, 4
-Conjured Mana Cake, 1, 4
+Conjured Mana Cake, 1, 2
-Conjured Mana Cake, 0, 3
+Conjured Mana Cake, 0, 0
-Conjured Mana Cake, -1, 1
+Conjured Mana Cake, -1, 0
```

From day 5 on, both versions show quality 0, so no further lines differ.

### Checkpoint discussion points

1. **Lines of code.** 12 lines, in places that are easy to find. In the original `updateQuality`, the conjured rule would have needed changes in at least three places in the nested conditions: the first decrease, the second decrease after the sell-by date, and the exclusions in each `if`. Each change would have risked breaking another kind of item.
2. **A good failure.** The behavior was meant to change, so the characterization test had to fail. If it had passed, either the feature was not working or the golden master did not cover conjured items. The failure also showed exactly which lines changed, which is a precise review of the behavior change.
3. **Reviewing the approved file.** That only the lines for conjured items changed, and that each change matches the new rule. Any other changed line would be an unintended behavior change. This is why the approved file is committed with the feature, and not in a separate "update test data" commit.

---

## Exercise 5 -- Reviewing the History

### Checkpoint discussion points

1. **Reverting the feature.** Revert only the `feat:` commit. The refactoring commits did not change behavior, so they can stay; the code remains easier to work with, and fixing and reapplying the feature is quick. If the structure changes had been mixed into the feature commit, reverting it would have undone the refactoring too.
2. **The boy scout rule versus this lab.** The boy scout rule is a small improvement each time you pass through code, within the scope of your change, such as one rename or one extracted constant. This lab was a preparatory refactoring for a specific feature, larger than a boy scout cleanup, but still in small steps and separate commits. Both are everyday practice; neither needs a separate refactoring project.

---

## Final Reflection Points

1. **Which was harder.** For most people, making the change easy: writing a trustworthy golden master and restructuring the rules took most of the hour, and the feature took minutes. That is Beck's point. The investment pays off with this change, and again with every later change to the item rules.
2. **Before trusting an AI assistant.** A characterization test that is known to catch changes, as in Task 1.4. Small requests, one refactoring at a time, each committed separately. A rule that the assistant must not change `Item` or the approved output. And a review of each step as if a colleague had made it, as the module recommends.

---

## Source Files

The files below are the finished project after Exercise 4.

### `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>gilded-rose</artifactId>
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

### `.gitignore`

```text
target/
.idea/
*.iml
```

### `src/main/java/com/gildedrose/Item.java`

```java
package com.gildedrose;

public class Item {

    public String name;

    public int sellIn;

    public int quality;

    public Item(String name, int sellIn, int quality) {
        this.name = name;
        this.sellIn = sellIn;
        this.quality = quality;
    }

    @Override
    public String toString() {
        return this.name + ", " + this.sellIn + ", " + this.quality;
    }
}
```

### `src/main/java/com/gildedrose/GildedRose.java`

```java
package com.gildedrose;

class GildedRose {
    private static final String AGED_BRIE = "Aged Brie";
    private static final String BACKSTAGE_PASSES = "Backstage passes to a TAFKAL80ETC concert";
    private static final String SULFURAS = "Sulfuras, Hand of Ragnaros";
    private static final String CONJURED = "Conjured";
    private static final int MAX_QUALITY = 50;

    Item[] items;

    public GildedRose(Item[] items) {
        this.items = items;
    }

    public void updateQuality() {
        for (Item item : items) {
            updateItem(item);
        }
    }

    private static void updateItem(Item item) {
        switch (item.name) {
            case SULFURAS -> {
                // Legendary: never sold and never changes.
            }
            case AGED_BRIE -> updateAgedBrie(item);
            case BACKSTAGE_PASSES -> updateBackstagePasses(item);
            case String name when name.startsWith(CONJURED) -> updateConjuredItem(item);
            default -> updateNormalItem(item);
        }
    }

    private static void updateAgedBrie(Item item) {
        item.sellIn--;
        increaseQuality(item);
        if (item.sellIn < 0) {
            increaseQuality(item);
        }
    }

    private static void updateBackstagePasses(Item item) {
        increaseQuality(item);
        if (item.sellIn < 11) {
            increaseQuality(item);
        }
        if (item.sellIn < 6) {
            increaseQuality(item);
        }
        item.sellIn--;
        if (item.sellIn < 0) {
            item.quality = 0;
        }
    }

    private static void updateNormalItem(Item item) {
        item.sellIn--;
        decreaseQuality(item);
        if (item.sellIn < 0) {
            decreaseQuality(item);
        }
    }

    private static void updateConjuredItem(Item item) {
        item.sellIn--;
        decreaseQuality(item);
        decreaseQuality(item);
        if (item.sellIn < 0) {
            decreaseQuality(item);
            decreaseQuality(item);
        }
    }

    private static void increaseQuality(Item item) {
        if (item.quality < MAX_QUALITY) {
            item.quality++;
        }
    }

    private static void decreaseQuality(Item item) {
        if (item.quality > 0) {
            item.quality--;
        }
    }
}
```

### `src/test/java/com/gildedrose/GoldenMasterTest.java`

```java
package com.gildedrose;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

import org.junit.jupiter.api.Test;

/**
 * A characterization test. It records what GildedRose does today for a wide range of items
 * over many days, and fails if any of that output changes.
 */
class GoldenMasterTest {

    private static final Path APPROVED = Path.of("src/test/resources/golden-master-approved.txt");
    private static final Path RECEIVED = Path.of("target/golden-master-received.txt");
    private static final int DAYS = 30;

    @Test
    void outputMatchesTheApprovedGoldenMaster() throws IOException {
        String received = simulate(DAYS);
        Files.createDirectories(RECEIVED.getParent());
        Files.writeString(RECEIVED, received);

        assertTrue(Files.exists(APPROVED),
                "No approved output yet. Review " + RECEIVED + " and, if it is right, copy it to " + APPROVED);
        assertEquals(Files.readAllLines(APPROVED), received.lines().toList(),
                "The output differs from the approved golden master. Compare " + RECEIVED + " with " + APPROVED);
    }

    /** Runs the shop for the given number of days and returns every item's state on every day. */
    static String simulate(int days) {
        Item[] items = {
                new Item("+5 Dexterity Vest", 10, 20),
                new Item("+5 Dexterity Vest", 5, 1),
                new Item("Elixir of the Mongoose", 5, 7),
                new Item("Elixir of the Mongoose", 0, 1),
                new Item("Aged Brie", 2, 0),
                new Item("Aged Brie", 0, 48),
                new Item("Sulfuras, Hand of Ragnaros", 0, 80),
                new Item("Sulfuras, Hand of Ragnaros", -1, 80),
                new Item("Backstage passes to a TAFKAL80ETC concert", 15, 20),
                new Item("Backstage passes to a TAFKAL80ETC concert", 11, 20),
                new Item("Backstage passes to a TAFKAL80ETC concert", 10, 49),
                new Item("Backstage passes to a TAFKAL80ETC concert", 8, 48),
                new Item("Backstage passes to a TAFKAL80ETC concert", 6, 45),
                new Item("Backstage passes to a TAFKAL80ETC concert", 5, 48),
                new Item("Conjured Mana Cake", 3, 6)
        };
        GildedRose shop = new GildedRose(items);

        StringBuilder output = new StringBuilder();
        for (int day = 0; day <= days; day++) {
            output.append("-------- day ").append(day).append(" --------\n");
            output.append("name, sellIn, quality\n");
            for (Item item : items) {
                output.append(item).append('\n');
            }
            output.append('\n');
            shop.updateQuality();
        }
        return output.toString();
    }
}
```

### `src/test/java/com/gildedrose/ConjuredItemTest.java`

```java
package com.gildedrose;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.api.Test;

/**
 * The new behavior: conjured items lose quality twice as fast as normal items.
 */
class ConjuredItemTest {

    @Test
    void conjuredItemsLoseTwoQualityPerDayBeforeTheSellDate() {
        Item item = updatedOnce(new Item("Conjured Mana Cake", 3, 6));
        assertEquals(2, item.sellIn);
        assertEquals(4, item.quality);
    }

    @Test
    void conjuredItemsLoseFourQualityPerDayAfterTheSellDate() {
        Item item = updatedOnce(new Item("Conjured Mana Cake", 0, 6));
        assertEquals(-1, item.sellIn);
        assertEquals(2, item.quality);
    }

    @Test
    void conjuredItemQualityNeverGoesBelowZero() {
        Item item = updatedOnce(new Item("Conjured Mana Cake", 0, 3));
        assertEquals(0, item.quality);
    }

    private static Item updatedOnce(Item item) {
        new GildedRose(new Item[] {item}).updateQuality();
        return item;
    }
}
```
