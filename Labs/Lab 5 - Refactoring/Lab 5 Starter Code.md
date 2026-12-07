# Lab 5 -- Refactoring a Legacy Module
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** VI. Refactoring and Tidying
> **Version:** December 6, 2026

This file contains every file you create or paste in Lab 5, grouped by setup step and exercise. It is a backup of the code in the lab instructions. Use it if you lose your place or need to reset a file. The approved golden master file is not included: the test generates it.

---

## Project Structure

```text
gilded-rose/
  pom.xml                                       Setup Step 2
  .gitignore                                    Setup Step 3
  ASSESSMENT.md                                 Setup Step 3
  src/main/java/com/gildedrose/
    Item.java                                   Setup Step 4
    GildedRose.java                             Setup Step 4, changed in Exercises 3 and 4
  src/test/java/com/gildedrose/
    GoldenMasterTest.java                       Exercise 1
    ConjuredItemTest.java                       Exercise 4
  src/test/resources/
    golden-master-approved.txt                  generated in Exercise 1, updated in Exercise 4
```

## Step 1 -- Create a Maven project

In IntelliJ IDEA, choose **File > New > Project**, select the **Java** generator, and use these settings:

| Field | Value |
|---|---|
| Name | `gilded-rose` |
| Location | `C:\labs\lab5` |
| Create Git repository | Unchecked |
| Build system | Maven |
| JDK | 25 |
| Add sample code | Unchecked |
| GroupId | `com.example` |
| ArtifactId | `gilded-rose` |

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

## Setup Step 3 -- Files at the project root

### `.gitignore`

```text
target/
.idea/
*.iml
```

### `ASSESSMENT.md`

```markdown
# Lab 5 Assessment Worksheet

## Exercise 1 -- Characterization tests

| Deliberate change | Did the golden master fail? |
|---|---|
| Line 14: `> 0` to `> 1` | |
| Line 25: `< 50` to `< 49` | |
| Line 30: `< 6` to `< 5` | |

## Exercise 2 -- SonarQube for IDE findings

| Issue | Where | Fix now, later or never? | Why |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

Number of issues in `GildedRose.java` before refactoring:

## Exercise 3 -- Refactoring log

| Step | Refactoring | How you did it (IDE action or edit) | Golden master passed? | Commit message |
|---|---|---|---|---|
| 3.1 | | | | |
| 3.2 | | | | |
| 3.3 | | | | |
| 3.4 | | | | |
| 3.5 | | | | |

Number of issues in `GildedRose.java` after refactoring:

## Exercise 4 -- The behavior change

| Measure | Value |
|---|---|
| Minutes to add Conjured items after the refactoring | |
| Lines of production code added | |
| Lines that changed in the golden master output | |
| Were they all expected? | |

## Exercise 5 -- Reflection

How long do you estimate the Conjured change would have taken in the original code, and how confident would you have been in it?

Which SonarQube finding did you decide not to fix, and why?
```

## Setup Step 4 -- The legacy code

