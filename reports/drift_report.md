# Drift Report (AI381 Lab 5)

- **Argo CD Status:** Synced / Degraded (check after tunnel IP assignment)
- **Gateway Status:** churn-gateway tunnel started via minikube tunnel
- **Root Cause:** Local Minikube image load + manual imagePullPolicy=IfNotPresent patch after ghcr.io denied/ImagePullBackOff; initial AddressNotAssigned before minikube tunnel; legacy churn-api pods present in default namespace.
- **Remediation:** Keep minikube tunnel active during testing, commit imagePullPolicy/tag strategy in Git, remove duplicate default workload if unintended, and re-verify Argo CD health.
