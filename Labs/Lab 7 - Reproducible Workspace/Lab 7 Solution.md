# Lab 7 -- A Reproducible Workspace
## Worked Solution

> **Course:** Clean Code: Software Craftsmanship
> **Module:** VIII. The Code Base, Tools and Delivery
> **Version:** December 8, 2026

---

## How to Use This Solution

Use this file to check your work after each exercise, or for a hint if you are stuck. The checkpoint questions are about trade-offs. The answers below are points to consider in the discussion, not the only correct answers.

---

## Project Structure

```text
library-loans/
  pom.xml                                       Spotless 3.12.0 and the SonarQube scanner 5.8.0.7211
  .gitignore
  .gitattributes                                LF for mvnw and the hook, CRLF for .cmd files
  .editorconfig
  README.md
  compose.yaml                                  SonarQube Community Build 26.11
  verify.ps1
  ASSESSMENT.md
  .githooks/pre-commit                          runs spotless:check
  mvnw, mvnw.cmd, .mvn/wrapper/                 Maven Wrapper 3.3.4, pinned to Maven 3.9.16
  src/main/java/com/example/library/
    Loan.java
    LoanPolicy.java
    LoanService.java                            unused method removed, TODO linked to LIB-142
  src/test/java/com/example/library/
    TestClock.java
    LoanPolicyTest.java                         4 tests
    LoanServiceTest.java                        4 tests
```

The history at the end of Exercise 5, newest first:

```text
Link the renewals TODO to ticket LIB-142
Remove unused pre-policy late fee method
Create the library loans project
```

With the optional Exercise 6, one more commit sits on top: `Add late fee grace period behind a release toggle`.

---

## Exercise 1 -- Clone and Build

### Expected results

| Step | Result |
|---|---|
| `mvn -v` | The Maven installed on the VM |
| `.\mvnw.cmd --version` | `Apache Maven 3.9.16`, downloaded on first use to `%USERPROFILE%\.m2\wrapper` |
| `.\mvnw.cmd verify` | 8 tests pass, Spotless reports no violations, `BUILD SUCCESS` |

### Checkpoint discussion points

1. **Which Maven is right?** The wrapper's, because the repository says so. The installed Maven is whatever someone put on the machine, and it differs between laptops, CI agents and next year's VM image. With the wrapper, upgrading Maven is a one-line change in `maven-wrapper.properties`, reviewed and committed like any other change, and everyone gets it on their next pull. The JDK is still a machine prerequisite here; teams that want to pin it too use a toolchain file, a version manager such as SDKMAN!, or a Dev Container.
2. **What the README did, and what is missing.** It answered: what to install, how to build and test, how to fix formatting, how to run SonarQube, and the team's commit rules. Common gaps worth discussing: how to run the application, where the architecture is described (for example ADRs), who to ask, how CI and deployment work, and how to get access to anything that needs credentials.

---

## Exercise 2 -- The Verification Script

### Expected results

| Check | First run | After `git config core.hooksPath .githooks` |
|---|---|---|
| Java 25 | PASS | PASS |
| Maven wrapper | PASS | PASS |
| Build, tests and formatting | PASS | PASS |
| Git hooks | FAIL | PASS |
| Docker | PASS if Docker Desktop is running | PASS |

### Checkpoint discussion points

1. **Other checks.** Ideas: the right Docker images are present; required ports (such as 9000) are free; environment variables the application needs are set (without printing their values); the machine can reach the package repository; the Git user name and email are configured; IntelliJ's code style matches `.editorconfig` (hard to check from a script, which is why the README covers it). The best checks come from real support questions: each time a new person gets stuck, add a check with the fix.
2. **README and script.** The README explains intent and is read once; the script verifies state and is run whenever something seems wrong. The script also keeps the README honest: if the README says "you need Docker" and the script checks it, the two drift apart visibly. Some teams go further and make the script fix what it can, such as installing the hooks, so the README's setup section becomes one command.

---

## Exercise 3 -- Formatting

### Expected results

