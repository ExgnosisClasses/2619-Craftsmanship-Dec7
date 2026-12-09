# Module VIII: The Code Base, Tools and Delivery
## Lab 7 -- A Reproducible Workspace

> **Version:** December 8, 2026

---

## Overview

In this lab you play two roles. First you are the developer who sets up a small team repository. Then you are the new team member who clones it on their first day and has to become productive with nothing but the repository and a JDK.

The project is a small library loans service: it records which books are on loan, when they are due and what a late return costs. The code is not the point. The point is everything around it: the Maven wrapper, the README, the editor settings, the verification script, the pre-commit hook, the SonarQube configuration and the commit history.

You will:

- Set up the team repository, including the files that make it reproducible, and publish it to a shared location.
- Clone it as a new team member and build it with the Maven wrapper, with no other setup.
- Run the verification script and fix what it reports until every check is green.
- Turn on format on save, install the pre-commit hook, and watch the hook refuse a badly formatted commit.
- Run SonarQube, review the quality gate and fix one finding.
- Commit the fix as an atomic commit with a meaningful message, separate from an unrelated change in the same file.
- Optionally, merge an unfinished feature to `main` behind a feature toggle.

By the end of this lab you will be able to:

- Explain which files make a repository reproducible, and what each one protects against.
- Use a build wrapper so that the repository, not each developer's machine, decides the tool versions.
- Combine editor settings, a pre-commit hook and the build so that a rule is enforced in every place a change can come from.
- Read a SonarQube quality gate and explain why gates apply to new code.
- Split work into atomic commits with `git add -p`, and write commit messages for the developer who reads them two years from now.

You record your observations in a worksheet, `ASSESSMENT.md`. Bring it to the class discussion at the end of the lab.

---

## Before You Start

Open a PowerShell window and confirm the command-line tools:

```powershell
java -version
mvn -v
git --version
docker version
```

| Tool | Expected |
|---|---|
| Java JDK | Version 25 |
| Maven | Apache Maven 3.9.x. You use it once, to create the Maven wrapper. After that, the wrapper replaces it. |
| Git | Version 2.28 or later (for `git init -b`) |
| Docker | Both a **Client** and a **Server** section. If the Server section shows an error, start Docker Desktop and wait until it says it is running. |

You also need **IntelliJ IDEA**. You do all the work in this lab inside IntelliJ, including running commands in its built-in terminal.

SonarQube is a large image. Start the download now so it is ready for Exercise 4:

```powershell
docker pull sonarqube:26.11.0.134175-community
```

**Expected result:** the download ends with `Status: Downloaded newer image for sonarqube:26.11.0.134175-community`.

---

## Lab Project Setup -- The Team Repository

**Estimated time:** 12 minutes

In this part you are the developer who creates the repository for the team. Everything you add here is something the new team member will rely on in the exercises.

### What you are building

```text
C:\labs\lab7\
  lead\library-loans\                           your working copy as the team lead (this setup)
  team\library-loans.git                        the shared repository, standing in for a server (Step 8)
  newcomer\library-loans\                       the new team member's clone (Exercise 1)
```

The repository contains:

```text
library-loans/
  pom.xml                                       build file, including formatting and SonarQube (Step 2)
  .gitignore                                    keeps build output out of Git (Step 3)
  .gitattributes                                line endings per file type (Step 3)
  .editorconfig                                 editor settings for everyone (Step 3)
  README.md                                     how to build, test and work in the project (Step 3)
  compose.yaml                                  a local SonarQube server (Step 3)
  verify.ps1                                    checks that a workspace is ready (Step 3)
  ASSESSMENT.md                                 your worksheet (Step 3)
  .githooks/pre-commit                          the shared pre-commit hook (Step 4)
  mvnw, mvnw.cmd, .mvn/wrapper/                 the Maven wrapper, generated (Step 6)
  src/main/java/com/example/library/
    Loan.java                                   a book on loan (Step 5)
    LoanPolicy.java                             due dates and late fees (Step 5)
    LoanService.java                            checking books out and in (Step 5)
  src/test/java/com/example/library/
    TestClock.java                              a controllable clock for tests (Step 5)
    LoanPolicyTest.java                         (Step 5)
    LoanServiceTest.java                        (Step 5)
```

