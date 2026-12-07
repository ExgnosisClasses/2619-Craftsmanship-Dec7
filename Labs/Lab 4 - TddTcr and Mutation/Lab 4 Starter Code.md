# Lab 4 -- TDD, TCR and Mutation Testing
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** V. Testing and Quality
> **Version:** December 6, 2026

This file contains the starter files for Lab 4 and a backup of the code at key points in the kata. Use it if you lose your place or need to reset a file. The code after every individual TDD cycle is in the lab instructions, at the end of each cycle.

---

## Project Structure

```text
roman-numerals/
  pom.xml                                       Setup Step 2
  .gitignore                                    Setup Step 3
  tcr.ps1                                       Setup Step 3
  ASSESSMENT.md                                 Setup Step 3
  src/main/java/com/example/roman/
    RomanNumerals.java                          Exercise 1
  src/test/java/com/example/roman/
    RomanNumeralsTest.java                      Exercise 1
```

## Step 1 -- Create a Maven project

In IntelliJ IDEA, choose **File > New > Project**, select the **Java** generator, and use these settings:

| Field | Value |
|---|---|
| Name | `roman-numerals` |
| Location | `C:\labs\lab4` |
| Create Git repository | Unchecked |
| Build system | Maven |
| JDK | 25 |
| Add sample code | Unchecked |
| GroupId | `com.example` |
| ArtifactId | `roman-numerals` |

If IntelliJ creates a `Main.java` file, delete it and the empty `com.example` package.

---

## Setup Step 2 -- The POM

Replace the generated `pom.xml` with this file, then press **Ctrl+Shift+O** to load the Maven changes.

> **Note:** IntelliJ may mark `pitest-junit5-plugin` in red with "Dependency not found". This is an editor check only: when IntelliJ loads a POM, it downloads the project's dependencies but not the dependencies of plugins. The marking goes away after Maven has downloaded PIT once. To clear it now, run this in the IntelliJ terminal (**Alt+F12**), then press **Ctrl+Shift+O** again:
>
> ```powershell
> mvn test-compile org.pitest:pitest-maven:mutationCoverage
> ```
>
> With no code in the project yet, PIT may stop with a message that there is nothing to mutate. That is expected.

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

## Setup Step 3 -- Files at the project root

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

### `ASSESSMENT.md`

```markdown
# Lab 4 Assessment Worksheet

## Exercise 1 -- TDD with TCR

| Measure | Value |
|---|---|
| Green commits (`git log --oneline` count, minus the setup commit) | |
| Reverts | |
| The step you lost to a revert, and what you did differently next time | |
| Longest time between two green commits (minutes) | |

## Exercise 2 -- First mutation run

| Measure | Value |
|---|---|
| Line coverage | |
| Mutations generated | |
| Mutations killed | |
| Mutation coverage (score) | |

Surviving mutants:

| Line | What PIT changed | Why no test failed | Kill it, or explain why it cannot be killed |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

## Exercise 3 -- After closing the gaps

| Measure | After adding a test | After simplifying the loop |
|---|---|---|
| Line coverage | | |
| Mutations generated | | |
| Mutations killed | | |
| Mutation coverage (score) | | |

## Exercise 4 -- Coverage versus mutation score

Line coverage was 100% from the start. What did the mutation score tell you that coverage did not?

Would you set a mutation score target for a team? If so, how would you avoid gaming it?
```

## Setup Steps 4 to 6 -- Packages, script permission and repository

Create the package `com.example.roman` under both `src/main/java` and `src/test/java`. Then, in the IntelliJ terminal:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
git init
git add -A
git commit -m "Starter project"
.\tcr.ps1
```

---

## End of Exercise 1 -- The finished kata

Use these if you want to skip ahead to Exercise 2, or to reset after a lost step.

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
        for (int i = 0; i < VALUES.length && remaining > 0; i++) {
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
            "3888, MMMDCCCLXXXVIII"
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

Expected: `mvn test` reports `Tests run: 13, Failures: 0, Errors: 0`.
