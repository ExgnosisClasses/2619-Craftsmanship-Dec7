# Module VII: Secure by Design and the Software Supply Chain
## Lab 6 -- Securing a Service and Its Supply Chain

> **Version:** December 8, 2026

---

## Overview

In this lab you take a small Java service that works, passes its tests and is not safe to ship, and you make it safe, then make sure it stays that way.

The service builds the messages sent to customers when their order ships or is delivered. It is about a hundred lines of code, but it depends on four libraries you did not write, and one of its configuration files contains an API key. Both problems are common, and neither shows up in a code review of the service's own code.

You will:

- Generate a Software Bill of Materials (SBOM) for the service with **Syft**, and see what you actually ship.
- Scan the SBOM for known vulnerabilities with **Grype**, and decide which findings matter for this service.
- Fix the findings: update two dependencies and replace a third with a few lines of your own code.
- Scan the Git history for secrets with **Gitleaks**, move the key out of the code, and deal with the copy that stays in the history.
- Add the scans to a local gate (a check script and a Git pre-commit hook) and to a GitHub Actions workflow, so new problems are caught automatically.

All three scanners run from Docker images, so there is nothing to install apart from the images.

By the end of this lab you will be able to:

- Produce and read a CycloneDX SBOM, including the transitive dependencies you never declared.
- Interpret a vulnerability scan, and tell a vulnerable version from a reachable vulnerability.
- Choose between updating and replacing a vulnerable dependency.
- Remove a committed secret correctly: rotate it, move it to the environment and record the accepted history finding.
- Build a security gate that is fast where it runs often and thorough where it runs once per change.

You record your observations in a worksheet, `ASSESSMENT.md`. Bring it to the class discussion at the end of the lab.

> **Note:** The API key in this lab is fake. It was made up to look like a real key so that the scanner finds it. Do not use any real key or password anywhere in the lab.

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
| Maven | Apache Maven 3.9.x, running on Java 25 |
| Git | Any recent version |
| Docker | Both a **Client** and a **Server** section. If the Server section shows an error, start Docker Desktop and wait until it says it is running. |

You also need **IntelliJ IDEA**. You do all the work in this lab inside IntelliJ, including running commands in its built-in terminal.

Now download the three scanner images and the vulnerability database. This takes a few minutes the first time, so start it now and read the rest of this section while it runs:

```powershell
docker pull anchore/syft:v1.57.1
docker pull anchore/grype:v0.117.0
docker pull zricethezav/gitleaks:v8.30.1
docker run --rm -v grype-db:/grype-db -e GRYPE_DB_CACHE_DIR=/grype-db anchore/grype:v0.117.0 db update
```

Each `docker pull` ends with a line similar to `Status: Downloaded newer image for anchore/syft:v1.57.1`. The last command downloads Grype's vulnerability database into a Docker volume called `grype-db`, so that later scans do not download it again. It ends with a message that the database was updated.

Confirm that each tool runs:

```powershell
docker run --rm anchore/syft:v1.57.1 version
docker run --rm anchore/grype:v0.117.0 version
docker run --rm zricethezav/gitleaks:v8.30.1 version
```

| Tool | What it does in this lab | Expected output |
|---|---|---|
| Syft | Lists every component of the service and writes the SBOM | Several lines, including `Version: 1.57.1` |
| Grype | Matches the SBOM against databases of known vulnerabilities | Several lines, including `Version: 0.117.0` |
| Gitleaks | Searches files and Git history for secrets | `8.30.1` or `v8.30.1` |

Notice that every image has an exact version tag, never `latest`. A scanner runs with access to your source code, and scanners have themselves been the target of supply-chain attacks: in 2026, attackers published compromised versions of a widely used open-source scanner. A pinned version means you run what you tested, and an upgrade is a change you make on purpose.

---

## Lab Project Setup

**Estimated time:** 7 minutes

### What you are building

```text
order-notifications/                            project folder
  pom.xml                                       build file (Step 2)
  .gitignore                                    keeps build output out of Git (Step 3)
  ASSESSMENT.md                                 your worksheet (Step 3)
  security-check.ps1                            the security gate (Exercise 5)
  .gitleaksignore                               reviewed secret findings (Exercise 4)
  .githooks/pre-commit                          runs the gate before each commit (Exercise 5)
  .github/workflows/security.yml                runs the gate in CI (Exercise 5)
  src/main/java/com/example/notifications/
    NotificationTemplates.java                  loads message templates from YAML (Step 4)
    OrderNotifier.java                          fills in the templates and logs (Step 4)
    NotificationSettings.java                   provider URL and API key (Step 4)
  src/main/resources/
    templates.yml                               the message templates (Step 4)
    notification.properties                     provider settings, including the key (Step 4)
    log4j2.xml                                  logging configuration (Step 4)
  src/test/java/com/example/notifications/
    OrderNotifierTest.java                      (Step 4)
    NotificationSettingsTest.java               (Step 4)
```

If you get stuck at any step, every file is also in `Lab 6 Starter Code.md`.

### Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**. If the Welcome screen is showing, click **New Project** instead.

