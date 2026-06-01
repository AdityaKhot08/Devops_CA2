# Week 9 — Maven & Docker Integration

## 🎯 Learning Objectives
- Understand how Maven and Docker work together
- Use `dockerfile-maven-plugin` (Spotify) and `jib-maven-plugin` (Google)
- Dockerize a Maven-based Java application
- Push artifacts to Docker Hub and container registries

---

## 📖 Topics Covered

### 1. Why Integrate Maven with Docker?
Without integration, you need two separate steps:
1. `mvn package` → build JAR
2. `docker build` → build image

With Maven-Docker integration, a single `mvn package` or `mvn deploy` handles both.

### 2. dockerfile-maven-plugin (Spotify)

**Project structure:**
```
hello-maven/
├── pom.xml
├── src/
└── src/main/docker/
    └── Dockerfile
```

**Dockerfile:**
```dockerfile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY target/hello-maven-1.0-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**pom.xml plugin:**
```xml
<plugin>
  <groupId>com.spotify</groupId>
  <artifactId>dockerfile-maven-plugin</artifactId>
  <version>1.4.13</version>
  <executions>
    <execution>
      <id>default</id>
      <goals>
        <goal>build</goal>
        <goal>push</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <repository>docker.io/nandha1101/hello-maven</repository>
    <tag>${project.version}</tag>
    <buildArgs>
      <JAR_FILE>target/${project.build.finalName}.jar</JAR_FILE>
    </buildArgs>
  </configuration>
</plugin>
```

**Build & push:**
```bash
mvn package dockerfile:build
mvn dockerfile:push
```

### 3. Jib Plugin (Recommended — No Docker Daemon needed)
```xml
<plugin>
  <groupId>com.google.cloud.tools</groupId>
  <artifactId>jib-maven-plugin</artifactId>
  <version>3.4.0</version>
  <configuration>
    <from>
      <image>eclipse-temurin:17-jre-alpine</image>
    </from>
    <to>
      <image>docker.io/nandha1101/hello-maven</image>
      <tags><tag>${project.version}</tag><tag>latest</tag></tags>
    </to>
    <container>
      <mainClass>com.devopslab.App</mainClass>
      <ports><port>8080</port></ports>
    </container>
  </configuration>
</plugin>
```

**Build to Docker daemon:**
```bash
mvn jib:dockerBuild
```

**Build and push directly to registry:**
```bash
mvn jib:build
```

### 4. Running the Dockerized App
```bash
# Build image
mvn package dockerfile:build

# Run container
docker run -p 8080:8080 nandha1101/hello-maven:1.0-SNAPSHOT

# Check running containers
docker ps

# View logs
docker logs <container-id>
```

### 5. Pushing to Registries

**Docker Hub:**
```bash
docker login
mvn dockerfile:push
# or
docker push nandha1101/hello-maven:latest
```

**GitHub Container Registry (GHCR):**
```bash
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin
docker tag nandha1101/hello-maven ghcr.io/nandha1101/hello-maven:latest
docker push ghcr.io/nandha1101/hello-maven:latest
```

---

## 🖼️ Screenshots

### Jib Build Output
![Jib Build](screenshots/01_jib_build.svg)

### Docker Image Listing
![Docker Images](screenshots/02_docker_images.svg)

### Push to Docker Hub
![Docker Push](screenshots/03_docker_push.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