Package `com.gildedrose` under `src/main/java`. The Gilded Rose kata was created by Terry Hughes and is maintained by Emily Bache in the GildedRose-Refactoring-Kata repository on GitHub, under the MIT license.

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
    Item[] items;

    public GildedRose(Item[] items) {
        this.items = items;
    }

    public void updateQuality() {
        for (int i = 0; i < items.length; i++) {
            if (!items[i].name.equals("Aged Brie")
                    && !items[i].name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                if (items[i].quality > 0) {
                    if (!items[i].name.equals("Sulfuras, Hand of Ragnaros")) {
                        items[i].quality = items[i].quality - 1;
                    }
                }
            } else {
                if (items[i].quality < 50) {
                    items[i].quality = items[i].quality + 1;

                    if (items[i].name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                        if (items[i].sellIn < 11) {
                            if (items[i].quality < 50) {
                                items[i].quality = items[i].quality + 1;
                            }
                        }

                        if (items[i].sellIn < 6) {
                            if (items[i].quality < 50) {
                                items[i].quality = items[i].quality + 1;
                            }
                        }
                    }
                }
            }

            if (!items[i].name.equals("Sulfuras, Hand of Ragnaros")) {
                items[i].sellIn = items[i].sellIn - 1;
            }

            if (items[i].sellIn < 0) {
                if (!items[i].name.equals("Aged Brie")) {
                    if (!items[i].name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                        if (items[i].quality > 0) {
                            if (!items[i].name.equals("Sulfuras, Hand of Ragnaros")) {
                                items[i].quality = items[i].quality - 1;
                            }
                        }
                    } else {
                        items[i].quality = items[i].quality - items[i].quality;
                    }
                } else {
                    if (items[i].quality < 50) {
                        items[i].quality = items[i].quality + 1;
                    }
                }
            }
        }
    }
}
```

## Setup Step 6 -- Create the repository

```powershell
git init
git add -A
git commit -m "Legacy code as received"
```

---

## Exercise 1 -- The golden master test

Package `com.gildedrose` under `src/test/java`. Also create the folder `src/test/resources`.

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

To generate and approve the golden master:

```powershell
mvn test
Copy-Item target\golden-master-received.txt src\test\resources\golden-master-approved.txt
mvn test
```

Expected after the second run: `Tests run: 1, Failures: 0, Errors: 0`. The approved file has 558 lines.

---

## Exercise 3 -- GildedRose.java after each refactoring step

### After Task 3.1: enhanced for loop

```java
package com.gildedrose;

class GildedRose {
    Item[] items;

    public GildedRose(Item[] items) {
        this.items = items;
    }

    public void updateQuality() {
        for (Item item : items) {
            if (!item.name.equals("Aged Brie")
                    && !item.name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                if (item.quality > 0) {
                    if (!item.name.equals("Sulfuras, Hand of Ragnaros")) {
                        item.quality = item.quality - 1;
                    }
                }
            } else {
                if (item.quality < 50) {
                    item.quality = item.quality + 1;

                    if (item.name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                        if (item.sellIn < 11) {
                            if (item.quality < 50) {
                                item.quality = item.quality + 1;
                            }
                        }

                        if (item.sellIn < 6) {
                            if (item.quality < 50) {
                                item.quality = item.quality + 1;
                            }
                        }
                    }
                }
            }

            if (!item.name.equals("Sulfuras, Hand of Ragnaros")) {
                item.sellIn = item.sellIn - 1;
            }

            if (item.sellIn < 0) {
                if (!item.name.equals("Aged Brie")) {
                    if (!item.name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                        if (item.quality > 0) {
                            if (!item.name.equals("Sulfuras, Hand of Ragnaros")) {
                                item.quality = item.quality - 1;
                            }
                        }
                    } else {
                        item.quality = item.quality - item.quality;
                    }
                } else {
                    if (item.quality < 50) {
                        item.quality = item.quality + 1;
                    }
                }
            }
        }
    }
}
```

### After Task 3.2: extract updateItem

```java
package com.gildedrose;

class GildedRose {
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
        if (!item.name.equals("Aged Brie")
                && !item.name.equals("Backstage passes to a TAFKAL80ETC concert")) {
            if (item.quality > 0) {
                if (!item.name.equals("Sulfuras, Hand of Ragnaros")) {
                    item.quality = item.quality - 1;
                }
            }
        } else {
            if (item.quality < 50) {
                item.quality = item.quality + 1;

                if (item.name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                    if (item.sellIn < 11) {
                        if (item.quality < 50) {
                            item.quality = item.quality + 1;
                        }
                    }

                    if (item.sellIn < 6) {
                        if (item.quality < 50) {
                            item.quality = item.quality + 1;
                        }
                    }
                }
            }
        }

        if (!item.name.equals("Sulfuras, Hand of Ragnaros")) {
            item.sellIn = item.sellIn - 1;
        }

        if (item.sellIn < 0) {
            if (!item.name.equals("Aged Brie")) {
                if (!item.name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                    if (item.quality > 0) {
                        if (!item.name.equals("Sulfuras, Hand of Ragnaros")) {
                            item.quality = item.quality - 1;
                        }
                    }
                } else {
                    item.quality = item.quality - item.quality;
                }
            } else {
                if (item.quality < 50) {
                    item.quality = item.quality + 1;
                }
            }
        }
    }
}
```

### After Task 3.3: name the item types

```java
package com.gildedrose;

