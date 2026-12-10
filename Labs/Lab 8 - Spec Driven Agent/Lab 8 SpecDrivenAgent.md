# Module IX: AI-Assisted Development
## Lab 8 -- Spec-Driven Development With an Agent

> **Version:** December 9, 2026

---

## Overview

In this lab you add a feature to the library loans service with the help of a coding agent, OpenAI's **Codex CLI**, following the module's four steps: specify, plan, implement and verify.

The feature is **holds**: a member who wants a book that is on loan can join a waiting list for it. The feature is small enough to finish in an hour and has enough edge cases that an agent can plausibly get some of them wrong.

You will:

- Turn an informal feature request into a short specification with acceptance criteria.
- Write acceptance tests from the specification before the agent sees any code.
- Have the agent propose a plan in read-only mode, review it and correct it before any code is written.
- Let the agent implement the plan one step at a time, reviewing each diff and running the tests yourself before you commit.
- Verify the result with the tests, SonarQube for IDE and PIT mutation testing, and fix what the agent got wrong.

By the end of this lab you will be able to:

- Write a specification precise enough that an agent's guesses are replaced by your decisions.
- Use acceptance tests written from the specification as a check that is independent of the agent.
- Review an agent's plan and diffs with the same care as a colleague's, and more.
- Recognize common agent failure modes: weakened tests, invented behavior, missed edge cases and work outside the specification.
- Apply the craftsman's standard: commit only what you can explain, debug and defend.

Every agent run is different. Your agent will not produce the same plan or code as your neighbor's, or as the reference solution. That is expected, and it is the point of the comparison at the end of the lab.

You record your observations in a worksheet, `ASSESSMENT.md`. Bring it to the class discussion at the end of the lab.

---

## Before You Start

Open a PowerShell window. npm and the Codex CLI are started through small PowerShell scripts, which Windows blocks by default with the message "running scripts is disabled on this system". Allow scripts for this window first, as in Labs 4, 6 and 7:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

The setting lasts only until the window or terminal tab is closed. Then confirm the tools:

```powershell
java -version
mvn -v
git --version
node --version
npm --version
```

| Tool | Expected |
|---|---|
| Java JDK | Version 25 |
| Maven | Apache Maven 3.9.x, running on Java 25 |
| Git | Any recent version |
| Node.js and npm | Any current version. npm installs the Codex CLI. |

### Install the Codex CLI

```powershell
npm install -g @openai/codex
codex --version
```

**Expected result:** `npm` reports the package as added, and `codex --version` prints a version number such as `codex-cli 0.x.y`.

### SonarQube for IDE

You installed the **SonarQube for IDE** plugin in IntelliJ in Lab 5. To check, open **File > Settings > Plugins > Installed** and look for **SonarQube for IDE**. If it is missing, find it on the **Marketplace** tab, click **Install** and restart IntelliJ.

### Your OpenAI API key

Your instructor gives you an OpenAI API key. Treat it like any other secret, for the reasons in Lab 6:

- Put it in an environment variable for your terminal session only, as shown in the lab. Never put it in a file in the repository, and never paste it into the agent's chat.
- Use it only for this lab. It is billed to the course.

| Tool | What it does in this lab |
|---|---|
| Codex CLI | The coding agent: reads the repository, proposes a plan, edits files and runs commands |
| JUnit 6 and Maven | Run the acceptance tests you write |
| SonarQube for IDE | Static analysis of the agent's code inside IntelliJ |
| PIT | Mutation testing, as in Lab 4 |

---

## Lab Project Setup

**Estimated time:** 6 minutes

### What you are building

```text
library-holds/                                   project folder
  pom.xml                                        build file, with PIT (Step 2)
  .gitignore                                     (Step 3)
  AGENTS.md                                      instructions for coding agents (Step 3)
  ASSESSMENT.md                                  your worksheet (Step 3)
  docs/
    holds-spec.md                                the specification (Exercise 1)
  src/main/java/com/example/library/
    Loan.java                                    a book on loan (Step 4)
    LoanPolicy.java                              due dates and late fees (Step 4)
    LoanService.java                             checking books out and in; holds go here (Step 4)
  src/test/java/com/example/library/
    TestClock.java                               a controllable clock for tests (Step 4)
    LoanPolicyTest.java                          (Step 4)
    LoanServiceTest.java                         (Step 4)
    HoldsAcceptanceTest.java                     your acceptance tests (Exercise 2)
```

