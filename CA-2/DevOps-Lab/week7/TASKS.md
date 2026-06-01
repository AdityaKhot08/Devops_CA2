# Week 7 — Tasks & Lab Exercises

## Task 1: Install Maven and Verify Setup
**Objective:** Install Maven and confirm the environment is ready.

**Steps:**
1. Download Apache Maven 3.9.x from https://maven.apache.org/download.cgi
2. Extract and set `MAVEN_HOME` environment variable
3. Add `$MAVEN_HOME/bin` to `PATH`
4. Verify installation:
```bash
mvn --version
java -version
```

**Expected Output:**
```
Apache Maven 3.9.6 (bc0240f3c744dd6b6ec2920b3cd08dcc295161ae)
Maven home: /opt/maven
Java version: 17.0.9, vendor: Eclipse Adoptium
```

**Screenshot:** Take a screenshot of your terminal showing `mvn --version` output.

---

## Task 2: Create Your First Maven Project
**Objective:** Use the Maven archetype to scaffold a Java project.

**Steps:**
```bash
mvn archetype:generate \
  -DgroupId=com.devopslab \
  -DartifactId=hello-maven \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.4 \
  -DinteractiveMode=false
```

**Verify structure:**
```bash
find hello-maven -type f
```

**Deliverable:** Screenshot of the generated directory tree.

---

## Task 3: Run All Build Lifecycle Phases
**Objective:** Execute each phase and observe outputs.

```bash
cd hello-maven
mvn validate    # Should print BUILD SUCCESS
mvn compile     # Check target/classes/
mvn test        # Should run AppTest
mvn package     # Check target/hello-maven-1.0-SNAPSHOT.jar
mvn install     # Check ~/.m2/repository/com/devopslab/
```

**Document:**
- What files are created at each phase?
- Where is the compiled `.class` file stored?
- Where is the installed JAR stored?

---

## Task 4: Explore the POM File
**Objective:** Modify pom.xml and observe changes.

1. Change the Java version to 17 in `<properties>`
2. Add the Apache Commons Lang dependency:
```xml
<dependency>
  <groupId>org.apache.commons</groupId>
  <artifactId>commons-lang3</artifactId>
  <version>3.12.0</version>
</dependency>
```
3. Run `mvn compile` and check if the dependency was downloaded to `~/.m2`

---

## Task 5: Write a Simple Java App and Run Tests
**Objective:** Practice TDD with Maven.

**App.java:**
```java
package com.devopslab;

public class App {
    public static String greet(String name) {
        return "Hello, " + name + "!";
    }
    public static void main(String[] args) {
        System.out.println(greet("DevOps"));
    }
}
```

**AppTest.java:**
```java
package com.devopslab;

import org.junit.Test;
import static org.junit.Assert.*;

public class AppTest {
    @Test
    public void testGreet() {
        assertEquals("Hello, DevOps!", App.greet("DevOps"));
    }
}
```

Run: `mvn test` — verify tests pass.

---

## Submission
- [ ] Screenshot of `mvn --version`
- [ ] Screenshot of generated project structure
- [ ] Screenshot of `mvn package` showing BUILD SUCCESS
- [ ] Screenshot of `mvn test` with test results
- [ ] Modified `pom.xml` file committed to your repo
