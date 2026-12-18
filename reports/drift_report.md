# Drift Report (AI381 Lab 5)

- **Argo CD Status:** Synced / Degraded
- **Gateway Status:** churn-gateway has PROGRAMMED=False (Reason: AddressNotAssigned - No addresses have been assigned to the Gateway; Listener http is Accepted/Programmed with 1 attached HTTPRoute)
- **Root Cause:** Local Minikube image load + manual imagePullPolicy=IfNotPresent patch after ghcr.io denied/ImagePullBackOff; missing LoadBalancer IP assignment (minikube tunnel not running); legacy churn-api pods present in default namespace.
- **Remediation:** Run minikube tunnel in a separate terminal to assign an external IP, commit imagePullPolicy/tag strategy in Git, remove duplicate default workload if unintended, and re-verify Argo CD health.
