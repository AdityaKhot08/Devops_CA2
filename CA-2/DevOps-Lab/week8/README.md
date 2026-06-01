# Week 8 — Maven Advanced: Dependencies, Plugins & Maven Wrapper

## 🎯 Learning Objectives
- Understand Parent POM and multi-module projects
- Master dependency scopes and transitive dependencies
- Resolve version conflicts using `dependencyManagement`
- Configure and use Maven plugins (Compiler, Surefire, Shade)
- Use Maven Wrapper (`mvnw`) for reproducible builds

---

## 📖 Topics Covered

### 1. Parent POM
A parent POM centralizes common configuration across multiple Maven modules.

```xml
<!-- Parent pom.xml -->
<project>
  <groupId>com.devopslab</groupId>
  <artifactId>devops-parent</artifactId>
  <version>1.0</version>
  <packaging>pom</packaging>

  <modules>
    <module>app-core</module>
    <module>app-web</module>
  </modules>

  <dependencyManagement>
    <dependencies>
      <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-dependencies</artifactId>
        <version>3.2.0</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
    </dependencies>
  </dependencyManagement>
</project>
```

### 2. Dependency Scopes

| Scope | Classpath | Description |
|-------|-----------|-------------|
| `compile` (default) | compile + runtime + test | Available everywhere |
| `provided` | compile + test | Provided by JDK/container (e.g., Servlet API) |
| `runtime` | runtime + test | Not needed for compile (e.g., JDBC drivers) |
| `test` | test only | JUnit, Mockito, etc. |
| `system` | compile + test | Explicit local path — avoid |
| `import` | N/A | BOM import in `dependencyManagement` |

### 3. Transitive Dependencies
Maven automatically pulls in dependencies of your dependencies.

```bash
# Visualize dependency tree
mvn dependency:tree

# Resolve conflicts
mvn dependency:tree -Dverbose
```

**Conflict resolution with `dependencyManagement`:**
```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>commons-logging</groupId>
      <artifactId>commons-logging</artifactId>
      <version>1.2</version>  <!-- Forced version -->
    </dependency>
  </dependencies>
</dependencyManagement>
```

### 4. Maven Plugins

#### Compiler Plugin
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <version>3.11.0</version>
  <configuration>
    <source>17</source>
    <target>17</target>
    <compilerArgs>
      <arg>-Xlint:all</arg>
    </compilerArgs>
  </configuration>
</plugin>
```

#### Surefire Plugin (Unit Testing)
```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-surefire-plugin</artifactId>
  <version>3.1.2</version>
  <configuration>
    <includes>
      <include>**/*Test.java</include>
    </includes>
    <reportsDirectory>${project.build.directory}/surefire-reports</reportsDirectory>
  </configuration>
</plugin>
```

#### Shade Plugin (Uber/Fat JAR)
Packages the app and all its dependencies into a single executable JAR.

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-shade-plugin</artifactId>
  <version>3.5.1</version>
  <executions>
    <execution>
      <phase>package</phase>
      <goals><goal>shade</goal></goals>
      <configuration>
        <transformers>
          <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
            <mainClass>com.devopslab.App</mainClass>
          </transformer>
        </transformers>
      </configuration>
    </execution>
  </executions>
</plugin>
```

Run: `java -jar target/hello-maven-1.0-SNAPSHOT-shaded.jar`

### 5. Maven Wrapper (mvnw)
Bundles a specific Maven version with the project — no global Maven install needed.

```bash
# Generate wrapper (requires Maven installed once)
mvn wrapper:wrapper -Dmaven=3.9.6

# Use the wrapper
./mvnw clean package     # Linux/Mac
mvnw.cmd clean package   # Windows
```

**Files generated:**
```
.mvn/
└── wrapper/
    ├── maven-wrapper.jar
    └── maven-wrapper.properties
mvnw
mvnw.cmd
```

---

## 🖼️ Screenshots

### Dependency Tree Output
![Dependency Tree](screenshots/01_dependency_tree.svg)

### Shade Plugin — Fat JAR Build
![Shade Plugin](screenshots/02_shade_plugin.svg)

### Maven Wrapper Setup
![Maven Wrapper](screenshots/03_mvnw.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
