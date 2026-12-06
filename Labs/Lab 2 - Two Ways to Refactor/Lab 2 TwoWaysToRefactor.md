# Module II: Code Design and Architecture
## Lab 2 -- Two Ways to Refactor

> **Version:** December 6, 2026

---

## Overview

In this lab you refactor one class two different ways and compare the results.

The class imports orders from a text file, checks them, prices them and writes the accepted orders to a second file. It is the import side of the same order system you worked with in Lab 1. The class works and has tests, but it mixes file handling, validation, pricing and formatting in one long method, so every change means understanding all of it.

You refactor it twice, keeping the original for comparison:

- **Toward Clean Code:** small methods and single-purpose classes, following the Single Responsibility Principle.
- **Toward deep modules:** a few classes with simple interfaces that hide substantial functionality, following Ousterhout's *A Philosophy of Software Design*.

Then you make the same change request in all three versions and compare them on cognitive load, ease of change and testing effort. Both refactorings are guided: the code is provided, and each step explains which design principle from Module II it applies. Your work is to follow the reasoning, measure the results and form a view on which design you would rather maintain.

By the end of this lab you will be able to:

- Identify the separate concerns in a class and the different reasons each one changes.
- Explain the difference between decomposing by responsibility and decomposing by the knowledge a module hides.
- Recognize information leakage and temporal decomposition in your own code.
- Compare two designs on interface cost, change cost and testing effort, rather than on style.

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

---

## Lab Project Setup

**Estimated time:** 10 minutes

### What you are building

By the end of the lab the project holds three versions of the same importer, side by side, all tested by one shared test suite.

```text
order-import/                                   project folder
  pom.xml                                       build file (Step 2)
  ASSESSMENT.md                                 your worksheet (Step 3)
  src/main/java/com/example/orderimport/
    ImportSummary.java                          shared: the result of an import (Step 4)
    OrderImporter.java                          shared: the interface all versions implement (Step 4)
    original/
      OrderImportService.java                   the class you refactor (Step 5)
    cleancode/                                  the Clean Code version (Exercise 2)
      ... ten small classes and records
    deep/                                       the deep-module version (Exercise 3)
      ... three classes
  src/test/java/com/example/orderimport/
    OrderImporterContractTest.java              the expected behavior, written once (Step 6)
    OriginalImporterTest.java                   runs it against the original (Step 6)
    CleanCodeImporterTest.java                  runs it against the Clean Code version (Exercise 2)
    DeepImporterTest.java                       runs it against the deep version (Exercise 3)
```

Each version lives in its own package and has a class named `OrderImportService` that implements the shared `OrderImporter` interface. The package name tells them apart. The contract test describes the behavior once, and one small subclass per version runs it. Because all three versions pass the same tests, every difference you measure in this lab is a difference in design, not in behavior.

If you get stuck at any step, every file is also in `Lab 2 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `order-import` |
| Location | `C:\labs\lab2` |
| Create Git repository | Leave unchecked. You create the repository at the end of setup. |
| Build system | **Maven** |
| JDK | **25** |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `order-import` |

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
    <artifactId>order-import</artifactId>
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

The POM sets Java 25 and adds JUnit 6 for the tests. No other libraries are needed: the importer uses only the Java standard library.

### Step 3 -- Add the worksheet

In the **Project** tool window (**Alt+1**), right-click the top-level `order-import` folder, choose **New > File**, name it `ASSESSMENT.md` and paste in:

```markdown
# Lab 2 Assessment Worksheet

## Exercise 1 -- Concerns in the original class

| Lines of `importOrders` | Concern | Who would ask for a change here? |
|---|---|---|
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |

## Exercise 4 -- Change request

Prediction, before you open any file: which classes will change in each version?

| Version | Predicted classes | Actual classes changed | Places changed |
|---|---|---|---|
| Original | | | |
| Clean Code | | | |
| Deep modules | | | |

## Exercise 5 -- Comparison

| Measure | Original | Clean Code | Deep modules |
|---|---|---|---|
| Java files (top-level types) | | | |
| Non-blank lines of code | | | |
| Public members (methods, constructors, constants, nested types) | | | |
| Classes changed by the price format change | | | |
| Classes to read to understand the file format | | | |
| Unit test classes needed to cover the price format change | | | |

Which design would you rather maintain, and what is your main evidence?

Describe one change that would be easier in the design you did not choose:
```

### Step 4 -- Create the shared types

Right-click `src/main/java`, choose **New > Package** and enter `com.example.orderimport`.

Create the two shared types in that package. As in Lab 1, the quickest way is to copy a class from this page, click the package in the Project tool window and press **Ctrl+V**.

`ImportSummary.java`:

```java
package com.example.orderimport;

/** The result of importing an order file. The grand total is in cents. */
public record ImportSummary(int accepted, int rejected, long grandTotalCents) {
}
```

`OrderImporter.java`:

```java
package com.example.orderimport;

import java.io.IOException;
import java.nio.file.Path;

/**
 * Reads orders from an input file, rejects invalid ones, prices the rest
 * and writes them with their totals to an output file.
 */
public interface OrderImporter {

