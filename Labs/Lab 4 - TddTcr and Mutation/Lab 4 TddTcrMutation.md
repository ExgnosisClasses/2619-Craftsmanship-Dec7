# Module V: Testing and Quality
## Lab 4 -- TDD, TCR and Mutation Testing

> **Version:** December 6, 2026

---

## Overview

In this lab you build a small piece of code test-first, under a script that punishes large steps, and then find out how good your tests really are.

You implement the Roman Numerals kata: convert a whole number from 1 to 3999 into a Roman numeral, so that 1994 becomes MCMXCIV. You work in short TDD cycles of red, green and refactor. Each cycle gives you the next failing test; you write the simplest code that makes it pass. A TCR script (test && commit || revert) runs the tests for you: if they pass, it commits; if they fail, it throws away your production code change and you try again in a smaller step.

When the kata is finished, every line of code is covered by tests. You then run PIT, a mutation testing tool, which plants small faults in your code and checks whether your tests notice. Some faults survive. You kill the ones that point at missing tests, explain the ones that cannot be killed, and compare the coverage score with the mutation score.

By the end of this lab you will be able to:

- Work in red, green, refactor cycles, writing only enough code to pass the current failing test.
- Use TCR to make small steps a habit rather than a resolution.
- Run mutation testing with PIT and read its report.
- Tell a surviving mutant that reveals a missing test from an equivalent mutant that cannot be killed.
- Explain why 100% line coverage does not mean the tests check the code.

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
| PowerShell | Built into Windows; used to run the TCR script |
| A web browser | To view the PIT report |

You also need **IntelliJ IDEA**. You do all the work in this lab inside IntelliJ, including running commands in its built-in terminal.

PIT, the mutation testing tool, needs no installation. Maven downloads it the first time you run it.

---

## Lab Project Setup

**Estimated time:** 8 minutes

### What you are building

```text
roman-numerals/                                 project folder
  pom.xml                                       build file, including PIT (Step 2)
  .gitignore                                    keeps build output out of Git (Step 3)
  tcr.ps1                                       the TCR script (Step 3)
  ASSESSMENT.md                                 your worksheet (Step 3)
  src/main/java/com/example/roman/
    RomanNumerals.java                          the code, written test-first (Exercise 1)
  src/test/java/com/example/roman/
    RomanNumeralsTest.java                      the tests, one cycle at a time (Exercise 1)
```

The project starts with no Java code at all. Every line of `RomanNumerals.java` will exist because a test asked for it.

