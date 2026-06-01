# Week 13 — Tasks & Lab Exercises

## Task 1: Install Jenkins
**Objective:** Get Jenkins running locally.

**Option A — Docker (recommended):**
```bash
docker run -d -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  --name jenkins jenkins/jenkins:lts-jdk17
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

1. Open http://localhost:8080
2. Enter initial admin password
3. Install "Suggested Plugins"
4. Create admin user

**Deliverable:** Screenshot of Jenkins dashboard after setup.

---

## Task 2: Create a Freestyle Job
**Objective:** Explore basic Jenkins job configuration.

1. New Item → Freestyle project → "hello-freestyle"
2. Source Code Management: Git → your DevOps-Lab repo
3. Build step → Execute shell: `echo "Hello from Jenkins! Build: $BUILD_NUMBER"`
4. Build Now
5. Console Output

---

## Task 3: Create a Pipeline Job with Jenkinsfile
**Objective:** Write your first Jenkinsfile.

1. Create `Jenkinsfile` at repo root (use the declarative example from README)
2. New Item → Pipeline → "hello-pipeline"
3. Pipeline → Definition: Pipeline script from SCM
4. Configure GitHub repo URL
5. Build and inspect stage view

**Deliverable:** Screenshot of stage view with all stages green.

---

## Task 4: Configure Maven in Jenkins
**Objective:** Set up Maven global tool.

1. Manage Jenkins → Tools → Maven installations
2. Add Maven: Name="Maven 3.9.6", Install automatically → version 3.9.6
3. Update Jenkinsfile to use: `tools { maven 'Maven 3.9.6' }`
4. Re-run pipeline

---

## Task 5: Multibranch Pipeline
**Objective:** Auto-discover branches.

1. New Item → Multibranch Pipeline
2. Add GitHub as branch source
3. Add credentials (GitHub PAT)
4. Scan repository
5. Observe jobs auto-created for each branch

---

## Task 6: Configure GitHub Webhook
**Objective:** Trigger builds automatically on push.

1. In Jenkins: Manage Jenkins → Configure System → GitHub
2. Add GitHub Server with your PAT
3. In GitHub repo: Settings → Webhooks → Add:
   - URL: `http://<jenkins-ip>:8080/github-webhook/`
   - Events: Just the push event
4. Push a commit and watch Jenkins auto-trigger

---

## Submission
- [ ] Screenshot of Jenkins dashboard
- [ ] Jenkinsfile committed to repo
- [ ] Screenshot of pipeline stage view (all green)
- [ ] Screenshot of test results in Jenkins
- [ ] Screenshot of webhook triggering a build
