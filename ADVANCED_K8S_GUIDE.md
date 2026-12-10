# Advanced Kubernetes DevSecOps Guide

This guide covers the installation of the "Advanced Stack": **Prometheus** (Observability), **Falco** (Runtime Security), **Istio** (Service Mesh), and **ArgoCD** (GitOps).

> [!IMPORTANT]
> **Is this Free?**
> Yes, all the software below is **Open Source (Free)**.
> However, running them requires computing power (RAM/CPU).
>
> - **Free Option**: Run locally on **Minikube** (Requires ~8GB RAM).
> - **Cloud Free Tier (AWS t2.micro)**: **NOT SUFFICIENT**. This stack is too heavy for standard cloud free tiers. You will crash the node.
> - **Alternative**: Use free interactive labs like [Killercoda](https://killercoda.com) or [Play with Kubernetes](https://labs.play-with-k8s.com/) to test these tools temporarily for $0.

## Prerequisites

- [Helm](https://helm.sh/docs/intro/install/) installed.
- A running Kubernetes cluster (Minikube or Cloud).

### 🐧 WSL / Ubuntu Installation (Copy & Paste)

**1. Install Minikube**

```bash
# Download and install binary
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64
```

**2. Install Helm**

```bash
# Use official script
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

**3. Install Kubectl**

```bash
# Download and install binary
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
```

**4. Start Cluster**

```bash
# 8GB RAM recommended for this stack
minikube start --driver=docker --memory=8192 --cpus=4
```

## 1. Observability (Prometheus + Grafana)

We will use the `kube-prometheus-stack` community chart.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

**Access Grafana**:

```bash
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
# Open http://localhost:3000 (User: admin, Pass: prom-operator)
```

## 2. Runtime Security (Falco)

Falco detects unexpected behavior in your pods.

```bash
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm repo update
helm install falco falcosecurity/falco -n falco --create-namespace \
  --set driver.kind=modern_ebpf \
  --set tty=true
```

## 3. Service Mesh (Istio)

Istio adds mTLS and traffic management.

```bash
# Download Istio (Windows PowerShell)
$version = "1.20.0" # Use latest
Invoke-WebRequest -Uri "https://github.com/istio/istio/releases/download/$version/istio-$version-win.zip" -OutFile "istio.zip"
Expand-Archive istio.zip -DestinationPath .
$Env:PATH += ";$PWD/istio-$version/bin"

# Install configuration profile
istioctl install --set profile=demo -y

# Enable sidecar injection
kubectl label namespace default istio-injection=enabled
```

## 4. GitOps (ArgoCD)

ArgoCD syncs your Git repository to the cluster.

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Create the Application
kubectl apply -f k8s-addons/argocd-app.yaml
```

**Access UI**:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Open https://localhost:8080
# Password: kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```
