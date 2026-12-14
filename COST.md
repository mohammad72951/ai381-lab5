# Cost Analysis - Lab 5

## Local Kubernetes (Minikube)
- Compute & Storage: Local workstation resources (0 cloud billing).
- Churn API resources: requests 100m CPU / 128Mi RAM, limits 500m CPU / 512Mi RAM, HPA 1-3 replicas.
- Monitoring stack: kube-prometheus-stack (Prometheus, Grafana, Alertmanager, kube-state-metrics, node-exporter) running locally.

## Cloud Deployment (Azure Container Apps)
- Scales to zero or active vCPU/GiB-seconds when `DEPLOY_TO_AZURE=true` is enabled in CI/CD.
- GHCR image storage: container images tagged by commit SHA.
