# Lab 2 -- Two Ways to Refactor
## Worked Solution

> **Course:** Clean Code: Software Craftsmanship
> **Module:** II. Code Design and Architecture
> **Version:** December 6, 2026

---

## How to Use This Solution

- The source files at the end of this document are the finished project after Exercise 4, including the price format change in all three versions. The versions before the change are shown in full in the lab instructions and in `Lab 2 Starter Code.md`.
- Exercises 1 and 4 have definite answers. Check yours against them.
- Exercises 2, 3 and 5 ask you to weigh trade-offs. For those, this file gives points to consider rather than one right answer. Your own reasoning, supported by your measurements, matters more than agreeing with the points listed here. They are also starting points for the class discussion.

---

## Project Structure

```text
order-import/
  pom.xml
  ASSESSMENT.md
  src/main/java/com/example/orderimport/
    ImportSummary.java
    OrderImporter.java
    original/
      OrderImportService.java
    cleancode/
      Order.java
      OrderLine.java
      PricedOrder.java
      OrderFileFormat.java
      OrderFileReader.java
      OrderRecordParser.java
      OrderValidator.java
      OrderTotalCalculator.java
      OrderFileWriter.java
      OrderImportService.java
    deep/
      Order.java
      OrderFile.java
      OrderImportService.java
  src/test/java/com/example/orderimport/
    OrderImporterContractTest.java
    OriginalImporterTest.java
    CleanCodeImporterTest.java
    DeepImporterTest.java
```

---

## Exercise 1 -- Concerns in the Original

Line numbers refer to the original class before the change request.

| Lines of `importOrders` | Concern | Who would ask for a change here? |
|---|---|---|
| 16 to 17 | Writing the format (the output header) | Whoever owns the file format, or the system that reads the output |
| 18 to 20, 68 to 69, 73 | Summary | Whoever uses the import report |
| 22 to 25 | Reading the file (blank lines and comments) | Whoever owns the file format |
| 26 to 32, 40 to 49 | Parsing the format | Whoever owns the file format |
| 33 to 36, 50 to 53 | Validation | Customer service or order management |
| 37, 54, 65 to 66 | Pricing (subtotal and tax) | Finance |
| 55, 67, 72 | Writing the format | Whoever owns the file format |

### Task 1.2 -- Lines that depend on the file format

Lines 17, 23, 26, 27, 31, 32, 40, 41, 42, 49, 55 and 67. The knowledge "how a price is written" appears on lines 49 (reading), 55 (writing a unit price) and 67 (writing the total). These are exactly the three places you changed in Task 4.5.

### Checkpoint discussion points

1. **Mixed statements.** Line 55 builds the output text for an order line while still inside the parsing loop, so writing the format is mixed into parsing. Line 50 mixes validation into parsing, and line 54 mixes pricing into parsing. Line 67 combines writing the format with the result of pricing.
2. **Actors.** At least three: the owner of the file format, finance and whoever defines what a valid order is. Two requests in the same week mean two developers editing the same method, with a real chance of merge conflicts and of one change breaking the other.
3. **What makes it hard to change.** Not its length alone. Every change requires understanding the whole loop, because the state that each concern needs (`valid`, `items`, `subtotal`) is shared and built up step by step. The format knowledge is scattered through it, so a format change has no single place to go.

---

## Exercise 2 -- Points to Consider

1. **One sentence per class.** Every class in `cleancode` has a clear one-sentence responsibility, which is the strength of the style. Naming a distinct actor is harder: `OrderFileReader`, `OrderRecordParser`, `OrderFileWriter` and `OrderFileFormat` all change for the same actor, the owner of the file format. By the module's definition of the Single Responsibility Principle (one actor, not one task), they are one responsibility split four ways. This is the misreading the module warns about: "one thing per class" instead of "one reason to change".
2. **What does a line look like?** You need `OrderFileFormat` for the separators, `OrderFileReader` for comments, `OrderRecordParser` for the field order and number formats, and `OrderFileWriter` for the extra total column and the header. Four classes.
3. **Shared knowledge.** Both encode the same decision: how a price is written in the file. If the decision changes, both must change together. This is information leakage, and it is the subject of Exercise 4.