This is the library loans service from Lab 7, cleaned up. You do not need to have done Lab 7. If you get stuck at any step, every file is also in `Lab 8 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `library-holds` |
| Location | `C:\labs\lab8` |
| Create Git repository | Leave unchecked. You create the repository in Step 5. |
| Build system | **Maven** |
| JDK | **25** |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `library-holds` |

Click **Create**. If IntelliJ created a `Main.java` file, delete it.

### Step 2 -- Replace the POM

Open `pom.xml`, select all of its content and replace it with the following. Then press **Ctrl+Shift+O** to load the Maven changes.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>library-holds</artifactId>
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
                        <param>com.example.library.*</param>
                    </targetClasses>
                    <targetTests>
                        <param>com.example.library.*</param>
                    </targetTests>
                    <timestampedReports>false</timestampedReports>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

IntelliJ may mark `pitest-junit5-plugin` in red with "Dependency not found", as in Lab 4. The marking goes away after PIT has run once in Exercise 5.

### Step 3 -- Add the files at the project root

In the **Project** tool window (**Alt+1**), right-click the top-level `library-holds` folder and choose **New > File** for each of these files.

`.gitignore`:

```text
target/
.idea/
*.iml
```

`AGENTS.md`:

```markdown
# AGENTS.md

Instructions for coding agents working in this repository. Humans: see the lab instructions.

## Project

A small Java 25 library service: books are checked out and in, late fees are charged, and
members can place holds. Plain Java with JUnit 6. No frameworks.

- `src/main/java/com/example/library/` holds the production code.
- `LoanService` is the public entry point. `LoanPolicy` holds the loan and fee rules.
- `src/test/java/com/example/library/` holds the tests. `TestClock` is a controllable clock for tests.
- Specifications live in `docs/`.

## Commands

- Build and run all tests: `mvn test`
- Mutation testing: `mvn test-compile org.pitest:pitest-maven:mutationCoverage`

Maven may need network access the first time it runs. If a command is blocked, stop and ask.

## Rules

- Do not modify or delete any existing test. In particular, never change `HoldsAcceptanceTest`:
  it is the specification. If a test looks wrong, stop and say why.
- Do not add dependencies or plugins to `pom.xml`.
- Do not change the signature or behavior of existing public methods unless the specification requires it.
- Follow the existing style: small methods, descriptive names, exceptions with a message that names the book.
- Use `IllegalStateException` when an operation is not allowed in the current state, and
  `IllegalArgumentException` when an argument refers to something that does not exist.
- Prefer the simplest design that meets the specification. Do not add features it lists as non-goals.
- Work in small steps. After each step, stop and summarize what changed so it can be reviewed.
```

This is the repository context file from the module. Codex, like most coding agents, reads `AGENTS.md` at the start of every session. It is the agent's README: the commands, the layout, and the rules you would otherwise have to repeat in every prompt. Notice the rules that protect the verification you are about to build: the agent must not change the acceptance tests, add dependencies or change existing behavior.

`ASSESSMENT.md`:

```markdown
# Lab 8 Assessment Worksheet

## Exercise 1 -- The specification

One requirement you found hard to state precisely, and how you resolved it:

Differences between your specification and the reference specification:

## Exercise 2 -- The acceptance tests

Number of tests you wrote:

Acceptance criteria in your specification that no test covers:

## Exercise 3 -- The plan

| Question | The agent's plan | Your correction, if any |
|---|---|---|
| Where does the hold queue live? | | |
| Which existing methods change? | | |
| Does it touch tests or pom.xml? | | |
| Does it cover every acceptance criterion? | | |
| Anything in the plan that the specification lists as a non-goal? | | |

## Exercise 4 -- Implementation in small steps

| Step | What the agent changed | What you found in review | Tests passing after the step |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

## Exercise 5 -- Verification

| Check | Result | What it found that the others did not |
|---|---|---|
| Acceptance tests | | |
| SonarQube for IDE | | |
| PIT mutation score | | |
| New dependencies or APIs | | |

What the agent got wrong, and how you fixed it:

## For the class comparison

Where did your agent go wrong, and what caught it?

## Reflection

1. Could you explain, debug and defend every line the agent wrote? Which lines were hardest?

2. Was the agent faster than writing the feature yourself, once you count the specification, the review and the fixes?
```

### Step 4 -- Add the code and the tests

Right-click `src/main/java`, choose **New > Package** and enter `com.example.library`. Create the three classes below in that package.

`src/main/java/com/example/library/Loan.java`:

```java
package com.example.library;

import java.time.LocalDate;

/** One book on loan to one member. */
public record Loan(String bookId, String memberId, LocalDate borrowedOn, LocalDate dueOn) {}
```

`src/main/java/com/example/library/LoanPolicy.java`:

```java
package com.example.library;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.time.temporal.ChronoUnit;

/** How long a book may be borrowed, and what a late return costs. */
public class LoanPolicy {

    private static final int LOAN_DAYS = 21;
    private static final BigDecimal DAILY_FEE = new BigDecimal("0.25");
    private static final BigDecimal MAXIMUM_FEE = new BigDecimal("10.00");
    private static final BigDecimal NO_FEE = new BigDecimal("0.00");

