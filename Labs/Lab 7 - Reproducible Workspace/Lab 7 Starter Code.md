# Lab 7 -- A Reproducible Workspace
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** VIII. The Code Base, Tools and Delivery
> **Version:** December 8, 2026

This file is a backup of every file you create in the lab, in the order you create them. Use it if a copy and paste from the lab instructions goes wrong. The lab instructions explain each step; this file only lists the content and the commands.

---

## Folders

```text
C:\labs\lab7\
  lead\library-loans\                           the team lead's working copy (setup)
  team\library-loans.git                        the shared bare repository (setup Step 8)
  newcomer\library-loans\                       the new team member's clone (Exercise 1 onward)
```

---

## Setup Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**, with the generator **Java**, name `library-loans`, location `C:\labs\lab7\lead`, build system **Maven**, JDK **25**, **Add sample code** unchecked, GroupId `com.example` and ArtifactId `library-loans`. Delete `Main.java` if IntelliJ created it.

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
    <artifactId>library-loans</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <!-- SonarQube settings. The token is never stored here: it comes from the SONAR_TOKEN environment variable. -->
        <sonar.host.url>http://localhost:9000</sonar.host.url>
        <sonar.projectKey>library-loans</sonar.projectKey>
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
                <!-- Formatting rules, checked by every build in the verify phase and by the pre-commit hook. -->
                <groupId>com.diffplug.spotless</groupId>
                <artifactId>spotless-maven-plugin</artifactId>
                <version>3.12.0</version>
                <configuration>
                    <java>
                        <trimTrailingWhitespace/>
                        <endWithNewline/>
                    </java>
                </configuration>
                <executions>
                    <execution>
                        <goals>
                            <goal>check</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <!-- Declared here so that "sonar:sonar" always runs this tested version. -->
                <groupId>org.sonarsource.scanner.maven</groupId>
                <artifactId>sonar-maven-plugin</artifactId>
                <version>5.8.0.7211</version>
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

### `.gitattributes`

```text
# Let Git choose line endings for text files on each machine...
* text=auto

# ...except where the file is run by a Unix shell or by cmd.exe, which each need their own.
mvnw text eol=lf
.githooks/* text eol=lf
*.cmd text eol=crlf
```

### `.editorconfig`

```text
# Editor settings shared by everyone who works on this repository.
# IntelliJ IDEA reads this file automatically; most other editors do too.
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 4
insert_final_newline = true
trim_trailing_whitespace = true

[*.{yml,yaml}]
indent_size = 2

[*.md]
# Two trailing spaces are a line break in Markdown.
trim_trailing_whitespace = false
```

### `README.md`

````markdown
# Library Loans

Tracks which books are on loan, when they are due and what a member owes for a late return.

## What you need

- JDK 25 on the PATH
- Git
- Docker Desktop, for the local SonarQube server

You do not need Maven: the Maven wrapper (`mvnw.cmd` on Windows, `mvnw` elsewhere) downloads the version this project uses.

## First-time setup

After cloning, run these once from the project folder:

```powershell
git config core.hooksPath .githooks
.\verify.ps1
```

The first command installs the shared Git hooks. The second checks that your workspace is ready; every check should say PASS. If PowerShell refuses to run the script, first run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal.

In IntelliJ IDEA, turn on **Settings > Tools > Actions on Save > Reformat code**. The editor settings come from `.editorconfig`.

## Everyday commands

| Task | Command |
|---|---|
| Build and run all checks | `.\mvnw.cmd verify` |
| Run the tests only | `.\mvnw.cmd test` |
| Fix formatting | `.\mvnw.cmd spotless:apply` |
| Check the workspace | `.\verify.ps1` |

The pre-commit hook checks formatting before each commit. Run `.\mvnw.cmd verify` before you push.

## Code quality

Start the local SonarQube server, then analyze the project:

```powershell
docker compose up -d
$env:SONAR_TOKEN = "<your token>"
.\mvnw.cmd verify sonar:sonar
```

On a new SonarQube server, first make **Sonar way comprehensive** the default Java profile (**Quality Profiles**, then the menu on its row, then **Set as Default**). The built-in default, Sonar way core, skips most maintainability rules.

Open http://localhost:9000 to see the results. Create the token in SonarQube under **My Account > Security**. Never commit a token.

## Working agreements