If you get stuck at any step, every file is also in `Lab 4 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `roman-numerals` |
| Location | `C:\labs\lab4` |
| Create Git repository | Leave unchecked. You create the repository at the end of setup. |
| Build system | **Maven** |
| JDK | **25** |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `roman-numerals` |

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

Compared with the earlier labs, this POM adds the PIT plugin, `pitest-maven`, with its JUnit plugin so that PIT can run JUnit 6 tests. The configuration tells PIT to mutate the classes in `com.example.roman` and to use the tests in the same package, and to write its report to the same folder on every run.

> **Note:** IntelliJ may mark `pitest-junit5-plugin` in red with "Dependency not found". This is an editor check only: when IntelliJ loads a POM, it downloads the project's dependencies but not the dependencies of plugins. The marking goes away after Maven has downloaded PIT once. To clear it now, run this in the IntelliJ terminal (**Alt+F12**), then press **Ctrl+Shift+O** again:
>
> ```powershell
> mvn test-compile org.pitest:pitest-maven:mutationCoverage
> ```
>
> With no code in the project yet, PIT may stop with a message that there is nothing to mutate. That is expected.

### Step 3 -- Add the files at the project root

In the **Project** tool window (**Alt+1**), right-click the top-level `roman-numerals` folder and choose **New > File** for each of these three files.

`.gitignore` keeps compiled classes and IntelliJ's settings out of Git, so that TCR only commits and reverts source code:

```text
target/
.idea/
*.iml
```

`tcr.ps1` is the TCR script:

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

Read the script before you use it:

- `mvn -q test` compiles the code and runs every test quietly. Maven still prints the details when something fails.
- **Green:** if the tests pass, everything is committed. Each green step becomes a commit you can always get back to.
- **Red:** if the tests fail, or the code does not compile, the production code in `src/main` goes back to the last commit. New files there are deleted. Your tests in `src/test` are kept, so you can retry the step without retyping the test.

Beck's original TCR reverts the tests too. This lab uses a common, gentler variant that keeps them, so that a revert costs you only the production code you wrote since the last green.

`ASSESSMENT.md`:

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

### Step 4 -- Create the packages

Right-click `src/main/java`, choose **New > Package** and enter `com.example.roman`. Do the same for `src/test/java`. Both packages stay empty for now.

### Step 5 -- Allow the script to run

Windows blocks PowerShell scripts by default. Open the IntelliJ terminal with **Alt+F12** and allow scripts for this terminal session only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

This setting lasts until you close the terminal tab. If you open a new terminal tab later, run it again.

### Step 6 -- Create the repository and try the script

TCR needs a Git repository with a first commit:

```powershell
git init
git add -A
git commit -m "Starter project"
```

Now run the script once:

```powershell
.\tcr.ps1
```

There are no tests yet, so the build succeeds and the script reports `GREEN`. Git may add "nothing to commit", which is fine: there was nothing new to commit.

Use the IntelliJ terminal for every command in the rest of the lab.

---

## Exercise 1 -- The Kata, Test First, Under TCR

**Estimated time:** 25 minutes
**Topics covered:** TDD, the three laws, TCR, working in small bundles

### Context

TDD works in short cycles:

- **Red:** write a small test that fails for the right reason.
- **Green:** write the simplest code that makes it pass, even if it looks naive.
- **Refactor:** improve the code while all tests stay green.

The three laws of TDD from the module make the cycles short: write no production code except to pass a failing test, write no more of a test than is enough to fail, and write no more code than is enough to pass.

TCR adds a mechanical consequence. If your step is too big and the tests fail, the step is gone. That sounds harsh, and it is meant to: it turns "work in small steps" from advice into a habit, because a small step is cheap to lose.

### How each cycle works

You edit only two files in this exercise:

| File | What it holds | Path |
|---|---|---|
| The test | `RomanNumeralsTest.java` | `src/test/java/com/example/roman/` |
| The code | `RomanNumerals.java` | `src/main/java/com/example/roman/` |

Every cycle has the same four parts:

1. **Red: change the test.** The cycle gives you the complete test file. Replace the whole content of `RomanNumeralsTest.java` with it. The only difference from the previous cycle is the new example, which the cycle names.
2. **Run the tests** with `mvn -q test` and check that the new example fails with the message the cycle shows. A test you have never seen fail might not be testing anything.
3. **Green: change the code.** Edit `RomanNumerals.java` with the simplest change that makes every test pass. Save it, then run `.\tcr.ps1`. If it reports `GREEN`, your step is committed. If it reports `RED`, your change to `RomanNumerals.java` is undone (IntelliJ reloads the file) and the test stays. Try again with a smaller or simpler change.
4. **Code, if you are stuck.** Each cycle ends with the complete `RomanNumerals.java` after the cycle. Try the green step yourself first. The code is deliberately simple, sometimes naive: pass the test, nothing more. The refactor step comes when the duplication is clear.

### Cycle 1 -- One

**Red: create the test.** Create the file `RomanNumeralsTest.java` in the test package `com.example.roman` (under `src/test/java`) with this content:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class RomanNumeralsTest {

    private final RomanNumerals numerals = new RomanNumerals();

    @ParameterizedTest(name = "{0} is {1}")
    @CsvSource({
            "1, I"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }
}
```

The test is a parameterized test: each row of `@CsvSource` is a number and its expected numeral. Converting numbers is one concept, so it is one test with many examples, as the module recommends.

IntelliJ immediately marks `RomanNumerals` and `toRoman` in red with "Cannot resolve symbol". That is expected: this is the red step, and the class does not exist yet.

**Run the tests:**

```powershell
mvn -q test
```

Expected: a compilation error, `cannot find symbol ... class RomanNumerals`. Under the three laws, failing to compile counts as failing.

