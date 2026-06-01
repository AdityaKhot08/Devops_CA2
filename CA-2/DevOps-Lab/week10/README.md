# Week 10 — GitHub Actions: CI Fundamentals

## 🎯 Learning Objectives
- Understand workflow automation and GitHub Actions architecture
- Configure workflow triggers (push, pull_request, schedule, manual)
- Define jobs, steps, and actions
- Use matrix strategies for multi-environment testing
- Cache dependencies for faster builds

---

## 📖 Topics Covered

### 1. GitHub Actions Architecture

```
Repository
└── .github/
    └── workflows/
        ├── ci.yml
        ├── deploy.yml
        └── nightly.yml
```

**Key Components:**
| Component | Description |
|-----------|-------------|
| **Workflow** | Automated process defined in YAML |
| **Event/Trigger** | What causes the workflow to run |
| **Job** | A set of steps on a runner |
| **Step** | Individual task (shell command or action) |
| **Action** | Reusable unit of code (from marketplace) |
| **Runner** | VM/container that executes the job |

### 2. Workflow Triggers

```yaml
on:
  push:
    branches: [main, develop]
    paths: ['src/**', 'pom.xml']
  
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]
  
  schedule:
    - cron: '0 2 * * *'   # Daily at 2 AM UTC
  
  workflow_dispatch:        # Manual trigger
    inputs:
      environment:
        description: 'Deploy environment'
        required: true
        default: 'staging'
        type: choice
        options: [staging, production]
```

### 3. Basic CI Workflow

```yaml
# .github/workflows/ci.yml
name: Java CI with Maven

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      
      - name: Cache Maven packages
        uses: actions/cache@v4
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-m2
      
      - name: Build and test
        run: mvn -B clean verify
      
      - name: Upload test reports
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-reports
          path: target/surefire-reports/
```

### 4. Matrix Strategies

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
        java: ['11', '17', '21']
        exclude:
          - os: macos-latest
            java: '11'
    
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: ${{ matrix.java }}
          distribution: 'temurin'
      - run: mvn -B test
```

### 5. Dependency Caching

```yaml
- name: Cache Maven
  uses: actions/cache@v4
  with:
    path: |
      ~/.m2/repository
      ~/.sonar/cache
    key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
    restore-keys: |
      ${{ runner.os }}-maven-
```

---

## 🖼️ Screenshots

### Workflow Run Overview
![Workflow Run](screenshots/01_workflow_run.svg)

### Matrix Build Jobs
![Matrix Build](screenshots/02_matrix_build.svg)

### Cache Hit
![Cache Hit](screenshots/03_cache_hit.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
