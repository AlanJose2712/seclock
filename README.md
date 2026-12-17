# 🔐 Seclock – DevSecOps CI/CD & GitOps Deployment on AWS EKS

Seclock is a **legally-aware digital inheritance and emergency-access vault** (FastAPI). This repo focuses on how it is **built, scanned, shipped and deployed**: a full Jenkins CI/CD pipeline with SonarQube quality gates, images in Amazon ECR, and GitOps delivery to Amazon EKS through Argo CD.

## 🏗️ Architecture

```text
Developer ──push──▶ GitHub ──▶ Jenkins
                                 │
        ┌────────────────────────┼─────────────────────────┐
        ▼                        ▼                         ▼
   Test (Docker)        SonarQube + Quality Gate     Build Docker image
                                                           │
                                                           ▼
                                                      Amazon ECR
                                                           │
                         Jenkins updates image tag in k8s/deployment.yaml
                                                           │
                                                           ▼
                        GitHub (k8s/)  ◀──watches──  Argo CD ──sync──▶ Amazon EKS
```

## ⚙️ CI/CD Pipeline (Jenkinsfile)

| # | Stage | What it does |
|---|-------|--------------|
| 1 | Checkout | Pulls source from GitHub |
| 2 | Test | Builds a test image and runs `test_e2e.py` inside the container |
| 3 | SonarQube Analysis | Static analysis with `sonar-scanner` |
| 4 | Quality Gate | Pipeline **aborts** if the gate fails (5 min timeout) |
| 5 | Docker Build | Tags image with the Git commit SHA and `latest` |
| 6 | ECR Login | Uses Jenkins stored AWS credentials (no secrets in code) |
| 7 | Push to ECR | Pushes both tags |
| 8 | Update Manifest | `sed` updates the image tag in `k8s/deployment.yaml` |
| 9 | GitOps Commit | Commits and pushes the manifest with `[skip ci]` to avoid build loops |

Argo CD (`argocd-app.yaml`) watches the `k8s/` folder with **automated sync, prune and self-heal**, so every merged change is rolled out to EKS automatically.

## 🛠️ Tech Stack

AWS (EKS, ECR) · Jenkins · Docker · Kubernetes · Argo CD · SonarQube · Python 3.12 · FastAPI

## 📁 Repository Structure

```text
seclock/
├── Jenkinsfile          # CI/CD pipeline
├── Dockerfile           # python:3.12-slim, serves on port 8080
├── argocd-app.yaml      # Argo CD Application (GitOps)
├── k8s/                 # namespace, deployment, service
├── main.py              # FastAPI app
├── crypto_engine.py     # Shamir's Secret Sharing + AES-GCM
├── ocr_engine.py        # Rule-based legal-document parser
├── audit_ledger.py      # Tamper-evident hash-chained audit log
├── test_e2e.py          # End-to-end tests
└── static/              # Web UI
```

## 💡 The Application (brief)

- Splits the vault master key with **Shamir's Secret Sharing** (3-of-5 nominees).
- Encrypts vault data with **AES-GCM**.
- Validates Indian death / heirship certificates with a rule-based OCR parser.
- Records every action in a **SHA-256 hash-chained audit ledger**.

> The vault contents in the demo are **fictional sample data** for a prototype.

## 🚀 Run Locally

```bash
docker build -t seclock .
docker run -p 8080:8080 seclock
# open http://localhost:8080  (API docs: /docs)
```

## ☁️ Deploy

1. Create the Jenkins credentials `aws-credentials` and `github`, plus the SonarQube server and scanner (`sonarqube`, `sonarscanner`).
2. Create an ECR repository named `seclock` and an EKS cluster.
3. Install Argo CD, then: `kubectl apply -f argocd-app.yaml`
4. Run the Jenkins pipeline. Argo CD syncs the new image to the `seclock` namespace.

## 📸 Screenshots

_Add: Jenkins pipeline view · SonarQube quality gate · Argo CD synced app · running application._

## 📚 What I Learned

- Building a quality-gated CI pipeline and wiring SonarQube into Jenkins
- GitOps with Argo CD instead of pushing directly to the cluster
- Managing credentials safely in Jenkins
- Tagging images by commit SHA for traceable deployments