    ImportSummary importOrders(Path input, Path output) throws IOException;
}
```

`OrderImporter` is the abstraction all three versions implement. Callers, including the tests, depend only on this interface, never on how a version works inside. That is "program to an interface, not an implementation" from the module, and it is what lets you swap one design for another in this lab without touching the tests.

### Step 5 -- Create the original class

Right-click the `com.example.orderimport` package, choose **New > Package** and enter `com.example.orderimport.original`. Paste this class into it:

```java
package com.example.orderimport.original;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

import com.example.orderimport.ImportSummary;
import com.example.orderimport.OrderImporter;

public class OrderImportService implements OrderImporter {

    @Override
    public ImportSummary importOrders(Path input, Path output) throws IOException {
        List<String> outputLines = new ArrayList<>();
        outputLines.add("# id|customer|lines|total");
        int accepted = 0;
        int rejected = 0;
        long grandTotal = 0;

        for (String line : Files.readAllLines(input)) {
            if (line.isBlank() || line.startsWith("#")) {
                continue;
            }
            String[] fields = line.split("\\|");
            if (fields.length != 3) {
                rejected++;
                continue;
            }
            String id = fields[0].trim();
            String customer = fields[1].trim();
            if (id.isEmpty() || !customer.contains("@")) {
                rejected++;
                continue;
            }
            long subtotal = 0;
            boolean valid = true;
            List<String> items = new ArrayList<>();
            for (String item : fields[2].split(",")) {
                String[] parts = item.trim().split(":");
                if (parts.length != 3) {
                    valid = false;
                    break;
                }
                try {
                    String sku = parts[0].trim();
                    int quantity = Integer.parseInt(parts[1].trim());
                    long unitPrice = Long.parseLong(parts[2].trim());
                    if (sku.isEmpty() || quantity <= 0 || unitPrice < 0) {
                        valid = false;
                        break;
                    }
                    subtotal += quantity * unitPrice;
                    items.add(sku + ":" + quantity + ":" + unitPrice);
                } catch (NumberFormatException e) {
                    valid = false;
                    break;
                }
            }
            if (!valid) {
                rejected++;
                continue;
            }
            long tax = (subtotal * 8 + 50) / 100;
            long total = subtotal + tax;
            outputLines.add(id + "|" + customer + "|" + String.join(",", items) + "|" + total);
            accepted++;
            grandTotal += total;
        }

        Files.write(output, outputLines);
        return new ImportSummary(accepted, rejected, grandTotal);
    }
}
```

### Step 6 -- Create the tests

Right-click `src/test/java`, choose **New > Package** and enter `com.example.orderimport`. Paste the two test classes into it.

`OrderImporterContractTest.java`:

```java
package com.example.orderimport;

import static org.junit.jupiter.api.Assertions.assertEquals;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

/**
 * The behavior every order importer must have, written once and run against each version.
 */
abstract class OrderImporterContractTest {

    static final String INPUT = """
            # id|customer|lines
            A-100|alice@example.com|BOOK-1:2:1500,PEN-9:10:199
            A-101|bob@example.com|LAMP-3:1:4999

            A-102|not-an-email|BOOK-1:1:1500
            A-103|carol@example.com|BOOK-1:0:1500
            A-104|dave@example.com|BOOK-1:two:1500
            A-105|erin@example.com
            """;

    static final String EXPECTED_OUTPUT = """
            # id|customer|lines|total
            A-100|alice@example.com|BOOK-1:2:1500,PEN-9:10:199|5389
            A-101|bob@example.com|LAMP-3:1:4999|5399
            """;

    @TempDir
    Path folder;

    protected abstract OrderImporter importer();

    @Test
    void acceptsValidOrdersAndCountsRejectedOnes() throws IOException {
        assertEquals(new ImportSummary(2, 4, 10788), importText(INPUT));
    }

    @Test
    void writesAcceptedOrdersWithTheirTotals() throws IOException {
        importText(INPUT);
        assertEquals(EXPECTED_OUTPUT.lines().toList(), outputLines());
    }

    @Test
    void emptyInputWritesOnlyTheHeader() throws IOException {
        assertEquals(new ImportSummary(0, 0, 0), importText(""));
        assertEquals(List.of("# id|customer|lines|total"), outputLines());
    }

    @Test
    void ignoresBlankLinesAndComments() throws IOException {
        assertEquals(new ImportSummary(0, 0, 0), importText("# a comment\n\n   \n# another\n"));
    }

    protected ImportSummary importText(String text) throws IOException {
        Path input = folder.resolve("orders.txt");
        Files.writeString(input, text);
        return importer().importOrders(input, folder.resolve("priced.txt"));
    }

    protected List<String> outputLines() throws IOException {
        return Files.readAllLines(folder.resolve("priced.txt"));
    }
}
```

`OriginalImporterTest.java`:

```java
package com.example.orderimport;

import com.example.orderimport.original.OrderImportService;

class OriginalImporterTest extends OrderImporterContractTest {

