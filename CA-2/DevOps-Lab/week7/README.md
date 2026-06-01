# Week 7 — Maven Build Automation: Fundamentals

## 🎯 Learning Objectives
By the end of this week, students will be able to:
- Explain why build tools exist and what problems they solve
- Understand the Project Object Model (POM)
- Navigate Maven's standard directory structure
- Execute Maven build lifecycle phases

---

## 📖 Topics Covered

### 1. Why Build Tools Exist
Manual compilation of large Java projects quickly becomes impractical:
- Multiple source files across packages
- External library (JAR) dependencies
- Repetitive compile → test → package steps
- Inconsistent environments across developers

**Build tools solve:**
- Dependency management (automatic downloads)
- Standardized project layout
- Reproducible builds
- Integration with CI/CD

### 2. Project Object Model (POM)
The `pom.xml` is Maven's core configuration file. It describes the project, its dependencies, plugins, and build instructions.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.devopslab</groupId>
  <artifactId>hello-maven</artifactId>
  <version>1.0-SNAPSHOT</version>
  <packaging>jar</packaging>

  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
  </properties>

  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.13.2</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

### 3. Maven Standard Directory Structure

```
hello-maven/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/devopslab/App.java
    │   └── resources/
    │       └── application.properties
    └── test/
        ├── java/
        │   └── com/devopslab/AppTest.java
        └── resources/
```

### 4. Build Lifecycle Phases

| Phase | Description |
|-------|-------------|
| `validate` | Validates project is correct and all info is available |
| `compile` | Compiles source code |
| `test` | Runs unit tests using a suitable testing framework |
| `package` | Packages compiled code into distributable format (JAR/WAR) |
| `verify` | Runs integration tests and checks quality criteria |
| `install` | Installs package into local `.m2` repository |
| `deploy` | Copies package to remote repository |

**Running phases:**
```bash
mvn validate
mvn compile
mvn test
mvn package
mvn verify
mvn install
mvn deploy
```

> Each phase runs all preceding phases automatically.

---

## 🖼️ Screenshots

### Maven Installation & Version Check
![Maven Version](screenshots/01_maven_version.svg)

### First Project Structure
![Project Structure](screenshots/02_project_structure.svg)

### Build Lifecycle Run
![Build Run](screenshots/03_build_lifecycle.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
