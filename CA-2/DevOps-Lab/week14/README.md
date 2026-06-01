# Week 14 — Jenkins: Docker Integration & Full CI/CD Flows

## 🎯 Learning Objectives
- Build Docker images inside Jenkins pipelines
- Use Docker plugins in Jenkins
- Publish images to Docker Hub and GHCR from Jenkins
- Implement complete Jenkins CI/CD with Maven, Docker, and deployments
- Apply pipeline best practices

---

## 📖 Topics Covered

### 1. Docker Inside Jenkins

**Option A — Docker CLI on agent:**
```groovy
pipeline {
    agent any
    stages {
        stage('Docker Build') {
            steps {
                sh 'docker build -t nandha1101/hello-maven:latest .'
                sh 'docker push nandha1101/hello-maven:latest'
            }
        }
    }
}
```

**Option B — Docker Pipeline plugin:**
```groovy
pipeline {
    agent any
    stages {
        stage('Build & Push') {
            steps {
                script {
                    def image = docker.build("nandha1101/hello-maven:${env.BUILD_NUMBER}")
                    docker.withRegistry('https://registry.hub.docker.com', 'dockerhub-creds') {
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }
    }
}
```

### 2. Complete Jenkins CI/CD Jenkinsfile

```groovy
pipeline {
    agent { label 'linux' }
    
    environment {
        IMAGE_NAME = "nandha1101/hello-maven"
        IMAGE_TAG  = "${env.BUILD_NUMBER}"
        REGISTRY   = "docker.io"
    }
    
    tools {
        maven 'Maven 3.9.6'
        jdk   'JDK 17'
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    
    triggers {
        pollSCM('H/5 * * * *')   // Poll every 5 min
        // Or use webhook: githubPush()
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script { env.GIT_COMMIT_MSG = sh(script: 'git log -1 --pretty=%B', returnStdout: true).trim() }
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
                    jacoco execPattern: 'target/jacoco.exec'
                }
            }
        }
        
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
        
        stage('Docker Build') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:${IMAGE_TAG}")
                }
            }
        }
        
        stage('Docker Push') {
            when { branch 'main' }
            steps {
                script {
                    docker.withRegistry('', 'dockerhub-credentials') {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }
        
        stage('Deploy to Staging') {
            when { branch 'main' }
            environment {
                DEPLOY_HOST = credentials('staging-host')
                SSH_KEY     = credentials('staging-ssh-key')
            }
            steps {
                sh """
                    ssh -i $SSH_KEY deploy@$DEPLOY_HOST \\
                    "docker pull ${IMAGE_NAME}:${IMAGE_TAG} && \\
                     docker stop app || true && \\
                     docker run -d --name app -p 8080:8080 ${IMAGE_NAME}:${IMAGE_TAG}"
                """
            }
        }
    }
    
    post {
        success {
            slackSend channel: '#devops',
                      color: 'good',
                      message: "✅ Build #${env.BUILD_NUMBER} passed — ${env.GIT_COMMIT_MSG}"
        }
        failure {
            slackSend channel: '#devops',
                      color: 'danger',
                      message: "❌ Build #${env.BUILD_NUMBER} failed — ${env.JOB_NAME}"
            mail to: 'devops@example.com',
                 subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Build URL: ${env.BUILD_URL}"
        }
        always {
            cleanWs()
        }
    }
}
```

### 3. Build Triggers

```groovy
triggers {
    // Poll SCM every 5 minutes
    pollSCM('H/5 * * * *')
    
    // GitHub webhook (requires GitHub plugin + webhook configured)
    githubPush()
    
    // Scheduled build (nightly)
    cron('0 2 * * *')
}
```

**Webhook setup:**
1. Jenkins → Manage Jenkins → Configure System → GitHub → Add GitHub Server
2. GitHub repo → Settings → Webhooks → `http://<jenkins>:8080/github-webhook/`

### 4. Pipeline Best Practices
- Always use `Jenkinsfile` in source control
- Use `options { timeout(...) }` to prevent hanging builds
- Use `cleanWs()` in `post { always }` to free disk
- Parameterize with `parameters { }` block
- Use `when { }` conditions to skip stages by branch/tag
- Store credentials with `credentials()` — never hardcode
- Use shared libraries for reusable pipeline code

### 5. Backup & Restore
```bash
# Backup Jenkins home
tar czf jenkins-backup-$(date +%Y%m%d).tar.gz /var/jenkins_home

# Restore
tar xzf jenkins-backup-20250814.tar.gz -C /
docker restart jenkins
```

---

## 🖼️ Screenshots

### Jenkins Docker Build Stage
![Docker Stage](screenshots/01_docker_stage.svg)

### Webhook Trigger
![Webhook Trigger](screenshots/02_webhook_trigger.svg)

### Full Pipeline Dashboard
![Full Pipeline](screenshots/03_full_pipeline.svg)

---

## 📝 Tasks

See [TASKS.md](TASKS.md) for this week's lab exercises.