    @Override
    protected OrderImporter importer() {
        return new OrderImportService();
    }
}
```

The contract test also documents the order file format. Each order is one line with three fields separated by `|`: an order id, a customer email address, and the order lines. Order lines are separated by `,`, and each one is `sku:quantity:unitPrice` with the price in cents. Blank lines and lines starting with `#` are ignored. The output file has the same format with a fourth field, the total including 8% tax.

`@TempDir` asks JUnit to create a fresh temporary folder for each test, so the tests can write real files without leaving anything behind.

### Step 7 -- Check the build

Check that your Project tool window matches the tree in **What you are building** so far: two shared types, the `original` package with one class, and two test classes. The `cleancode` and `deep` packages come later.

Open the IntelliJ terminal with **Alt+F12** and run the tests:

```powershell
mvn test
```

The end of the output should show:

```text
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

Put the project under version control so that you can measure each refactoring and the change request:

```powershell
git init
git add -A
git commit -m "Starter project"
```

Use the IntelliJ terminal for every command in the rest of the lab.

---

## Exercise 1 -- Reading the Original

**Estimated time:** 6 minutes
**Topics covered:** separation of concerns, cohesion and coupling, the Single Responsibility Principle as "one actor"

### Context

Before you refactor anything, you need to know what is mixed together. The module defines the Single Responsibility Principle in terms of actors: a module should be responsible to one group of people who request changes for the same reason. In this exercise you find the concerns in `importOrders` and ask who would request a change to each one.

### Task 1.1 -- Map the concerns

Open `original/OrderImportService.java`. Turn on line numbers if they are not showing (right-click the left margin and choose **Appearance > Show Line Numbers**).

Go through `importOrders` and group its lines by concern. Use these concerns:

- **Reading the file:** getting lines from disk, skipping blanks and comments.
- **Parsing the format:** splitting lines into fields and turning text into numbers.
- **Validation:** deciding whether an order is acceptable.
- **Pricing:** subtotal and tax.
- **Writing the format:** turning an order back into a line of text and writing the file.
- **Summary:** counting accepted and rejected orders and the grand total.

Record the line ranges and concerns in the Exercise 1 table of `ASSESSMENT.md`. For the third column, name who would ask for a change, for example "whoever owns the file format", "the finance team" or "customer service".

### Task 1.2 -- Find the shared knowledge

Look for every line that depends on the file format: the separators `|`, `,` and `:`, the comment marker, the column order, and how prices are written. Note the line numbers. You will come back to them in Exercise 4.

### Checkpoints

1. Which lines mix two or more concerns in a single statement? Line 55 is one example: what two concerns does it combine?
2. How many different actors could ask for a change to this one method? What happens when two of them ask for changes in the same week?
3. The method works and is tested. What, specifically, makes it hard to change?

---

## Exercise 2 -- Refactoring Toward Clean Code

**Estimated time:** 14 minutes
**Topics covered:** Single Responsibility Principle, small methods, intention-revealing names, Beck's rules of simple design, DRY

### Context

The Clean Code approach splits the method by responsibility. Each class does one thing and has one reason to change. Methods are short, each at one level of abstraction, and their names say what they do, so the top-level method reads like a summary. This is a faithful, good-practice version of that style: it is how a careful developer following *Clean Code* would refactor this class.

All classes in this exercise go in a new package. Right-click `com.example.orderimport` in `src/main/java`, choose **New > Package** and enter `com.example.orderimport.cleancode`. Paste every class in this exercise into that package.

> **Note:** The `cleancode` package gets its own class named `OrderImportService`. Make sure you paste it into `cleancode` and not into `original`. If IntelliJ asks whether to overwrite an existing file, you have selected the wrong package.

### Task 2.1 -- The data

Three records carry data between the steps. `Order` and `OrderLine` hold a parsed order. `PricedOrder` pairs an order with its total, because in this design the order itself does not know how to price itself: pricing is a separate responsibility.

`Order.java`:

```java
package com.example.orderimport.cleancode;

import java.util.List;

public record Order(String id, String customer, List<OrderLine> lines) {
}
```

`OrderLine.java`:

```java
package com.example.orderimport.cleancode;

public record OrderLine(String sku, int quantity, long unitPriceCents) {
}
```

`PricedOrder.java`:

```java
package com.example.orderimport.cleancode;

public record PricedOrder(Order order, long totalCents) {
}
```

### Task 2.2 -- The format constants

`OrderFileFormat.java`:

```java
package com.example.orderimport.cleancode;

public final class OrderFileFormat {

    public static final String HEADER = "# id|customer|lines|total";
    public static final String COMMENT_PREFIX = "#";
    public static final String FIELD_SEPARATOR = "|";
    public static final String LINE_SEPARATOR = ",";
    public static final String ITEM_SEPARATOR = ":";

    private OrderFileFormat() {
    }
}
```

The separators are used by both the reading and the writing side. Putting them in one place follows Beck's third rule, no duplication: every piece of knowledge has a single representation.

### Task 2.3 -- Reading and parsing

`OrderFileReader` gets the order records from disk. `OrderRecordParser` turns one record into an `Order`. Each has one job.

`OrderFileReader.java`:

```java
package com.example.orderimport.cleancode;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

public class OrderFileReader {

