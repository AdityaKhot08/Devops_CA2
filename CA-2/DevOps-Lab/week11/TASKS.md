# Week 11 — Tasks & Lab Exercises

## Task 1: Multi-Job Workflow with Artifact Passing
**Objective:** Chain jobs together.

1. Create `build` job that compiles and uploads JAR artifact
2. Create `test` job (`needs: build`) that downloads artifact and tests
3. Create `package` job (`needs: test`) that creates a deployment package

**Observe:** The dependency graph in GitHub's workflow visualization.

---

## Task 2: Configure Repository Secrets
**Objective:** Securely store credentials.

1. Go to Settings → Secrets and variables → Actions
2. Add `DOCKER_USERNAME` and `DOCKER_PASSWORD`
3. Use them in a workflow step:
```yaml
- name: Log in to Docker Hub
  uses: docker/login-action@v3
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
```

---

## Task 3: Deploy to a Server
**Objective:** Use SSH to deploy via Actions.

Using `appleboy/ssh-action` or a custom step:
1. Add SSH key to repo secrets
2. Configure deploy step to SSH into a server and restart the app
3. Test end-to-end deployment pipeline

---

## Task 4: Register a Self-Hosted Runner
**Objective:** Set up a runner on a VM or local machine.

1. Go to Settings → Actions → Runners → New self-hosted runner
2. Follow the instructions to register
3. Verify the runner appears as "Idle" in the UI
4. Update your workflow to use `runs-on: self-hosted`
5. Trigger a run and watch it execute locally

---

## Task 5: Slack or Email Notification
**Objective:** Add notification to workflow.

```yaml
- name: Notify on failure
  if: failure()
  uses: slackapi/slack-github-action@v1.27
  with:
    payload: '{"text":"❌ Build failed on ${{ github.ref }}"}'
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}
```

---

## Submission
- [ ] Multi-job workflow YAML committed
- [ ] Screenshot of multi-job dependency graph
- [ ] Screenshot of self-hosted runner registered
- [ ] Screenshot of successful deployment step