**Green: create the code.** Create the class `RomanNumerals` in the main package `com.example.roman` (under `src/main/java`, not `src/test/java`), with a method `public String toRoman(int number)` that makes the test pass. IntelliJ can create both for you: click `RomanNumerals` in the test, press **Alt+Enter**, choose **Create class 'RomanNumerals'** and check that the target folder is `src/main/java`; then do the same on `toRoman`. Save and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Create `src/main/java/com/example/roman/RomanNumerals.java` with this content:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    public String toRoman(int number) {
        return "I";
    }
}
```

Returning the constant `"I"` is the simplest code that passes. It feels like cheating; it is the discipline. The next test will force something more general.

### Cycle 2 -- Three

**Red: change the test.** Each cycle adds one example to the test. This cycle adds the row `"3, III"`. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class RomanNumeralsTest {

    private final RomanNumerals numerals = new RomanNumerals();

    @ParameterizedTest(name = "{0} is {1}")
    @CsvSource({
            "1, I",
            "3, III"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }
}
```

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. The message contains `expected: <III> but was: <I>`.

**Green: change the code.** Make `toRoman` work for both 1 and 3. Save the file (**Ctrl+S**) and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Try the green step yourself first. If you need help, replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    public String toRoman(int number) {
        return "I".repeat(number);
    }
}
```



### Cycle 3 -- Five, and a deliberate revert

**Red: change the test.** Each cycle adds one example to the test. This cycle adds the row `"5, V"`. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class RomanNumeralsTest {

    private final RomanNumerals numerals = new RomanNumerals();

    @ParameterizedTest(name = "{0} is {1}")
    @CsvSource({
            "1, I",
            "3, III",
            "5, V"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }
}
```

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. The message contains `expected: <V> but was: <IIIII>`.

**Experience a revert on purpose.** Before you write the real code, replace the body of `toRoman` with only `return "V";`, save, and run `.\tcr.ps1`. It reports `RED`, because 1 and 3 now fail, and IntelliJ shows `RomanNumerals.java` back as it was after cycle 2. The test file still has the new row. Note the revert in the Exercise 1 section of `ASSESSMENT.md`.

**Green: change the code.** Now write a change that keeps 1 and 3 working and adds 5. Save the file (**Ctrl+S**) and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Try the green step yourself first. If you need help, replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    public String toRoman(int number) {
        if (number == 5) {
            return "V";
        }
        return "I".repeat(number);
    }
}
```



### Cycle 4 -- Seven

**Red: change the test.** Each cycle adds one example to the test. This cycle adds the row `"7, VII"`. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class RomanNumeralsTest {

    private final RomanNumerals numerals = new RomanNumerals();

    @ParameterizedTest(name = "{0} is {1}")
    @CsvSource({
            "1, I",
            "3, III",
            "5, V",
            "7, VII"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }
}
```

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. The message contains `expected: <VII> but was: <IIIIIII>`.

**Green: change the code.** Make `toRoman` work for 5 to 8. Save the file (**Ctrl+S**) and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Try the green step yourself first. If you need help, replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    public String toRoman(int number) {
        if (number >= 5) {
            return "V" + "I".repeat(number - 5);
        }
        return "I".repeat(number);
    }
}
```

The special case for 5 has become a general rule for 5 to 8.

### Cycle 5 -- Four

**Red: change the test.** Each cycle adds one example to the test. This cycle adds the row `"4, IV"`. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class RomanNumeralsTest {

    private final RomanNumerals numerals = new RomanNumerals();

    @ParameterizedTest(name = "{0} is {1}")
    @CsvSource({
            "1, I",
            "3, III",
            "5, V",
            "7, VII",
            "4, IV"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }
}
```

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. The message contains `expected: <IV> but was: <IIII>`.

**Green: change the code.** Make `toRoman` return IV for 4. Save the file (**Ctrl+S**) and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Try the green step yourself first. If you need help, replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    public String toRoman(int number) {
        if (number == 4) {
            return "IV";
        }
        if (number >= 5) {
            return "V" + "I".repeat(number - 5);
        }
        return "I".repeat(number);
    }
}
```



### Cycle 6 -- Ten

**Red: change the test.** Each cycle adds one example to the test. This cycle adds the row `"10, X"`. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class RomanNumeralsTest {

    private final RomanNumerals numerals = new RomanNumerals();

    @ParameterizedTest(name = "{0} is {1}")
    @CsvSource({
            "1, I",
            "3, III",
            "5, V",
            "7, VII",
            "4, IV",
            "10, X"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }
}
```

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. The message contains `expected: <X> but was: <VIIIII>`.