| Field | Value |
|---|---|
| Generator (left panel) | **Java** |
| Name | `order-notifications` |
| Location | `C:\labs\lab6` |
| Create Git repository | Leave unchecked. You create the repository at the end of setup. |
| Build system | **Maven** |
| JDK | **25** |
| Add sample code | **Uncheck** |
| Advanced Settings > GroupId | `com.example` |
| Advanced Settings > ArtifactId | `order-notifications` |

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
    <artifactId>order-notifications</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <log4j.version>2.14.1</log4j.version>
        <commons-text.version>1.9</commons-text.version>
        <snakeyaml.version>1.33</snakeyaml.version>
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
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-api</artifactId>
            <version>${log4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-core</artifactId>
            <version>${log4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-text</artifactId>
            <version>${commons-text.version}</version>
        </dependency>
        <dependency>
            <groupId>org.yaml</groupId>
            <artifactId>snakeyaml</artifactId>
            <version>${snakeyaml.version}</version>
        </dependency>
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
                <!-- Copies every runtime dependency into target/dependency, so the SBOM lists what the service ships. -->
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-dependency-plugin</artifactId>
                <version>3.8.1</version>
                <executions>
                    <execution>
                        <id>copy-runtime-dependencies</id>
                        <phase>package</phase>
                        <goals>
                            <goal>copy-dependencies</goal>
                        </goals>
                        <configuration>
                            <includeScope>runtime</includeScope>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

The four library versions are old on purpose. They are the versions a team might have picked when the service was first written and never revisited. The `maven-dependency-plugin` copies every library the service needs at run time into `target/dependency` when you build, so the SBOM in Exercise 1 describes what you would actually deploy.

### Step 3 -- Add the files at the project root

In the **Project** tool window (**Alt+1**), right-click the top-level `order-notifications` folder and choose **New > File** for each of these two files.

`.gitignore`:

```text
target/
.idea/
*.iml
sbom.cdx.json
```

The SBOM is ignored because it is a build output: you regenerate it from the code each time, and CI keeps a copy with each build.

`ASSESSMENT.md`:

```markdown
# Lab 6 Assessment Worksheet

## Exercise 1 -- The SBOM

Number of components in the SBOM:

Components you did not declare in `pom.xml`, and which dependency brought each one in:

| Component | Version | Brought in by |
|---|---|---|
| | | |
| | | |

## Exercise 2 -- Known vulnerabilities

| Component | Vulnerability | Severity | Fixed in | Is the vulnerable code reachable from this service? Why? |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |
| | | | | |

Exit code of the scan with `--fail-on high`:

## Exercise 3 -- Fixing the dependencies

| Component | Action (update or replace) | New version, or what replaced it |
|---|---|---|
| | | |
| | | |
| | | |

Findings left after the fix, and why each one is acceptable:

## Exercise 4 -- The exposed secret

Where Gitleaks found the secret (file, line and commit):

Why removing the key in a new commit is not enough:

What you would do to rotate the key in a real system:

## Exercise 5 -- The gate

What the pre-commit hook printed when you tried to commit a secret:

Why the hook checks only secrets, while the full check runs in CI:

## Reflection

1. Which finding would you fix first in a real service, and why?

2. What does the scanner not tell you about these vulnerabilities?

3. What would you need to keep this service clean six months from now?
```

### Step 4 -- Add the service

Right-click `src/main/java`, choose **New > Package** and enter `com.example.notifications`. Create the three classes below in that package. As in the earlier labs, the quickest way is to copy a class, click the package in the Project tool window and press **Ctrl+V**.

`src/main/java/com/example/notifications/NotificationTemplates.java`:

```java
package com.example.notifications;

import java.io.IOException;
import java.io.InputStream;
import java.io.UncheckedIOException;
import java.util.Map;

import org.yaml.snakeyaml.Yaml;

/** Message templates, loaded from templates.yml on the classpath. */
public final class NotificationTemplates {

    private final Map<String, String> templates;

    private NotificationTemplates(Map<String, String> templates) {
        this.templates = Map.copyOf(templates);
    }

    public static NotificationTemplates load() {
        try (InputStream in = NotificationTemplates.class.getResourceAsStream("/templates.yml")) {
            if (in == null) {
                throw new IllegalStateException("templates.yml not found on the classpath");
            }
            Map<String, String> templates = new Yaml().load(in);
            return new NotificationTemplates(templates);
        } catch (IOException e) {
            throw new UncheckedIOException("Cannot read templates.yml", e);
        }
    }

    public String get(String name) {
        String template = templates.get(name);
        if (template == null) {
            throw new IllegalArgumentException("No template named " + name);
        }
        return template;
    }
}
```

`src/main/java/com/example/notifications/OrderNotifier.java`:

```java
package com.example.notifications;

import java.util.Map;

import org.apache.commons.text.StringSubstitutor;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

/** Builds the messages sent to customers when something happens to their order. */
public class OrderNotifier {

    private static final Logger LOG = LogManager.getLogger(OrderNotifier.class);

    private final NotificationTemplates templates;

    public OrderNotifier(NotificationTemplates templates) {
        this.templates = templates;
    }

    /** The message for an order event, such as "shipped" or "delivered". */
    public String message(String event, String orderId, String customer) {
        Map<String, String> values = Map.of("orderId", orderId, "customer", customer);
        String text = new StringSubstitutor(values).replace(templates.get(event));
        LOG.info("Prepared {} notification for order {}", event, orderId);
        return text;
    }
}
```

`src/main/java/com/example/notifications/NotificationSettings.java`:

```java
package com.example.notifications;

import java.io.IOException;
import java.io.InputStream;
import java.io.UncheckedIOException;
import java.util.Properties;

/** Connection settings for the notification provider, read from notification.properties. */
public record NotificationSettings(String apiUrl, String apiKey) {

    public static NotificationSettings load() {
        Properties properties = new Properties();
        try (InputStream in = NotificationSettings.class.getResourceAsStream("/notification.properties")) {
            properties.load(in);
        } catch (IOException e) {
            throw new UncheckedIOException("Cannot read notification.properties", e);
        }
        return new NotificationSettings(
                properties.getProperty("notification.api.url"),
                properties.getProperty("notification.api.key"));
    }
}
```

Right-click `src/main/resources` and choose **New > File** for each of the following three files.

`src/main/resources/templates.yml`:

```yaml
shipped: "Hello ${customer}, your order ${orderId} has shipped."
delivered: "Hello ${customer}, your order ${orderId} has been delivered."
```

`src/main/resources/notification.properties`:

```properties
notification.api.url=https://notify.example.com/v1/messages
notification.api.key=nt_live_7Hq2Xk9Pz4Rw8Ld3Vb6Mc1Jf5Ts0Yg
```

`src/main/resources/log4j2.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
    <Appenders>
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{HH:mm:ss} %-5level %logger{1} - %msg%n"/>
        </Console>
    </Appenders>
    <Loggers>
        <Root level="info">
            <AppenderRef ref="Console"/>
        </Root>
    </Loggers>
</Configuration>
```

Right-click `src/test/java`, create the package `com.example.notifications` and add the two test classes.

`src/test/java/com/example/notifications/OrderNotifierTest.java`:

```java
package com.example.notifications;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import org.junit.jupiter.api.Test;

class OrderNotifierTest {

    private final OrderNotifier notifier = new OrderNotifier(NotificationTemplates.load());

    @Test
    void fillsInTheShippedTemplate() {
        assertEquals("Hello Alice, your order A-100 has shipped.", notifier.message("shipped", "A-100", "Alice"));
    }

    @Test
    void rejectsUnknownEvents() {
        assertThrows(IllegalArgumentException.class, () -> notifier.message("lost", "A-100", "Alice"));
    }
}
```

`src/test/java/com/example/notifications/NotificationSettingsTest.java`:

```java
package com.example.notifications;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;

import org.junit.jupiter.api.Test;

class NotificationSettingsTest {

    @Test
    void loadsTheProviderSettings() {
        NotificationSettings settings = NotificationSettings.load();
        assertEquals("https://notify.example.com/v1/messages", settings.apiUrl());
        assertFalse(settings.apiKey().isBlank());
    }
}
```

### Step 5 -- Build and test

Open the IntelliJ terminal with **Alt+F12** and run:

```powershell
mvn package
```

**Expected result:** `Tests run: 3, Failures: 0, Errors: 0, Skipped: 0` and `BUILD SUCCESS`. The folder `target/dependency` now holds five JAR files.

The service works. Its tests pass, and the code itself is short and readable. Keep that in mind: nothing you are about to find is visible from here.

### Step 6 -- Create the repository

```powershell
git init
git add -A
git commit -m "Order notification service"
```

This commit contains the API key in `notification.properties`. That is the mistake you will clean up in Exercise 4, and it is a realistic one: the key was in a configuration file next to harmless settings, and nothing stopped the commit.

Use the IntelliJ terminal for every command in the rest of the lab.

---

## Exercise 1 -- What Do You Ship? The SBOM

**Estimated time:** 6 minutes

### Context

The module describes dependencies as code you ship but did not review. Before you can judge that code, you need a list of it. An SBOM is that list in a standard format. CycloneDX and SPDX are the two common formats; regulations such as the EU Cyber Resilience Act now expect manufacturers to be able to produce one.

Syft builds an SBOM by inspecting files, not by asking the build tool. Here it reads the JAR files in `target`, which is what you would deploy.

### Task 1.1 -- Generate the SBOM

```powershell
docker run --rm -v "${PWD}:/src" anchore/syft:v1.57.1 scan dir:/src/target -o cyclonedx-json=/src/sbom.cdx.json
```

The `-v` option makes the project folder visible inside the container as `/src`. Syft scans `/src/target` and writes the SBOM back to the project folder.

**Expected result:** Syft prints a short progress summary that reports 6 packages, and the file `sbom.cdx.json` appears in the project folder.

### Task 1.2 -- Read it

Open `sbom.cdx.json` in IntelliJ by double-clicking it in the Project tool window. Syft writes the whole file on one line, so click anywhere in the editor and press **Ctrl+Alt+L** (or choose **Code > Reformat Code**) to indent it. Then scroll through it. Each entry in `components` has a name, a version, a package URL (`purl`) that identifies it exactly, and the file it was found in. Now list just the components:

```powershell
(Get-Content sbom.cdx.json -Raw | ConvertFrom-Json).components |
    Where-Object type -eq 'library' | Sort-Object name | Format-Table name, version
```

**Expected result:**

```text
name                version
----                -------
commons-lang3       3.11
commons-text        1.9
log4j-api           2.14.1
log4j-core          2.14.1
order-notifications 1.0.0
snakeyaml           1.33
```

Compare the list with the `<dependencies>` section of `pom.xml`. One component is not declared anywhere in the POM. Find out where it comes from:

```powershell
mvn dependency:tree
```

**Expected result:** `commons-lang3:3.11` appears indented under `commons-text:1.9`. It is a transitive dependency: you ship it because a library you chose depends on it.

Record the component count and the transitive dependency in `ASSESSMENT.md`.

### Checkpoints

1. The service has one class that uses each library, yet it ships five third-party JAR files. Who reviewed the code in those files before it went into your build?
2. Syft found the components by reading files. Why is an SBOM built from the artifact more trustworthy than one written by hand or taken only from the POM?

---

## Exercise 2 -- Known Vulnerabilities

**Estimated time:** 8 minutes

### Context

A vulnerability scanner compares each component in the SBOM with databases of published vulnerabilities, such as the GitHub Advisory Database and the National Vulnerability Database. It matches on name and version. That is both its strength (it is fast and needs no access to your code) and its limit: it tells you that a vulnerable version is present, not whether the vulnerable code can be reached in your service. Judging that is your job, and it is where the module's material on trust boundaries and insecure deserialization comes in.

### Task 2.1 -- Scan the SBOM

```powershell
docker run --rm -v "${PWD}:/src" -v grype-db:/grype-db -e GRYPE_DB_CACHE_DIR=/grype-db anchore/grype:v0.117.0 sbom:/src/sbom.cdx.json --by-cve
```

The `grype-db` volume is the database you downloaded before the lab. `--by-cve` shows CVE identifiers, which you can look up anywhere, instead of the database's internal identifiers.

**Expected result:** a table of findings. Your output will look similar to the following, but the exact list grows as new vulnerabilities are published, and your version of Grype may show extra columns such as `EPSS` and `RISK`:

```text
NAME           INSTALLED  FIXED IN  TYPE          VULNERABILITY   SEVERITY
log4j-core     2.14.1     2.15.0    java-archive  CVE-2021-44228  Critical
log4j-core     2.14.1     2.16.0    java-archive  CVE-2021-45046  Critical
commons-text   1.9        1.10.0    java-archive  CVE-2022-42889  Critical
snakeyaml      1.33       2.0       java-archive  CVE-2022-1471   High
log4j-core     2.14.1     2.17.1    java-archive  CVE-2021-44832  Medium
commons-lang3  3.11       3.18.0    java-archive  CVE-2025-48924  Medium
...
```

You will see several more rows for `log4j-core`. You may recognize two of these: CVE-2021-44228 is Log4Shell, and CVE-2022-42889 is Text4Shell.

### Task 2.2 -- Decide what matters

For each of the four components with findings, read the short description below and decide whether the vulnerable code is reachable from this service. Look at the service's code to check. Record each decision and your reason in `ASSESSMENT.md`.

| Component | What the vulnerability needs | Where the service uses the library |
|---|---|---|
| `log4j-core` (Log4Shell) | A logged string that contains a lookup such as `${jndi:...}`. Version 2.14.1 evaluates lookups in logged values, including parameters. | `OrderNotifier.message` logs the order ID. |
| `commons-text` (Text4Shell) | A call to `StringSubstitutor.createInterpolator()`, which enables lookups such as `${script:...}`, on text an attacker controls. | `OrderNotifier.message` creates a `StringSubstitutor` from a map. |
| `snakeyaml` (CVE-2022-1471) | `new Yaml().load(...)` on a document an attacker controls. The document can name any Java class, and SnakeYAML 1.x creates it. | `NotificationTemplates.load` parses `templates.yml`. |
| `commons-lang3` | A call to `ClassUtils.getClass` with a very long, attacker-supplied class name. | Not used by the service directly. |

> **Hint:** For each row, ask where the input comes from. The order ID arrives from outside the service, so it crosses a trust boundary. The templates file is part of the service's own JAR.

### Task 2.3 -- Run it as a gate

Run the scan again, this time asking Grype to fail when it finds anything rated high or critical:

```powershell
docker run --rm -v "${PWD}:/src" -v grype-db:/grype-db -e GRYPE_DB_CACHE_DIR=/grype-db anchore/grype:v0.117.0 sbom:/src/sbom.cdx.json --by-cve --fail-on high
$LASTEXITCODE
```

**Expected result:** the same table, followed by an error message saying that vulnerabilities were found at or above the `high` threshold, and an exit code of `1`. A non-zero exit code is what makes a CI step fail. Record it in `ASSESSMENT.md`.

### Checkpoints

1. You probably decided that only one of the four is reachable today. Should you still fix the other three? What would have to change in the code for each one to become reachable?
2. The order ID is a plain string that the service only logs. Why does a logging library need to know about trust boundaries?
3. The severity in the table comes from the vulnerability, not from your service. When would a "Medium" in your service matter more than a "Critical"?

---

## Exercise 3 -- Fixing the Dependencies

**Estimated time:** 10 minutes

### Context

The slide gives two ways to fix a vulnerable dependency: update it to a fixed version, or replace it. Updating is the usual answer. Replacing makes sense when you use a small part of a large library: every dependency is attack surface, and code you do not need cannot hurt you only if you do not ship it.

This service uses all of Log4j and SnakeYAML's parsing, so you update them. It uses `commons-text` to replace two placeholders in a sentence. That is a few lines of code, so you replace it, and its transitive dependency `commons-lang3` goes with it.

### Task 3.1 -- Update Log4j and SnakeYAML, and remove commons-text

Open `pom.xml`, select all of its content and replace it with the following. Then press **Ctrl+Shift+O**.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>order-notifications</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.release>25</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <log4j.version>2.26.1</log4j.version>
        <snakeyaml.version>2.7</snakeyaml.version>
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
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-api</artifactId>
            <version>${log4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-core</artifactId>
            <version>${log4j.version}</version>
        </dependency>
        <dependency>
            <groupId>org.yaml</groupId>
            <artifactId>snakeyaml</artifactId>
            <version>${snakeyaml.version}</version>
        </dependency>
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
                <!-- Copies every runtime dependency into target/dependency, so the SBOM lists what the service ships. -->
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-dependency-plugin</artifactId>
                <version>3.8.1</version>
                <executions>
                    <execution>
                        <id>copy-runtime-dependencies</id>
                        <phase>package</phase>
                        <goals>
                            <goal>copy-dependencies</goal>
                        </goals>
                        <configuration>
                            <includeScope>runtime</includeScope>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

Three things changed in the `<properties>` and `<dependencies>` sections: `log4j.version` is now `2.26.1`, `snakeyaml.version` is now `2.7`, and the `commons-text` property and dependency are gone. Log4j 2.26.1 is the current release; it is newer than the fix for Log4Shell because later releases fixed later vulnerabilities, and you want all of those fixes, not just the famous one.

`OrderNotifier.java` no longer compiles, because it imports `StringSubstitutor`. Confirm it in the terminal:

```powershell
mvn clean
mvn compile
```

`mvn clean` deletes the `target` folder, so the compile starts from nothing and cannot use classes left over from an earlier build.

**Expected result:** `BUILD FAILURE`, with errors in `OrderNotifier.java` that include `package org.apache.commons.text does not exist` and `cannot find symbol` for `StringSubstitutor`. This is the compiler showing you every place the service depended on the library you removed. Here there is only one, and you fix it in the next task.

### Task 3.2 -- Replace StringSubstitutor

Replace the content of `src/main/java/com/example/notifications/OrderNotifier.java` with:

```java
package com.example.notifications;

import java.util.Map;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

/** Builds the messages sent to customers when something happens to their order. */
public class OrderNotifier {

    private static final Logger LOG = LogManager.getLogger(OrderNotifier.class);

    /** A placeholder such as ${orderId}. Only letters, digits and underscores are allowed in the name. */
    private static final Pattern PLACEHOLDER = Pattern.compile("\\$\\{(\\w+)}");

    private final NotificationTemplates templates;

    public OrderNotifier(NotificationTemplates templates) {
        this.templates = templates;
    }

    /** The message for an order event, such as "shipped" or "delivered". */
    public String message(String event, String orderId, String customer) {
        Map<String, String> values = Map.of("orderId", orderId, "customer", customer);
        String text = fill(templates.get(event), values);
        LOG.info("Prepared {} notification for order {}", event, orderId);
        return text;
    }

    /**
     * Replaces each placeholder with its value in a single pass. Values are inserted as plain text:
     * a value that itself looks like a placeholder is not expanded again.
     */
    static String fill(String template, Map<String, String> values) {
        return PLACEHOLDER.matcher(template)
                .replaceAll(match -> Matcher.quoteReplacement(values.getOrDefault(match.group(1), match.group())));
    }
}
```

The `fill` method does one thing: it finds each `${name}` and replaces it with the value from the map, in one pass. A value is inserted as plain text and never examined again, so a customer who calls themselves `${orderId}` gets exactly that name in the message. That is the property that `StringSubstitutor`'s optional lookups broke. `Matcher.quoteReplacement` keeps a `$` or `\` in a value from being read as part of the replacement syntax.

Add tests for those properties. Replace the content of `src/test/java/com/example/notifications/OrderNotifierTest.java` with:

```java
package com.example.notifications;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

import java.util.Map;

import org.junit.jupiter.api.Test;

class OrderNotifierTest {

    private final OrderNotifier notifier = new OrderNotifier(NotificationTemplates.load());

    @Test
    void fillsInTheShippedTemplate() {
        assertEquals("Hello Alice, your order A-100 has shipped.", notifier.message("shipped", "A-100", "Alice"));
    }

    @Test
    void rejectsUnknownEvents() {
        assertThrows(IllegalArgumentException.class, () -> notifier.message("lost", "A-100", "Alice"));
    }

    @Test
    void insertsValuesAsPlainText() {
        assertEquals("Hello ${orderId}, your order A-100 has shipped.",
                notifier.message("shipped", "A-100", "${orderId}"));
    }

    @Test
    void leavesUnknownPlaceholdersAlone() {
        assertEquals("Total: ${total}", OrderNotifier.fill("Total: ${total}", Map.of()));
    }

    @Test
    void handlesDollarSignsAndBackslashesInValues() {
        assertEquals("Paid $5 \\ thanks", OrderNotifier.fill("Paid ${amount} thanks", Map.of("amount", "$5 \\")));
    }
}
```

Run the tests:

```powershell
mvn test
```

**Expected result:** `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0` and `BUILD SUCCESS`.

`NotificationTemplates.java` needs no change. SnakeYAML 2.0 changed the default so that `new Yaml().load(...)` no longer creates arbitrary Java classes, which fixes CVE-2022-1471 without a code change.

### Task 3.3 -- Scan again

Build from a clean `target` folder, regenerate the SBOM and scan it:

```powershell
mvn clean package
docker run --rm -v "${PWD}:/src" anchore/syft:v1.57.1 scan dir:/src/target -o cyclonedx-json=/src/sbom.cdx.json
docker run --rm -v "${PWD}:/src" -v grype-db:/grype-db -e GRYPE_DB_CACHE_DIR=/grype-db anchore/grype:v0.117.0 sbom:/src/sbom.cdx.json --by-cve --fail-on high
$LASTEXITCODE
```

The `clean` matters. The dependency plugin copies JAR files into `target/dependency` but never deletes the ones that are already there, so without it the old Log4j, Commons Text and SnakeYAML files stay next to the new ones. Syft scans whatever is in the folder, and Grype would report the old versions as if you still shipped them. A scan is only as accurate as the build output it reads, which is why CI always builds from a fresh checkout.

**Expected result:** Syft reports 4 packages, Grype reports `No vulnerabilities found`, and the exit code is `0`. If a vulnerability has been published for one of the new versions since this lab was written, Grype lists it: record it in `ASSESSMENT.md`, with the version that fixes it if there is one.

Fill in the Exercise 3 table in `ASSESSMENT.md`, then commit:

```powershell
git add -A
git commit -m "fix(deps): update log4j and snakeyaml, replace commons-text"
```

### Checkpoints

1. The fix removed two components from the SBOM. What else did removing `commons-text` save you, apart from these findings?
2. Your `fill` method is now code you own and must maintain. When is writing your own replacement the wrong choice? Where would you draw the line?
3. Grype reports nothing today. Will it still report nothing next month, with no change to your code? What does that tell you about when the scan has to run?

---

## Exercise 4 -- The Secret in the History

**Estimated time:** 12 minutes

### Context

The module's secrets hygiene rules are: keep credentials out of code, know which ones you have, give them an expiry, and be able to rotate them. A key in a committed file breaks the first rule, and Git makes it worse: every clone of the repository has a copy of every commit, forever. Once a secret has been pushed, you must assume someone has it.

Gitleaks searches files and Git history for things that look like secrets, using patterns for known key formats and a measure of randomness (entropy) for generic ones.

### Task 4.1 -- Scan the history

```powershell
docker run --rm -v "${PWD}:/repo" -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory -e GIT_CONFIG_VALUE_0=* zricethezav/gitleaks:v8.30.1 git /repo --redact --verbose
$LASTEXITCODE
```

The three `GIT_CONFIG` variables tell Git inside the container to trust the mounted folder, which it would otherwise refuse because the folder appears to belong to a different user. `git /repo` scans every commit in the repository. `--redact` hides the secret in the output, which matters because scanner output often ends up in CI logs that many people can read.

**Expected result:** one finding, similar to this (your commit hash, author and date differ), then a warning that leaks were found, and an exit code of `1`:

```text
Finding:     notification.api.key=REDACTED
Secret:      REDACTED
RuleID:      generic-api-key
Entropy:     ...
File:        src/main/resources/notification.properties
Line:        2
Commit:      3f1c9e2...
...
Fingerprint: 3f1c9e2...:src/main/resources/notification.properties:generic-api-key:2
```

Record the file, line and commit in `ASSESSMENT.md`.

### Task 4.2 -- Move the key to the environment

A secret should be supplied by the environment the service runs in, not packaged inside it. The service will read the key from the environment variable `NOTIFICATION_API_KEY`, and refuse to start without it. Failing fast with a clear message is better than starting and failing later on the first notification.

Replace the content of `src/main/resources/notification.properties` with:

```properties
notification.api.url=https://notify.example.com/v1/messages
```

Replace the content of `src/main/java/com/example/notifications/NotificationSettings.java` with:

```java
package com.example.notifications;

import java.io.IOException;
import java.io.InputStream;
import java.io.UncheckedIOException;
import java.util.Map;
import java.util.Properties;

/**
 * Connection settings for the notification provider. The URL is configuration and lives in
 * notification.properties. The API key is a secret and comes from the environment.
 */
public record NotificationSettings(String apiUrl, String apiKey) {

    static final String API_KEY_VARIABLE = "NOTIFICATION_API_KEY";

    public static NotificationSettings load() {
        return load(System.getenv());
    }

    static NotificationSettings load(Map<String, String> environment) {
        String apiKey = environment.get(API_KEY_VARIABLE);
        if (apiKey == null || apiKey.isBlank()) {
            throw new IllegalStateException("Set the " + API_KEY_VARIABLE + " environment variable");
        }
        return new NotificationSettings(readProperties().getProperty("notification.api.url"), apiKey);
    }

    private static Properties readProperties() {
        Properties properties = new Properties();
        try (InputStream in = NotificationSettings.class.getResourceAsStream("/notification.properties")) {
            properties.load(in);
        } catch (IOException e) {
            throw new UncheckedIOException("Cannot read notification.properties", e);
        }
        return properties;
    }

    /** Keeps the key out of logs and stack traces if the settings object is ever printed. */
    @Override
    public String toString() {
        return "NotificationSettings[apiUrl=" + apiUrl + ", apiKey=****]";
    }
}
```

The package-private `load(Map)` method lets the tests supply an environment without changing real environment variables, which Java cannot do. The `toString` override keeps the key out of logs: a record prints all of its fields by default.

Replace the content of `src/test/java/com/example/notifications/NotificationSettingsTest.java` with:

```java
package com.example.notifications;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.Map;

import org.junit.jupiter.api.Test;

class NotificationSettingsTest {

    @Test
    void readsTheKeyFromTheEnvironment() {
        NotificationSettings settings = NotificationSettings.load(Map.of("NOTIFICATION_API_KEY", "test-key"));
        assertEquals("https://notify.example.com/v1/messages", settings.apiUrl());
        assertEquals("test-key", settings.apiKey());
    }

    @Test
    void failsFastWhenTheKeyIsMissing() {
        IllegalStateException e = assertThrows(IllegalStateException.class, () -> NotificationSettings.load(Map.of()));
        assertTrue(e.getMessage().contains("NOTIFICATION_API_KEY"));
    }

    @Test
    void neverPrintsTheKey() {
        NotificationSettings settings = NotificationSettings.load(Map.of("NOTIFICATION_API_KEY", "test-key"));
        assertFalse(settings.toString().contains("test-key"));
    }
}
```

Run the tests, then commit:

```powershell
mvn test
git add -A
git commit -m "fix: read the notification API key from the environment"
```

**Expected result:** `Tests run: 8, Failures: 0, Errors: 0, Skipped: 0`, then the commit.

To run the service locally, a developer would set the variable in the terminal, for example `$env:NOTIFICATION_API_KEY = "..."`, or in the IntelliJ run configuration. Neither is stored in the repository.

### Task 4.3 -- Scan again

Run the scan from Task 4.1 again.

**Expected result:** the same finding, with the same commit, and an exit code of `1`.

Your new commit removed the key from the current files, but the first commit still contains it. Anyone who clones the repository can run `git show` on that commit and read the key. Write in `ASSESSMENT.md` why removing the key is not enough.

### Task 4.4 -- Rotate, then record the finding

The only real fix for an exposed secret is to make it worthless: revoke it at the provider and issue a new one. In a real system you would do this first, before any clean-up in Git, because the clean-up does not reach copies that already exist. The new key then goes straight into the environment or a secrets manager, never into a file.

The key in this lab is fake, so there is nothing to revoke. Write in `ASSESSMENT.md` the steps you would follow for a real key.

After rotation, the old key in the history is harmless, but the scanner still reports it, and a check that always fails is a check that people learn to ignore. Gitleaks lets you record a finding you have reviewed in a `.gitleaksignore` file at the root of the repository, one fingerprint per line.

Right-click the `order-notifications` folder, choose **New > File** and name it `.gitleaksignore`. Paste the following, then replace the last line with the `Fingerprint` value from your own Gitleaks output and fill in the date:

```text
# Findings reviewed and accepted. One fingerprint per line, copied from the Gitleaks report.
# The key below was committed by mistake in the first commit. It was revoked and replaced
# on <date> (ticket or note: <reference>). The replacement is read from NOTIFICATION_API_KEY.
<commit>:src/main/resources/notification.properties:generic-api-key:2
```

The fingerprint identifies this one finding in this one commit. If the same key appeared in another commit or file, Gitleaks would still report it. The comment records why the finding is accepted, so the next person who reads the file does not have to guess.

Run the scan from Task 4.1 again.

**Expected result:** a message that no leaks were found, and an exit code of `0`.

Commit the file:

```powershell
git add .gitleaksignore
git commit -m "chore: record the rotated notification key as reviewed"
```

### Checkpoints

1. Another option is to rewrite the history to remove the key, for example with `git filter-repo`. What does that fix, and what does it not fix? When would you do it anyway?
2. The `.gitleaksignore` file is committed and visible to everyone. Is that a problem? What would you check in a code review of a change to this file?
3. The module lists inventory and expiry as part of secrets hygiene. How would you know, a year from now, that this key exists, who uses it and when it should next be rotated?

---

## Exercise 5 -- Keeping It Clean: The Gate

**Estimated time:** 12 minutes

### Context

You fixed today's findings by hand. The module's point is that a craftsman makes the right thing automatic, so the same problems cannot come back unnoticed. You will put the scans in two places:

- A **Git pre-commit hook** runs on your machine before every commit. It must be fast, or people bypass it, so it checks only the staged changes for secrets. A secret is the one problem that must be stopped before it enters the history, because afterwards it can only be rotated.
- A **GitHub Actions workflow** runs on every push. It can afford the full check: build, SBOM, vulnerability scan and a scan of the whole history.

Both use the same pinned tool versions, and a single script, `security-check.ps1`, lets you run the full check locally exactly as CI does.

### Task 5.1 -- The check script

Right-click the `order-notifications` folder, choose **New > File**, name it `security-check.ps1` and paste:

```powershell
# Security gate for the order notification service.
#   .\security-check.ps1             full check: build, SBOM, dependency scan, secrets in all history
#   .\security-check.ps1 -PreCommit  fast check: secrets in the staged changes only (used by the Git hook)
# The tool versions are pinned. Change them on purpose, in a commit of their own, never by pulling "latest".
param([switch]$PreCommit)

$Syft     = 'anchore/syft:v1.57.1'
$Grype    = 'anchore/grype:v0.117.0'
$Gitleaks = 'zricethezav/gitleaks:v8.30.1'

# The repository is mounted into the container, where Git sees a different owner. This tells Git to trust it.
$TrustRepo = @('-e', 'GIT_CONFIG_COUNT=1', '-e', 'GIT_CONFIG_KEY_0=safe.directory', '-e', 'GIT_CONFIG_VALUE_0=*')

function Invoke-Check([string]$Name, [scriptblock]$Command) {
    Write-Host "== $Name" -ForegroundColor Cyan
    & $Command
    if ($LASTEXITCODE -ne 0) {
        Write-Host "FAILED: $Name" -ForegroundColor Red
        exit 1
    }
}

if ($PreCommit) {
    Invoke-Check 'Secrets in staged changes' {
        docker run --rm -v "${PWD}:/repo" @TrustRepo $Gitleaks git /repo --pre-commit --staged --redact --verbose
    }
    exit 0
}

Invoke-Check 'Build' {
    mvn --quiet clean package
}
Invoke-Check 'SBOM' {
    docker run --rm -v "${PWD}:/src" $Syft scan dir:/src/target -o cyclonedx-json=/src/sbom.cdx.json
}
Invoke-Check 'Known vulnerabilities (high or critical fail the check)' {
    docker run --rm -v "${PWD}:/src" -v grype-db:/grype-db -e GRYPE_DB_CACHE_DIR=/grype-db $Grype sbom:/src/sbom.cdx.json --by-cve --fail-on high
}
Invoke-Check 'Secrets in the whole Git history' {
    docker run --rm -v "${PWD}:/repo" @TrustRepo $Gitleaks git /repo --redact --verbose
}
Write-Host 'All security checks passed.' -ForegroundColor Green
```

IntelliJ may offer to install a PowerShell plugin. It is not needed for this lab.

The script runs `mvn clean package`, for the reason you saw in Task 3.3: it must scan only what the current POM produces.

Run the full check:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\security-check.ps1
```

**Expected result:** the four checks run in order, each starting with a `==` heading, and the script ends with `All security checks passed.`

### Task 5.2 -- Prove that it catches a vulnerable dependency

A check you have never seen fail is a check you cannot trust. Open `pom.xml`, change `snakeyaml.version` back to `1.33`, save, and run the check again:

```powershell
.\security-check.ps1
```

**Expected result:** the dependency check lists CVE-2022-1471 for `snakeyaml`, and the script ends with `FAILED: Known vulnerabilities (high or critical fail the check)`.

Change `snakeyaml.version` back to `2.7` and save.

### Task 5.3 -- The pre-commit hook

Git looks for hooks in `.git/hooks`, which is not part of the repository. To share a hook with your team, put it in a folder that is committed and tell Git to use that folder. Run:

```powershell
New-Item -ItemType Directory -Force .githooks | Out-Null
[IO.File]::WriteAllText("$PWD\.githooks\pre-commit", "#!/bin/sh`nexec powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./security-check.ps1 -PreCommit`n")
git config core.hooksPath .githooks
```

The hook is created from the terminal rather than in the editor because Git runs it with a Unix shell, which needs Unix line endings. The hook does nothing but call the script in its fast mode, so the rules live in one place.

Each developer runs the `git config` command once per clone. A hook is a convenience for the developer, not an enforcement point: anyone can skip it with `git commit --no-verify`. That is why CI runs the full check as well.

### Task 5.4 -- Prove that it catches a secret

Right-click `src/main/resources`, choose **New > File**, name it `backup.properties` and paste:

```properties
backup.api.token=bk_live_4Rt8Wq2Zx7Mn5Lp9Hs3Df6Gj1Ka0Vc
```

Stage and try to commit it:

```powershell
git add src/main/resources/backup.properties
git commit -m "Add backup settings"
```

**Expected result:** the hook prints `== Secrets in staged changes`, a Gitleaks finding for `backup.properties`, and `FAILED: Secrets in staged changes`. There is no commit: `git log --oneline -1` still shows your previous commit. Record what the hook printed in `ASSESSMENT.md`.

Remove the file:

```powershell
git restore --staged src/main/resources/backup.properties
Remove-Item src/main/resources/backup.properties
```

### Task 5.5 -- The CI workflow

Right-click the `order-notifications` folder and choose **New > Directory**. Enter `.github/workflows`. Right-click the new `workflows` folder, choose **New > File**, name it `security.yml` and paste:

```yaml
name: security

on:
  push:
  pull_request:

# The workflow only reads the repository. A compromised step cannot push code or change releases.
permissions:
  contents: read

jobs:
  scan:
    runs-on: ubuntu-latest
    env:
      SYFT: anchore/syft:v1.57.1
      GRYPE: anchore/grype:v0.117.0
      GITLEAKS: zricethezav/gitleaks:v8.30.1
    steps:
      - name: Check out the full history
        uses: actions/checkout@v5
        with:
          fetch-depth: 0   # Gitleaks needs every commit, not just the latest one

      - name: Set up Java
        uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '25'
          cache: maven

      - name: Build and test
        run: mvn --batch-mode package

      - name: Generate the SBOM
        run: docker run --rm -v "$PWD:/src" "$SYFT" scan dir:/src/target -o cyclonedx-json=/src/sbom.cdx.json

      - name: Scan dependencies for known vulnerabilities
        run: docker run --rm -v "$PWD:/src" "$GRYPE" sbom:/src/sbom.cdx.json --by-cve --fail-on high

      - name: Scan the history for secrets
        run: >
          docker run --rm -v "$PWD:/repo"
          -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory -e GIT_CONFIG_VALUE_0='*'
          "$GITLEAKS" git /repo --redact --verbose

      - name: Keep the SBOM with the build
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: sbom
          path: sbom.cdx.json
```

Read it against the module's supply-chain advice:

- `permissions: contents: read` gives the workflow's token the least privilege it needs. A compromised step in this job cannot push code, create releases or change settings.
- `fetch-depth: 0` checks out the full history. The default is the latest commit only, and Gitleaks would then miss secrets in older commits.
- The tool images are pinned, as in the script. The actions are pinned to a major version; for stronger protection, teams pin actions to a full commit hash, because a version tag can be moved to different code.
- The SBOM is uploaded with every build, so you can answer "which builds contain library X, version Y?" the next time a Log4Shell happens.

Commit the gate:

```powershell
git add -A
git commit -m "ci: add the security gate and the pre-commit hook"
```

**Expected result:** the hook runs first and prints `== Secrets in staged changes` with no findings, then the commit completes.

If you have a GitHub account, you can push the repository to a new private repository on GitHub and watch the workflow run under the **Actions** tab. This is optional; the workflow runs the same commands you ran locally.

### Checkpoints

1. The hook checks only secrets, and only in the staged changes. Why not run the full check before every commit?
2. The vulnerability scan in CI can fail on a commit that changed nothing but a comment. Is that a bug in the gate or a feature? How would your team handle it?
3. What in this gate would you change before relying on it in a real project?

---

## Summary and Reflection

You took a working service with vulnerable dependencies and a committed secret, fixed both, and built a gate so that the same problems are caught before they reach anyone else.

| Exercise | Topic | Key Insight |
|---|---|---|
| 1 -- The SBOM | SBOMs, transitive dependencies | You ship more code than you chose; the SBOM is how you find out what. |
| 2 -- Known vulnerabilities | Dependency scanning, trust boundaries | A scanner finds vulnerable versions; deciding what is reachable takes knowledge of your code. |
| 3 -- Fixing the dependencies | Update or replace | Update by default; replace when you use a small part of a large library. |
| 4 -- The secret | Secrets hygiene, rotation | A committed secret is fixed by rotation; the history clean-up is secondary. |
| 5 -- The gate | Shift left, least-privilege CI, pinning | Fast checks where they run often, full checks once per change, the same pinned tools in both. |

### Final Reflection Questions

1. Which of today's problems would a careful code review of the service's own code have found?
2. An AI coding agent adds a dependency to this service while implementing a feature. What in your gate would catch a package that does not exist, or one that was published last week by someone you have never heard of? What would not?

---

*End of Lab 6*