- Commit to `main` in small, atomic commits. Each commit builds and passes its tests.
- Write commit subjects in the imperative mood, about 50 characters, and explain why in the body.
- Keep refactoring and behavior changes in separate commits.
- A TODO needs a ticket reference and a reason, for example `// TODO(LIB-123): reason`.
````

### `compose.yaml`

```yaml
# A local SonarQube server for this project. Start it with: docker compose up -d
services:
  sonarqube:
    image: sonarqube:26.11.0.134175-community
    ports:
      - "9000:9000"
    environment:
      # Development only: skips the Elasticsearch checks that a production server must pass.
      SONAR_ES_BOOTSTRAP_CHECKS_DISABLE: "true"
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
```

### `verify.ps1`

```powershell
# Checks that this workspace is ready to work in. Run it from the project folder: .\verify.ps1
# Each check prints PASS or FAIL. A failed check says how to fix it.

$failures = 0

function Test-Step([string]$Name, [scriptblock]$Check, [string]$Fix) {
    $ok = & $Check
    if ($ok) {
        Write-Host "[PASS] $Name" -ForegroundColor Green
    } else {
        Write-Host "[FAIL] $Name" -ForegroundColor Red
        Write-Host "       Fix: $Fix"
        $script:failures++
    }
}

Test-Step 'Java 25 is on the PATH' {
    (cmd /c "java -version 2>&1") -match 'version "25'
} 'Install JDK 25 and put its bin folder on the PATH.'

Test-Step 'The Maven wrapper runs the pinned Maven version' {
    (.\mvnw.cmd --version 2>&1 | Out-String) -match 'Apache Maven 3\.9\.16'
} 'Check your network connection: the wrapper downloads Maven the first time it runs.'

Test-Step 'The build, the tests and the formatting check pass' {
    .\mvnw.cmd --quiet verify | Out-Null
    $LASTEXITCODE -eq 0
} 'Run .\mvnw.cmd verify and read the error. For formatting errors, run .\mvnw.cmd spotless:apply.'

Test-Step 'The Git hooks are installed' {
    (git config core.hooksPath) -eq '.githooks'
} 'Run: git config core.hooksPath .githooks'

Test-Step 'Docker is running (needed for SonarQube)' {
    docker info *> $null
    $LASTEXITCODE -eq 0
} 'Start Docker Desktop and wait until it reports that it is running.'

if ($failures -eq 0) {
    Write-Host 'All checks passed. The workspace is ready.' -ForegroundColor Green
    exit 0
}
Write-Host "$failures check(s) failed." -ForegroundColor Red
exit 1
```

### `ASSESSMENT.md`

```markdown
# Lab 7 Assessment Worksheet

## Exercise 1 -- Clone and build

Maven version from `mvn -v`:

Maven version from `.\mvnw.cmd --version`:

Minutes from `git clone` to a green build:

What the README told you that you would otherwise have had to ask someone:

## Exercise 2 -- The verification script

| Check | First run (PASS or FAIL) | After following the fix |
|---|---|---|
| Java 25 | | |
| Maven wrapper | | |
| Build, tests and formatting | | |
| Git hooks | | |
| Docker | | |

## Exercise 3 -- Formatting

What format on save changed when you saved the file:

What the pre-commit hook printed when it refused the commit:

Why the hook checks only formatting:

## Exercise 4 -- SonarQube

Quality gate status after the first analysis, and why:

| Issue | File | Fix now, later or never? | Why |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

The issue you fixed, and the number of issues before and after:

## Exercise 5 -- Atomic commits

| Commit | Subject line | What the body explains |
|---|---|---|
| 1 | | |
| 2 | | |

Why these are two commits and not one:

## Reflection

1. What would make a new team member productive on their first day in a code base you work on today?

2. Which file in this repository would you add to your own projects first, and why?
```

---

## Setup Step 4 -- The pre-commit hook

### `.githooks/pre-commit`

```sh
#!/bin/sh
# Refuses the commit if any Java file breaks the formatting rules.
# Kept fast on purpose: the tests and the full checks run in "mvnw verify" and in CI.
# Install once per clone with: git config core.hooksPath .githooks
echo "pre-commit: checking formatting"
if [ -n "$WINDIR" ]; then
    exec cmd.exe //c mvnw.cmd --quiet spotless:check
else
    exec ./mvnw --quiet spotless:check
fi
```

---

