# Node.js DevOps Project

A simple Node.js application with CI/CD pipeline integration using **Docker**, **Jenkins**, and **Kubernetes**.

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/nodejs-devops-app.git
   cd nodejs-devops-app

#----------------------------------------------------------------------

#build docker image
docker-compose up --build

#----------------------------------------------------------------------

#Deploy to Kubernetes
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml

#Used services

Node.js
Docker
Jenkins
Kubernetes (EKS)
Git