class GildedRose {
    private static final String AGED_BRIE = "Aged Brie";
    private static final String BACKSTAGE_PASSES = "Backstage passes to a TAFKAL80ETC concert";
    private static final String SULFURAS = "Sulfuras, Hand of Ragnaros";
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
        if (!item.name.equals(AGED_BRIE)
                && !item.name.equals(BACKSTAGE_PASSES)) {
            if (item.quality > 0) {
                if (!item.name.equals(SULFURAS)) {
                    item.quality = item.quality - 1;
                }
            }
        } else {
            if (item.quality < 50) {
                item.quality = item.quality + 1;

                if (item.name.equals(BACKSTAGE_PASSES)) {
                    if (item.sellIn < 11) {
                        if (item.quality < 50) {
                            item.quality = item.quality + 1;
                        }
                    }

                    if (item.sellIn < 6) {
                        if (item.quality < 50) {
                            item.quality = item.quality + 1;
                        }
                    }
                }
            }
        }

        if (!item.name.equals(SULFURAS)) {
            item.sellIn = item.sellIn - 1;
        }

        if (item.sellIn < 0) {
            if (!item.name.equals(AGED_BRIE)) {
                if (!item.name.equals(BACKSTAGE_PASSES)) {
                    if (item.quality > 0) {
                        if (!item.name.equals(SULFURAS)) {
                            item.quality = item.quality - 1;
                        }
                    }
                } else {
                    item.quality = item.quality - item.quality;
                }
            } else {
                if (item.quality < 50) {
                    item.quality = item.quality + 1;
                }
            }
        }
    }
}
```

### After Task 3.4: quality is zero after the concert

```java
package com.gildedrose;

class GildedRose {
    private static final String AGED_BRIE = "Aged Brie";
    private static final String BACKSTAGE_PASSES = "Backstage passes to a TAFKAL80ETC concert";
    private static final String SULFURAS = "Sulfuras, Hand of Ragnaros";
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
        if (!item.name.equals(AGED_BRIE)
                && !item.name.equals(BACKSTAGE_PASSES)) {
            if (item.quality > 0) {
                if (!item.name.equals(SULFURAS)) {
                    item.quality = item.quality - 1;
                }
            }
        } else {
            if (item.quality < 50) {
                item.quality = item.quality + 1;

                if (item.name.equals(BACKSTAGE_PASSES)) {
                    if (item.sellIn < 11) {
                        if (item.quality < 50) {
                            item.quality = item.quality + 1;
                        }
                    }

                    if (item.sellIn < 6) {
                        if (item.quality < 50) {
                            item.quality = item.quality + 1;
                        }
                    }
                }
            }
        }

        if (!item.name.equals(SULFURAS)) {
            item.sellIn = item.sellIn - 1;
        }

        if (item.sellIn < 0) {
            if (!item.name.equals(AGED_BRIE)) {
                if (!item.name.equals(BACKSTAGE_PASSES)) {
                    if (item.quality > 0) {
                        if (!item.name.equals(SULFURAS)) {
                            item.quality = item.quality - 1;
                        }
                    }
                } else {
                    item.quality = 0;
                }
            } else {
                if (item.quality < 50) {
                    item.quality = item.quality + 1;
                }
            }
        }
    }
}
```

### After Task 3.5: one method per kind of item

```java
package com.gildedrose;

class GildedRose {
    private static final String AGED_BRIE = "Aged Brie";
    private static final String BACKSTAGE_PASSES = "Backstage passes to a TAFKAL80ETC concert";
    private static final String SULFURAS = "Sulfuras, Hand of Ragnaros";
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

---

## Exercise 4 -- The Conjured feature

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

After this change, approve the new golden master output:

```powershell
mvn test
Copy-Item target\golden-master-received.txt src\test\resources\golden-master-approved.txt
mvn test
```

Expected after the second run: `Tests run: 4, Failures: 0, Errors: 0`.