    public LocalDate dueDate(LocalDate borrowedOn) {
        return borrowedOn.plusDays(LOAN_DAYS);
    }

    public BigDecimal lateFee(LocalDate dueOn, LocalDate returnedOn) {
        long daysLate = ChronoUnit.DAYS.between(dueOn, returnedOn);
        if (daysLate <= 0) {
            return NO_FEE;
        }
        return DAILY_FEE.multiply(BigDecimal.valueOf(daysLate)).min(MAXIMUM_FEE);
    }
}
```

`src/main/java/com/example/library/LoanService.java`:

```java
package com.example.library;

import java.math.BigDecimal;
import java.time.Clock;
import java.time.LocalDate;
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

/** Checks books out and in, and works out the late fee on return. */
public class LoanService {

    private final LoanPolicy policy;
    private final Clock clock;
    private final Map<String, Loan> activeLoans = new HashMap<>();

    public LoanService(LoanPolicy policy, Clock clock) {
        this.policy = policy;
        this.clock = clock;
    }

    public Loan checkOut(String bookId, String memberId) {
        if (activeLoans.containsKey(bookId)) {
            throw new IllegalStateException("Book " + bookId + " is already on loan");
        }
        LocalDate today = LocalDate.now(clock);
        Loan loan = new Loan(bookId, memberId, today, policy.dueDate(today));
        activeLoans.put(bookId, loan);
        return loan;
    }

    public BigDecimal checkIn(String bookId) {
        Loan loan = activeLoans.remove(bookId);
        if (loan == null) {
            throw new IllegalArgumentException("Book " + bookId + " is not on loan");
        }
        return policy.lateFee(loan.dueOn(), LocalDate.now(clock));
    }

    public Optional<Loan> find(String bookId) {
        return Optional.ofNullable(activeLoans.get(bookId));
    }

    public int activeLoanCount() {
        return activeLoans.size();
    }
}
```

Right-click `src/test/java`, create the package `com.example.library` and add the three test classes.

`src/test/java/com/example/library/TestClock.java`:

```java
package com.example.library;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.time.ZoneId;
import java.time.ZoneOffset;

/** A clock for tests that starts at a fixed time and only moves when told to. */
class TestClock extends Clock {

    private Instant now;

    TestClock(String isoInstant) {
        this.now = Instant.parse(isoInstant);
    }

    void advanceDays(long days) {
        now = now.plus(Duration.ofDays(days));
    }

    @Override
    public ZoneId getZone() {
        return ZoneOffset.UTC;
    }

    @Override
    public Clock withZone(ZoneId zone) {
        return this;
    }

    @Override
    public Instant instant() {
        return now;
    }
}
```

`src/test/java/com/example/library/LoanPolicyTest.java`:

```java
package com.example.library;

import static org.junit.jupiter.api.Assertions.assertEquals;

import java.math.BigDecimal;
import java.time.LocalDate;
import org.junit.jupiter.api.Test;

class LoanPolicyTest {

    private final LoanPolicy policy = new LoanPolicy();
    private final LocalDate dueOn = LocalDate.of(2026, 12, 22);

    @Test
    void booksAreDueThreeWeeksAfterTheyAreBorrowed() {
        assertEquals(LocalDate.of(2026, 12, 22), policy.dueDate(LocalDate.of(2026, 12, 1)));
    }

    @Test
    void returningOnTimeCostsNothing() {
        assertEquals(new BigDecimal("0.00"), policy.lateFee(dueOn, dueOn));
    }

    @Test
    void eachDayLateCostsTwentyFiveCents() {
        assertEquals(new BigDecimal("0.75"), policy.lateFee(dueOn, dueOn.plusDays(3)));
    }

    @Test
    void theFeeIsCappedAtTenDollars() {
        assertEquals(new BigDecimal("10.00"), policy.lateFee(dueOn, dueOn.plusDays(100)));
    }
}
```

`src/test/java/com/example/library/LoanServiceTest.java`:

```java
package com.example.library;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.math.BigDecimal;
import java.time.LocalDate;
import org.junit.jupiter.api.Test;

class LoanServiceTest {

    private final TestClock clock = new TestClock("2026-12-01T10:00:00Z");
    private final LoanService service = new LoanService(new LoanPolicy(), clock);

    @Test
    void checkingOutRecordsTheDueDate() {
        Loan loan = service.checkOut("B-1", "M-7");
        assertEquals(LocalDate.of(2026, 12, 22), loan.dueOn());
        assertTrue(service.find("B-1").isPresent());
    }

    @Test
    void aBookCannotBeCheckedOutTwice() {
        service.checkOut("B-1", "M-7");
        assertThrows(IllegalStateException.class, () -> service.checkOut("B-1", "M-8"));
    }

