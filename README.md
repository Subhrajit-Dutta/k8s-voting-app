# K8s Kind Voting App

A production-style, multi-service voting application deployed on Kubernetes using Kind, with GitOps (Argo CD) and observability (Prometheus + Grafana).

## Tech Stack

- Frontend voting app: Python (Flask)
- Results app: Node.js
- Worker service: .NET
- Queue: Redis
- Database: PostgreSQL
- Container runtime/orchestration: Docker, Kubernetes
- GitOps: Argo CD
- Observability: kube-prometheus-stack

## What This Project Demonstrates

- Multi-container local development with Docker Compose
- Kubernetes deployments and services for a polyglot microservices app
- End-to-end flow: vote -> queue -> worker -> database -> real-time results
- Local cluster operations with Kind
- GitOps and monitoring setup on the same cluster

## Architecture

![Architecture diagram](k8s-kind-voting-app.png)

## Repository Structure

- `vote/` - Python voting frontend
- `result/` - Node.js result dashboard
- `worker/` - .NET background worker
- `k8s-specifications/` - Kubernetes manifests
- `kind-cluster/` - Kind and cluster helper scripts/docs
- `healthchecks/` - DB/Redis health checks
- `seed-data/` - Optional vote generator

## Run Locally With Docker Compose

### Development (build from source)

```bash
docker compose up -d --build
```

Apps:
- Vote: http://localhost:5002
- Result: http://localhost:5001

Optional seed profile:

```bash
docker compose --profile seed up -d
```

### Prebuilt Images

```bash
docker compose -f docker-compose.prod.yml up -d
```

## Run on Kubernetes (Kind)

### 1. Create cluster

```bash
kind create cluster --config=kind-cluster/config.yml
kubectl get nodes
```

### 2. Deploy app

```bash
kubectl apply -f k8s-specifications/
kubectl get pods,svc
```

### 3. Access services

```bash
kubectl port-forward service/vote 5000:5000 --address=0.0.0.0
kubectl port-forward service/result 5001:5001 --address=0.0.0.0
```

## Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward -n argocd service/argocd-server 8443:443
```

## Monitoring (Prometheus + Grafana)

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm install kind-prometheus prometheus-community/kube-prometheus-stack --namespace monitoring
```

Monitoring UI examples:

- Prometheus: `kubectl port-forward -n monitoring svc/kind-prometheus-kube-prome-prometheus 9090:9090`
- Grafana: `kubectl port-forward -n monitoring svc/kind-prometheus-grafana 31000:80`

## Observability Snapshots

![Grafana diagram](grafana.png)
![Prometheus diagram](prometheus.png)



