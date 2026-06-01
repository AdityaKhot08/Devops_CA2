# Week 8 — Tasks & Lab Exercises

## Task 1: Explore Dependency Tree
**Objective:** Visualize and analyze transitive dependencies.

```bash
cd hello-maven
# Add Spring Web dependency to pom.xml
mvn dependency:tree
mvn dependency:tree -Dverbose | grep "omitted for conflict"
```

**Questions to answer:**
- How many transitive dependencies does Spring Web pull in?
- Are there any version conflicts? How does Maven resolve them?

---

## Task 2: Test Dependency Scopes
**Objective:** Understand how scope affects the classpath.

Add these to your `pom.xml` and verify behavior:
```xml
<!-- Test scope - only available during testing -->
<dependency>
  <groupId>org.junit.jupiter</groupId>
  <artifactId>junit-jupiter</artifactId>
  <version>5.10.0</version>
  <scope>test</scope>
</dependency>

<!-- Runtime scope - JDBC driver not needed at compile time -->
<dependency>
  <groupId>com.h2database</groupId>
  <artifactId>h2</artifactId>
  <version>2.2.224</version>
  <scope>runtime</scope>
</dependency>
```

Try using an H2 class in `main()` — does it compile? Run? Explain why.

---

## Task 3: Configure Surefire Plugin
**Objective:** Generate test reports with Surefire.

1. Add Surefire plugin to pom.xml
2. Write at least 3 unit tests
3. Run: `mvn test`
4. Open `target/surefire-reports/*.txt`

**Deliverable:** Screenshot of test report showing all tests passing.

---

## Task 4: Create an Uber JAR with Shade Plugin
**Objective:** Package a self-contained executable JAR.

1. Add Shade plugin with `mainClass` configuration
2. Run `mvn package`
3. Note the two JARs in `target/`:
   - `hello-maven-1.0-SNAPSHOT.jar` (original)
   - `hello-maven-1.0-SNAPSHOT-shaded.jar` (uber jar)
4. Run: `java -jar target/hello-maven-1.0-SNAPSHOT-shaded.jar`

**Compare sizes:** `ls -lh target/*.jar`

---

## Task 5: Set Up Maven Wrapper
**Objective:** Make project portable without requiring Maven installation.

```bash
mvn wrapper:wrapper -Dmaven=3.9.6
git add .mvn/ mvnw mvnw.cmd
git commit -m "Add Maven wrapper"
./mvnw clean package
```

**Deliverable:** Run `./mvnw --version` and screenshot the output showing the wrapper version.

---

## Task 6: Multi-Module Project (Bonus)
**Objective:** Create a parent POM with two child modules.

```
devops-multi/
├── pom.xml           (parent, packaging=pom)
├── core/
│   ├── pom.xml
│   └── src/
└── web/
    ├── pom.xml
    └── src/
```

Run from parent: `mvn clean package` — observe both modules being built.

---

## Submission
- [ ] Screenshot of `mvn dependency:tree` output
- [ ] Screenshot of `mvn test` with Surefire report
- [ ] `ls -lh target/` showing uber JAR
- [ ] Screenshot of `./mvnw --version`
- [ ] Final `pom.xml` committed to repo
