# Week 12 — Tasks & Lab Exercises

## Task 1: Build Docker Image in GitHub Actions
**Objective:** Automate Docker image creation in CI.

1. Add a `Dockerfile` to your repo root
2. Create a workflow that builds the image on every push
3. Use `docker/build-push-action` to build (push=false for now)
4. Add a step to test the image: `docker run --rm my-image echo "works"`

---

## Task 2: Push to Docker Hub from Actions
**Objective:** Publish images automatically.

1. Add `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` to repo secrets
2. Configure `docker/login-action` and `docker/build-push-action`
3. Set `push: true` only when building `main` branch
4. Tag with `latest` and the git SHA

**Verify:** Check Docker Hub for the new image.

---

## Task 3: Push to GHCR
**Objective:** Use GitHub's native container registry.

1. Use `secrets.GITHUB_TOKEN` (no extra secret needed)
2. Push to `ghcr.io/nandha1101/devops-lab/hello-maven:latest`
3. Make the package public: Package Settings → Make public
4. Pull and run: `docker run ghcr.io/nandha1101/devops-lab/hello-maven:latest`

---

## Task 4: Multi-stage Dockerfile
**Objective:** Reduce image size with multi-stage builds.

1. Create a multi-stage Dockerfile (build stage + runtime stage)
2. Build the image in CI
3. Compare image sizes: `docker images | grep hello-maven`
4. Document the size reduction

---

## Task 5: Full End-to-End Pipeline
**Objective:** Implement complete CI/CD.

Create a single workflow that:
1. Runs unit tests
2. Builds Docker image
3. Pushes to GHCR on `main` branch merge
4. Deploys to a staging server

---

## Submission
- [ ] Dockerfile committed (multi-stage preferred)
- [ ] Workflow YAML committed
- [ ] Screenshot of Docker Hub showing published image
- [ ] Screenshot of GHCR package page
- [ ] Screenshot of complete pipeline passing (all green)
