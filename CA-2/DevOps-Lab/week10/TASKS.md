# Week 10 — Tasks & Lab Exercises

## Task 1: Create Your First GitHub Actions Workflow
**Objective:** Set up a basic CI pipeline.

1. In your repo, create `.github/workflows/ci.yml`
2. Configure it to trigger on push to `main`
3. Add steps to checkout, set up Java 17, and run `mvn test`
4. Push a commit and watch the workflow run

**Deliverable:** Screenshot of successful workflow run on GitHub.

---

## Task 2: Add Dependency Caching
**Objective:** Speed up builds with Maven cache.

1. Add the `actions/cache@v4` step before the Maven build step
2. Run the workflow twice — compare build times
3. On the second run, verify cache was restored (look for "Cache restored")

**Measure:** Record build times with and without cache.

---

## Task 3: Configure Multiple Triggers
**Objective:** Understand different event triggers.

Set up your workflow to trigger on:
- Push to `main` and `develop`
- Pull requests to `main`
- Manual trigger (`workflow_dispatch`) with an input for environment
- Scheduled: every day at midnight UTC

**Bonus:** Create a PR and verify the PR trigger fires.

---

## Task 4: Matrix Build
**Objective:** Test across multiple Java versions.

```yaml
strategy:
  matrix:
    java: ['11', '17', '21']
```

1. Configure matrix for Java 11, 17, 21
2. Watch 3 parallel jobs run
3. Deliberately introduce a test failure — which jobs fail?

---

## Task 5: Upload Artifacts
**Objective:** Preserve build outputs.

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: jar-artifact
    path: target/*.jar
    retention-days: 7
```

Download the artifact from the workflow run page.

---

## Submission
- [ ] `.github/workflows/ci.yml` committed
- [ ] Screenshot of successful workflow run (green check)
- [ ] Screenshot showing cache hit on second run
- [ ] Screenshot of matrix build (multiple jobs running in parallel)
- [ ] Screenshot of downloaded artifact