| Task | Result |
|---|---|
| 3.1 | IntelliJ re-indents the line on save; `git status` shows no change |
| 3.2 | The hook prints a Spotless violation for `LoanPolicy.java`; no commit is created |
| 3.3 | `spotless:apply` removes the line of spaces; `git status` reports a clean working tree |

### Checkpoint discussion points

1. **Why not run the tests in the hook?** A hook that takes a minute gets skipped with `--no-verify`, and then it protects nothing. The hook's job is to catch cheap mistakes at the cheapest moment. The tests run in `mvnw verify`, which the README asks you to run before you push, and in CI, which cannot be skipped. This is the same split as Lab 6: fast checks where they run often, full checks once per change.
2. **Working folder versus staged content.** If you stage a badly formatted file and then fix it in the working folder without staging the fix, the hook passes but the commit contains the bad version. The reverse also happens: an unstaged mess blocks a clean commit. Tools such as lint-staged or the pre-commit framework check exactly the staged content. For a hook that is a convenience this is acceptable, because CI checks the commit itself and catches anything that slips through. CI must be exact because it is the enforcement point.
3. **A full formatter.** Gains: no formatting discussions in review, consistent layout across the code base, and diffs that show only real changes. Costs: every developer needs the matching IDE plugin (otherwise format on save and the build disagree), the first adoption reformats every file in one large commit that should be listed in `.git-blame-ignore-revs`, and some developers dislike the chosen style. Most teams that adopt one stop noticing the style within weeks. The minimal rules in this lab avoid the plugin requirement, which is why they were chosen for a one-hour lab.

---

## Exercise 4 -- SonarQube and the Quality Gate

### Expected results

| Step | Result |
|---|---|
| Quality profile | `Quality profile for java: Sonar way comprehensive` in the scanner output |
| First analysis | `ANALYSIS SUCCESSFUL`; quality gate **Passed**; no new code yet |
| Issues | At least the five listed in Task 4.5 |
| After deleting `oldLateFee` | The unused-method issue is closed; the total is one lower |

A reasonable set of decisions:

| Issue | Decision | Why |
|---|---|---|
| Unused private method | Fix now | Dead code; nothing calls it, and it could be reactivated by mistake |
| Unused import | Fix now, or let the IDE do it | Trivial; turning on **Optimize imports** on save would prevent it |
| `System.out` instead of a logger | Fix soon | Output to the console cannot be filtered, routed or turned off in production |
| TODO comment | Fix the comment now (Exercise 5); the work itself later | The renewal feature is real work, but the TODO must be traceable |
| Commented-out code | Fix now | Version control already remembers it; the line only misleads readers |

### Checkpoint discussion points

1. **A gate that passes with issues.** That is the point. A gate on overall code would fail every build of this project until someone cleaned up everything, so the team would either stop all work or lower the gate. A gate on new code means every change must be clean, and the old issues shrink as the code around them is changed. The slide's "fix the code, not the gate" works only if the gate is achievable. The trade-off: old issues in code nobody touches stay forever, so the team still needs to review **Overall Code** and plan fixes for the ones that matter.
2. **Choosing the profile.** With the default Sonar way core profile, none of the five issues are reported: core concentrates on security and the most severe reliability and maintainability problems. That is a reasonable start for a team adopting SonarQube on a large legacy code base, where hundreds of minor findings would bury the important ones. A team that wants the code base to stay clean as it grows needs more, which is why this project's README asks for comprehensive. Too strict, and developers learn to ignore the findings or fight the tool; too lenient, and dead code and TODO debt build up unseen. The profile is a team decision, recorded where everyone can see it (here, the README), and revisited as the code base improves.
3. **Issues you would never fix.** Candidates in a real project might be a rule that does not fit the team's style or a false positive. In SonarQube you can mark an issue as **Accepted** or **False positive**, with a comment; you can also change the quality profile to turn a rule off for everyone. Who should decide: marking a single issue is usually a developer's call, visible in review. Changing the profile or the gate affects everyone and should be a team decision, like any other working agreement.
4. **Numbers as targets.** Developers would avoid touching legacy code (new issues appear on changed lines), mark issues as false positives to make them disappear, split code to dodge complexity thresholds, and prefer easy fixes over important ones. The measure stops measuring quality and starts measuring skill at gaming it. Use the dashboard to choose where to work as a team, not to rank people.