    public List<String> readOrderRecords(Path input) throws IOException {
        return Files.readAllLines(input).stream()
                .filter(line -> !isBlankOrComment(line))
                .toList();
    }

    private boolean isBlankOrComment(String line) {
        return line.isBlank() || line.startsWith(OrderFileFormat.COMMENT_PREFIX);
    }
}
```

`OrderRecordParser.java`:

```java
package com.example.orderimport.cleancode;

import static com.example.orderimport.cleancode.OrderFileFormat.FIELD_SEPARATOR;
import static com.example.orderimport.cleancode.OrderFileFormat.ITEM_SEPARATOR;
import static com.example.orderimport.cleancode.OrderFileFormat.LINE_SEPARATOR;

import java.util.Arrays;
import java.util.List;
import java.util.Optional;
import java.util.regex.Pattern;

public class OrderRecordParser {

    public Optional<Order> parse(String record) {
        String[] fields = record.split(Pattern.quote(FIELD_SEPARATOR));
        if (fields.length != 3) {
            return Optional.empty();
        }
        try {
            return Optional.of(new Order(fields[0].trim(), fields[1].trim(), parseLines(fields[2])));
        } catch (IllegalArgumentException e) {
            return Optional.empty();
        }
    }

    private List<OrderLine> parseLines(String field) {
        return Arrays.stream(field.split(Pattern.quote(LINE_SEPARATOR)))
                .map(this::parseLine)
                .toList();
    }

    private OrderLine parseLine(String item) {
        String[] parts = item.trim().split(Pattern.quote(ITEM_SEPARATOR));
        if (parts.length != 3) {
            throw new IllegalArgumentException("Malformed order line: " + item);
        }
        return new OrderLine(parts[0].trim(), Integer.parseInt(parts[1].trim()), parseCents(parts[2]));
    }

    private long parseCents(String text) {
        return Long.parseLong(text.trim());
    }
}
```

Note the small private methods in the parser: `parseLines`, `parseLine` and `parseCents`. Each sits at one level of abstraction, and you can read `parse` without reading the methods below it. This is the stepdown rule from *Clean Code*.

### Task 2.4 -- The business rules

`OrderValidator` decides whether an order is acceptable. `OrderTotalCalculator` prices it. These are the two classes the business is most likely to ask about, and each can now change without touching the file handling.

`OrderValidator.java`:

```java
package com.example.orderimport.cleancode;

public class OrderValidator {

    public boolean isValid(Order order) {
        return hasId(order) && hasValidCustomer(order) && order.lines().stream().allMatch(this::isValidLine);
    }

    private boolean hasId(Order order) {
        return !order.id().isEmpty();
    }

    private boolean hasValidCustomer(Order order) {
        return order.customer().contains("@");
    }

    private boolean isValidLine(OrderLine line) {
        return !line.sku().isEmpty() && line.quantity() > 0 && line.unitPriceCents() >= 0;
    }
}
```

`OrderTotalCalculator.java`:

```java
package com.example.orderimport.cleancode;

public class OrderTotalCalculator {

    private static final int TAX_PERCENT = 8;

    public long totalCents(Order order) {
        long subtotal = subtotalCents(order);
        return subtotal + taxCents(subtotal);
    }

    private long subtotalCents(Order order) {
        return order.lines().stream()
                .mapToLong(line -> line.quantity() * line.unitPriceCents())
                .sum();
    }

    private long taxCents(long subtotal) {
        return (subtotal * TAX_PERCENT + 50) / 100;
    }
}
```

### Task 2.5 -- Writing

`OrderFileWriter.java`:

```java
package com.example.orderimport.cleancode;

import static com.example.orderimport.cleancode.OrderFileFormat.FIELD_SEPARATOR;
import static com.example.orderimport.cleancode.OrderFileFormat.HEADER;
import static com.example.orderimport.cleancode.OrderFileFormat.ITEM_SEPARATOR;
import static com.example.orderimport.cleancode.OrderFileFormat.LINE_SEPARATOR;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

public class OrderFileWriter {

    public void write(Path output, List<PricedOrder> orders) throws IOException {
        List<String> lines = new ArrayList<>();
        lines.add(HEADER);
        orders.stream().map(this::formatOrder).forEach(lines::add);
        Files.write(output, lines);
    }

    private String formatOrder(PricedOrder priced) {
        Order order = priced.order();
        return String.join(FIELD_SEPARATOR,
                order.id(), order.customer(), formatLines(order.lines()), formatCents(priced.totalCents()));
    }

    private String formatLines(List<OrderLine> lines) {
        return lines.stream().map(this::formatLine).collect(Collectors.joining(LINE_SEPARATOR));
    }

    private String formatLine(OrderLine line) {
        return String.join(ITEM_SEPARATOR,
                line.sku(), String.valueOf(line.quantity()), formatCents(line.unitPriceCents()));
    }

    private String formatCents(long cents) {
        return String.valueOf(cents);
    }
}
```

### Task 2.6 -- Coordination

`OrderImportService` connects the steps. Read `importOrders`: four lines that say what happens, with the detail one level down.

`OrderImportService.java`:

```java
package com.example.orderimport.cleancode;