## Setup Step 5 -- The code and the tests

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
    // private static final int GRACE_DAYS = 2;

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
import java.util.List;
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

    // TODO renewals
    public BigDecimal checkIn(String bookId) {
        Loan loan = activeLoans.remove(bookId);
        if (loan == null) {
            throw new IllegalArgumentException("Book " + bookId + " is not on loan");
        }
        BigDecimal fee = policy.lateFee(loan.dueOn(), LocalDate.now(clock));
        System.out.println("Late fee for " + bookId + ": " + fee);
        return fee;
    }

    public Optional<Loan> find(String bookId) {
        return Optional.ofNullable(activeLoans.get(bookId));
    }

    public int activeLoanCount() {
        return activeLoans.size();
    }

    private BigDecimal oldLateFee(long daysLate) {
        // The flat daily fee charged before the current policy.
        return new BigDecimal("0.50").multiply(BigDecimal.valueOf(daysLate));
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

## Setup Steps 6 to 8 -- Wrapper, repository and publishing

Run in the IntelliJ terminal, in `C:\labs\lab7\lead\library-loans`:

```powershell
mvn org.apache.maven.plugins:maven-wrapper-plugin:3.3.4:wrapper "-Dmaven=3.9.16"
git init -b main
git add -A
git commit -m "Create the library loans project"
git clone --bare . ..\..\team\library-loans.git
```

Then close the project with **File > Close Project**.

---

## Exercises 1 and 2 -- Clone, build and verify

```powershell
git clone C:\labs\lab7\team\library-loans.git C:\labs\lab7\newcomer\library-loans
```

Open `C:\labs\lab7\newcomer\library-loans` in IntelliJ with **File > Open**, then in its terminal:

```powershell
.\mvnw.cmd verify
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\verify.ps1
git config core.hooksPath .githooks
.\verify.ps1
```

---

## Exercise 3 -- Formatting

Turn on **File > Settings > Tools > Actions on Save > Reformat code**, scope **Changed lines**.

```powershell
Add-Content src\main\java\com\example\library\LoanPolicy.java "    "
git add src\main\java\com\example\library\LoanPolicy.java
git commit -m "Update loan policy"
.\mvnw.cmd spotless:apply
git add src\main\java\com\example\library\LoanPolicy.java
git status
```

---

## Exercise 4 -- SonarQube

```powershell
docker compose up -d
$env:SONAR_TOKEN = "paste-your-token-here"
.\mvnw.cmd verify sonar:sonar
```

Open http://localhost:9000, log in as `admin` / `admin` and change the password. Under **Quality Profiles**, set **Sonar way comprehensive** as the default for Java. Then create a **Global Analysis Token** under **My Account > Security**.

The fix: delete the `oldLateFee` method from `LoanService.java`. The file after Exercises 4 and 5 is under Exercise 5.

---

## Exercise 5 -- Atomic commits

### `src/main/java/com/example/library/LoanService.java` (after Exercises 4 and 5)

```java
package com.example.library;

import java.math.BigDecimal;
import java.time.Clock;
import java.time.LocalDate;
import java.util.HashMap;
import java.util.List;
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

    // TODO(LIB-142): Add renewals once the renewal policy is agreed.
    public BigDecimal checkIn(String bookId) {
        Loan loan = activeLoans.remove(bookId);
        if (loan == null) {
            throw new IllegalArgumentException("Book " + bookId + " is not on loan");
        }
        BigDecimal fee = policy.lateFee(loan.dueOn(), LocalDate.now(clock));
        System.out.println("Late fee for " + bookId + ": " + fee);
        return fee;
    }

    public Optional<Loan> find(String bookId) {
        return Optional.ofNullable(activeLoans.get(bookId));
    }

    public int activeLoanCount() {
        return activeLoans.size();
    }
}
```

```powershell
git diff
git add -p src\main\java\com\example\library\LoanService.java
git diff --staged
git commit -m "Remove unused pre-policy late fee method" -m "SonarQube rule S1144 reported it as unused. Nothing has called it since the current fee policy replaced it, and dead code can be reactivated by mistake."
git add src\main\java\com\example\library\LoanService.java
git commit -m "Link the renewals TODO to ticket LIB-142" -m "The README requires a ticket reference and a reason on every TODO, so the work can be found and planned."
git log --oneline
.\mvnw.cmd verify
git push
```

At the `git add -p` prompts, answer `n` for the TODO hunk and `y` for the removed method.

---

## Exercise 6 (Optional) -- A feature toggle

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

    private final int graceDays;

    /** The standard policy: every day late is charged. */
    public LoanPolicy() {
        this(0);
    }

    /** A policy that does not charge for the first graceDays days late. */
    public LoanPolicy(int graceDays) {
        if (graceDays < 0) {
            throw new IllegalArgumentException("graceDays must not be negative");
        }
        this.graceDays = graceDays;
    }

    public LocalDate dueDate(LocalDate borrowedOn) {
        return borrowedOn.plusDays(LOAN_DAYS);
    }

    public BigDecimal lateFee(LocalDate dueOn, LocalDate returnedOn) {
        long chargeableDays = ChronoUnit.DAYS.between(dueOn, returnedOn) - graceDays;
        if (chargeableDays <= 0) {
            return NO_FEE;
        }
        return DAILY_FEE.multiply(BigDecimal.valueOf(chargeableDays)).min(MAXIMUM_FEE);
    }
}
```

### `src/main/java/com/example/library/FeatureToggles.java`

```java
package com.example.library;