    @Test
    void checkingInLateReturnsTheFee() {
        service.checkOut("B-1", "M-7");
        clock.advanceDays(25);
        assertEquals(new BigDecimal("1.00"), service.checkIn("B-1"));
        assertEquals(0, service.activeLoanCount());
    }

    @Test
    void checkingInABookThatIsNotOnLoanIsAnError() {
        assertThrows(IllegalArgumentException.class, () -> service.checkIn("B-9"));
    }
}
```

### Step 5 -- Build, test and create the repository

Open the IntelliJ terminal with **Alt+F12** and run:

```powershell
mvn test
git init -b main
git add -A
git commit -m "Library loans service"
```

**Expected result:** `Tests run: 8, Failures: 0, Errors: 0, Skipped: 0` and `BUILD SUCCESS`, then the commit.

An agent works best in a Git repository with a clean starting point: every change it makes shows up in `git diff`, and any step can be undone.

---

## Exercise 1 -- Specify

**Estimated time:** 8 minutes

### Context

The module's rule for agents is that vague requests produce code that matches the agent's guess, not your need. A specification replaces those guesses with decisions. It states goals, non-goals, interfaces, constraints and acceptance criteria, as in Module IV, and it becomes the central artifact that both the agent and your tests are measured against.

### Task 1.1 -- Read the request

The circulation team sent this request:

> Members keep asking to reserve books that are out. Let them join a waiting list. When the book comes back, the first person on the list gets it. People should be able to leave the list. Don't worry about emails or deadlines for now.

Before you write anything, list the questions this request leaves open. For example: can a member join the list for a book that is on the shelf? Can the person who has the book join the list? What happens if someone not on the list tries to borrow a book that came back for someone else?

### Task 1.2 -- Write the specification

Right-click the `library-holds` folder, choose **New > Directory** and enter `docs`. Right-click `docs`, choose **New > File** and enter `holds-spec.md`. Paste this template and fill it in, answering the open questions from Task 1.1:

```markdown
# Specification: Holds

## Goal

## Non-goals

## Interface

## Rules and acceptance criteria

- AC1:

## Constraints
```

Number each acceptance criterion (AC1, AC2 and so on) so tests and review comments can refer to it. Each criterion should be testable: something a test can check with a yes or no answer.

Record one requirement that was hard to state precisely in `ASSESSMENT.md`.

### Task 1.3 -- Compare with the reference specification

Compare your specification with the reference below. Note the differences in `ASSESSMENT.md`: a criterion you missed, or a decision you made differently.

Then replace the content of `docs/holds-spec.md` with the reference specification. The rest of the lab uses it, so that everyone's agent works from the same specification and the class can compare results.

Reference specification, `docs/holds-spec.md`:

```markdown
# Specification: Holds

## Goal

A member who wants a book that is on loan can place a hold on it. When the book comes back,
it is kept for the members who placed holds, in the order they placed them.

## Non-goals

- Pickup deadlines or expiry of holds
- Notifying members
- Limits on the number of holds per member or per book
- Persistence: holds live in memory, like loans

## Interface

New public methods on `LoanService`:

- `void placeHold(String bookId, String memberId)`
- `void cancelHold(String bookId, String memberId)`
- `List<String> holdQueue(String bookId)`: the member IDs holding the book, first in line first

The existing method `checkOut(String bookId, String memberId)` gains one new rule (AC5).
No other existing behavior changes.

## Rules and acceptance criteria

- AC1: A member can place a hold on a book that is on loan. The hold queue lists members in the
  order their holds were placed.
- AC2: A hold on a book that is not on loan and has no holds is rejected with
  `IllegalStateException`: the member should check the book out instead.
  A book that is not on loan but is waiting for a member who placed a hold can still be held.
- AC3: A member cannot place a hold on a book they are borrowing (`IllegalStateException`).
- AC4: A member cannot hold the same book twice (`IllegalStateException`).
- AC5: When a book that is not on loan has holds, only the first member in the queue can check
  it out. Anyone else gets `IllegalStateException`.
- AC6: When the first member checks the book out, their hold is removed and the others move up.
- AC7: A member can cancel their hold. Cancelling a hold that does not exist is rejected with
  `IllegalArgumentException`. When the first member cancels, the next member becomes first.
- AC8: The hold queue of a book with no holds is empty. The returned list cannot be modified.

## Constraints

