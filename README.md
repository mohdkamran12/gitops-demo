<div align="center">

# 🚀 GitOps Web with Argo CD

### Nginx on Kubernetes, deployed straight from Git

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS_EKS-232F3E?style=for-the-badge)

</div>

---

## 🔄 How It Works

```mermaid
flowchart LR
    A[👨‍💻 Git push] --> B[GitHub repo]
    C[Argo CD] -->|watches| B
    C -->|syncs| D[Kubernetes<br/>3 Nginx pods]
```

Git is the source of truth. Change the file in Git, and Argo CD updates the cluster.

## 📋 Prerequisites

- A running Kubernetes cluster (for example, AWS EKS)
- `kubectl` connected to it (AWS CloudShell works)
- This repository on GitHub, set to **public**

## ⚙️ Setup

### 1. Connect to the cluster

```bash
aws eks update-kubeconfig --name YOUR_CLUSTER --region YOUR_REGION
kubectl get nodes
```

### 2. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

Wait until all pods are `Running`.

### 3. Open the dashboard

```bash
kubectl patch svc argocd-server -n argocd -p '{"spec":{"type":"LoadBalancer"}}'
kubectl get svc argocd-server -n argocd
```

Open `https://EXTERNAL-IP` (accept the certificate warning). The username is `admin`. Get the password with:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

> ⚠️ This load balancer is public and costs money. Change the password and delete it after your demo.

### 4. Create the application

Replace `YOUR_USERNAME/YOUR_REPO`, then run:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: gitops-web
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/YOUR_USERNAME/YOUR_REPO.git
    targetRevision: HEAD
    path: .
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
```

> `path: .` assumes the deployment YAML is in the repository root. If it is in a folder, use the folder name.

### 5. Verify

```bash
kubectl get applications -n argocd
kubectl get pods -l app=gitops-web
```

You should see **Synced**, **Healthy** and **3 running pods**. ✅

## 🧪 Test GitOps

**Auto sync:** change `replicas: 3` to `replicas: 5` on GitHub and commit. Within a few minutes, there will be 5 pods.

**Self-heal:** run this and watch Argo CD restore the Git value:

```bash
kubectl scale deployment gitops-web --replicas=1
kubectl get pods -l app=gitops-web -w
```

## 🧹 Cleanup

```bash
kubectl delete application gitops-web -n argocd
kubectl delete deployment gitops-web
kubectl delete svc argocd-server -n argocd
kubectl delete namespace argocd
```

Delete the EKS cluster too if you no longer need it.

---

<div align="center">

Made by **Kamran** while learning DevOps ⭐

</div>