import java.io.IOException;
import java.nio.file.Path;
import java.util.List;
import java.util.Optional;

import com.example.orderimport.ImportSummary;
import com.example.orderimport.OrderImporter;

public class OrderImportService implements OrderImporter {

    private final OrderFileReader reader = new OrderFileReader();
    private final OrderRecordParser parser = new OrderRecordParser();
    private final OrderValidator validator = new OrderValidator();
    private final OrderTotalCalculator calculator = new OrderTotalCalculator();
    private final OrderFileWriter writer = new OrderFileWriter();

    @Override
    public ImportSummary importOrders(Path input, Path output) throws IOException {
        List<String> records = reader.readOrderRecords(input);
        List<PricedOrder> accepted = priceValidOrders(records);
        writer.write(output, accepted);
        return summarize(records.size(), accepted);
    }

    private List<PricedOrder> priceValidOrders(List<String> records) {
        return records.stream()
                .map(parser::parse)
                .flatMap(Optional::stream)
                .filter(validator::isValid)
                .map(this::price)
                .toList();
    }

    private PricedOrder price(Order order) {
        return new PricedOrder(order, calculator.totalCents(order));
    }

    private ImportSummary summarize(int recordCount, List<PricedOrder> accepted) {
        long grandTotal = accepted.stream().mapToLong(PricedOrder::totalCents).sum();
        return new ImportSummary(accepted.size(), recordCount - accepted.size(), grandTotal);
    }
}
```

### Task 2.7 -- Test and commit

Add a test class for this version in the test package `com.example.orderimport`:

`CleanCodeImporterTest.java`:

```java
package com.example.orderimport;

import com.example.orderimport.cleancode.OrderImportService;

class CleanCodeImporterTest extends OrderImporterContractTest {

    @Override
    protected OrderImporter importer() {
        return new OrderImportService();
    }
}
```

Run the tests:

```powershell
mvn test
```

Expected: `Tests run: 8, Failures: 0, Errors: 0`. The contract tests now run against the original and the Clean Code version.

```powershell
git add -A
git commit -m "Refactor toward Clean Code"
```

### Checkpoints

1. Pick any class in `cleancode`. Can you state its single responsibility in one sentence? Can you name the actor who would ask for a change to it?
2. Which classes would you have to read to answer the question "what does a line in an order file look like?"
3. `OrderRecordParser.parseCents` and `OrderFileWriter.formatCents` are in different classes. What knowledge do they share?

---

## Exercise 3 -- Refactoring Toward Deep Modules

**Estimated time:** 10 minutes
**Topics covered:** deep modules, information hiding, temporal decomposition, encapsulation, "tell, don't ask"

### Context

Ousterhout's approach organizes modules around the knowledge they hide, not around the steps that run. A deep module offers a simple interface and hides a lot behind it. In this version:

- One class, `OrderFile`, owns the file format completely: reading and writing. No other class knows what an order file looks like.
- The `Order` record owns the business rules about an order: whether it is valid and what it costs. Callers ask the order, instead of pulling its data out and deciding for it.
- The service is left with almost nothing to do, which is the point: complexity has been pulled downward into the modules.

Create the package `com.example.orderimport.deep` under `src/main/java` and paste every class in this exercise into it.

### Task 3.1 -- The order and its rules

`Order.java`:

```java
package com.example.orderimport.deep;

import java.util.List;

/** An order and the business rules that apply to it. Amounts are in cents. */
public record Order(String id, String customer, List<Line> lines) {

    private static final int TAX_PERCENT = 8;

    public record Line(String sku, int quantity, long unitPriceCents) {

        boolean isValid() {
            return !sku.isEmpty() && quantity > 0 && unitPriceCents >= 0;
        }

        long amountCents() {
            return quantity * unitPriceCents;
        }
    }

    /** An order is valid if it has an id, a customer email address and only valid lines. */
    public boolean isValid() {
        return !id.isEmpty() && customer.contains("@") && lines.stream().allMatch(Line::isValid);
    }

    /** The subtotal plus tax, with tax rounded half up to the nearest cent. */
    public long totalCents() {
        long subtotal = lines.stream().mapToLong(Line::amountCents).sum();
        return subtotal + (subtotal * TAX_PERCENT + 50) / 100;
    }
}
```

Compare this with the Clean Code version, which needed `Order`, `OrderLine`, `PricedOrder`, `OrderValidator` and `OrderTotalCalculator`. Here the data and the rules that use it live together. This is encapsulation as the module describes it: the order protects its own rules, and callers tell it what they need rather than computing it from its fields. The Clean Code version is closer to what the module calls an anemic domain model, where objects hold data and the logic lives elsewhere.

`Line.isValid` and `Line.amountCents` have no `public` modifier. They are visible inside the package only, so they are not part of the interface a caller has to learn.

### Task 3.2 -- The file

`OrderFile.java`:

```java
package com.example.orderimport.deep;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

/**
 * An order file on disk. This class is the only place that knows the file format:
 * one order per line as {@code id|customer|sku:quantity:unitPrice,...}, with a total
 * column added on output. Blank lines and lines starting with # are ignored.
 */
