# Lab 4 -- TDD, TCR and Mutation Testing
## Worked Solution

> **Course:** Clean Code: Software Craftsmanship
> **Module:** V. Testing and Quality
> **Version:** December 6, 2026

---

## How to Use This Solution

- The code after every TDD cycle is in the lab instructions, at the end of each cycle. This file gives the finished project after Exercise 3, the expected mutation testing results, and the checkpoint answers.
- Your intermediate code may differ from the lab's and still be correct. TDD only requires that each step is the simplest code that passes the tests you have; there are often several.
- Many checkpoint questions are about judgment. For those, this file gives points to consider. Your own reasoning matters more than agreeing with the points listed here. They are also starting points for the class discussion.

---

## Project Structure

```text
roman-numerals/
  pom.xml
  .gitignore
  tcr.ps1
  ASSESSMENT.md
  src/main/java/com/example/roman/
    RomanNumerals.java
  src/test/java/com/example/roman/
    RomanNumeralsTest.java
```

---

## Exercise 1 -- The Kata

### Typical results

- About 10 to 14 green commits, one for each cycle and the refactoring, plus any extra steps.
- At least one revert: the deliberate one in cycle 3. Students who try to write the whole table in cycle 2 or 3 usually get more.
- The most common accidental revert is in the refactoring, when the table and the loop are written in one go and one entry is wrong.

### Checkpoint discussion points

1. **Returning a constant.** It proved that the test runs, fails for the right reason and passes when the behavior is right, and it set up the class and the method signature. It also kept the code honest: there is no logic yet that no test asked for. The general code then appeared only when a second example forced it.
2. **Step size under TCR.** Most people find that they start making smaller changes and running the script more often, because a revert costs only the work since the last green. That is the purpose of TCR: it makes the cost of a large step immediate and visible.
3. **Why the refactoring was safe.** The six tests describe the required behavior from the outside, through `toRoman`, not how it is implemented. Any implementation that passes them is acceptable, so the whole method could be replaced. Tests coupled to the implementation, the anti-pattern from the module, would have broken and made the refactoring expensive.

---

## Exercise 2 -- Mutation Testing

### Expected first run

| Measure | Value |
|---|---|
| Line coverage | 100% |
| Mutations generated | 13 |
| Mutations killed | 10, including timeouts |
| Mutation coverage (score) | 77% |

PIT versions can differ slightly in the mutants they generate. The three survivors below are the important result.

### The surviving mutants

Line numbers refer to `RomanNumerals.java` after cycle 9.

| Line | What PIT changed | Why no test failed | Kill it, or explain why it cannot be killed |
|---|---|---|---|
| 10 | `number > 3999` to `number >= 3999` (changed conditional boundary) | No test converts 3999. The tests check 3888 (accepted) and 4000 (rejected), and the mutant agrees with both | Kill it: add a test that converts 3999 |
| 15 | `i < VALUES.length` to `i <= VALUES.length` (changed conditional boundary) | The extra iteration would need something left after I, which never happens, so `remaining > 0` always stops the loop first | Equivalent mutant: cannot be killed while `remaining > 0` is in the condition |
| 15 | `remaining > 0` to `remaining >= 0` (changed conditional boundary) | With nothing left, the extra iterations append nothing, because 0 is less than every value in the table | Equivalent mutant: cannot be killed |

### The killed mutants

For reference, the other ten mutants and the tests that kill them:

| Line | Mutant | Killed by |
|---|---|---|
| 10 | `number < 1` to `number <= 1` | `1, I`: 1 is rejected |
| 10 | `number < 1` negated | Every valid number is rejected |
| 10 | `number > 3999` negated | Every valid number is rejected |
| 15 | `i < VALUES.length` negated | The loop never runs, so every result is empty |
| 15 | `remaining > 0` negated | The loop never runs, so every result is empty |
| 15 | `i++` to `i--` | The index goes below zero: exception |
| 16 | `remaining >= VALUES[i]` to `remaining > VALUES[i]` | `1, I`: 1 is never appended |
| 16 | `remaining >= VALUES[i]` negated | Infinite loop: timed out |
| 18 | `-=` to `+=` | Infinite loop: timed out |
| 21 | Returns `""` | Every conversion |

### Checkpoint discussion points

1. **What coverage missed.** Coverage only records that line 10 ran. It cannot know whether any test distinguishes `> 3999` from `>= 3999`. Mutation testing asks exactly that question: does any test fail if this decision is slightly wrong?
2. **Coverage per line.** Line 15 holds five mutants, three of them killed and two not. Line coverage reports the line as fully tested. A line with several conditions has several ways to be wrong, and line coverage treats them as one.
3. **The easy-to-miss boundary.** Testing invalid values just outside the range (0 and 4000) feels like boundary testing, but a boundary has two sides. The ZOMBIES mnemonic's B, Boundaries, means testing the last valid value as well as the first invalid one. A property-based test that generates numbers across the whole range would also have found it.

---

## Exercise 3 -- Closing the Gaps

### Expected results

| Measure | After adding a test | After simplifying the loop |
|---|---|---|
| Line coverage | 100% | 100% |
| Mutations generated | 13 | 11 |
| Mutations killed | 11 | 11 |
| Mutation coverage (score) | 85% | 100% |

Removing `remaining > 0` removes two mutants (its boundary and negation mutants). It also changes the `i < VALUES.length` boundary mutant from equivalent to killed: without the extra check, `i <= VALUES.length` reads past the end of the table and throws an exception.