**Green: change the code.** Make `toRoman` return X for 10. Save the file (**Ctrl+S**) and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Try the green step yourself first. If you need help, replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    public String toRoman(int number) {
        if (number == 10) {
            return "X";
        }
        if (number == 4) {
            return "IV";
        }
        if (number >= 5) {
            return "V" + "I".repeat(number - 5);
        }
        return "I".repeat(number);
    }
}
```



### Refactor -- From special cases to a table

All six tests pass, but the code is a growing list of special cases, and every new numeral adds another. The pattern is now visible: a numeral is built from the largest symbols first, and some symbols are pairs such as IV. That is the signal to refactor.

**Do not change the test.** A refactoring changes structure, not behavior, so the six existing examples must stay green.

**Change the code.** Replace the special cases in `RomanNumerals.java` with a table of values and symbols and one loop. Save and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN`. If it reports `RED`, the refactoring is undone and the special cases come back. Try again in smaller steps.

**Code, if you are stuck.** Replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    private static final int[] VALUES = {10, 5, 4, 1};
    private static final String[] SYMBOLS = {"X", "V", "IV", "I"};

    public String toRoman(int number) {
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

The loop takes the largest value that still fits, appends its symbol and subtracts it, then moves on, and stops as soon as nothing remains. Pairs such as IV are just entries in the table.

### Cycle 7 -- Nine

**Red: change the test.** Each cycle adds one example to the test. This cycle adds the row `"9, IX"`. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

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
            "9, IX"
    })
    void convertsNumbersToRomanNumerals(int number, String expected) {
        assertEquals(expected, numerals.toRoman(number));
    }
}
```

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. The message contains `expected: <IX> but was: <VIV>`.

**Green: change the code.** After the refactoring, this is just a new entry in the table. Save the file (**Ctrl+S**) and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Try the green step yourself first. If you need help, replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    private static final int[] VALUES = {10, 9, 5, 4, 1};
    private static final String[] SYMBOLS = {"X", "IX", "V", "IV", "I"};

    public String toRoman(int number) {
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



### Cycle 8 -- The whole table

**Red: change the test.** Each cycle adds one example to the test. This cycle adds four rows that together need every symbol, from M down to I: `"40, XL"`, `"444, CDXLIV"`, `"1994, MCMXCIV"` and `"3888, MMMDCCCLXXXVIII"`. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

```java
package com.example.roman;

import static org.junit.jupiter.api.Assertions.assertEquals;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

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
}
```

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. Four examples fail; the first message contains `expected: <XL> but was: <XXXX>`.

**Green: change the code.** Complete the table. This is a larger step than the others, but the design now makes it a small code change. If TCR reverts you, add one table entry at a time. Save the file (**Ctrl+S**) and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Try the green step yourself first. If you need help, replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

```java
package com.example.roman;

/** Converts whole numbers to Roman numerals. */
public class RomanNumerals {