public class OrderFile {

    /** The orders that could be read, and the number of records that could not. */
    public record Contents(List<Order> orders, int unreadableRecords) {
    }

    private static final String HEADER = "# id|customer|lines|total";
    private static final Pattern FIELD_SEPARATOR = Pattern.compile("\\|");
    private static final Pattern LINE_SEPARATOR = Pattern.compile(",");
    private static final Pattern ITEM_SEPARATOR = Pattern.compile(":");

    private final Path path;

    public OrderFile(Path path) {
        this.path = path;
    }

    public Contents read() throws IOException {
        List<Order> orders = new ArrayList<>();
        int unreadable = 0;
        for (String line : Files.readAllLines(path)) {
            if (line.isBlank() || line.startsWith("#")) {
                continue;
            }
            Optional<Order> order = parseOrder(line);
            if (order.isPresent()) {
                orders.add(order.get());
            } else {
                unreadable++;
            }
        }
        return new Contents(orders, unreadable);
    }

    public void write(List<Order> orders) throws IOException {
        List<String> lines = new ArrayList<>();
        lines.add(HEADER);
        for (Order order : orders) {
            lines.add(formatOrder(order));
        }
        Files.write(path, lines);
    }

    private static Optional<Order> parseOrder(String text) {
        String[] fields = FIELD_SEPARATOR.split(text);
        if (fields.length != 3) {
            return Optional.empty();
        }
        try {
            List<Order.Line> lines = LINE_SEPARATOR.splitAsStream(fields[2]).map(OrderFile::parseLine).toList();
            return Optional.of(new Order(fields[0].trim(), fields[1].trim(), lines));
        } catch (IllegalArgumentException e) {
            return Optional.empty();
        }
    }

    private static Order.Line parseLine(String text) {
        String[] parts = ITEM_SEPARATOR.split(text.trim());
        if (parts.length != 3) {
            throw new IllegalArgumentException("Malformed order line: " + text);
        }
        return new Order.Line(parts[0].trim(), Integer.parseInt(parts[1].trim()), parseCents(parts[2]));
    }

    private static String formatOrder(Order order) {
        String lines = order.lines().stream().map(OrderFile::formatLine).collect(Collectors.joining(","));
        return String.join("|", order.id(), order.customer(), lines, formatCents(order.totalCents()));
    }

    private static String formatLine(Order.Line line) {
        return String.join(":", line.sku(), String.valueOf(line.quantity()), formatCents(line.unitPriceCents()));
    }

    private static long parseCents(String text) {
        return Long.parseLong(text.trim());
    }

    private static String formatCents(long cents) {
        return String.valueOf(cents);
    }
}
```

This is the deep module of the lab. Its interface is a constructor, `read` and `write`. Behind them it hides the whole format: separators, comments, the header, the column order and the price encoding. The class comment documents the format in one place.

The Clean Code version split the same knowledge across `OrderFileFormat`, `OrderFileReader`, `OrderRecordParser` and `OrderFileWriter`. Ousterhout calls this temporal decomposition: splitting code by the order the steps run in (read, then parse, then write) instead of by the knowledge involved. The reader and the writer both need to know the format, so the knowledge leaks across them.

### Task 3.3 -- Coordination

`OrderImportService.java`:

```java
package com.example.orderimport.deep;

import java.io.IOException;
import java.nio.file.Path;
import java.util.List;

import com.example.orderimport.ImportSummary;
import com.example.orderimport.OrderImporter;

public class OrderImportService implements OrderImporter {

    @Override
    public ImportSummary importOrders(Path input, Path output) throws IOException {
        OrderFile.Contents contents = new OrderFile(input).read();
        List<Order> accepted = contents.orders().stream().filter(Order::isValid).toList();
        new OrderFile(output).write(accepted);

        int rejected = contents.unreadableRecords() + contents.orders().size() - accepted.size();
        long grandTotal = accepted.stream().mapToLong(Order::totalCents).sum();
        return new ImportSummary(accepted.size(), rejected, grandTotal);
    }
}
```

### Task 3.4 -- Test and commit

Add the test class for this version to the test package:

`DeepImporterTest.java`:

```java
package com.example.orderimport;

import com.example.orderimport.deep.OrderImportService;

class DeepImporterTest extends OrderImporterContractTest {