---

## Exercise 3 -- Points to Consider

1. **Names to learn.** For the deep version: `OrderImportService`, `OrderFile` with its constructor, `read`, `write` and `Contents`, and `Order` with `Line`, `isValid` and `totalCents`. For the Clean Code version: ten types, five public constants and six public methods, plus the order in which the service calls them. The Clean Code version has roughly twice the interface to learn for the same behavior.
2. **Validation and pricing in `Order`.** Strictly, they could belong to different actors (customer service and finance), so a strict reading of SRP says split them. Points in favor of keeping them together: both are short, both are rules about the same object, and putting them on `Order` lets callers ask the order instead of handling its data. If tax rules grew complex, for example rates by region or product type, extracting a tax policy would become worthwhile. That is a decision to make when the need appears, not in advance (YAGNI).
3. **Private parsing.** Edge cases in the format can only be tested by writing a file and calling `read`. With `@TempDir` this is cheap, but it is still slower and less direct than calling a parser method with a string. This is a genuine cost of hiding: what is hidden from callers is also hidden from unit tests. See Exercise 5, checkpoint 3, for ways to reduce it.

---

## Exercise 4 -- The Change Request

### Expected results

| Version | Classes changed | Places changed | How you found them |
|---|---|---|---|
| Original | 1 (`OrderImportService`) | 3 lines in one method | Reading the whole method, or the Exercise 1 map |
| Clean Code | 2 (`OrderRecordParser`, `OrderFileWriter`) | 2 methods | `parseCents` was easy to find; `formatCents` was found when the output test failed |
| Deep modules | 1 (`OrderFile`) | 2 methods, next to each other | The class comment says the class owns the format |

Typical predictions: most students predict the deep version and the original correctly. Many predict only the parser for the Clean Code version, or include `OrderFileFormat`, which does not change.

### Checkpoint discussion points

1. **Predictions.** Surprises usually come from the Clean Code version. `OrderFileFormat` looks like the place for format knowledge, but it only holds the separators. The knowledge that changed was elsewhere.
2. **Only the parser changed, and no output test.** The importer would read dollar prices and calculate correct totals, then write the output file in cents. Whatever system reads the output would misread every price by a factor of 100. The import summary would look correct, so the problem might go unnoticed until a downstream system or a customer found it.
3. **A change that favors the Clean Code version.** For example: "orders can also be imported from a JSON file". In the Clean Code version, the validator, the calculator and the records can be reused unchanged with a new reader and parser. In the deep version, `OrderFile` would need a sibling class or a second format inside it. Another example: "tax depends on the customer's region", which changes one small class, `OrderTotalCalculator`, and is easy to test on its own. Whether such a change is more or less likely than a format change depends on the system. That is the central judgment of design: organize the code around the changes you actually expect.

---

## Exercise 5 -- Expected Measurements

After the change request:

| Measure | Original | Clean Code | Deep modules |
|---|---|---|---|
| Java files (top-level types) | 1 | 10 | 3 |
| Non-blank lines of code | 75 | 178 | 128 |
| Public members (methods, constructors, constants, nested types) | 1 | 11 | 8 |
| Classes changed by the price format change | 1 | 2 | 1 |
| Classes to read to understand the file format | 1 | 4 | 1 |
| Unit test classes needed to cover the price format change | 1 (whole import) | 2 (parser and writer) | 1 (`OrderFile`, through files) |

The original wins on size and interface cost because it hides everything inside one method, but that method is also the hardest to read and change (Exercise 1). Small size and a small interface are only valuable when what is behind the interface is easy to work with.

### Testing effort

| Version | Classes worth unit testing | Need real files | Where a "three decimal places" test goes |
|---|---|---|---|
| Original | `OrderImportService` | Every test | The contract test, through files |
| Clean Code | Parser, validator, calculator, writer, reader, service | Reader, writer and service | `OrderRecordParser` test, with a plain string |
| Deep modules | `Order`, `OrderFile`, service | `OrderFile` and service | `OrderFile` test, through a temporary file |

