# Week 12 — GitHub Actions: Docker CI/CD Integration

## 🎯 Learning Objectives
- Build Docker images in GitHub Actions CI pipelines
- Push images to Docker Hub and GHCR
- Deploy containerized apps using Actions
- Implement full end-to-end CI/CD with containers

---

## 📖 Topics Covered

### 1. Complete Docker CI/CD Workflow

```yaml
name: Docker CI/CD

on:
  push:
    branches: [main]
    tags: ['v*']

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      
      - name: Cache Maven
        uses: actions/cache@v4
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
      
      - name: Build JAR
        run: mvn -B clean package -DskipTests
      
      - name: Run unit tests
        run: mvn -B test

  docker-publish:
    runs-on: ubuntu-latest
    needs: build-test
    permissions:
      contents: read
      packages: write
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Maven build
        run: mvn -B clean package -DskipTests
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      
      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: |
            nandha1101/hello-maven
            ghcr.io/${{ github.repository }}
          tags: |
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-
            type=raw,value=latest,enable=${{ github.ref == 'refs/heads/main' }}
      
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64
```

### 2. Dockerfile Best Practices (Multi-stage)

```dockerfile
# Stage 1: Build
FROM maven:3.9.6-eclipse-temurin-17 AS builder
WORKDIR /build
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src/ src/
RUN mvn package -DskipTests

# Stage 2: Runtime
FROM eclipse-temurin:17-jre-alpine AS runtime
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget -q --spider http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 3. Pushing to GitHub Container Registry (GHCR)

```yaml
- name: Push to GHCR
  run: |
    echo ${{ secrets.GITHUB_TOKEN }} | \
      docker login ghcr.io -u ${{ github.actor }} --password-stdin
    docker tag hello-maven:latest \
      ghcr.io/nandha1101/devops-lab/hello-maven:latest
    docker push ghcr.io/nandha1101/devops-lab/hello-maven:latest
```

### 4. Deployment After Docker Push

```yaml
  deploy:
    needs: docker-publish
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://app.devopslab.example.com
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.PROD_HOST }}
          username: deploy
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            docker pull ghcr.io/nandha1101/devops-lab/hello-maven:latest
            docker stop hello-maven || true
            docker rm hello-maven || true
            docker run -d --name hello-maven \
              -p 8080:8080 \
              --restart unless-stopped \
              ghcr.io/nandha1101/devops-lab/hello-maven:latest
```

---

## 🖼️ Screenshots

### Docker Build & Push in CI
![Docker Build CI](screenshots/01_docker_build_ci.svg)

### GHCR Package Published
![GHCR Package](screenshots/02_ghcr_package.svg)

### Full Pipeline Success
![Full Pipeline](screenshots/03_full_pipeline.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
