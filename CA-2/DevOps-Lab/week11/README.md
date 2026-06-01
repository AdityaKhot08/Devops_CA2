# Week 11 — GitHub Actions: Advanced Workflows & Deployments

## 🎯 Learning Objectives
- Build multi-job workflows with dependencies
- Use environment secrets and variables
- Deploy to servers and cloud using Actions
- Understand GitHub-hosted vs self-hosted runners

---

## 📖 Topics Covered

### 1. Multi-Job Workflows

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      jar-name: ${{ steps.build.outputs.jar-name }}
    steps:
      - uses: actions/checkout@v4
      - id: build
        run: |
          mvn package
          echo "jar-name=$(ls target/*.jar | head -1)" >> $GITHUB_OUTPUT
      - uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: target/*.jar

  test:
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/download-artifact@v4
        with: { name: app-jar, path: target/ }
      - run: mvn test

  deploy-staging:
    runs-on: ubuntu-latest
    needs: [build, test]
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Staging
        run: |
          echo "Deploying to staging..."
          # scp target/*.jar user@staging-server:/app/
```

### 2. Environment Secrets & Variables

```yaml
env:
  APP_ENV: production

jobs:
  deploy:
    environment: production
    steps:
      - name: Deploy
        env:
          SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          SERVER_HOST: ${{ vars.PRODUCTION_HOST }}
        run: |
          echo "$SSH_KEY" > /tmp/key && chmod 600 /tmp/key
          ssh -i /tmp/key user@$SERVER_HOST "cd /app && ./restart.sh"
```

### 3. Deploying to Cloud

**AWS EC2:**
```yaml
- name: Deploy to EC2
  uses: appleboy/ssh-action@v1.0.0
  with:
    host: ${{ secrets.EC2_HOST }}
    username: ubuntu
    key: ${{ secrets.EC2_SSH_KEY }}
    script: |
      cd /opt/app
      docker pull nandha1101/hello-maven:latest
      docker-compose up -d
```

**Deploy to Azure App Service:**
```yaml
- name: Deploy to Azure
  uses: azure/webapps-deploy@v3
  with:
    app-name: 'hello-maven-app'
    publish-profile: ${{ secrets.AZURE_PUBLISH_PROFILE }}
    package: target/*.jar
```

### 4. Runners

#### GitHub-Hosted Runners
| Runner | OS | RAM | Storage |
|--------|-----|-----|---------|
| `ubuntu-latest` | Ubuntu 22.04 | 7 GB | 14 GB |
| `windows-latest` | Windows Server 2022 | 7 GB | 14 GB |
| `macos-latest` | macOS 13 | 14 GB | 14 GB |

#### Self-Hosted Runners

```yaml
jobs:
  build:
    runs-on: self-hosted
    # or: runs-on: [self-hosted, linux, X64]
```

**Register a self-hosted runner:**
```bash
# On your server:
mkdir actions-runner && cd actions-runner
curl -o actions-runner-linux-x64.tar.gz -L \
  https://github.com/actions/runner/releases/download/v2.311.0/...
tar xzf ./actions-runner-linux-x64.tar.gz
./config.sh --url https://github.com/Nandha1101/DevOps-Lab \
            --token YOUR_TOKEN
./run.sh        # Or: sudo ./svc.sh install && sudo ./svc.sh start
```

**Runner security best practices:**
- Use ephemeral runners (`--ephemeral` flag)
- Never use self-hosted on public repos
- Isolate runners with Docker containers
- Rotate registration tokens regularly

### 5. Marketplace Actions

```yaml
steps:
  # Code coverage report
  - uses: codecov/codecov-action@v4
    with:
      token: ${{ secrets.CODECOV_TOKEN }}

  # Slack notification
  - uses: slackapi/slack-github-action@v1.27
    with:
      payload: |
        {"text": "Build ${{ job.status }}: ${{ github.ref }}"}
    env:
      SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK }}

  # OWASP security scan
  - uses: zaproxy/action-full-scan@v0.10.0
    with:
      target: 'https://your-app.example.com'
```

---

## 🖼️ Screenshots

### Multi-Job Pipeline
![Multi-Job Pipeline](screenshots/01_multi_job.svg)

### Self-Hosted Runner
![Self-Hosted Runner](screenshots/02_self_hosted_runner.svg)

### Deployment Log
![Deployment](screenshots/03_deployment.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
