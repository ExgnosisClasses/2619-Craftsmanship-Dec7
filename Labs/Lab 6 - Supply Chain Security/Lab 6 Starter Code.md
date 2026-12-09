# Lab 6 -- Securing a Service and Its Supply Chain
## Starter Code

> **Course:** Clean Code: Software Craftsmanship
> **Module:** VII. Secure by Design and the Software Supply Chain
> **Version:** December 8, 2026

This file is a backup of every file you create in the lab, in the order you create them. Use it if a copy and paste from the lab instructions goes wrong, or if you need to start an exercise from a known state. The lab instructions explain each step; this file only lists the content.

---

## Project Structure

```text
order-notifications/
  pom.xml                                       Setup Step 2, replaced in Exercise 3
  .gitignore                                    Setup Step 3
  ASSESSMENT.md                                 Setup Step 3
  .gitleaksignore                               Exercise 4
  security-check.ps1                            Exercise 5
  .githooks/pre-commit                          Exercise 5
  .github/workflows/security.yml                Exercise 5
  src/main/java/com/example/notifications/
    NotificationTemplates.java                  Setup Step 4
    OrderNotifier.java                          Setup Step 4, replaced in Exercise 3
    NotificationSettings.java                   Setup Step 4, replaced in Exercise 4
  src/main/resources/
    templates.yml                               Setup Step 4
    notification.properties                     Setup Step 4, replaced in Exercise 4
    log4j2.xml                                  Setup Step 4
  src/test/java/com/example/notifications/
    OrderNotifierTest.java                      Setup Step 4, replaced in Exercise 3
    NotificationSettingsTest.java               Setup Step 4, replaced in Exercise 4
```

---

## Setup Step 1 -- Create a Maven project

In IntelliJ, choose **File > New > Project**, with the generator **Java**, name `order-notifications`, location `C:\labs\lab6`, build system **Maven**, JDK **25**, **Add sample code** unchecked, GroupId `com.example` and ArtifactId `order-notifications`. Delete `Main.java` if IntelliJ created it.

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

---

## Setup Step 3 -- Files at the project root

### `.gitignore`

```text
target/
.idea/
*.iml
sbom.cdx.json
```

### `ASSESSMENT.md`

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

---

## Setup Step 4 -- The service

### `src/main/java/com/example/notifications/NotificationTemplates.java`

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

### `src/main/java/com/example/notifications/OrderNotifier.java`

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

### `src/main/java/com/example/notifications/NotificationSettings.java`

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

### `src/main/resources/templates.yml`

```yaml
shipped: "Hello ${customer}, your order ${orderId} has shipped."
delivered: "Hello ${customer}, your order ${orderId} has been delivered."
```

### `src/main/resources/notification.properties`

```properties
notification.api.url=https://notify.example.com/v1/messages
notification.api.key=nt_live_7Hq2Xk9Pz4Rw8Ld3Vb6Mc1Jf5Ts0Yg
```

### `src/main/resources/log4j2.xml`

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

### `src/test/java/com/example/notifications/OrderNotifierTest.java`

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

### `src/test/java/com/example/notifications/NotificationSettingsTest.java`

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

---

## Setup Steps 5 and 6 -- Build, test and create the repository

```powershell
mvn package
git init
git add -A
git commit -m "Order notification service"
```

---

## Exercise 3 -- The fixed dependencies

### `pom.xml`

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

### `src/main/java/com/example/notifications/OrderNotifier.java`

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

### `src/test/java/com/example/notifications/OrderNotifierTest.java`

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

---

## Exercise 4 -- The key in the environment

### `src/main/resources/notification.properties`

```properties
notification.api.url=https://notify.example.com/v1/messages
```

### `src/main/java/com/example/notifications/NotificationSettings.java`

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

### `src/test/java/com/example/notifications/NotificationSettingsTest.java`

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

### `.gitleaksignore`

Replace the last line with the `Fingerprint` value from your own Gitleaks output, and fill in the date.

```text
# Findings reviewed and accepted. One fingerprint per line, copied from the Gitleaks report.
# The key below was committed by mistake in the first commit. It was revoked and replaced
# on <date> (ticket or note: <reference>). The replacement is read from NOTIFICATION_API_KEY.
<commit>:src/main/resources/notification.properties:generic-api-key:2
```

---

## Exercise 5 -- The gate

### `security-check.ps1`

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

### `.githooks/pre-commit`

Create the hook from the terminal, so that it has Unix line endings:

```powershell
New-Item -ItemType Directory -Force .githooks | Out-Null
[IO.File]::WriteAllText("$PWD\.githooks\pre-commit", "#!/bin/sh`nexec powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./security-check.ps1 -PreCommit`n")
git config core.hooksPath .githooks
```

The resulting file:

```sh
#!/bin/sh
exec powershell.exe -NoProfile -ExecutionPolicy Bypass -File ./security-check.ps1 -PreCommit
```

### `src/main/resources/backup.properties` (Task 5.4 only; delete it afterwards)

```properties
backup.api.token=bk_live_4Rt8Wq2Zx7Mn5Lp9Hs3Df6Gj1Ka0Vc
```

### `.github/workflows/security.yml`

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

---

## Scanner commands

Run these from the project folder in the IntelliJ terminal. Syft writes `sbom.cdx.json` on one line; to read it, open it in IntelliJ, click in the editor and press **Ctrl+Alt+L** to indent it.

```powershell
# SBOM
docker run --rm -v "${PWD}:/src" anchore/syft:v1.57.1 scan dir:/src/target -o cyclonedx-json=/src/sbom.cdx.json

# Known vulnerabilities (add --fail-on high to use it as a gate)
docker run --rm -v "${PWD}:/src" -v grype-db:/grype-db -e GRYPE_DB_CACHE_DIR=/grype-db anchore/grype:v0.117.0 sbom:/src/sbom.cdx.json --by-cve

# Secrets in the whole Git history
docker run --rm -v "${PWD}:/repo" -e GIT_CONFIG_COUNT=1 -e GIT_CONFIG_KEY_0=safe.directory -e GIT_CONFIG_VALUE_0=* zricethezav/gitleaks:v8.30.1 git /repo --redact --verbose
```

---

*End of Lab 6 Starter Code*