---

## Exercise 5 -- An Atomic Commit

### Expected results

| Commit | Subject | Body explains |
|---|---|---|
| 1 | Remove unused pre-policy late fee method | Which rule reported it, that nothing calls it, and why dead code is a risk |
| 2 | Link the renewals TODO to ticket LIB-142 | The working agreement that requires a ticket and a reason |

`git push` sends both commits to the team repository, and `.\mvnw.cmd verify` passes with 8 tests before the push.

### Checkpoint discussion points

1. **What two commits make possible.** You could revert just the TODO change and keep the fix. `git bisect` would point at the exact commit that broke the build. A reviewer could approve one and question the other. With one commit, every one of those operations takes both changes or neither.
2. **Messages for the future.** "Remove unused pre-policy late fee method" tells an investigator that this commit removed code nobody used, so it is unlikely to cause a change in behavior. Compare "fix sonar issue" or "cleanup", which tell them nothing and force them to read the diff. The body answers the question the diff cannot: why.
3. **Committing straight to `main`.** This is trunk-based development without branches. It is safe when commits are small, the build and tests are fast and trusted, CI runs on every push and is fixed immediately when red, unfinished work is behind toggles, and the team has agreed on how review happens (pair programming, or review after merge). Many teams use very short-lived branches with pull requests instead, to get review before merge; the principle of integrating at least daily is the same.

---

## Exercise 6 (Optional) -- A Feature Toggle

### Expected results

`Tests run: 10`, `BUILD SUCCESS`, and a fourth commit on `main`. With `late-fee-grace-period=false`, fees are unchanged; the test with the toggle on shows that a return two days late costs nothing and three days late costs 0.25.

### Checkpoint discussion points

1. **The cost of a long branch.** Two months of other people's changes to merge at the end, including any refactoring of `LoanPolicy`; no CI feedback on how the feature interacts with the rest of the code; and a large, risky merge on the day the policy is approved, which is the day the team least wants a surprise. With the toggle, the work was integrated, reviewed and tested from the first day, and approval is a one-line configuration change.
2. **Making sure the toggle is removed.** Only the comment in `features.properties`, which names an owner and a ticket. That is better than nothing and worse than a reminder that fires. Teams use a removal date checked in CI, a ticket scheduled at creation time, or a feature-flag service that reports flags unchanged for months. The Knight Capital case is the argument for treating toggle removal as part of finishing the feature.

---

## Final Reflection Points

1. **A productive first day.** Typical answers: one-command build, a README that is current, a verification script, versioned editor settings and hooks, a local environment started by `docker compose up`, a small first task with a named buddy, and access granted before day one. The DORA research links these practices to delivery performance; the cost of not having them is paid by every new hire, and by every existing developer each time they set up a new machine.
2. **The first file to add.** Many people pick the build wrapper (the biggest reproducibility gain for one command), `.editorconfig` (zero cost, ends whitespace arguments) or `.gitattributes` (ends line-ending problems for mixed Windows and Unix teams). There is no wrong answer; the reason matters more than the choice.

---

## Source Files

These are the files at the end of Exercise 5. Files that do not change from the setup are listed once. The Maven wrapper files are generated in setup Step 6 and are not listed.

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

### Exercise 6 (optional): `src/main/java/com/example/library/LoanPolicy.java`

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

### Exercise 6 (optional): `src/main/java/com/example/library/FeatureToggles.java`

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

### Exercise 6 (optional): `src/main/java/com/example/library/LibraryConfiguration.java`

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

### Exercise 6 (optional): `src/main/resources/features.properties`

```properties
# Release toggle for the two-day grace period on late fees.
# Owner: circulation team. Ticket: LIB-150. Remove this toggle once the feature is fully rolled out.
late-fee-grace-period=false
```

### Exercise 6 (optional): `src/test/java/com/example/library/LibraryConfigurationTest.java`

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

---

*End of Lab 7 Solution*