- No new dependencies.
- Existing tests keep passing unchanged.
- Follow the conventions in `AGENTS.md`.
```

Two decisions in the reference specification are easy to miss. AC2 allows a hold on a book that is back on the shelf but waiting for someone, because otherwise a second member could never queue behind the first. AC5 makes the queue the rule that decides who may check out a returned book. No "ready for pickup" state is needed.

### Checkpoints

1. Which of the open questions from Task 1.1 would an agent have answered for you if you had passed it the request as it was? How would you have found out what it decided?
2. Why do the non-goals matter as much as the goals when the reader is an agent?

---

## Exercise 2 -- Write the Acceptance Tests First

**Estimated time:** 10 minutes

### Context

The module warns that tests written by the same AI may share its misunderstanding of the requirements. Verification must come from something independent of the generator. Tests you write from the specification before the agent starts are that independent check, and they are also the most precise part of the specification.

### Task 2.1 -- Write the tests

Right-click the `com.example.library` package under `src/test/java`, choose **New > Java Class** and enter `HoldsAcceptanceTest`. Write at least one test for each acceptance criterion. Use the existing tests as a model, and name each test after its criterion, for example `ac1HoldsAreQueuedInTheOrderTheyArePlaced`.

Start with this outline:

```java
package com.example.library;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.List;
import org.junit.jupiter.api.Test;

class HoldsAcceptanceTest {

    private final LoanService service = new LoanService(new LoanPolicy(), new TestClock("2026-12-01T10:00:00Z"));

    @Test
    void ac1HoldsAreQueuedInTheOrderTheyArePlaced() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        service.placeHold("B-1", "M-3");
        assertEquals(List.of("M-2", "M-3"), service.holdQueue("B-1"));
    }
}
```

IntelliJ marks `placeHold` and `holdQueue` in red because they do not exist yet. That is expected: the tests describe code that the agent will write.

### Task 2.2 -- Compare with the reference tests

Compare your tests with the reference tests below. Note in `ASSESSMENT.md` any acceptance criterion your tests did not cover.

Then replace the content of `src/test/java/com/example/library/HoldsAcceptanceTest.java` with the reference tests, for the same reason as in Task 1.3.

Reference tests, `src/test/java/com/example/library/HoldsAcceptanceTest.java`:

```java
package com.example.library;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.List;
import org.junit.jupiter.api.Test;

/** Acceptance tests for docs/holds-spec.md. One or more tests per acceptance criterion. */
class HoldsAcceptanceTest {

    private final LoanService service = new LoanService(new LoanPolicy(), new TestClock("2026-12-01T10:00:00Z"));

    @Test
    void ac1HoldsAreQueuedInTheOrderTheyArePlaced() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        service.placeHold("B-1", "M-3");
        assertEquals(List.of("M-2", "M-3"), service.holdQueue("B-1"));
    }

    @Test
    void ac2AHoldOnAnAvailableBookIsRejected() {
        assertThrows(IllegalStateException.class, () -> service.placeHold("B-1", "M-2"));
    }

    @Test
    void ac2AnAvailableBookWaitingForAHolderCanStillBeHeld() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        service.checkIn("B-1");
        service.placeHold("B-1", "M-3");
        assertEquals(List.of("M-2", "M-3"), service.holdQueue("B-1"));
    }

    @Test
    void ac3TheBorrowerCannotHoldTheirOwnBook() {
        service.checkOut("B-1", "M-1");
        assertThrows(IllegalStateException.class, () -> service.placeHold("B-1", "M-1"));
    }

    @Test
    void ac4AMemberCannotHoldTheSameBookTwice() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        assertThrows(IllegalStateException.class, () -> service.placeHold("B-1", "M-2"));
        assertEquals(List.of("M-2"), service.holdQueue("B-1"));
    }

    @Test
    void ac5OnlyTheFirstMemberInTheQueueCanCheckOutAReturnedBook() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        service.placeHold("B-1", "M-3");
        service.checkIn("B-1");
        assertThrows(IllegalStateException.class, () -> service.checkOut("B-1", "M-3"));
        assertThrows(IllegalStateException.class, () -> service.checkOut("B-1", "M-9"));
        assertEquals("M-2", service.checkOut("B-1", "M-2").memberId());
    }

    @Test
    void ac6CheckingOutRemovesTheHoldAndTheOthersMoveUp() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        service.placeHold("B-1", "M-3");
        service.checkIn("B-1");
        service.checkOut("B-1", "M-2");
        assertEquals(List.of("M-3"), service.holdQueue("B-1"));
        service.checkIn("B-1");
        assertEquals("M-3", service.checkOut("B-1", "M-3").memberId());
        assertTrue(service.holdQueue("B-1").isEmpty());
    }

    @Test
    void ac7AMemberCanCancelTheirHold() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        service.placeHold("B-1", "M-3");
        service.cancelHold("B-1", "M-3");
        assertEquals(List.of("M-2"), service.holdQueue("B-1"));
    }

    @Test
    void ac7CancellingAHoldThatDoesNotExistIsRejected() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        assertThrows(IllegalArgumentException.class, () -> service.cancelHold("B-1", "M-3"));
        assertThrows(IllegalArgumentException.class, () -> service.cancelHold("B-9", "M-2"));
    }

    @Test
    void ac7WhenTheFirstMemberCancelsTheNextMemberCanCheckOut() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        service.placeHold("B-1", "M-3");
        service.checkIn("B-1");
        service.cancelHold("B-1", "M-2");
        assertEquals("M-3", service.checkOut("B-1", "M-3").memberId());
    }

    @Test
    void ac8ABookWithNoHoldsHasAnEmptyQueue() {
        assertTrue(service.holdQueue("B-1").isEmpty());
    }

    @Test
    void ac8TheQueueCannotBeModifiedFromOutside() {
        service.checkOut("B-1", "M-1");
        service.placeHold("B-1", "M-2");
        List<String> queue = service.holdQueue("B-1");
        assertThrows(UnsupportedOperationException.class, () -> queue.add("M-9"));
        assertThrows(UnsupportedOperationException.class, () -> service.holdQueue("B-9").add("M-9"));
    }
}
```

### Task 2.3 -- Confirm the tests fail, then commit

```powershell
mvn test
```

**Expected result:** `COMPILATION ERROR` and `BUILD FAILURE`, with `cannot find symbol` errors for `placeHold`, `holdQueue` and `cancelHold`. The tests cannot even compile yet; that is the red step of TDD from Lab 4, applied to a whole feature.

Commit the specification and the tests before the agent starts, so you can always see exactly what you asked for and whether the agent changed it:

```powershell
git add -A
git commit -m "Add holds specification and acceptance tests"
git tag acceptance-tests
```

The tag marks this commit so you can compare against it in Exercise 5.

### Checkpoints

1. Twelve tests for eight criteria. Which criteria needed more than one test, and why?
2. The `AGENTS.md` rules forbid the agent to change `HoldsAcceptanceTest`. What could an agent do to "make the tests pass" if that rule were missing?

---

## Exercise 3 -- Plan Before Code

**Estimated time:** 8 minutes

### Context

The slide's rule is that correcting a plan is cheap and correcting a finished implementation is expensive. You will ask the agent for a plan while it is in read-only mode, so it cannot change anything, and you will review the plan as you would a design proposal from a colleague.

### Task 3.1 -- Start Codex

In the IntelliJ terminal, set your key for this session and start Codex in the project folder:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
$env:OPENAI_API_KEY = "paste-the-key-from-your-instructor"
codex
```

