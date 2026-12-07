# Module VI: Refactoring and Tidying
## Lab 5 -- Refactoring a Legacy Module

> **Version:** December 6, 2026

---

## Overview

In this lab you take over a working but tangled piece of legacy code with no tests, make it safe to change, clean it up, and then add a new feature to it.

The code is the Gilded Rose, a well-known refactoring kata. It updates the stock of a small shop at the end of each day: each item has a number of days left to sell it and a quality, and the rules for how they change depend on the kind of item. All of those rules live in one method of deeply nested conditions. The code works. Nobody wants to touch it.

You will:

- Write a characterization test, a golden master, that records exactly what the code does today, and prove that it catches changes.
- Use SonarQube for IDE to find the smells, and decide which ones to fix.
- Refactor in small steps, mostly with IntelliJ's automated refactorings, running the tests after every step and committing each step separately.
- Add a new kind of item, after the refactoring has made the change easy, in a commit of its own.

The lab follows Michael Feathers' legacy code change process and Kent Beck's advice from the module: make the change easy, then make the easy change.

By the end of this lab you will be able to:

- Write a golden master test for code whose requirements nobody remembers.
- Use static analysis findings to prioritize refactoring, including deciding what not to fix.
- Refactor in small, safe, tested steps with IDE refactorings.
- Keep structure changes and behavior changes in separate commits, and review a behavior change by its effect on the golden master.

You record your observations in a worksheet, `ASSESSMENT.md`. Bring it to the class discussion at the end of the lab.

> **Note:** The Gilded Rose kata was created by Terry Hughes and is maintained by Emily Bache in the GildedRose-Refactoring-Kata repository on GitHub, under the MIT license. The Java code in this lab is based on that repository.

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

You will install the **SonarQube for IDE** plugin in Exercise 2. It is free and needs no server. If you want to install it now: in IntelliJ, open **File > Settings > Plugins**, select the **Marketplace** tab, search for `SonarQube for IDE`, click **Install** and restart IntelliJ when asked. (The plugin was previously called SonarLint.)

---

## Lab Project Setup

**Estimated time:** 8 minutes

### What you are building

```text
gilded-rose/                                    project folder
  pom.xml                                       build file (Step 2)
  .gitignore                                    keeps build output out of Git (Step 3)
  ASSESSMENT.md                                 your worksheet (Step 3)
  src/main/java/com/gildedrose/
    Item.java                                   an item in the shop; you may not change it (Step 4)
    GildedRose.java                             the legacy code you will refactor (Step 4)
  src/test/java/com/gildedrose/
    GoldenMasterTest.java                       the characterization test (Exercise 1)
    ConjuredItemTest.java                       tests for the new feature (Exercise 4)
  src/test/resources/
    golden-master-approved.txt                  the approved output (Exercise 1)
```

