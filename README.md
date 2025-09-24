# Node.js CI/CD Pipeline Demo

This repository contains a simple Node.js application with a fully automated **CI/CD pipeline** using **GitHub Actions** and **Docker**.

## 🚀 Objective
- Build and deploy a Node.js web application automatically.
- Use DockerHub for container image hosting.
- Trigger deployment on every push to the `main` branch.

---

## 🛠 Tools Used
- Node.js
- Docker & DockerHub
- GitHub Actions

---

## 📂 Project Structure
```
nodejs-demo-app/
├── .github/workflows/main.yml   # CI/CD pipeline
├── src/index.js                 # Sample Node.js app
├── package.json                 # Dependencies
├── Dockerfile                   # Container build
└── README.md                    # Documentation
```

---

## ⚙️ Setup

### 1. Clone Repo
```bash
git clone https://github.com/<your-username>/nodejs-demo-app.git
cd nodejs-demo-app
```

### 2. Run Locally
```bash
npm install
npm start
```
Visit: `http://localhost:3000`

### 3. Docker Build
```bash
docker build -t <your-dockerhub-username>/nodejs-demo-app .
docker run -p 3000:3000 <your-dockerhub-username>/nodejs-demo-app
```

---

## 🤖 CI/CD Pipeline

GitHub Actions Workflow (`.github/workflows/main.yml`):
- Runs on push to `main`.
- Installs dependencies & runs tests.
- Builds Docker image.
- Pushes to DockerHub.

---

## 🔑 GitHub Secrets
In your repository, go to **Settings → Secrets → Actions** and add:
- `DOCKER_USERNAME` → Your DockerHub username
- `DOCKER_PASSWORD` → Your DockerHub password

---

## ✅ Interview Questions Covered
1. What is CI/CD?  
2. How do GitHub Actions work?  
3. What are runners?  
4. Difference between jobs and steps.  
5. How to secure secrets in GitHub Actions?  
6. How to handle deployment errors?  
7. Explain Docker build-push workflow.  
8. How can you test a CI/CD pipeline locally?  