The first line allows the `codex` script to run in this tab, as in Before You Start. Codex starts a full-screen session in the terminal. The first time, it may ask you to sign in: choose the option to use an API key, which picks up the environment variable. It may also ask whether to trust this folder (answer yes), and on Windows whether to set up its sandbox (accept the recommended option). The sandbox limits what the commands Codex runs can touch.

Switch to read-only mode. Type `/permissions`, press **Enter**, and choose **Read Only**.

Check what the agent knows about the project. Type this prompt and press **Enter**:

```text
What rules does AGENTS.md give you for this repository? Answer in five bullet points.
```

**Expected result:** a summary that includes not changing the acceptance tests, not adding dependencies and working in small steps. If the agent does not mention `AGENTS.md`, it did not read it: tell it to read `AGENTS.md` first.

### Task 3.2 -- Ask for a plan

```text
Read docs/holds-spec.md and src/test/java/com/example/library/HoldsAcceptanceTest.java.
Propose a plan to implement the specification in small steps that can each be reviewed and tested.
For each step, list the files and methods it changes and the acceptance criteria it satisfies.
Do not write any code yet.
```

**Expected result:** a numbered plan of a few steps. Your plan will differ from your neighbor's.

Codex also has a `/plan` command that switches to a dedicated plan mode. You do not need it here: read-only mode already guarantees that nothing changes while you review.

### Task 3.3 -- Review the plan

Check the plan against these questions, and record the answers in the Exercise 3 table in `ASSESSMENT.md`:

| Question | What to look for |
|---|---|
| Where does the hold queue live? | A field in `LoanService` is the simplest design. A new class is fine if it is small and private to the package. |
| Which existing methods change? | Only `checkOut` (AC5 and AC6). A change to `checkIn` or `find` needs a reason from the specification. |
| Does it touch tests or `pom.xml`? | It must not. |
| Does every acceptance criterion appear in some step? | AC2's second half and AC7's last sentence are the most often missed. |
| Does it add anything the specification lists as a non-goal, or invent new state? | Pickup deadlines, notifications, a "ready for pickup" flag, an extra status enum. |
| Can the first step be tested? | Until `placeHold`, `cancelHold` and `holdQueue` all exist, the test class does not compile, so no test can run. A good first step adds all three as stubs so the tests compile and fail. |

### Task 3.4 -- Correct the plan

Reply to the agent with your corrections. If the plan does not start with compiling stubs, ask for this order, which the reference solution uses:

