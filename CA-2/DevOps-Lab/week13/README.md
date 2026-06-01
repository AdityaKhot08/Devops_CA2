# Week 13 — Jenkins: Foundations & Pipelines

## 🎯 Learning Objectives
- Understand Jenkins architecture (Master/Agent model)
- Install Jenkins and navigate the UI
- Create Freestyle and Pipeline jobs
- Write Declarative and Scripted Jenkinsfiles
- Integrate Jenkins with GitHub

---

## 📖 Topics Covered

### 1. Jenkins Architecture

```
Jenkins Master
├── Manages UI, API, job scheduling
├── Stores configurations & build history
└── Delegates builds to agents

Jenkins Agents
├── agent-linux-1 (Ubuntu, builds Java apps)
├── agent-windows-1 (Windows, .NET builds)
└── agent-docker-1 (Docker-in-Docker)
```

**Master responsibilities:** Scheduling, distributing work, managing plugins, storing configs
**Agent responsibilities:** Executing build steps, running tests, deploying

### 2. Installation (Docker — Recommended)

```bash
docker run -d \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  --name jenkins \
  jenkins/jenkins:lts-jdk17

# Get initial admin password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Access at: http://localhost:8080

### 3. Freestyle vs Pipeline Jobs

| Aspect | Freestyle | Pipeline |
|--------|-----------|---------|
| Configuration | GUI-based | Code (Jenkinsfile) |
| Version control | No | Yes |
| Reusability | Low | High |
| Complex flows | Difficult | Easy |
| Recommended for | Simple tasks | All new projects |

### 4. Declarative Pipeline Syntax

```groovy
// Jenkinsfile
pipeline {
    agent any
    
    environment {
        MAVEN_OPTS = '-Xmx512m'
        APP_NAME = 'hello-maven'
    }
    
    tools {
        maven 'Maven 3.9.6'
        jdk 'JDK 17'
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Nandha1101/DevOps-Lab.git'
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }
        
        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                sh './deploy.sh staging'
            }
        }
    }
    
    post {
        success {
            echo "Pipeline succeeded! Build: ${env.BUILD_NUMBER}"
        }
        failure {
            mail to: 'devops@example.com',
                 subject: "Build Failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Check: ${env.BUILD_URL}"
        }
        always {
            cleanWs()
        }
    }
}
```

### 5. Scripted Pipeline Syntax

```groovy
node {
    def mvn = tool 'Maven 3.9.6'
    
    stage('Checkout') {
        checkout scm
    }
    
    stage('Build') {
        try {
            sh "${mvn}/bin/mvn clean package"
        } catch (err) {
            currentBuild.result = 'FAILURE'
            throw err
        }
    }
    
    stage('Test') {
        sh "${mvn}/bin/mvn test"
        junit 'target/surefire-reports/*.xml'
    }
}
```

### 6. Multibranch Pipeline
Automatically detects branches and creates pipeline jobs per branch.

```
Jenkins Job: DevOps-Lab (Multibranch)
├── main         → Runs Jenkinsfile from main branch
├── develop      → Runs Jenkinsfile from develop branch
└── feature/...  → Runs Jenkinsfile from each feature branch
```

---

## 🖼️ Screenshots

### Jenkins Dashboard
![Jenkins Dashboard](screenshots/01_jenkins_dashboard.svg)

### Pipeline Job Build
![Pipeline Build](screenshots/02_pipeline_build.svg)

### Blue Ocean View
![Blue Ocean](screenshots/03_blue_ocean.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