### Checkpoint discussion points

1. **Two ways to raise the score.** Adding the 3999 test improved the tests: it now checks a decision it did not check before. Removing the redundant condition improved the code: there is less of it, and every remaining part is checked. Both raised the score, for different reasons, which is why the score alone is not the goal.
2. **Marking a mutant equivalent.** If you cannot explain why a mutant is equivalent, treat it as a missing test until you can. The risk of marking a mutant equivalent too quickly is that it hides a real gap, and the mutation score then gives false confidence, the same problem as coverage theater. A sound explanation, written down, is the standard.
3. **Worth a reviewer's attention.** The boundary mutant on line 10: it is a real, plausible bug (an off-by-one on the upper limit) that the tests would not catch. The two equivalent mutants are the kind Google's system tries to filter out as unproductive, although here they did point at redundant code.

---

## Exercise 4 -- Coverage Versus Mutation Score

### Checkpoint discussion points

1. **Gaming a mutation score.** A team could add tests that kill mutants without checking meaningful behavior, for example asserting on incidental details, or could mark real survivors as equivalent. Signs: tests that are hard to explain, assertions on implementation details, and a rising count of excluded or "equivalent" mutants. As with coverage, the answer is to use the score to find gaps, and to review the survivors rather than the number.
2. **Where mutation testing pays off.** On critical logic with many decisions: pricing, validation, financial calculations, parsers, security checks. It is less useful on code with little logic, such as configuration, simple data carriers or framework wiring, and on code dominated by I/O, where mutants are slow to run and hard to kill meaningfully. Running it on changed code only, as Google does, keeps the cost down.

---

## Final Reflection Points

1. **What would have caught 3999 earlier.** Any of the three. A ZOMBIES checklist names boundaries explicitly. A property-based test, for example "every number from 1 to 3999 converts to a non-empty numeral", would have exercised 3999. A TDD habit of writing the test for the largest valid input when adding a range check would also have done it. TDD gives you tests for the behavior you thought of; edge-case checklists and property-based testing help with the behavior you did not.
2. **TDD and design.** Cycles 3 to 6 produced a growing chain of special cases that each passed the current test but did not move toward a good design. The design only appeared in the deliberate refactoring step. Ousterhout's concern is real if the refactor step is skipped; the discipline depends on taking it. Points to discuss: who decided when to refactor, and what would the code look like after 30 more cycles without that step?

---

## Source Files

The files below are the finished project after Exercise 3.

### `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>roman-numerals</artifactId>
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
                <groupId>org.pitest</groupId>
                <artifactId>pitest-maven</artifactId>
                <version>1.30.2</version>
                <dependencies>
                    <dependency>
                        <groupId>org.pitest</groupId>
                        <artifactId>pitest-junit5-plugin</artifactId>
                        <version>1.2.3</version>
                    </dependency>
                </dependencies>
                <configuration>
                    <targetClasses>
                        <param>com.example.roman.*</param>
                    </targetClasses>
                    <targetTests>
                        <param>com.example.roman.*</param>
                    </targetTests>
                    <timestampedReports>false</timestampedReports>
                </configuration>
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

### `tcr.ps1`

```powershell
# Test && Commit || Revert
#
# Runs the tests. If they pass, commits everything. If they fail, puts the
# production code (src/main) back to the last commit and keeps the tests,
# so you can try again with a smaller step. New files in src/main that were
# never committed are deleted; folders are kept.

mvn -q test
if ($LASTEXITCODE -eq 0) {
    git add -A
    git commit -q -m "TCR: green"
    Write-Host "GREEN: tests pass, change committed" -ForegroundColor Green
}
else {
    if (git ls-files src/main) {
        git checkout -q -- src/main
    }
    git ls-files --others --exclude-standard -- src/main | ForEach-Object { Remove-Item -LiteralPath $_ }
    Write-Host "RED: tests fail, production code reverted" -ForegroundColor Red
}
```

### `src/main/java/com/example/roman/RomanNumerals.java`

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    private static final int[] VALUES = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
    private static final String[] SYMBOLS = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};

    public String toRoman(int number) {
        if (number < 1 || number > 3999) {
            throw new IllegalArgumentException("Roman numerals cover 1 to 3999, not " + number);
        }
        StringBuilder roman = new StringBuilder();
        int remaining = number;
        for (int i = 0; i < VALUES.length; i++) {
            while (remaining >= VALUES[i]) {
                roman.append(SYMBOLS[i]);
                remaining -= VALUES[i];
            }
        }
        return roman.toString();
    }
}
```

### `src/test/java/com/example/roman/RomanNumeralsTest.java`

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.ValueSource;

class RomanNumeralsTest {

    private final RomanNumerals numerals = new RomanNumerals();

    @ParameterizedTest(name = "{0} is {1}")
    @CsvSource({
            "1, I",
            "3, III",
            "5, V",
            "7, VII",
            "4, IV",
            "10, X",
            "9, IX",
            "40, XL",
            "444, CDXLIV",
            "1994, MCMXCIV",
            "3888, MMMDCCCLXXXVIII",
            "3999, MMMCMXCIX"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }

    @ParameterizedTest(name = "{0} is rejected")
    @ValueSource(ints = {0, 4000})
    void rejectsNumbersOutsideOneTo3999(int number) {
        assertThrows(IllegalArgumentException.class, () -> numerals.toRoman(number));
    }
}
```
