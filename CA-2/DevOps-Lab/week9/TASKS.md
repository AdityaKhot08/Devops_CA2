# Week 9 — Tasks & Lab Exercises

## Task 1: Write a Dockerfile for Your Maven App
**Objective:** Manually Dockerize the hello-maven application.

Create `src/main/docker/Dockerfile`:
```dockerfile
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```bash
mvn package
docker build -t hello-maven:local -f src/main/docker/Dockerfile .
docker run --rm hello-maven:local
```

---

## Task 2: Integrate dockerfile-maven-plugin
**Objective:** Automate Docker build with Maven.

1. Add the Spotify dockerfile-maven-plugin to pom.xml
2. Configure `<repository>` to your Docker Hub username
3. Run: `mvn package dockerfile:build`
4. Verify: `docker images | grep hello-maven`

---

## Task 3: Use Jib Plugin (No Daemon)
**Objective:** Build Docker image without Docker installed.

1. Add `jib-maven-plugin` to pom.xml
2. Run: `mvn jib:dockerBuild`
3. Run the image: `docker run -p 8080:8080 nandha1101/hello-maven`

**Compare:** What's different about Jib vs Dockerfile approach?

---

## Task 4: Push to Docker Hub
**Objective:** Publish your image to a public registry.

```bash
docker login -u nandha1101
mvn dockerfile:push
# Verify at: https://hub.docker.com/r/nandha1101/hello-maven
```

**Deliverable:** Screenshot of the image on Docker Hub website.

---

## Task 5: Push to GHCR
**Objective:** Use GitHub Container Registry.

```bash
# Create PAT with packages:write scope at github.com/settings/tokens
export GITHUB_TOKEN=<your-token>
echo $GITHUB_TOKEN | docker login ghcr.io -u nandha1101 --password-stdin
docker tag hello-maven:latest ghcr.io/nandha1101/hello-maven:latest
docker push ghcr.io/nandha1101/hello-maven:latest
```

**Deliverable:** Screenshot of package visible in your GitHub profile.

---

## Submission
- [ ] Dockerfile committed to repo
- [ ] Screenshot of `docker images` after build
- [ ] Screenshot of successful push to Docker Hub or GHCR
- [ ] Updated `pom.xml` with plugin configuration