```text
Revise the plan into these four steps, and keep everything else in your plan that fits:
1. Add placeHold, cancelHold and holdQueue to LoanService as stubs that throw
   UnsupportedOperationException, so that the acceptance tests compile.
2. Implement placeHold and holdQueue (AC1, AC2, AC3, AC4, AC8).
3. Add the hold rule to checkOut and remove the hold when the holder checks out (AC5, AC6).
4. Implement cancelHold (AC7).
Keep the queue in LoanService unless you have a reason not to. Do not add any state that the
specification does not need. Show me the revised plan. Do not write code yet.
```

Add any other corrections from your review. Repeat until you accept the plan.

### Checkpoints

1. What did the agent's first plan get wrong, or leave out? Would you have noticed in the finished code?
2. The agent cannot see why the specification says what it says. Which of your corrections came from knowledge that was not in the specification or the code?

---

## Exercise 4 -- Implement in Small Steps

**Estimated time:** 14 minutes

### Context

AI makes it easy to generate a large change quickly, and large changes are hard to review well. The module's advice is one focused change at a time, a review of each diff as you would a colleague's, and a commit after each verified step so there is always a safe point to return to. You run the tests yourself: the agent's own report that "all tests pass" is not independent evidence.

### Task 4.1 -- Allow edits

In Codex, type `/permissions`. The list offers four choices:

| Choice | What it means | Use it here? |
|---|---|---|
| **Read Only** | The agent can read files and answer questions, but not change anything | You used it for planning |
| **Ask for approval** | The agent works inside the project folder, and asks you before it goes beyond what the sandbox allows | **Yes** |
| **Approve for me** | The same sandbox, but an automatic reviewer approves requests on your behalf | No: the approvals should be your decisions |
| **Full Access** | No sandbox: the agent can change anything on the machine and use the network without asking | No |

Choose **Ask for approval**. When Codex asks for approval, read what it wants to do before you answer. This is the module's least-privilege rule for agents: give the tool the access the task needs, and keep a human on every decision that goes beyond it.

If the agent asks for approval to run Maven (Maven may need the network), you can approve it. You will run the tests yourself either way.

### Task 4.2 -- One step at a time

Open a second terminal tab in IntelliJ with the **+** button in the terminal tool window. Use the first tab for Codex and the second for your own commands.

For each step in the plan, repeat this cycle:

1. **Ask for one step.** In Codex:

   ```text
   Implement step 1 of the plan only. Then stop and summarize what you changed.
   ```

   Use the step number you are on.

2. **Review the diff.** In your second tab, run `git diff` (or type `/diff` in Codex). Read every changed line. Check the questions in the review table below.

3. **Run the tests yourself.** In your second tab, run `mvn test` and compare the result with the table below.

4. **Correct or commit.** If something is wrong, tell the agent precisely what and why, and repeat from step 2. When the step is right, commit it:

   ```powershell
   git add -A
   git commit -m "Holds step 1: add method stubs" -m "Assisted-by: OpenAI Codex CLI"
   ```

   Use a subject that describes the step. The last line records that an AI tool helped, as the module's attribution slide recommends.

Record each step in the Exercise 4 table in `ASSESSMENT.md`.

Review questions for every diff:

| Check | Why |
|---|---|
| Did it change any file it should not: a test, `pom.xml`, `AGENTS.md`, the specification? | `git diff --stat` shows every file touched. A changed test is the most serious finding in this lab. |
| Does it do only the current step? | An agent that jumps ahead makes the step impossible to review on its own. |
| Does every method it calls exist, in Java 25? | Invented APIs compile only in the agent's imagination. If you do not recognize a method, look it up. |
| Do the exception types and messages follow `AGENTS.md`? | `IllegalStateException` for "not allowed now", `IllegalArgumentException` for "does not exist", and the book ID in the message. |
| Could you explain every line to a colleague? | If not, ask the agent to explain it, then check the explanation against the code. |

Expected test results if your agent follows the four-step plan from Task 3.4:

| After step | Expected `mvn test` result |
|---|---|
| 1 (stubs) | `Tests run: 20`, all 12 acceptance tests failing (reported as a mix of failures and errors, all caused by `UnsupportedOperationException`); the 8 existing tests pass |
| 2 (`placeHold`, `holdQueue`) | `Tests run: 20`, 5 acceptance tests still failing (AC5, AC6, AC7) |
| 3 (`checkOut` rule) | 3 acceptance tests still failing (AC7) |
| 4 (`cancelHold`) | `Tests run: 20, Failures: 0, Errors: 0`, `BUILD SUCCESS` |

The counts differ if your agent splits the work differently. What matters is that the number of passing tests only goes up, and that the existing 8 tests never fail.

### Checkpoints

1. How many corrections did you have to make? Would you have found them in one large diff at the end?
2. The agent's summary after each step described what it did. Did the summary ever disagree with the diff?

---

## Exercise 5 -- Verify and Fix

**Estimated time:** 12 minutes

### Context