The Clean Code version is the easiest to unit test in fine detail: most of its classes work on strings and objects in memory. The deep version needs fewer tests, but its format tests need files. `Order` in the deep version is easy to test without any infrastructure, which is the benefit of keeping business rules out of the I/O code.

### Checkpoint discussion points

1. **Readable pieces or fewer pieces.** For a class this small, many developers find the deep version easier overall: there is less to learn, and each design decision has one home. The Clean Code version's advantage, small and independently readable pieces, grows with the complexity of each piece. In a larger code base, the deciding question is usually how often changes cut across the pieces. When they often do, as with format changes here, deep modules cost less. When changes usually stay within one piece, the fine-grained design costs little and makes those changes easy to test.
2. **Did the Clean Code version go too far?** Points to consider: `OrderFileReader` does very little (it filters lines) and could merge with the parser. `OrderFileFormat` holds constants for knowledge that already lives in two other classes. Merging reader, parser, writer and format into one class would give you `OrderFile`, which is a sign that the split was by step rather than by knowledge. `OrderValidator` and `OrderTotalCalculator` are reasonable as they are, or as methods on `Order`.
3. **Reducing the testing cost without a shallower module.** Options: make the parsing methods package-private and test them from a test class in the same package; add `OrderFile` methods that read from and write to a `Reader` and `Writer` (or a `String`), with the `Path` versions delegating to them; or accept file-based tests, since `@TempDir` makes them fast and reliable. The first two keep the public interface the same while making the hidden logic easier to reach from tests.

---

## Final Reflection Points

1. **Choosing a style.** Look at the change history: which changes happen most often, and how many classes does each touch? Look at who owns what: if different teams own different concerns, finer separation helps them work independently. Look at the domain: rich, changing business rules favor keeping rules together with their data, as in the deep version's `Order`.
2. **Continuous design.** The price format change exposed that the Clean Code version's format knowledge was split. A reasonable next step, done the next time the format changes or as part of this change, is to merge the reader, parser, writer and format constants into one class that owns the format. That is a small, safe refactoring under the contract tests, and it is an example of improving the design a little with each change, as the module recommends.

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

### `src/main/java/com/example/orderimport/original/OrderImportService.java`

```java
package com.example.orderimport.original;

import java.io.IOException;
import java.math.BigDecimal;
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
                    BigDecimal unitPriceDollars = new BigDecimal(parts[2].trim());
                    if (unitPriceDollars.scale() > 2) {
                        valid = false;
                        break;
                    }
                    long unitPrice = unitPriceDollars.movePointRight(2).longValue();
                    if (sku.isEmpty() || quantity <= 0 || unitPrice < 0) {
                        valid = false;
                        break;
                    }
                    subtotal += quantity * unitPrice;
                    items.add(sku + ":" + quantity + ":" + BigDecimal.valueOf(unitPrice, 2).toPlainString());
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
            outputLines.add(id + "|" + customer + "|" + String.join(",", items) + "|" + BigDecimal.valueOf(total, 2).toPlainString());
            accepted++;
            grandTotal += total;
        }

        Files.write(output, outputLines);
        return new ImportSummary(accepted, rejected, grandTotal);
    }
}
```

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

import java.math.BigDecimal;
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
        BigDecimal dollars = new BigDecimal(text.trim());
        if (dollars.scale() > 2) {
            throw new NumberFormatException("More than two decimal places: " + text);
        }
        return dollars.movePointRight(2).longValue();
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
import java.math.BigDecimal;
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
        return BigDecimal.valueOf(cents, 2).toPlainString();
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
import java.math.BigDecimal;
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
        BigDecimal dollars = new BigDecimal(text.trim());
        if (dollars.scale() > 2) {
            throw new NumberFormatException("More than two decimal places: " + text);
        }
        return dollars.movePointRight(2).longValue();
    }

    private static String formatCents(long cents) {
        return BigDecimal.valueOf(cents, 2).toPlainString();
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

    @Test
    void rejectsPricesWithMoreThanTwoDecimalPlaces() throws IOException {
        assertEquals(new ImportSummary(0, 1, 0), importText("A-106|frank@example.com|BOOK-1:1:15.001\n"));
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