    private static final int[] VALUES = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
    private static final String[] SYMBOLS = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};

    public String toRoman(int number) {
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



### Cycle 9 -- Numbers that have no numeral

Roman numerals have no zero, and standard numerals stop at 3999. Following fail fast from the module, the method should reject such numbers immediately rather than return something wrong.

**Red: change the test.** This cycle adds a second test method for this second concept, `rejectsNumbersOutsideOneTo3999`, with its imports. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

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

**Run the tests:**

```powershell
mvn -q test
```

Expected: the build fails. Both new examples fail with `Expected java.lang.IllegalArgumentException to be thrown, but nothing was thrown`.

**Green: change the code.** Add a guard clause at the start of `toRoman` that throws an `IllegalArgumentException` for numbers below 1 or above 3999. Save and run:

```powershell
.\tcr.ps1
```

Expected: `GREEN: tests pass, change committed`.

**Code, if you are stuck.** Replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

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

The guard clause at the top of the method states the method's precondition and fails immediately when it is broken.

### Task 1.10 -- Look back

Run the full test suite once more:

```powershell
mvn test
```

Expected: `Tests run: 13, Failures: 0, Errors: 0`. Each row of a parameterized test counts as one test: 11 conversions and 2 rejections.

Look at the history TCR built for you:

```powershell
git log --oneline
```

Every line is a green step. Record the number of green commits and reverts in `ASSESSMENT.md`.

### Checkpoints

1. In cycle 1 you returned a constant. What did that step accomplish, given that the next test immediately replaced it?
2. How did knowing that TCR would revert a failing step change the size of the steps you took?
3. The refactoring changed every line of the method, yet you added no test. What made that safe?

---

## Exercise 2 -- Mutation Testing

**Estimated time:** 12 minutes
**Topics covered:** test coverage, mutation testing, surviving mutants

### Context

Every line of `RomanNumerals` is executed by your tests: line coverage is 100%. The module warns that coverage shows what is not tested, but not that tested code is checked. A test can run a line without checking what it does.

Mutation testing checks the tests themselves. PIT makes small changes to the compiled code, one at a time: it turns `<` into `<=`, negates a condition, changes `-` to `+`, or returns an empty string. Each changed version is a mutant. PIT runs your tests against every mutant:

- If a test fails, the mutant is **killed**: your tests noticed the fault.
- If all tests pass, the mutant **survived**: your tests ran the changed code and did not notice.
- If the mutant makes the code loop forever, PIT stops it and counts it as **timed out**, which also counts as detected.

The mutation score is the percentage of mutants killed.

### Task 2.1 -- Run PIT

```powershell
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

The first run downloads PIT and takes a minute. The end of the output includes a summary like this:

```text
================================================================================
- Statistics
================================================================================
>> Line Coverage (for mutated classes only): 12/12 (100%)
>> Generated 13 mutations Killed 10 (77%)
```

The exact counts may differ slightly between PIT versions; the line coverage should be 100% and the mutation score well below it.

### Task 2.2 -- Read the report

Open the HTML report in your browser:

```powershell
Start-Process target\pit-reports\index.html
```

The first page shows the line coverage and the mutation coverage for the project. Record both, with the number of mutations generated and killed, in the Exercise 2 table of `ASSESSMENT.md`.

Click the package and then `RomanNumerals.java`. The report shows the source code with colored lines:

- Light green: the line is covered by tests. Dark green: mutants on the line were killed.
- Light pink: the line is not covered. Dark pink: a mutant on the line survived.

Below the source, the report lists every mutant, its line, what was changed and whether it was killed. Find the surviving mutants. You should see three: one on line 10, the guard clause, and two on line 15, the loop condition. Record each in the "Surviving mutants" table, with what PIT changed.

### Task 2.3 -- Reason about each survivor

For each surviving mutant, work out why no test failed. Try it by hand: make the same change in `RomanNumerals.java`, run `mvn -q test`, and see that everything still passes. Then put the code back with **Ctrl+Z**.

- **Line 10, "changed conditional boundary":** PIT changed `number > 3999` to `number >= 3999`. With that mutant, 3999 is rejected. Is there a test that converts 3999?
- **Line 15, the two boundary changes:** PIT changed `i < VALUES.length` to `i <= VALUES.length`, and `remaining > 0` to `remaining >= 0`. Trace the loop with each change for a small number such as 4. Does the result ever change?

Fill in the "Why no test failed" column. In the last column, decide for each mutant whether a new test could kill it.

### Checkpoints

1. Line coverage was 100% and the mutation score was below 80%. What exactly did the coverage number fail to tell you?
2. Two mutants were on the same line as a killed mutant. What does that say about coverage measured per line?
3. The tests checked 0 and 4000 and still missed a boundary. Why is that boundary easy to miss with example-based tests?

---

## Exercise 3 -- Closing the Gaps

**Estimated time:** 10 minutes
**Topics covered:** killing mutants, equivalent mutants, tests as design feedback

### Task 3.1 -- Kill the boundary mutant

The mutant on line 10 survived because nothing tests the largest valid number. Add the row `"3999, MMMCMXCIX"` at the end of the `@CsvSource` list. Replace the whole content of `src/test/java/com/example/roman/RomanNumeralsTest.java` with:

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

Run `.\tcr.ps1`. The new test passes at once, because the code was already correct. A test that passes immediately is normal here: the code was right, the test suite was not. TCR commits it.

Run PIT again and refresh the report:

```powershell
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

Expected: 13 mutations, 11 killed (85%). Record the result in the first column of the Exercise 3 table.

### Task 3.2 -- The equivalent mutants

The two mutants on line 15 still survive, and no test can kill them. They are equivalent mutants: they change the code without changing its behavior.

- `remaining >= 0` instead of `remaining > 0`: when nothing remains, the loop keeps going through the rest of the table, but the inner `while` never runs because 0 is less than every value. The result is the same.
- `i <= VALUES.length` instead of `i < VALUES.length`: the loop could only reach the extra index if something still remained after the last entry, I, which has the value 1. Something always reaches zero by then, so the `remaining > 0` check stops the loop first. The extra index is never used.

Write these explanations in the last column of your table. Explaining a survivor is a legitimate outcome of mutation testing, as long as the explanation is sound.

### Task 3.3 -- Listen to the design feedback

Look at why both mutants are equivalent: the condition `remaining > 0` is redundant. The loop works without it; it only saves a few iterations through a table of 13 entries. Equivalent mutants often point at code that does not need to exist.

Remove it. In `RomanNumerals.java`, the loop line changes from `for (int i = 0; i < VALUES.length && remaining > 0; i++) {` to `for (int i = 0; i < VALUES.length; i++) {`. Nothing else changes. Replace the whole content of `src/main/java/com/example/roman/RomanNumerals.java` with:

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

This is a refactoring, so the test does not change: run `.\tcr.ps1`. It should report `GREEN`. Then run PIT again:

```powershell
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

Expected: 11 mutations, 11 killed (100%). With the redundant condition gone, the boundary mutant on `i < VALUES.length` is no longer equivalent: `i <= VALUES.length` now reads past the end of the table, and every test fails. Record the result in the second column of the Exercise 3 table.

### Checkpoints

1. You raised the mutation score in two different ways: by adding a test and by deleting code. Which change improved the tests, and which improved the code?
2. If you had not been able to explain the two equivalent mutants, what would you have done? What is the risk of marking a mutant equivalent too quickly?
3. Google runs mutation testing on changed lines during code review, as the module describes. Which of the three mutants you found would have been worth a reviewer's attention?

---

## Exercise 4 -- Coverage Versus Mutation Score

**Estimated time:** 5 minutes
**Topics covered:** coverage, mutation testing, Goodhart's law

### Task 4.1 -- Compare

Put your three measurements side by side:

| Point in the lab | Line coverage | Mutation score |
|---|---|---|
| After the kata (Exercise 2) | 100% | about 77% |
| After adding the 3999 test (Task 3.1) | 100% | about 85% |
| After removing the redundant condition (Task 3.3) | 100% | 100% |

Coverage never moved. The mutation score moved every time you learned something about your tests or your code.

Answer the two questions in the Exercise 4 section of `ASSESSMENT.md`.

### Checkpoints

1. The module paraphrases Goodhart's law: when a measure becomes a target, it stops being a good measure. How could a team game a mutation score target, and how would you notice?
2. This kata is small and pure. Where in a real code base would mutation testing be worth its run time, and where would it not?

---

## Summary and Reflection

You built a small component test-first, under a script that made small steps the only practical way to work, and then measured the quality of the tests you wrote.

| Exercise | Topic | Key Insight |
|---|---|---|
| 1 -- The kata | TDD, TCR, small steps | Each line of code exists because a test asked for it, and TCR makes a lost step cheap and a large step expensive. |
| 2 -- Mutation testing | Coverage, mutants | 100% line coverage still left three faults that no test would have noticed. |
| 3 -- Closing the gaps | Killing and explaining mutants | Surviving mutants are either missing tests or, often, unnecessary code. |
| 4 -- Comparison | Coverage versus mutation score | Coverage shows what ran; the mutation score shows what was checked. |

### Final Reflection Questions

1. TDD produced 100% coverage without trying, yet missed the 3999 boundary. What would have caught it earlier: a different TDD habit, a property-based test, or a list of edge cases such as ZOMBIES from the module?
2. Ousterhout argues that TDD focuses attention on the next test rather than on overall design. Did you see any sign of that in this kata, for example in cycles 3 to 6 before the refactoring?

---

*End of Lab 4*
