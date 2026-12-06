# Lab 2 -- Two Ways to Refactor
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** II. Code Design and Architecture
> **Version:** December 6, 2026

This file contains every file you create in Lab 2 before the change request in Exercise 4. It is a backup of the code in the lab instructions, grouped by setup step and exercise. Use it if you lose your place or need to reset a file. The changes for Exercise 4 are in the lab instructions, and the finished files are in `Lab 2 Solution.md`.

---

## Project Structure

```text
order-import/
  pom.xml                                       Setup Step 2
  ASSESSMENT.md                                 Setup Step 3
  src/main/java/com/example/orderimport/
    ImportSummary.java                          Setup Step 4
    OrderImporter.java                          Setup Step 4
    original/OrderImportService.java            Setup Step 5
    cleancode/                                  Exercise 2
    deep/                                       Exercise 3
  src/test/java/com/example/orderimport/
    OrderImporterContractTest.java              Setup Step 6
    OriginalImporterTest.java                   Setup Step 6
    CleanCodeImporterTest.java                  Exercise 2
    DeepImporterTest.java                       Exercise 3
```

## Step 1 -- Create a Maven project

In IntelliJ IDEA, choose **File > New > Project**, select the **Java** generator, and use these settings:

| Field | Value |
|---|---|
| Name | `order-import` |
| Location | `C:\labs\lab2` |
| Create Git repository | Unchecked |
| Build system | Maven |
| JDK | 25 |
| Add sample code | Unchecked |
| GroupId | `com.example` |
| ArtifactId | `order-import` |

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

## Setup Step 3 -- The worksheet

### `ASSESSMENT.md`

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

## Setup Step 4 -- Shared types

Package `com.example.orderimport` under `src/main/java`.

### `src/main/java/com/example/orderimport/ImportSummary.java`

```java
package com.example.orderimport;

/** The result of importing an order file. The grand total is in cents. */
public record ImportSummary(int accepted, int rejected, long grandTotalCents) {
}
```

### `src/main/java/com/example/orderimport/OrderImporter.java`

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

## Setup Step 5 -- The original class

Package `com.example.orderimport.original` under `src/main/java`.

### `src/main/java/com/example/orderimport/original/OrderImportService.java`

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

## Setup Step 6 -- Tests

Package `com.example.orderimport` under `src/test/java`.

### `src/test/java/com/example/orderimport/OrderImporterContractTest.java`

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

### `src/test/java/com/example/orderimport/OriginalImporterTest.java`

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

## Setup Step 7 -- Check the build

```powershell
mvn test
```

Expected: `Tests run: 4, Failures: 0, Errors: 0, Skipped: 0`. Then:

```powershell
git init
git add -A
git commit -m "Starter project"
```

---

## Exercise 2 -- The Clean Code version

Package `com.example.orderimport.cleancode` under `src/main/java`.

### `src/main/java/com/example/orderimport/cleancode/Order.java`

```java
package com.example.orderimport.cleancode;

import java.util.List;

public record Order(String id, String customer, List<OrderLine> lines) {
}
```

### `src/main/java/com/example/orderimport/cleancode/OrderLine.java`

```java
package com.example.orderimport.cleancode;

public record OrderLine(String sku, int quantity, long unitPriceCents) {
}
```

### `src/main/java/com/example/orderimport/cleancode/PricedOrder.java`

```java
package com.example.orderimport.cleancode;

public record PricedOrder(Order order, long totalCents) {
}
```

### `src/main/java/com/example/orderimport/cleancode/OrderFileFormat.java`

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

### `src/main/java/com/example/orderimport/cleancode/OrderFileReader.java`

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

### `src/main/java/com/example/orderimport/cleancode/OrderRecordParser.java`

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

### `src/main/java/com/example/orderimport/cleancode/OrderValidator.java`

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

### `src/main/java/com/example/orderimport/cleancode/OrderTotalCalculator.java`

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

### `src/main/java/com/example/orderimport/cleancode/OrderFileWriter.java`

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

### `src/main/java/com/example/orderimport/cleancode/OrderImportService.java`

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

### `src/test/java/com/example/orderimport/CleanCodeImporterTest.java`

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

Expected after this exercise: `Tests run: 8, Failures: 0`.

---

## Exercise 3 -- The deep-module version

Package `com.example.orderimport.deep` under `src/main/java`.

### `src/main/java/com/example/orderimport/deep/Order.java`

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

### `src/main/java/com/example/orderimport/deep/OrderFile.java`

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

### `src/main/java/com/example/orderimport/deep/OrderImportService.java`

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

### `src/test/java/com/example/orderimport/DeepImporterTest.java`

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

Expected after this exercise: `Tests run: 12, Failures: 0`.