import java.io.IOException;
import java.io.InputStream;
import java.io.UncheckedIOException;
import java.util.Properties;

/** Feature toggles, read from features.properties. A toggle that is not listed is off. */
public class FeatureToggles {

    private final Properties toggles;

    public FeatureToggles(Properties toggles) {
        this.toggles = toggles;
    }

    public static FeatureToggles load() {
        Properties toggles = new Properties();
        try (InputStream in = FeatureToggles.class.getResourceAsStream("/features.properties")) {
            if (in != null) {
                toggles.load(in);
            }
        } catch (IOException e) {
            throw new UncheckedIOException("Cannot read features.properties", e);
        }
        return new FeatureToggles(toggles);
    }

    public boolean isEnabled(String name) {
        return Boolean.parseBoolean(toggles.getProperty(name, "false"));
    }
}
```

### `src/main/java/com/example/library/LibraryConfiguration.java`

```java
package com.example.library;

/**
 * Builds the objects the application uses. Feature toggles are read here, at the edge,
 * so that the policy and the service never need to know that a toggle exists.
 */
public final class LibraryConfiguration {

    static final String GRACE_PERIOD_TOGGLE = "late-fee-grace-period";
    static final int GRACE_DAYS = 2;

    private LibraryConfiguration() {}

    public static LoanPolicy loanPolicy(FeatureToggles toggles) {
        if (toggles.isEnabled(GRACE_PERIOD_TOGGLE)) {
            return new LoanPolicy(GRACE_DAYS);
        }
        return new LoanPolicy();
    }
}
```

### `src/main/resources/features.properties`

```properties
# Release toggle for the two-day grace period on late fees.
# Owner: circulation team. Ticket: LIB-150. Remove this toggle once the feature is fully rolled out.
late-fee-grace-period=false
```

### `src/test/java/com/example/library/LibraryConfigurationTest.java`

```java
package com.example.library;

import static org.junit.jupiter.api.Assertions.assertEquals;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Properties;
import org.junit.jupiter.api.Test;

class LibraryConfigurationTest {

    private final LocalDate dueOn = LocalDate.of(2026, 12, 22);

    @Test
    void theGracePeriodIsOffByDefault() {
        LoanPolicy policy = LibraryConfiguration.loanPolicy(FeatureToggles.load());
        assertEquals(new BigDecimal("0.50"), policy.lateFee(dueOn, dueOn.plusDays(2)));
    }

    @Test
    void theToggleTurnsOnTheGracePeriod() {
        Properties toggles = new Properties();
        toggles.setProperty("late-fee-grace-period", "true");
        LoanPolicy policy = LibraryConfiguration.loanPolicy(new FeatureToggles(toggles));
        assertEquals(new BigDecimal("0.00"), policy.lateFee(dueOn, dueOn.plusDays(2)));
        assertEquals(new BigDecimal("0.25"), policy.lateFee(dueOn, dueOn.plusDays(3)));
    }
}
```

```powershell
.\mvnw.cmd verify
git add src
git commit -m "Add late fee grace period behind a release toggle" -m "The two-day grace period is not approved yet. The toggle late-fee-grace-period keeps it off until it is. Ticket LIB-150."
git push
```

---

*End of Lab 7 Starter Code*
