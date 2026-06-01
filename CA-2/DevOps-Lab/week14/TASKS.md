# Week 14 — Tasks & Lab Exercises

## Task 1: Install Docker Pipeline Plugin
**Objective:** Enable Docker support in Jenkins.

1. Manage Jenkins → Plugins → Available → search "Docker Pipeline"
2. Install "Docker Pipeline" and "Docker" plugins
3. Restart Jenkins
4. Verify: New Pipeline job → check `docker.build()` works

---

## Task 2: Build and Push Docker Image from Jenkins
**Objective:** Automate Docker image creation.

1. Add `dockerhub-credentials` in Jenkins (Manage Jenkins → Credentials)
2. Update your Jenkinsfile with the Docker Build & Push stages
3. Run pipeline — verify image appears on Docker Hub

---

## Task 3: Configure pollSCM Trigger
**Objective:** Auto-trigger builds on code changes.

1. Add `triggers { pollSCM('H/5 * * * *') }` to Jenkinsfile
2. Push a commit
3. Wait up to 5 minutes — Jenkins should auto-start a build
4. Check Polling Log: job → Git Polling Log

---

## Task 4: Configure GitHub Webhook
**Objective:** Instant build trigger on push.

1. In GitHub: Settings → Webhooks → Add webhook
   - URL: `http://<your-jenkins-ip>:8080/github-webhook/`
   - Content type: `application/json`
   - Events: Just push
2. Push a commit and watch build start instantly
3. Compare: webhook (instant) vs pollSCM (up to 5 min delay)

---

## Task 5: Add Code Coverage with JaCoCo
**Objective:** Track test coverage in Jenkins.

1. Add JaCoCo plugin: `mvn jacoco:prepare-agent test jacoco:report`
2. Add to pom.xml:
```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.11</version>
</plugin>
```
3. In Jenkinsfile post-test: `jacoco execPattern: 'target/jacoco.exec'`
4. View coverage report in Jenkins build page

---

## Task 6: Full End-to-End Pipeline
**Objective:** Assemble everything into one production-ready pipeline.

Your final Jenkinsfile should include:
- [ ] Checkout from GitHub
- [ ] Maven build & test
- [ ] JUnit test results published
- [ ] JAR artifact archived
- [ ] Docker image built and pushed
- [ ] Deploy to staging (SSH or Docker)
- [ ] Slack/email notification on success/failure
- [ ] Workspace cleanup

---

## Submission
- [ ] Final `Jenkinsfile` committed to repo root
- [ ] Screenshot of complete pipeline (all stages green)
- [ ] Screenshot of Docker image in Docker Hub
- [ ] Screenshot of JUnit test results in Jenkins
- [ ] Screenshot of webhook delivery in GitHub
- [ ] Short write-up: what each stage does and why
