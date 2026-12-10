# Kubernetes Deployment Guide (3-Tier DevSecOps)

This guide covers how to deploy the **Web Tier** of the application to Kubernetes.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed.
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed.
- **For Free/Local**: [Minikube](https://minikube.sigs.k8s.io/docs/start/) installed.
- **For Cloud**: [Kops](https://kops.sigs.k8s.io/getting-started/) installed (Requires AWS/GCP account).

---

## Option 1: Minikube (Free / Local)

**Recommended for testing without cloud costs.**

1.  **Start Minikube**:

    ```bash
    minikube start
    ```

2.  **Point Docker to Minikube**:
    (Allows Minikube to see your local images)

    ```bash
    # Windows PowerShell
    minikube -p minikube docker-env | Invoke-Expression
    ```

3.  **Build the Image**:

    ```bash
    docker build -t unicharm-web:latest .
    ```

4.  **Deploy**:

    ```bash
    kubectl apply -f kubernetes/deployment.yaml
    kubectl apply -f kubernetes/service.yaml
    ```

5.  **Access the App**:
    ```bash
    minikube service unicharm-web-service
    ```
    This will open the application in your browser.

---

## Option 2: KOPS (Cloud / Production)

**Note**: This will incur costs on AWS (EC2, LoadBalancers, Route53).

1.  **Configure Environment**:

    ```bash
    export KOPS_CLUSTER_NAME=unicharm.k8s.local
    export KOPS_STATE_STORE=s3://prefix-example-com-state-store
    ```

2.  **Create Cluster**:

    ```bash
    kops create cluster --zones=us-east-1a ${KOPS_CLUSTER_NAME}
    kops update cluster ${KOPS_CLUSTER_NAME} --yes
    ```

3.  **Deploy**:
    First, push your image to a registry (Docker Hub / ECR):

    ```bash
    docker tag unicharm-web:latest your-username/unicharm-web:latest
    docker push your-username/unicharm-web:latest
    ```

    _Update `kubernetes/deployment.yaml` with your new image name._

    ```bash
    kubectl apply -f kubernetes/
    ```

4.  **Verify**:
    ```bash
    kubectl get nodes
    kubectl get pods
    kubectl get svc
    ```