If you get stuck at any step, every file is also in `Lab 5 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `gilded-rose` |
| Location | `C:\labs\lab5` |
| Create Git repository | Leave unchecked. You create the repository at the end of setup. |
| Build system | **Maven** |
| JDK | **25** |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `gilded-rose` |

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

### Step 3 -- Add the files at the project root

In the **Project** tool window (**Alt+1**), right-click the top-level `gilded-rose` folder and choose **New > File** for each of these two files.

`.gitignore`:

```text
target/
.idea/
*.iml
```

`ASSESSMENT.md`:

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

### Step 4 -- Add the legacy code

Right-click `src/main/java`, choose **New > Package** and enter `com.gildedrose`. Create the two classes below in that package. As in the earlier labs, the quickest way is to copy a class, click the package in the Project tool window and press **Ctrl+V**.

`src/main/java/com/gildedrose/Item.java`:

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

`src/main/java/com/gildedrose/GildedRose.java`:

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

### Step 5 -- Read the rules

These are the shop's rules, as far as anyone remembers them. In legacy code, the code is the real specification; this summary may be incomplete.

- Every item has `sellIn`, the number of days left to sell it, and `quality`, how valuable it is. At the end of each day, `updateQuality` updates both.
- For normal items, both go down by 1 each day. Once the sell-by date has passed (`sellIn` below 0), quality goes down twice as fast.
- Quality is never negative and never more than 50.
- Aged Brie gains quality as it gets older, twice as fast after the sell-by date.
- Sulfuras is a legendary item. It never has to be sold and its quality, 80, never changes.
- Backstage passes gain quality as the concert approaches: 1 per day, 2 per day when 10 days or fewer remain, and 3 per day when 5 days or fewer remain. After the concert their quality is 0.
- The `Item` class belongs to another team, and the code that uses it in other systems depends on it. You may not change `Item`. (In the original kata, it belongs to a goblin who does not believe in shared code ownership.)

### Step 6 -- Create the repository

Open the IntelliJ terminal with **Alt+F12** and run:

```powershell
git init
git add -A
git commit -m "Legacy code as received"
```

Use the IntelliJ terminal for every command in the rest of the lab.

---

## Exercise 1 -- Characterization Tests

**Estimated time:** 13 minutes
**Topics covered:** legacy code, characterization tests, golden master testing

### Context

Michael Feathers defines legacy code as code without tests. Before you change it, you need tests, but writing tests from the rules above is risky: the summary may be wrong, and the code is what users depend on. A characterization test records what the code actually does, not what it should do.

A golden master test is a characterization test for a large output. You run the code over many inputs, save the output once as the approved version, and from then on check that every run produces exactly the same output. It does not need to understand the rules, so it is quick to write even for code nobody understands.

### Task 1.1 -- Create the golden master test

Right-click `src/test/java`, choose **New > Package** and enter `com.gildedrose`. Create this class in it:

`src/test/java/com/gildedrose/GoldenMasterTest.java`:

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

How it works:

- `simulate` creates a shop with 15 items, runs it for 30 days and records the state of every item on every day: about 550 lines of output.
- The test writes that output to `target/golden-master-received.txt`, then compares it with the approved file in `src/test/resources`.
- The items are chosen to reach every rule and every boundary in the code: each kind of item, items before and after their sell-by date, and items close to quality 0 and 50. Two of them, the second `+5 Dexterity Vest` and the `Backstage passes` with 8 days and quality 48, were added after mutation testing showed that without them, a change to the code at a boundary went unnoticed. A golden master is only as good as its inputs, which is the lesson of Lab 4 applied here.

Now create the folder for the approved file: right-click `src/test`, choose **New > Directory** and enter `resources`. (IntelliJ may suggest `resources` in a list; you can pick it from there.)

### Task 1.2 -- Run it and review the output

```powershell
mvn test
```

Expected: the test fails, because nothing has been approved yet:

```text
[ERROR] Failures:
[ERROR]   GoldenMasterTest.outputMatchesTheApprovedGoldenMaster:28 No approved output yet. Review target\golden-master-received.txt and, if it is right, copy it to src\test\resources\golden-master-approved.txt
```

Open `target/golden-master-received.txt` in IntelliJ (in the Project tool window, the `target` folder may be hidden under the excluded files; you can also press **Ctrl+Shift+N** and type the file name). Check a few lines against the rules in Step 5. For example, both Sulfuras items should be unchanged on every day.

This review is the only point where a person decides that the output is right. In a characterization test, "right" means "what the code does today", even where that looks odd.

### Task 1.3 -- Approve the output

Copy the received file to the approved location:

```powershell
Copy-Item target\golden-master-received.txt src\test\resources\golden-master-approved.txt
```

Run the tests again:

```powershell
mvn test
```

Expected: `Tests run: 1, Failures: 0, Errors: 0`.

### Task 1.4 -- Prove that it catches changes

A test you have never seen fail might not be testing anything. Make each of these deliberate changes in `src/main/java/com/gildedrose/GildedRose.java`, one at a time. After each one, run `mvn test`, check that the golden master fails, then undo the change with **Ctrl+Z** before making the next.

| Line | Original | Change it to |
|---|---|---|
| 14 | `if (items[i].quality > 0) {` | `if (items[i].quality > 1) {` |
| 25 | `if (items[i].quality < 50) {` | `if (items[i].quality < 49) {` |
| 30 | `if (items[i].sellIn < 6) {` | `if (items[i].sellIn < 5) {` |

Expected for each: `Tests run: 1, Failures: 1`, with the message `The output differs from the approved golden master`. Record the results in the Exercise 1 table of `ASSESSMENT.md`.

After the last undo, run `mvn test` once more and confirm it passes. Then commit the test and the approved file:

```powershell
git add -A
git commit -m "test: golden master for GildedRose"
```

### Checkpoints

1. The golden master would also pass if the code had a bug, as long as the bug was already there when you approved the output. Is that a weakness or the point?
2. The first two deliberate changes in Task 1.4 would have gone unnoticed without the two extra items. How would you choose inputs for a golden master of code you do not understand?
3. What would make this golden master a poor test to keep after the refactoring is finished?

---

## Exercise 2 -- Finding the Smells With SonarQube for IDE

**Estimated time:** 8 minutes
**Topics covered:** code smells, static analysis, prioritizing refactoring

### Context

You could refactor by instinct, but a static analysis tool gives you a list with names, locations and reasons. SonarQube for IDE checks the open file as you type, with no server, and uses the same rules as a SonarQube server. The module's advice is to use these findings to guide refactoring, and to remember that not every smell needs fixing: context decides.

### Task 2.1 -- Install the plugin

If you did not install it in Before You Start: open **File > Settings > Plugins**, select the **Marketplace** tab, search for `SonarQube for IDE`, click **Install** and restart IntelliJ when asked.

### Task 2.2 -- Analyze the legacy code

Open `GildedRose.java` and `Item.java`. Open the plugin's tool window with **View > Tool Windows > SonarQube for IDE**. Its **Current File** tab lists the issues in the file in the editor. Issues are also underlined in the editor; hover over one to see the rule.

In `GildedRose.java` you should see issues such as:

- **Cognitive complexity:** `updateQuality` is far above the limit of 15. This is the smell this lab fixes.
- **Duplicated string literals:** `"Aged Brie"`, `"Backstage passes to a TAFKAL80ETC concert"` and `"Sulfuras, Hand of Ragnaros"` each appear several times. The rule suggests defining a constant.
- **Collapsible if statements:** nested `if`s that could be merged into one.
- **Identical expressions on both sides of a binary operator:** `items[i].quality - items[i].quality` on line 52.

In `Item.java` you should see an issue about public fields that should be private with accessors.

The exact list depends on the plugin version.

### Task 2.3 -- Prioritize

In the Exercise 2 table of `ASSESSMENT.md`, record five of the issues and decide for each: fix now, fix later, or never. Write down the total number of issues in `GildedRose.java`.

Use the module's guidance:

- Fix what stands in the way of the next change. The next change is a new kind of item, which will touch the item rules in `updateQuality`.
- Leave alone what you are not allowed to change, or what will not change again.

### Checkpoints

1. The public fields in `Item` are a real smell. Why is "never" a reasonable answer for it in this code base?
2. Which finding, if fixed alone, would make the next feature easiest to add?

---

## Exercise 3 -- Refactoring in Small Steps

**Estimated time:** 20 minutes
**Topics covered:** IDE refactorings, small safe steps, the two hats, tidying, separating structure from behavior

### Context

You now wear the refactoring hat: change structure, never behavior. Each step below is small, most are done by IntelliJ's automated refactorings, and each ends the same way:

1. Run the tests:

    ```powershell
    mvn test
    ```

    Expected: `Tests run: 1, Failures: 0, Errors: 0`. If the golden master fails, undo the step (**Ctrl+Z**, or `git checkout -- src/main` to return to the last commit) rather than debugging forward.

2. Compare your file with the full file given at the end of the step. IntelliJ may place a method or a constant in a slightly different position; that is fine. If anything else differs, replace the whole content of `GildedRose.java` with the given file.

3. Commit with a prefix that says what kind of change it is: `tidy:` for a tiny structure change, `refactor:` for a larger one. Neither changes behavior.

Record each step in the Exercise 3 table of `ASSESSMENT.md`.

### Task 3.1 -- Tidy: use an enhanced for loop

The loop index `i` exists only to write `items[i]` thirty-four times. In `GildedRose.java`, put the cursor on the keyword `for` on line 11, press **Alt+Enter** and choose **Replace with enhanced 'for'**. IntelliJ replaces every `items[i]` with `item`.

Run `mvn test` and commit:

```powershell
git commit -am "tidy: use an enhanced for loop"
```

`src/main/java/com/gildedrose/GildedRose.java` after this step:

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

### Task 3.2 -- Refactor: extract the loop body

`updateQuality` does two things at two levels of abstraction: it loops over the items, and it applies the rules to one item. Separate them with Extract Method.

Select the whole body of the `for` loop: every line between `for (Item item : items) {` and its closing `}`. Press **Ctrl+Alt+M**. In the dialog, enter the name `updateItem`. If the dialog offers **Declare static**, check it, because the method uses no fields of the class. Click **Refactor**.

Run `mvn test` and commit:

```powershell
git commit -am "refactor: extract updateItem"
```

`src/main/java/com/gildedrose/GildedRose.java` after this step:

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

### Task 3.3 -- Tidy: name the item types

SonarQube for IDE flagged the duplicated item names. Replace each with a constant, using Introduce Constant:

1. Put the cursor inside the first `"Aged Brie"`. Press **Ctrl+Alt+C**. If IntelliJ asks which expression to use, choose the string literal. Check **Replace all occurrences**, enter the name `AGED_BRIE` and press **Enter**.
2. Do the same for `"Backstage passes to a TAFKAL80ETC concert"`, with the name `BACKSTAGE_PASSES`.
3. Do the same for `"Sulfuras, Hand of Ragnaros"`, with the name `SULFURAS`.

IntelliJ suggests long names based on the text of each string. Replace them with the short names above: a constant names the concept, not its spelling.

Run `mvn test` and commit:

```powershell
git commit -am "tidy: name the item types"
```

`src/main/java/com/gildedrose/GildedRose.java` after this step:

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

### Task 3.4 -- Tidy: say what the code means

SonarQube for IDE flagged `item.quality = item.quality - item.quality;`. Subtracting a value from itself is a hard way to write zero. In `GildedRose.java`, change that line to:

```java
                    item.quality = 0;
```

This is an explaining tidying: the behavior is identical, and the intent, "after the concert the pass is worthless", is now visible.

Run `mvn test` and commit:

```powershell
git commit -am "tidy: set backstage pass quality to zero after the concert"
```

`src/main/java/com/gildedrose/GildedRose.java` after this step:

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

### Task 3.5 -- Refactor: one method per kind of item

The nested conditions in `updateItem` mix the rules of four kinds of item, and every condition has to exclude the other kinds. This is the main smell, and the one that stands in the way of a new kind of item. Separate the rules by kind:

- A `switch` on the item name chooses the rule. Sulfuras does nothing.
- Each kind of item gets one method with its own rule, which reads like the rule in Step 5.
- Two helpers, `increaseQuality` and `decreaseQuality`, hold the limits of 0 and 50 in one place each.

This step is too large for an automated refactoring. It is a Substitute Algorithm refactoring: you replace the body with a clearer one that must produce exactly the same output, and the golden master checks that it does. Replace the whole content of `src/main/java/com/gildedrose/GildedRose.java` with:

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

Run `mvn test`. Expected: `Tests run: 1, Failures: 0`. The golden master confirms that the new code produces the same 558 lines of output as the legacy code, on every day for every item.

Commit:

```powershell
git commit -am "refactor: one update method per kind of item"
```

### Task 3.6 -- Check the smells again

Look at the **Current File** tab of SonarQube for IDE for `GildedRose.java` again. The cognitive complexity, duplicated literals, collapsible ifs and identical expressions are gone. Record the new number of issues in `ASSESSMENT.md`.

### Checkpoints

1. Which steps did IntelliJ perform for you, and which did you type? Which kind of step would you trust more without tests?
2. Task 3.5 replaced the whole method at once, which the module warns against. What made it acceptable here?
3. Look at `git log --oneline`. Could a reviewer check each of these commits quickly? What would they need to look at?

---

## Exercise 4 -- Making the Easy Change

**Estimated time:** 8 minutes
**Topics covered:** make the change easy, then make the easy change; separating behavior changes from structure changes

### Context

Now you switch hats. The shop has started selling conjured items, and there is a new rule:

> Conjured items lose quality twice as fast as normal items: 2 per day before the sell-by date, and 4 per day after it. As for all items, quality never goes below 0. An item is conjured if its name starts with "Conjured".

In the original code, this would have meant adding conditions to almost every branch of the nested `if`s. After the refactoring, it is one new case and one new method. This exercise is a behavior change, so it gets new tests and its own commit.

### Task 4.1 -- Red: tests for the new rule

Create this test class in the test package `com.gildedrose`:

`src/test/java/com/gildedrose/ConjuredItemTest.java`:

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

Run the tests:

```powershell
mvn test
```

Expected: `Tests run: 4, Failures: 3`. The three new tests fail, because conjured items are still treated as normal items. The golden master still passes.

### Task 4.2 -- Green: add the rule

Add the new rule to `GildedRose.java`. Three changes:

1. A constant `CONJURED` for the name prefix.
2. A new case in the `switch` of `updateItem`, before `default`: `case String name when name.startsWith(CONJURED) -> updateConjuredItem(item);`. This is a guarded pattern in a switch, from Module III: it matches any name that starts with "Conjured".
3. A new method, `updateConjuredItem`, next to `updateNormalItem`.

Replace the whole content of `src/main/java/com/gildedrose/GildedRose.java` with:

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

Run the tests:

```powershell
mvn test
```

Expected: `Tests run: 4, Failures: 1`. The three new tests pass. The golden master now fails, and it should: the shop's behavior has changed on purpose.

### Task 4.3 -- Review the change in behavior

A failing golden master after a behavior change is a review tool: it shows exactly what changed. Compare the received and approved files:

```powershell
git diff --no-index src/test/resources/golden-master-approved.txt target/golden-master-received.txt
```

Expected: only the lines for `Conjured Mana Cake` differ, on four days, until its quality reaches 0. For example:

```text
-Conjured Mana Cake, 2, 5
+Conjured Mana Cake, 2, 4
```

Press **q** to leave the diff if it opens in a pager. No other item changed. If any other line differed, the change would have broken an existing rule. Record the number of changed lines in the Exercise 4 table of `ASSESSMENT.md`.

### Task 4.4 -- Approve and commit

The changes are the intended ones, so approve the new output:

```powershell
Copy-Item target\golden-master-received.txt src\test\resources\golden-master-approved.txt
mvn test
```

Expected: `Tests run: 4, Failures: 0, Errors: 0`.

Commit the behavior change, with its tests and the newly approved output, in a commit of its own:

```powershell
git add -A
git commit -m "feat: conjured items lose quality twice as fast"
```

### Checkpoints

1. How many lines of production code did the feature need? How many would it have needed in the original `updateQuality`?
2. The golden master failed in Task 4.2. Why was that a good sign rather than a problem?
3. The feature commit changed the approved file. What should a reviewer of that commit check in it?

---

## Exercise 5 -- Reviewing the History

**Estimated time:** 4 minutes

Look at the history you built:

```powershell
git log --oneline
```

Expected, newest first:

```text
... feat: conjured items lose quality twice as fast
... refactor: one update method per kind of item
... tidy: set backstage pass quality to zero after the concert
... tidy: name the item types
... refactor: extract updateItem
... tidy: use an enhanced for loop
... test: golden master for GildedRose
... Legacy code as received
```

The history tells the story of the legacy code change process: get it under test, change its structure in small steps, then change its behavior. Each commit wears one hat.

Answer the two reflection questions in the Exercise 5 section of `ASSESSMENT.md`.

### Checkpoints

1. If the feature commit caused a problem in production, what would you revert, and what would you keep?
2. The boy scout rule says to leave code cleaner than you found it. Where is the line between that and the refactoring you did in this lab?

---

## Summary and Reflection

You took a tangled legacy module with no tests, made it safe to change, cleaned it up in small steps and added a feature that would have been risky before.

| Exercise | Topic | Key Insight |
|---|---|---|
| 1 -- Characterization tests | Legacy code, golden master | You can test code you do not understand by recording what it does; the inputs decide what the test can catch. |
| 2 -- SonarQube for IDE | Code smells, prioritizing | A tool names and locates the smells; you decide which ones matter for the next change. |
| 3 -- Refactoring | Small steps, IDE refactorings, tidyings | Many small, tested steps, most automated, turned the worst method into the clearest. |
| 4 -- The easy change | Make the change easy, then make the easy change | After the refactoring the feature took a few lines, and the golden master showed exactly what it changed. |
| 5 -- The history | Separating structure and behavior | Commits that each change one thing are easy to review, revert and explain. |

### Final Reflection Questions

1. The module says "make the change easy (warning: this may be hard), then make the easy change". In this lab, which was harder: making the change easy, or the change itself?
2. Before you trusted an AI assistant to refactor this code, what would you want in place, based on this lab?

---

*End of Lab 5*
