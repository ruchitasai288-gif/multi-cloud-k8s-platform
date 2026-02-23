# Multi-Cloud Container Orchestration Platform

Deploy and manage Kubernetes workloads across **AWS EKS**, **Azure AKS**, and **Google GKE** using Helm and GitOps with GitHub Actions + ArgoCD.

## Architecture
```
GitHub Actions (CI) → Build & Push Docker Image → ECR/ACR/GCR
ArgoCD (CD)         → Sync Helm Charts          → EKS / AKS / GKE
```

## Tech Stack
- Kubernetes (EKS, AKS, GKE)
- Helm for packaging
- ArgoCD for GitOps continuous delivery
- GitHub Actions for CI pipeline
- RBAC & NetworkPolicies for security

## Project Structure
```
├── eks/              # AWS EKS cluster config (eksctl)
├── aks/              # Azure AKS cluster config
├── gke/              # Google GKE cluster config
├── helm/myapp/       # Helm chart for the application
├── argocd/           # ArgoCD Application manifests
└── .github/workflows # CI pipeline
```

## Setup
```bash
# 1. Provision EKS cluster
eksctl create cluster -f eks/cluster.yaml

# 2. Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 3. Apply ArgoCD app
kubectl apply -f argocd/application.yaml
```