    @Override
    protected OrderImporter importer() {
        return new OrderImportService();
    }
}
```

```powershell
mvn test
```

Expected: `Tests run: 12, Failures: 0, Errors: 0`. All three versions now pass the same tests.

```powershell
git add -A
git commit -m "Refactor toward deep modules"
```

### Checkpoints

1. How many names (classes and public methods) must a new developer learn to use the deep version from outside the package? How many for the Clean Code version?
2. `Order` now holds both validation and pricing. Are those the same actor? Does this break the Single Responsibility Principle, or is it a reasonable trade-off?
3. The parsing methods in `OrderFile` are private. What does that mean for testing an edge case such as a price with three decimal places?

---

## Exercise 4 -- The Change Request

**Estimated time:** 15 minutes
**Topics covered:** change amplification, information leakage, unknown unknowns

### Context

The real test of a design is a change. This change request affects the file format, which is the knowledge the two refactorings organized differently:

> Prices in order files are now written in dollars with two decimal places, for example `15.00` instead of `1500`. This applies to unit prices in the input file, and to unit prices and totals in the output file. A price with more than two decimal places is invalid, and the order is rejected. The import summary still reports the grand total in cents.

### Task 4.1 -- Predict

Before you open any file, write down in the Exercise 4 table of `ASSESSMENT.md` which classes you expect to change in each version. This is how you measure unknown unknowns: the gap between where you expect a change to go and where it actually goes.

### Task 4.2 -- Update the tests

In `OrderImporterContractTest`, replace the two constants `INPUT` and `EXPECTED_OUTPUT` with:

```java
    static final String INPUT = """
            # id|customer|lines
            A-100|alice@example.com|BOOK-1:2:15.00,PEN-9:10:1.99
            A-101|bob@example.com|LAMP-3:1:49.99

            A-102|not-an-email|BOOK-1:1:15.00
            A-103|carol@example.com|BOOK-1:0:15.00
            A-104|dave@example.com|BOOK-1:two:15.00
            A-105|erin@example.com
            """;

    static final String EXPECTED_OUTPUT = """
            # id|customer|lines|total
            A-100|alice@example.com|BOOK-1:2:15.00,PEN-9:10:1.99|53.89
            A-101|bob@example.com|LAMP-3:1:49.99|53.99
            """;
```

Add this test directly above the `importText` helper method:

```java
    @Test
    void rejectsPricesWithMoreThanTwoDecimalPlaces() throws IOException {
        assertEquals(new ImportSummary(0, 1, 0), importText("A-106|frank@example.com|BOOK-1:1:15.001\n"));
    }
```

Run the tests:

```powershell
mvn test
```

Expected: `Tests run: 15, Failures: 6`. In each version, the two tests that use the new price format fail. The new test already passes everywhere, because `15.001` was never a valid number of cents either.

```powershell
git add -A
git commit -m "Tests for prices in dollars"
```

### Task 4.3 -- Change the deep version

In `deep/OrderFile.java`, replace the methods `parseCents` and `formatCents` at the end of the class with:

```java
    private static long parseCents(String text) {
        BigDecimal dollars = new BigDecimal(text.trim());
        if (dollars.scale() > 2) {
            throw new NumberFormatException("More than two decimal places: " + text);
        }
        return dollars.movePointRight(2).longValue();
    }

    private static String formatCents(long cents) {
        return BigDecimal.valueOf(cents, 2).toPlainString();
    }
```

Add `import java.math.BigDecimal;` to the imports. In IntelliJ, you can instead click `BigDecimal` and press **Alt+Enter**, then choose **Import class**.

Run this version's tests:

```powershell
mvn test -Dtest=DeepImporterTest
```

Expected: `Tests run: 5, Failures: 0`. Record the result in the worksheet, then commit:

```powershell
git diff --stat
git add -A
git commit -m "Prices in dollars: deep version"
```

### Task 4.4 -- Change the Clean Code version

The price format is decoded in `OrderRecordParser` and encoded in `OrderFileWriter`. Change the parser first, as if you had only looked at the input side.

In `cleancode/OrderRecordParser.java`, replace `parseCents` with the following and import `java.math.BigDecimal`:

```java
    private long parseCents(String text) {
        BigDecimal dollars = new BigDecimal(text.trim());
        if (dollars.scale() > 2) {
            throw new NumberFormatException("More than two decimal places: " + text);
        }
        return dollars.movePointRight(2).longValue();
    }
```

Run this version's tests:

```powershell
mvn test -Dtest=CleanCodeImporterTest
```

Expected: `Tests run: 5, Failures: 1`. The summary test now passes, because the totals are calculated correctly. `writesAcceptedOrdersWithTheirTotals` still fails: the output file shows `1500` and `5389` instead of `15.00` and `53.89`. The writer also knows how prices are written, and nothing but a test told you so.

Now fix the writer. In `cleancode/OrderFileWriter.java`, replace `formatCents` with the following and import `java.math.BigDecimal`:

```java
    private String formatCents(long cents) {
        return BigDecimal.valueOf(cents, 2).toPlainString();
    }
```

```powershell
mvn test -Dtest=CleanCodeImporterTest
```

Expected: `Tests run: 5, Failures: 0`. Commit:

```powershell
git diff --stat
git add -A
git commit -m "Prices in dollars: Clean Code version"
```

### Task 4.5 -- Change the original

The original handles prices in three places in one method. Make these three edits in `original/OrderImportService.java`, and import `java.math.BigDecimal`.

**Edit 1, reading a unit price.** Replace line 49, `long unitPrice = Long.parseLong(parts[2].trim());`, with:

```java
                    BigDecimal unitPriceDollars = new BigDecimal(parts[2].trim());
                    if (unitPriceDollars.scale() > 2) {
                        valid = false;
                        break;
                    }
                    long unitPrice = unitPriceDollars.movePointRight(2).longValue();