If you get stuck at any step, every file is also in `Lab 7 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `library-loans` |
| Location | `C:\labs\lab7\lead` |
| Create Git repository | Leave unchecked. You create the repository in Step 7. |
| Build system | **Maven** |
| JDK | **25** |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `library-loans` |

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

Two plugins are new compared with earlier labs. **Spotless** checks formatting as part of every build: `mvn verify` fails if a Java file has trailing spaces or does not end with a newline. The rules are deliberately small, and they match what IntelliJ does when it formats a file, so the editor and the build never disagree. The **SonarQube scanner** is declared with an exact version so that every developer and every CI run uses the same one; its server address and project key are properties, and the access token is deliberately not here.

### Step 3 -- Add the files at the project root

In the **Project** tool window (**Alt+1**), right-click the top-level `library-loans` folder and choose **New > File** for each of the following files.

`.gitignore`:

```text
target/
.idea/
*.iml
```

`.gitattributes`:

```text
# Let Git choose line endings for text files on each machine...
* text=auto

# ...except where the file is run by a Unix shell or by cmd.exe, which each need their own.
mvnw text eol=lf
.githooks/* text eol=lf
*.cmd text eol=crlf
```

Windows uses CRLF line endings and Unix uses LF. Git can convert between them, but some files must have one particular kind, whatever machine they are checked out on. The hook in `.githooks` and the `mvnw` script are run by a Unix shell, which fails on CRLF; `mvnw.cmd` is run by `cmd.exe`. This file records those rules in the repository, so every clone gets them. (In Lab 6 you created the hook from the terminal to avoid this problem. This is the permanent fix.)

`.editorconfig`:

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

EditorConfig is a standard format that IntelliJ, VS Code and most other editors read. It puts the basic editor settings in the repository instead of in each developer's IDE preferences.

`README.md`:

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

Read the README as you paste it. In Exercise 1 you will rely on it as a new team member, so it must answer the questions they would otherwise ask a colleague: what do I need, how do I build, how do I test, what are the rules here.

`compose.yaml`:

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

`verify.ps1`:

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

The script turns the README's "what you need" list into checks that a new team member can run, each with the fix when it fails. IntelliJ may offer to install a PowerShell plugin; it is not needed for this lab.

`ASSESSMENT.md`:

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

### Step 4 -- Add the pre-commit hook

Right-click the `library-loans` folder, choose **New > Directory** and enter `.githooks`. Right-click `.githooks`, choose **New > File**, enter `pre-commit` and paste:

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

Git for Windows runs hooks with its own Unix shell, so the hook is a shell script. On Windows it calls `mvnw.cmd`; on macOS or Linux it calls `mvnw`. The hook is in a normal folder, so it is versioned and shared like any other file. Each developer turns it on once per clone, as the README says.

### Step 5 -- Add the code and the tests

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

`src/main/java/com/example/library/LoanService.java`:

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

The code has a few problems on purpose, of the kind that collect in any code base over time. SonarQube will find them in Exercise 4. Leave them as they are.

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

### Step 6 -- Generate the Maven wrapper

Open the IntelliJ terminal with **Alt+F12** and run:

```powershell
mvn org.apache.maven.plugins:maven-wrapper-plugin:3.3.4:wrapper "-Dmaven=3.9.16"
```

**Expected result:** `BUILD SUCCESS`, and three new items in the project folder: `mvnw`, `mvnw.cmd` and `.mvn\wrapper\maven-wrapper.properties`. Open the properties file. The `distributionUrl` line names Maven 3.9.16: that is the version every developer and CI run will use, whatever is installed on their machine. To upgrade Maven for the whole team, you change this line in a commit.

The quotes around `-Dmaven=3.9.16` stop PowerShell from splitting the argument at the dots.

### Step 7 -- Create the repository

```powershell
git init -b main
git add -A
git commit -m "Create the library loans project"
```

Git may warn that CRLF will be replaced by LF in some files. That is `.gitattributes` at work: the repository stores those files with LF, whatever your editor wrote.

### Step 8 -- Publish it for the team

A team shares a repository on a server such as GitHub. Here a bare repository in another folder stands in for the server. A bare repository has no working files, only the history, which is what a server keeps.

```powershell
git clone --bare . ..\..\team\library-loans.git
```

**Expected result:** `Cloning into bare repository '..\..\team\library-loans.git'...` and `done.`

Close the project with **File > Close Project**. Your work as the team lead is done.

---

## Exercise 1 -- Day One: Clone and Build

**Estimated time:** 5 minutes

### Context

The slide's test for a well-run code base is that a new developer can contribute within days, not months. The first hour decides a lot of that. A repository that needs a wiki page, three installers and a colleague's help to build is paying that cost on every new hire, every new laptop and every CI agent.

From now on you are the new team member. You have a JDK, Git and IntelliJ. You have never seen this project.

### Task 1.1 -- Clone

Open a PowerShell window (outside IntelliJ) and run:

```powershell
git clone C:\labs\lab7\team\library-loans.git C:\labs\lab7\newcomer\library-loans
```

**Expected result:** `Cloning into 'C:\labs\lab7\newcomer\library-loans'...` and `done.`

In IntelliJ, choose **File > Open**, select the folder `C:\labs\lab7\newcomer\library-loans` and click **OK**. If IntelliJ asks whether to trust the project, choose **Trust Project**. Open `README.md` and read it.

### Task 1.2 -- Build with the wrapper

Open the IntelliJ terminal and compare the two Maven versions:

```powershell
mvn -v
.\mvnw.cmd --version
```

**Expected result:** `mvn -v` shows whatever Maven is installed on the VM. The wrapper prints a short download message the first time, then `Apache Maven 3.9.16`. Record both in `ASSESSMENT.md`.

Now build exactly as the README says:

```powershell
.\mvnw.cmd verify
```

**Expected result:** `Tests run: 8, Failures: 0, Errors: 0, Skipped: 0`, a Spotless check with no violations, and `BUILD SUCCESS`. The test output also includes one line, `Late fee for B-1: 1.00`, printed by the code itself; SonarQube will have something to say about that.

You built the project with one command and no setup. The JDK was the only thing you needed from the machine.

### Checkpoints

1. The VM has Maven installed, and the wrapper used a different version. Which one is right, and who decided?
2. What did the README tell you that you would otherwise have had to ask someone? What is still missing from it?

---

## Exercise 2 -- The Verification Script

**Estimated time:** 5 minutes

### Context

A README tells you what to do; a verification script checks that you did it. When a new team member says "it does not work on my machine", the script turns the conversation from guessing into a list of checks with fixes. It also documents the workspace in a form that cannot drift out of date without someone noticing.

### Task 2.1 -- Run it

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\verify.ps1
```

**Expected result:** four checks pass, and one fails:

```text
[PASS] Java 25 is on the PATH
[PASS] The Maven wrapper runs the pinned Maven version
[PASS] The build, the tests and the formatting check pass
[FAIL] The Git hooks are installed
       Fix: Run: git config core.hooksPath .githooks
1 check(s) failed.
```

The Docker check also passes if Docker Desktop is running. Record the first-run results in `ASSESSMENT.md`.

### Task 2.2 -- Fix it and run it again

Apply the fix the script gave you, which is also the first step in the README, then run the script again:

```powershell
git config core.hooksPath .githooks
.\verify.ps1
```

**Expected result:** five `[PASS]` lines and `All checks passed. The workspace is ready.`

The hook was in the repository from the start, but Git does not run hooks from a clone until you tell it to. That is a deliberate safety feature: cloning a repository must never run code on your machine. It also means a hook is a convenience that each developer opts into, not something the team can enforce. Enforcement belongs in the build and in CI.

### Checkpoints

1. What else could this script check in a real project? Think of the questions new team members ask in their first week.
2. The script and the README overlap. Why keep both?

---

## Exercise 3 -- Formatting: Editor, Hook and Build

**Estimated time:** 8 minutes

### Context

The slide says tools amplify good habits, and that formatting rules should be automatic rather than argued about in code review. A rule is only reliable when it is enforced everywhere a change can come from. In this repository the formatting rules live in three places that agree with each other:

| Where | What it does | When it runs |
|---|---|---|
| `.editorconfig` and format on save | Fixes the file as you work | Every save, in IntelliJ only |
| `.githooks/pre-commit` | Refuses a commit with formatting errors | Every commit, if the hook is installed |
| Spotless in `pom.xml` | Fails the build | Every `mvnw verify`, including CI |

### Task 3.1 -- Turn on format on save

In IntelliJ, open **File > Settings > Tools > Actions on Save**. Check **Reformat code**. Next to it, set the scope to **Changed lines** if IntelliJ offers the choice. Click **OK**.

Reformatting only the lines you changed keeps your commits free of unrelated whitespace changes in lines you never touched. Those changes make reviews harder and fill `git blame` with noise, which is the problem the Module IV `.git-blame-ignore-revs` file works around.

Try it. Open `LoanPolicy.java`, delete the spaces in front of `return borrowedOn.plusDays(LOAN_DAYS);` so that the line starts at the left margin, and press **Ctrl+S**.

**Expected result:** IntelliJ indents the line again as soon as you save. Run `git status`: the file is not listed as changed, because the saved file is identical to the committed one. Record what happened in `ASSESSMENT.md`.

### Task 3.2 -- Commit a change that breaks the rules

Not every change goes through your editor. Scripts, code generators, merges and other editors all write files too. Simulate one: add a line containing only spaces to the end of `LoanPolicy.java`, from the terminal instead of the editor:

```powershell
Add-Content src\main\java\com\example\library\LoanPolicy.java "    "
git add src\main\java\com\example\library\LoanPolicy.java
git commit -m "Update loan policy"
```

**Expected result:** the hook prints `pre-commit: checking formatting`, then a Spotless error similar to:

```text
[ERROR] Failed to execute goal com.diffplug.spotless:spotless-maven-plugin:3.12.0:check (default-cli) on project library-loans:
The following files had format violations:
    src\main\java\com\example\library\LoanPolicy.java
...
Run 'mvn spotless:apply' to fix these violations.
```

There is no commit: `git log --oneline -1` still shows `Create the library loans project`. Record the hook's message in `ASSESSMENT.md`.

### Task 3.3 -- Let the tool fix it

```powershell
.\mvnw.cmd spotless:apply
git add src\main\java\com\example\library\LoanPolicy.java
git status
```

**Expected result:** `spotless:apply` removes the line of spaces, and `git status` reports `nothing to commit, working tree clean`. The file is back to its committed state, so there is nothing left to commit.

### Checkpoints

1. The hook checks formatting only, and runs in a few seconds. Why not run the tests in the hook too?
2. The hook checks the files in your working folder, not exactly what you staged. When could that give the wrong answer? Why is that acceptable for a hook but not for CI?
3. These formatting rules are deliberately minimal. A full formatter such as google-java-format or palantir-java-format decides every line break. What would the team gain, and what would it cost each developer?

---

## Exercise 4 -- SonarQube and the Quality Gate

**Estimated time:** 15 minutes

### Context

Static analysis finds likely bugs, dead code and maintainability problems cheaply and consistently. SonarQube adds a dashboard that tracks them over time and a quality gate: an automated pass or fail decision that a change must pass before it moves on. The slide's key advice is to set gates on new code, so standards rise without blocking all work on old problems, and to fix the code to pass a gate rather than lower the gate.

### Task 4.1 -- Start SonarQube

```powershell
docker compose up -d
```

**Expected result:** a line ending in `Started` for the `sonarqube` container.

SonarQube takes one to two minutes to start. Open http://localhost:9000 in a browser and refresh until you see the login page.

Log in with user `admin` and password `admin`. SonarQube asks you to choose a new password at once. Use `Lab7-Sonar-2026!` (or any password that meets the rules shown) and note it.

### Task 4.2 -- Choose the quality profile

A quality profile is the set of rules SonarQube applies to a language. SonarQube ships three built-in profiles for each language:

| Profile | What it checks |
|---|---|
| Sonar way core (the default) | Security rules, the more severe reliability rules, and only the most severe maintainability rules |
| Sonar way extended | Adds less severe reliability and maintainability rules |
| Sonar way comprehensive | All recommended security, reliability and maintainability rules |

This project's README says the team uses **Sonar way comprehensive** for Java. With the default core profile, the dead code, TODO and logging problems in this project would not be reported at all.

Click **Quality Profiles** in the top menu. In the **Java** section, find **Sonar way comprehensive**, click the menu button (three dots) at the end of its row and choose **Set as Default**.

**Expected result:** the **DEFAULT** label moves to **Sonar way comprehensive** in the Java section.

Setting the default is a server-wide choice, which is fine on your own lab server. On a shared server you would instead assign the profile to the project under **Project Settings > Quality Profiles**, so other teams keep their own choice.

### Task 4.3 -- Create a token and analyze the project

A token lets the scanner send results without your password. Click your avatar (top right) and choose **My Account > Security**. Under **Generate Tokens**, enter the name `lab7`, choose the type **Global Analysis Token**, leave the expiry at 30 days and click **Generate**. Copy the token: SonarQube shows it only once.

In the IntelliJ terminal, put the token in an environment variable for this terminal session, then run the analysis as the README describes:

```powershell
$env:SONAR_TOKEN = "paste-your-token-here"
.\mvnw.cmd verify sonar:sonar
```

**Expected result:** the build and tests run as before. Among the scanner's messages you should see `Quality profile for java: Sonar way comprehensive`. If it says `Sonar way core`, go back to Task 4.2. The scanner then reports `ANALYSIS SUCCESSFUL, you can find the results at: http://localhost:9000/dashboard?id=library-loans` and the build ends with `BUILD SUCCESS`.

The token is in the environment, not in the POM or a file, for the reason you saw in Lab 6: anything committed is shared with everyone who ever clones the repository. It expires in 30 days, so a forgotten token does not stay valid for years.

### Task 4.4 -- Review the quality gate

Open the link from the scanner output. The project overview shows the quality gate status and two views of the code: **New Code** and **Overall Code**.

**Expected result:** the quality gate shows **Passed**, and the **New Code** view says there is no new code to analyze yet.

The gate passed even though the project has issues. That is by design: the default gate, called "Sonar way", applies its conditions to new code only. On the first analysis everything is existing code, so the gate has nothing to judge. From now on, every change will be judged against the gate while the existing issues stay visible in **Overall Code**. Record the gate status and the reason in `ASSESSMENT.md`.

### Task 4.5 -- Review the issues

Click the **Issues** tab. At the top of the issue list, select **All** instead of the default **Assigned to you**: nobody has been assigned these issues yet, so the default view is empty. If a **New code** filter is selected on the left, clear it too: on a first analysis there is no new code, so that filter also hides everything. You should see at least these five:

| Issue | File | Rule |
|---|---|---|
| Remove this unused private "oldLateFee" method | `LoanService.java` | Dead code |
| Remove this unused import "java.util.List" | `LoanService.java` | Dead code |
| Replace this use of System.out by a logger | `LoanService.java` | Logging |
| Complete the task associated to this TODO comment | `LoanService.java` | TODO debt |
| This block of commented-out lines of code should be removed | `LoanPolicy.java` | Dead code |

Click an issue to see the rule's explanation and the exact line. For each issue, decide whether you would fix it now, later or never, and record your reasons in `ASSESSMENT.md`.

### Task 4.6 -- Fix one finding

Fix the unused method. Open `src/main/java/com/example/library/LoanService.java` and delete the whole `oldLateFee` method at the end of the class, from `private BigDecimal oldLateFee` to its closing brace, and the blank line before it. Save the file.

Code, if you are stuck: after the change, the end of `LoanService.java` reads:

```java
    public int activeLoanCount() {
        return activeLoans.size();
    }
}
```

Dead code is not harmless. Nothing calls this method today, but someone reading the class has to work out that it is unused, and someone may call it by mistake tomorrow. The slide's Knight Capital case shows how badly retired code can behave when it runs again. Version control keeps the method in the history if anyone ever needs it.

Run the analysis again:

```powershell
.\mvnw.cmd verify sonar:sonar
```

**Expected result:** `ANALYSIS SUCCESSFUL`. In SonarQube, refresh the **Issues** tab: the unused method issue is gone, and the total is one lower. Record the counts in `ASSESSMENT.md`.

Do not commit yet. You will commit this change in Exercise 5.

### Checkpoints

1. The gate passed with five issues in the code. Is that a weakness in the gate, or the point of it?
2. SonarQube's default profile would not have reported any of these five issues. Who should choose the profile for a project, and what are the risks of a profile that is too strict or too lenient?
3. Which of the five issues would you never fix? What would you do in SonarQube so that it stops reporting it, and who should be allowed to do that?
4. The slide warns against turning dashboard numbers into targets for individuals. What would go wrong if developers were rated on their SonarQube issue count?

---

## Exercise 5 -- An Atomic Commit

**Estimated time:** 8 minutes

### Context

The slide describes version control as the memory of the code base, and an atomic commit as one logical change, complete and working on its own. A commit that mixes unrelated changes is harder to review, harder to revert and useless to `git bisect`. Real work is rarely that tidy: while fixing one thing, you notice another in the same file. `git add -p` lets you stage part of a file, so each change still gets its own commit.

### Task 5.1 -- Make a second, unrelated change

The README's working agreements say every TODO needs a ticket reference and a reason. The TODO in `LoanService.java` has neither. In `src/main/java/com/example/library/LoanService.java`, replace the line:

```java
    // TODO renewals
```

with:

```java
    // TODO(LIB-142): Add renewals once the renewal policy is agreed.
```

Save the file. You now have two unrelated changes in one file: the deleted method and the improved TODO.

```powershell
git diff
```

**Expected result:** two separate hunks, each starting with `@@`: one replaces the TODO line, the other removes the method.

### Task 5.2 -- Stage only the first logical change

```powershell
git add -p src\main\java\com\example\library\LoanService.java
```

Git shows each hunk and asks `Stage this hunk [y,n,q,a,d,s,e,?]?`. The exact list of letters may differ.

1. The first hunk is the TODO change. Type `n` and press **Enter** to leave it unstaged.
2. The second hunk is the removed method. Type `y` and press **Enter** to stage it.

Check what you are about to commit:

```powershell
git diff --staged
```

**Expected result:** only the removed method. `git diff` without `--staged` shows only the TODO change.

### Task 5.3 -- Commit with a meaningful message

Each `-m` adds a paragraph: the first is the subject line, the second is the body.

```powershell
git commit -m "Remove unused pre-policy late fee method" -m "SonarQube rule S1144 reported it as unused. Nothing has called it since the current fee policy replaced it, and dead code can be reactivated by mistake."
```

**Expected result:** the hook prints `pre-commit: checking formatting` and passes, then the commit completes with `1 file changed, 5 deletions(-)`.

The subject is in the imperative mood and under 50 characters, so it reads well in `git log --oneline`. The body says why, which the diff cannot show. Now commit the second change:

```powershell
git add src\main\java\com\example\library\LoanService.java
git commit -m "Link the renewals TODO to ticket LIB-142" -m "The README requires a ticket reference and a reason on every TODO, so the work can be found and planned."
```

### Task 5.4 -- Review and share

```powershell
git log --oneline
.\mvnw.cmd verify
git push
```

**Expected result:** three commits, newest first; `BUILD SUCCESS` with 8 tests; and the push ends with a line similar to `abc1234..def5678  main -> main`.

Running the full build before pushing is the README's rule. The hook only checked formatting; `verify` confirms that the commits build and pass their tests before anyone else receives them.

Fill in the Exercise 5 table in `ASSESSMENT.md`.

### Checkpoints

1. Imagine the TODO change had broken the build. With two commits, what could you do that you could not do with one?
2. Look at the subject of your first commit in `git log --oneline`. Would a developer investigating a problem two years from now know whether to look at it?
3. You committed directly to `main`. What would have to be true of this team for that to be safe?

---

## Exercise 6 (Optional) -- A Feature Toggle

**Estimated time:** 10 minutes

### Context

Trunk-based development keeps everyone on `main` and integrates at least daily. Unfinished features cannot wait on a long-lived branch, so they are merged behind a feature toggle: the code is on `main`, but it is switched off. The slide's advice is to give each toggle an owner and a removal date, and to keep toggle checks at the edges rather than scattered through business logic.

The library plans a two-day grace period: a book returned up to two days late costs nothing. The policy is not approved yet, so the code must be merged but switched off.

### Task 6.1 -- Add the grace period to the policy

Replace the content of `src/main/java/com/example/library/LoanPolicy.java` with:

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

The policy takes the number of grace days as a constructor parameter. It does not know that a toggle exists. The commented-out `GRACE_DAYS` line, which someone left behind for exactly this feature, is gone.

### Task 6.2 -- Add the toggle at the edge

Create these two classes in `src/main/java/com/example/library`.

`src/main/java/com/example/library/FeatureToggles.java`:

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

`src/main/java/com/example/library/LibraryConfiguration.java`:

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

Right-click `src/main`, choose **New > Directory** and enter `resources` if the folder does not exist. Then create `src/main/resources/features.properties`:

```properties
# Release toggle for the two-day grace period on late fees.
# Owner: circulation team. Ticket: LIB-150. Remove this toggle once the feature is fully rolled out.
late-fee-grace-period=false
```

The toggle is read in one place, `LibraryConfiguration`, which builds the policy the application uses. When the feature is approved, someone sets the toggle to `true`. When it is fully rolled out, the comment tells them to delete the toggle and the `if` statement, leaving `new LoanPolicy(GRACE_DAYS)`.

### Task 6.3 -- Test both states

Every toggle doubles the number of paths through the code, so both states need tests. Create `src/test/java/com/example/library/LibraryConfigurationTest.java`:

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

Run the build and commit:

```powershell
.\mvnw.cmd verify
git add src
git commit -m "Add late fee grace period behind a release toggle" -m "The two-day grace period is not approved yet. The toggle late-fee-grace-period keeps it off until it is. Ticket LIB-150."
git push
```

**Expected result:** `Tests run: 10, Failures: 0, Errors: 0, Skipped: 0`, `BUILD SUCCESS`, then the commit and the push.

The unfinished feature is on `main`, integrated and tested, and no member pays a different fee.

### Checkpoints

1. What would it have cost to keep this work on a branch until the policy was approved, if the approval took two months?
2. The slide says old toggles are dead code with a switch attached. What in this repository makes sure this toggle is removed?

---

## Summary and Reflection

You set up a repository that a new developer can clone and build with one command, then proved it by being that developer. Every rule you met was written down in the repository and enforced by a tool.

| Exercise | Topic | Key Insight |
|---|---|---|
| Setup | Project layout, root files | The files around the code decide how easy the code is to work on. |
| 1 -- Clone and build | Build wrappers, README | The repository, not the machine, decides the tool versions. |
| 2 -- Verification script | Reproducible workspaces | A script that checks the setup turns "works on my machine" into a list of fixes. |
| 3 -- Formatting | Editor settings, hooks, build checks | A rule is reliable when the editor, the hook and the build all enforce the same thing. |
| 4 -- SonarQube | Static analysis, quality gates | Gates on new code raise standards without blocking work on old problems. |
| 5 -- Atomic commits | Version control as a craft tool | One logical change per commit, with the why in the message, is history worth reading. |
| 6 -- Feature toggle | Trunk-based development | Unfinished work can be merged daily when it is switched off, tested in both states and owned. |

### Final Reflection Questions

1. What would make a new team member productive on their first day in a code base you work on today?
2. Which file from this repository would you add to your own projects first, and why?

---

*End of Lab 7*
