# Dev-Ops-13.5 Operational & Troubleshooting Runbook

Standardized diagnostic procedures for verifying GitOps reconciliation, OpenTelemetry Collector health, Kubelet scraping, and Prometheus Remote Write ingestion across the 3-node bare-VM `kubeadm` cluster (`control-01`, `worker-01`, `worker-02`).

> **Sanitization Policy:** All commands use placeholder tokens (`<PROMETHEUS_HOST>`, `<WORKER_NODE>`, `<COREDNS_CLUSTER_IP>`) and Kubernetes DNS names. Never hardcode private RFC1918 IP addresses into committed runbooks or manifests.

---

## 1. Routine Health Verification Checklist

### A. ArgoCD Application Sync & Health Status
Verify all active Phase 1–2 ArgoCD applications report `Synced` and `Healthy`:

~~bash
kubectl get applications -n argocd -o wide | grep -E 'NAME|otel|observability'
~~

* **Expected Output:**
  * `00-observability-namespace`: `Synced` / `Healthy`
  * `00-otel-foundation`: `Synced` / `Healthy`
  * `01-otel-operator`: `Synced` / `Healthy`
  * `02-otel-collectors`: `Synced` / `Healthy`

### B. OpenTelemetry Operator & Collector Workloads
Confirm the operator controller, edge `DaemonSet`, and centralized `StatefulSet` gateway are running across all cluster nodes:

~~bash
kubectl get pods,daemonset,statefulset,endpoints -n observability -o wide
~~

* **Expected Output:**
  * `deployment.apps/opentelemetry-operator-controller-manager`: `1/1` (`2/2` containers Ready)
  * `daemonset.apps/otel-node-agent-collector`: `3/3` DESIRED/CURRENT/READY (`control-01`, `worker-01`, `worker-02`)
  * `statefulset.apps/otel-cluster-gateway-collector`: `1/1` READY (`otel-cluster-gateway-collector-0`)
  * `endpoints/otel-cluster-gateway-collector`: Resolves to the pod IP on ports `4317` (OTLP gRPC) and `4318` (OTLP HTTP)

### C. Secret & PKI Certificate Readiness
Confirm webhook TLS certificates and runtime secrets exist in `observability`:

~~bash
kubectl get certificates -n observability
kubectl get secret otel-gateway-secrets -n observability -o jsonpath='{.data}' | jq 'keys'
~~

* **Expected Output:** All `Certificate` resources report `READY=True`, and `otel-gateway-secrets` contains `PROMETHEUS_REMOTE_WRITE_URL`.

### D. End-to-End Prometheus Ingestion Check
Verify live `k8s_*` and `system_*` time series are actively landing on the external Prometheus server:

~~bash
curl -s http://<PROMETHEUS_HOST>:9090/api/v1/status/flags | jq -r '.data["web.enable-remote-write-receiver"]'
curl -sG http://<PROMETHEUS_HOST>:9090/api/v1/query --data-urlencode 'query=count(k8s_node_memory_working_set_bytes)' | jq -r '.data.result[0].value[1]'
curl -sG http://<PROMETHEUS_HOST>:9090/api/v1/query --data-urlencode 'query=count(k8s_pod_memory_working_set_bytes)' | jq -r '.data.result[0].value[1]'
~~

---

## 2. Incident Troubleshooting Procedures

### Scenario 1: ArgoCD Application Stuck in `Progressing` or `Degraded`
**Symptom:** `02-otel-collectors` remains `Progressing` in ArgoCD even though `otel-node-agent-collector` and `otel-cluster-gateway-collector` pods are `Running`.

1. **Inspect ArgoCD conditions & Lua health check in `argocd-cm`:**
   ```bash
   kubectl describe application 02-otel-collectors -n argocd
   kubectl get configmap argocd-cm -n argocd -o jsonpath='{.data.resource\.customizations\.health\.opentelemetry\.io_OpenTelemetryCollector}'
   ```
2. **Remediation:** Trigger a hard refresh once the `OpenTelemetryCollector` Lua health check is present in `argocd-cm`:
   ```bash
   kubectl annotate application 02-otel-collectors -n argocd argocd.argoproj.io/refresh=hard --overwrite
   ```

### Scenario 2: `kubeletstats` Receiver Failing to Scrape Kubelet (`:10250`)
**Symptom:** `otel-node-agent` logs show `lookup <WORKER_NODE> on <COREDNS_CLUSTER_IP>:53: no such host` or `403 Forbidden`.

1. **Verify `K8S_NODE_IP` Downward API injection & `nodes/stats` RBAC:**
   ```bash
   kubectl get pods -n observability -l app.kubernetes.io/instance=observability.otel-node-agent -o custom-columns=POD:.metadata.name,NODE:.spec.nodeName,HOST_IP:.status.hostIP
   kubectl auth can-i get nodes/stats --as=system:serviceaccount:observability:otel-collector
   ```
2. **Remediation:** Ensure `manifests/collectors/02-node-agent.yaml` sets `endpoint: "https://${env:K8S_NODE_IP}:10250"` with `auth_type: serviceAccount` and `insecure_skip_verify: true`.

### Scenario 3: Gateway OTLP Export Failures (`prometheusremotewrite`)
**Symptom:** Node Agents are healthy, but Grafana panels show `No data` or stale timestamps.

1. **Inspect gateway logs & recreate out-of-band secret if missing:**
   ```bash
   kubectl logs statefulset/otel-cluster-gateway-collector -n observability --tail=100
   kubectl create secret generic otel-gateway-secrets \
     -n observability \
     --from-literal=PROMETHEUS_REMOTE_WRITE_URL="http://<PROMETHEUS_HOST>:9090/api/v1/write" \
     --dry-run=client -o yaml | kubectl apply -f -
   kubectl rollout restart statefulset/otel-cluster-gateway-collector -n observability
   ```

### Scenario 4: `cert-manager` Webhook TLS Errors (`x509`)
**Symptom:** ArgoCD sync fails with `failed calling webhook "mopentelemetrycollector.kb.io": x509: certificate signed by unknown authority`.

1. **Verify `Certificate` `READY=True` and refresh webhook `caBundle`:**
   ```bash
   kubectl get certificate,issuer -n observability
   kubectl rollout restart deployment/opentelemetry-operator-controller-manager -n observability
   ```
