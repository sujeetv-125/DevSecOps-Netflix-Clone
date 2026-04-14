<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=32&duration=2800&pause=2000&color=E50914&center=true&vCenter=true&width=940&lines=DevSecOps+Netflix+Clone+%F0%9F%�%AC;CI%2FCD+%7C+Security+Scanning+%7C+Monitoring;Jenkins+%E2%86%92+Docker+%E2%86%92+Kubernetes+%E2%86%92+AWS+EC2" alt="Typing SVG" />

---

![Netflix Clone](https://img.shields.io/badge/App-Netflix%20Clone-E50914?style=for-the-badge&logo=netflix&logoColor=white)
![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![AWS EC2](https://img.shields.io/badge/Cloud-AWS%20EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)

![SonarQube](https://img.shields.io/badge/Code%20Quality-SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![Trivy](https://img.shields.io/badge/Security-Trivy-1904DA?style=for-the-badge&logo=aqua&logoColor=white)
![OWASP](https://img.shields.io/badge/Security-OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Dashboards-Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

<br/>

> **"Security is not a product, but a process — and this pipeline automates every step of it."**

<br/>

**Built & Deployed by [Sujeet](https://github.com/sujeetv-125) · AWS EC2 · End-to-End DevSecOps**

</div>

---

## 🎯 What This Project Is About

This is a **production-style DevSecOps pipeline** for a Netflix clone application — built to demonstrate how modern engineering teams ship software: fast, securely, and with full observability. Every code commit triggers an automated chain of events — from security scanning and code quality gates to containerization, orchestration, and real-time monitoring — all running on AWS EC2.

This isn't just "deploy an app." It's about shifting security **left** into the pipeline and making monitoring a **first-class concern**, not an afterthought.

---

## 🏗️ Architecture Overview

```
Developer Push
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│                     JENKINS CI/CD PIPELINE                  │
│                                                             │
│  📥 Checkout  ──▶  🔍 OWASP  ──▶  🛡️ Trivy FS Scan        │
│       │                                                     │
│  🔬 SonarQube ──▶  ✅ Quality Gate ──▶  🐳 Docker Build    │
│       │                                                     │
│  🔒 Trivy Image ──▶  📤 Push to DockerHub ──▶  ☸️  K8s     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────┐
              │     AWS EC2 CLUSTER       │
              │   Kubernetes (kubectl)    │
              │   Netflix Clone Pods  🎬  │
              └───────────────────────────┘
                              │
                              ▼
              ┌───────────────────────────┐
              │  OBSERVABILITY STACK      │
              │  Prometheus → Grafana     │
              │  Metrics · Alerts · Dash  │
              └───────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Tool | Purpose |
|-------|------|---------|
| **Application** | Netflix Clone + TMDB API | React-based streaming UI |
| **CI/CD** | Jenkins | Pipeline automation |
| **Containerization** | Docker | Build & package the app |
| **Orchestration** | Kubernetes | Deploy, scale, self-heal |
| **Infrastructure** | AWS EC2 | Cloud compute |
| **Code Quality** | SonarQube | Static analysis, code smells, coverage |
| **Security Scan** | Trivy | Container & filesystem vulnerability scanning |
| **Security Test** | OWASP Dependency Check | Known CVE detection in dependencies |
| **Monitoring** | Prometheus | Metrics collection |
| **Dashboards** | Grafana | Visual monitoring & alerting |

---

## 🚀 Jenkins Pipeline — Stage by Stage

```groovy
pipeline {
    stages {
        stage('📥 Git Checkout')          // Pull latest code
        stage('🔍 OWASP Dependency Check') // Scan for known CVEs in packages  
        stage('🛡️  Trivy FS Scan')        // Scan filesystem before building
        stage('🔬 SonarQube Analysis')    // Run static code analysis
        stage('✅ Quality Gate')          // Block pipeline if quality fails
        stage('🐳 Docker Build & Tag')    // Build the container image
        stage('🔒 Trivy Image Scan')      // Scan the built Docker image
        stage('📤 Push to DockerHub')     // Publish image to registry
        stage('☸️  Deploy to Kubernetes') // Apply manifests to K8s cluster
    }
}
```

> If **SonarQube Quality Gate fails** or **Trivy finds critical vulnerabilities**, the pipeline **stops**. Security is not optional.

---

## 📸 Screenshots

> Add your screenshots in a `/screenshots` folder and update the paths below.

| Jenkins Pipeline | SonarQube Quality Gate |
|:---:|:---:|
| ![Jenkins](./screenshots/jenkins-pipeline.png) | ![SonarQube](./screenshots/sonarqube.png) |

| Trivy Scan Results | Grafana Monitoring Dashboard |
|:---:|:---:|
| ![Trivy](./screenshots/trivy-scan.png) | ![Grafana](./screenshots/grafana-dashboard.png) |

| Netflix Clone — Live App |
|:---:|
| ![App](./screenshots/netflix-clone-app.png) |

---

## ⚙️ Prerequisites

Before you begin, make sure you have the following ready:

- **AWS EC2 Instance** (Ubuntu 22.04 recommended, t2.large or above)
- **Installed on the server:**
  - Jenkins (with required plugins)
  - Docker & Docker Compose
  - Kubernetes (kubectl + kubeadm or use K3s)
  - Trivy
  - SonarQube (running as Docker container)
  - Prometheus & Grafana
- **Accounts needed:**
  - DockerHub (for image registry)
  - TMDB API Key (for Netflix clone app data)
  - SonarQube token (generated from your SonarQube instance)

---

## 🏃 How to Run This Project

### Step 1 — Clone the Repository
```bash
git clone https://github.com/sujeetv-125/devsecops-netflix-clone.git
cd devsecops-netflix-clone
```

### Step 2 — Set Up Jenkins Credentials
In Jenkins → Manage Jenkins → Credentials, add:
```
DOCKER_HUB_CREDS   → your DockerHub username & password
SONAR_TOKEN        → your SonarQube auth token
TMDB_API_KEY       → your TMDB API key
KUBE_CONFIG        → your kubeconfig file
```

### Step 3 — Configure SonarQube
```bash
# Run SonarQube as a Docker container
docker run -d --name sonarqube \
  -p 9000:9000 \
  sonarqube:lts-community

# Access at: http://<your-ec2-ip>:9000
# Default login: admin / admin
```

### Step 4 — Configure Jenkins Pipeline
1. Create a new **Pipeline** job in Jenkins
2. Point it to this repository
3. Set branch to `main`
4. Jenkins will auto-detect the `Jenkinsfile`

### Step 5 — Deploy & Monitor
```bash
# Verify Kubernetes pods are running
kubectl get pods -n netflix

# Check services
kubectl get svc -n netflix

# Access Grafana dashboard
# http://<your-ec2-ip>:3000
```

---

## 🔐 Security Highlights

This project implements **DevSecOps** — security built into every phase:

- **OWASP Dependency Check** — catches vulnerable packages before they ship
- **Trivy Filesystem Scan** — scans source files & dependencies pre-build
- **Trivy Image Scan** — scans the final Docker image for OS + package CVEs
- **SonarQube Quality Gate** — enforces code quality standards (no bugs, no code smells crossing threshold)
- **Pipeline hard stops** — any critical finding blocks deployment automatically

---

## 📊 Monitoring Stack

| Component | Port | Purpose |
|-----------|------|---------|
| Prometheus | 9090 | Scrapes metrics from app & node |
| Grafana | 3000 | Visualizes metrics, dashboards, alerts |
| Node Exporter | 9100 | Exposes host-level system metrics |

Key Grafana dashboards configured:
- Jenkins build metrics
- Kubernetes pod/node health
- Application HTTP request rates & latency
- System CPU, Memory, Disk usage

---

## 💡 What I Learned

- How to **shift security left** — integrating scanning before a single line reaches production
- The real difference between **CI** (building & testing) and **CD** (deploying reliably)
- How **SonarQube quality gates** enforce code hygiene at scale
- Managing **Kubernetes deployments** from a CI pipeline without manual kubectl runs
- Setting up **Prometheus + Grafana** from scratch and building meaningful dashboards
- Debugging pipeline failures — from Docker layer cache issues to K8s `ImagePullBackOff` errors

---

## 🔮 What I'd Add Next

- **ArgoCD** for GitOps-based Kubernetes deployments (replace imperative kubectl in pipeline)
- **Helm charts** instead of raw Kubernetes YAML manifests
- **Slack/email alerts** from Grafana when error rates spike
- **Vault by HashiCorp** for secrets management instead of Jenkins credentials
- **Multi-stage Docker builds** to reduce final image size

---

## 📁 Repository Structure

```
devsecops-netflix-clone/
├── Jenkinsfile                  # Full CI/CD pipeline definition
├── Dockerfile                   # Multi-stage Docker build
├── kubernetes/
│   ├── deployment.yaml          # K8s Deployment manifest
│   ├── service.yaml             # K8s Service manifest
│   └── namespace.yaml           # Namespace definition
├── monitoring/
│   ├── prometheus.yml           # Prometheus scrape config
│   └── grafana-dashboard.json   # Exported Grafana dashboard
├── screenshots/                 # Project screenshots
└── README.md
```

---

## 🙌 Acknowledgements

- Original project reference: [NotHarshhaa/DevOps-Projects — Project 09](https://github.com/NotHarshhaa/DevOps-Projects/tree/master/DevOps-Project-09)
- TMDB API for Netflix clone data
- The open-source DevSecOps community

---

<div align="center">

**Made with 🔴 by [Sujeet](https://github.com/sujeetv-125)**

*If this helped you, drop a ⭐ — it keeps the motivation alive!*

![Profile Views](https://komarev.com/ghpvc/?username=sujeetv-125&color=E50914&style=flat-square)

</div>
