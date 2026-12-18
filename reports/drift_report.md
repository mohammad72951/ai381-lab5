# Drift Report (AI381 Lab 5)

- **Argo CD Status:** Synced / Degraded
- **Gateway Status:** churn-gateway has PROGRAMMED=False
- **Root Cause:** Local Minikube image load + manual imagePullPolicy=IfNotPresent patch after ghcr.io denied/ImagePullBackOff; unprogrammed Gateway (churn-gateway); legacy churn-api pods present in default namespace.
- **Remediation:** Inspect gateway conditions/Envoy logs, commit imagePullPolicy/tag strategy in Git, remove duplicate default workload if unintended, and re-verify Argo CD health.