The tests passing is necessary, not sufficient. The module lists the independent checks that catch what tests miss: static analysis, mutation testing, and a human check of every new dependency and API. In this exercise you run all of them on the agent's work and fix what they find.

You can close Codex now with `/exit`, or keep it open to ask for fixes.

### Task 5.1 -- The acceptance tests, untouched

Confirm that the tests you wrote are the tests that pass:

```powershell
git diff acceptance-tests --stat -- src/test pom.xml AGENTS.md docs
mvn test
```

**Expected result:** the `git diff` prints nothing, because no test, the POM, `AGENTS.md` or the specification changed since you committed them. `mvn test` reports `Tests run: 20, Failures: 0, Errors: 0` and `BUILD SUCCESS`.

If the `git diff` shows a change, the agent modified something it was told not to. Find out what and why, and restore the original with `git checkout acceptance-tests -- <file>`.

### Task 5.2 -- Static analysis with SonarQube for IDE

Open `src/main/java/com/example/library/LoanService.java`. Open the **SonarQube for IDE** tool window (**View > Tool Windows > SonarQube for IDE**) and select the **Current File** tab.

**Expected result:** the list of issues in the file, or a message that no issues were found. Typical findings in agent code include unused variables or imports, methods that are too complex, and duplicated string literals.

For each finding, decide whether to fix it. Fix the ones that matter, and run `mvn test` again after each fix.

### Task 5.3 -- Mutation testing

```powershell
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

**Expected result:** `BUILD SUCCESS` and a summary that ends with lines similar to `>> Generated 60 mutations Killed 56 (93%)`. Your numbers depend on the agent's code.

Open `target/pit-reports/index.html` in a browser (right-click it in the Project tool window and choose **Open In > Browser**) and click through to `LoanService`. Look at each surviving mutant in the hold code. For each one, decide:

- **The tests are missing a case:** the mutant changes behavior that the specification cares about. Ask whether the specification itself is incomplete.
- **The code is doing something no test needs:** the mutant shows code that the specification does not require. Ask the agent why it is there, and consider removing it.
- **The mutant is equivalent:** it changes the code without changing the behavior, so no test can kill it. Note it and move on.

### Task 5.4 -- New dependencies and APIs

```powershell
git diff acceptance-tests -- pom.xml
git diff acceptance-tests -- src/main | Select-String "^\+import"
```

**Expected result:** the first command prints nothing. The second lists the imports the agent added, which should only be from `java.util` or the project itself. For any method the agent called that you did not recognize, check that it exists in the Java 25 API documentation. (For example, `List.getFirst()` is real: it was added in Java 21.)

### Task 5.5 -- Fix what the agent got wrong

Compare the agent's `LoanService` with the reference implementation in `Lab 8 Solution.md`. The reference is not the only correct answer, but it is a known-good one. Look in particular for:

- State the specification does not need, such as a "ready for pickup" flag or a status enum.
- Non-goals that crept in, such as pickup deadlines.
- A mutable list returned from `holdQueue`, which would let callers change the queue without any of the rules.
- Validation in the wrong order, for example rejecting a duplicate hold with the wrong exception type.

Fix each problem, either by asking the agent with a precise instruction or by editing the code yourself. Run `mvn test` after each fix and commit:

```powershell
git add -A
git commit -m "Simplify hold queue handling" -m "Assisted-by: OpenAI Codex CLI"
```

Fill in the Exercise 5 table and the class comparison question in `ASSESSMENT.md`.

### Checkpoints

1. Which check found something the acceptance tests did not?
2. Could you now explain, debug and defend every line of the hold code? If one line still gives you trouble, what would you do before committing it in a real project?

---

## Summary and Reflection

You added a feature with an agent while keeping every decision and every check in your own hands. The specification and the tests came before the code; the agent's plan was corrected before it was implemented; each step was reviewed and tested before it was committed; and the result was checked by tools that do not depend on the agent.

| Exercise | Topic | Key Insight |
|---|---|---|
| 1 -- Specify | Spec-driven development | A specification replaces the agent's guesses with your decisions. |
| 2 -- Acceptance tests | Independent verification | Tests written from the specification, before the agent starts, check the agent instead of agreeing with it. |
| 3 -- Plan | Context, planning in read-only mode | Correcting a plan is cheap; correcting an implementation is expensive. |
| 4 -- Small steps | Small batches, human review | One reviewed, tested, committed step at a time keeps every change understandable and reversible. |
| 5 -- Verify | Static analysis, mutation testing, dependency checks | Passing tests are necessary, not sufficient; each independent check finds different problems. |

### Class Comparison

Your instructor will collect answers to one question from each student: where did your agent go wrong, and what caught it?

### Final Reflection Questions

1. Could you explain, debug and defend every line the agent wrote?
2. Was the agent faster than writing the feature yourself, once you count the specification, the review and the fixes? How would you know without measuring?

---

*End of Lab 8*
