# ArgoCD Test Setup

This repository contains a minimal ArgoCD configuration for testing GitOps deployments on Kubernetes.

## Repository Structure

```
.
├── apps/
│   ├── application.yaml   # ArgoCD Application manifest
│   └── project.yaml       # ArgoCD AppProject manifest
└── manifests/
    ├── deployment.yaml    # Sample nginx Deployment
    └── service.yaml       # ClusterIP Service for the deployment
```

## Prerequisites

- A running Kubernetes cluster
- ArgoCD installed in the `argocd` namespace

## Quick Start

### 1. Install ArgoCD (if not already installed)

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 2. Apply the AppProject and Application

```bash
kubectl apply -f apps/project.yaml
kubectl apply -f apps/application.yaml
```

ArgoCD will automatically sync and deploy the manifests in the `manifests/` directory to the `default` namespace.

### 3. Access the ArgoCD UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open https://localhost:8080 in your browser.

Retrieve the initial admin password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

## What Gets Deployed

| Resource     | Kind       | Namespace |
|--------------|------------|-----------|
| `sample-app` | Deployment | default   |
| `sample-app` | Service    | default   |

The deployment runs 2 replicas of `nginx:1.25.5` and exposes port 80 via a ClusterIP service.