```

**Edit 2, writing a unit price.** Replace the `items.add(...)` line with:

```java
                    items.add(sku + ":" + quantity + ":" + BigDecimal.valueOf(unitPrice, 2).toPlainString());
```

**Edit 3, writing the total.** Replace the `outputLines.add(...)` line that writes each accepted order with:

```java
            outputLines.add(id + "|" + customer + "|" + String.join(",", items) + "|" + BigDecimal.valueOf(total, 2).toPlainString());
```

Run the whole suite:

```powershell
mvn test
```

Expected: `Tests run: 15, Failures: 0, Errors: 0`.

```powershell
git diff --stat
git add -A
git commit -m "Prices in dollars: original"
```

Complete the "Actual" and "Places changed" columns of the Exercise 4 table.

### What happened

- **Deep modules:** one class changed, in the two methods that encode and decode prices. Only one place in the code base knew how prices are written.
- **Clean Code:** two classes changed. The format knowledge was split between the input side and the output side, a direct result of decomposing by the steps that run rather than by the knowledge involved. Changing only one side produced a half-working importer: correct totals, wrong file.
- **Original:** three places in one method. Nothing told you where they were. You needed Exercise 1's map, or a careful read of the whole method.

`OrderFileFormat` did not help here. It holds the separators once, which avoids duplicating them, but the knowledge that changed, how a price is written, was never in it. Removing duplicated constants is not the same as hiding a design decision.

### Checkpoints

1. How close were your predictions in Task 4.1? Which version surprised you most?
2. Suppose a developer changed only `OrderRecordParser` and the contract test did not check the output file. What would the result be in production?
3. Name a change request that would touch more classes in the deep version than in the Clean Code version. Is it more or less likely than a format change?

---

## Exercise 5 -- Comparing the Designs

**Estimated time:** 10 minutes
**Topics covered:** interface cost, cognitive load, testing effort, SOLID's limits, classitis

### Context

You now have three versions with identical behavior and one shared change history. In this exercise you put numbers on the differences and decide which design you would rather maintain.

### Task 5.1 -- Size and interface cost

Run this in the IntelliJ terminal from the project folder. It counts the files, the non-blank lines and the indented `public` declarations (methods, constructors, constants and nested types) in each version:

```powershell
foreach ($v in "original", "cleancode", "deep") {
    $dir = "src\main\java\com\example\orderimport\$v"
    $files = Get-ChildItem $dir -Filter *.java
    $lines = ($files | Get-Content | Where-Object { $_.Trim() -ne "" }).Count
    $public = (Select-String -Path "$dir\*.java" -Pattern '^\s+public ').Count
    "{0,-10} files: {1,2}   non-blank lines: {2,3}   public members: {3,2}" -f $v, $files.Count, $lines, $public
}
```

Record the results in the Exercise 5 table of `ASSESSMENT.md`.

The public members are the interface cost from the module: what a developer must learn before they can use or safely change a version. Compare it with what each version gives back.

### Task 5.2 -- Change cost

Copy the results of Exercise 4 into the Exercise 5 table: the classes changed, and the classes a new developer must read to understand the file format.

### Task 5.3 -- Testing effort

Suppose you were asked to write unit tests for each version, rather than relying only on the contract test. For each version, decide:

- Which classes need their own unit tests?
- Which of those tests need real files, and which can work on strings or objects in memory?
- Where would a test for "a price with three decimal places is rejected" go?

Record the number of test classes needed to cover the price format change in the last row of the table.

### Task 5.4 -- Decide

Complete the last two lines of the worksheet: which design you would rather maintain, with your main piece of evidence, and one change that would be easier in the design you did not choose.

### Checkpoints

1. The Clean Code version has more classes and more public members than the deep version, and each of its classes is easier to read on its own. Which matters more for this code, and would your answer change if the code base were ten times larger?
2. The module warns that applying SOLID mechanically produces many tiny classes and layers of indirection. Did the Clean Code version cross that line? Which classes, if any, would you merge?
3. The deep version's parsing logic can only be tested through a real file. Is that a real cost? What could you change to reduce it without making the module shallower?

---

## Summary and Reflection

You refactored one class two ways and measured both against the original and a real change.

| Exercise | Topic | Key Insight |
|---|---|---|
| 1 -- Reading the original | Separation of concerns, SRP | A class is hard to change when several actors' concerns are mixed in the same statements. |
| 2 -- Clean Code | Small methods, single-purpose classes | Each piece becomes easy to read on its own, at the cost of more names to learn and knowledge split along the steps. |
| 3 -- Deep modules | Information hiding, encapsulation | Organizing modules around what they know keeps each design decision in one place. |
| 4 -- Change request | Change amplification, information leakage | The design that hides a decision in one module turns a change to that decision into a one-class change. |
| 5 -- Comparison | Interface cost, testing effort | Neither style wins on every measure; the right choice depends on which changes are likely. |

### Final Reflection Questions

1. Both refactorings are reasonable designs, and both are improvements on the original. What would you look for in a code base to decide which style suits it?
2. The module says design is an ongoing activity, not a phase. If you were maintaining the Clean Code version, what would you change after this price format change, and when?

---

*End of Lab 2*
