# Lab 8 -- Spec-Driven Development With an Agent
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** IX. AI-Assisted Development
> **Version:** December 9, 2026

This file is a backup of every file you create in the lab, in the order you create them, and of the commands and prompts you use. The lab instructions explain each step; this file only lists the content.

---

## Before You Start

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
npm install -g @openai/codex
codex --version
```

---

## Setup Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**, with the generator **Java**, name `library-holds`, location `C:\labs\lab8`, build system **Maven**, JDK **25**, **Add sample code** unchecked, GroupId `com.example` and ArtifactId `library-holds`. Delete `Main.java` if IntelliJ created it.

---

## Setup Step 2 -- The POM

Press **Ctrl+Shift+O** after replacing the POM.

### `pom.xml`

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

---

## Setup Step 3 -- Files at the project root

### `.gitignore`

```text
target/
.idea/
*.iml
```

### `AGENTS.md`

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

### `ASSESSMENT.md`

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

---

## Setup Step 4 -- The code and the tests

### `src/main/java/com/example/library/Loan.java`

```java
package com.example.library;

import java.time.LocalDate;

/** One book on loan to one member. */
public record Loan(String bookId, String memberId, LocalDate borrowedOn, LocalDate dueOn) {}
```

### `src/main/java/com/example/library/LoanPolicy.java`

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

### `src/main/java/com/example/library/LoanService.java`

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

### `src/test/java/com/example/library/TestClock.java`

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

### `src/test/java/com/example/library/LoanPolicyTest.java`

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

### `src/test/java/com/example/library/LoanServiceTest.java`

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

---

## Setup Step 5 -- Build, test and create the repository

```powershell
mvn test
git init -b main
git add -A
git commit -m "Library loans service"
```

---

## Exercise 1 -- The reference specification

### `docs/holds-spec.md`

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

---

## Exercise 2 -- The reference acceptance tests

### `src/test/java/com/example/library/HoldsAcceptanceTest.java`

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

```powershell
mvn test
git add -A
git commit -m "Add holds specification and acceptance tests"
git tag acceptance-tests
```

---

## Exercise 3 -- Start Codex and plan

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
$env:OPENAI_API_KEY = "paste-the-key-from-your-instructor"
codex
```

In Codex, type `/permissions` and choose **Read Only**. Then:

```text
What rules does AGENTS.md give you for this repository? Answer in five bullet points.
```

```text
Read docs/holds-spec.md and src/test/java/com/example/library/HoldsAcceptanceTest.java.
Propose a plan to implement the specification in small steps that can each be reviewed and tested.
For each step, list the files and methods it changes and the acceptance criteria it satisfies.
Do not write any code yet.
```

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

---

## Exercise 4 -- One step at a time

In Codex, type `/permissions` and choose **Auto**. For each step:

```text
Implement step 1 of the plan only. Then stop and summarize what you changed.
```

In a second terminal tab:

```powershell
git diff
mvn test
git add -A
git commit -m "Holds step 1: add method stubs" -m "Assisted-by: OpenAI Codex CLI"
```

---

## Exercise 5 -- Verify

```powershell
git diff acceptance-tests --stat -- src/test pom.xml AGENTS.md docs
mvn test
mvn test-compile org.pitest:pitest-maven:mutationCoverage
git diff acceptance-tests -- pom.xml
git diff acceptance-tests -- src/main | Select-String "^\+import"
```

The PIT report is in `target/pit-reports/index.html`. SonarQube for IDE: open `LoanService.java`, then **View > Tool Windows > SonarQube for IDE**, tab **Current File**.

The reference implementation of `LoanService` is in `Lab 8 Solution.md`.

---

*End of Lab 8 Starter Code*
