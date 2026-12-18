# Cost Analysis (AI381 Lab 5)

- **Observed Workloads (kubectl top pods -A):**
  - churn (2 pods): ~241m CPU, ~245Mi RAM
  - default legacy churn-api (2 pods): ~6m CPU, ~317Mi RAM
  - monitoring (Grafana/Prometheus/Alertmanager/exporters): ~44m CPU, ~1145Mi RAM
  - argocd (7 pods): ~26m CPU, ~342Mi RAM
  - envoy-gateway-system (2 pods): ~13m CPU, ~122Mi RAM
- **Optimization Actions:** Remove duplicate churn-api in default, set explicit CPU/memory requests & limits, and tune Prometheus/Grafana retention for dev/Minikube.
