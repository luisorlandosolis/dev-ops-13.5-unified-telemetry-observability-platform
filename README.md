# Dev-Ops-13.5: Unified Telemetry & OpenTelemetry Observability Platform

**GitOps-managed OpenTelemetry observability control plane for bare-VM Kubernetes (`kubeadm`), providing unified infrastructure metrics, distributed tracing, and structured logging for AIOps root-cause remediation (`Dev-Ops-14`).**

---

![System Architecture Diagram](docs/images/system-architecture.jpg)

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white)
![cert-manager](https://img.shields.io/badge/cert--manager-326CE5?style=flat&logo=kubernetes&logoColor=white)

## 1. Overview & Executive Summary

Modern platform engineering requires deterministic correlation between infrastructure health, distributed request traces, and structured logs without introducing circular failure modes.

`Dev-Ops-13.5` solves telemetry fragmentation across a multi-node bare-VM `kubeadm` cluster (`control-01`, `worker-01`, `worker-02`) using the **OpenTelemetry Operator (`opentelemetry.io/v1beta1`)** and a **Two-Tier Layered Collector Architecture**. It decouples node scraping, single-writer cluster collection, TraceID-consistent routing, and stateful tail sampling—feeding **Prometheus**, **Grafana Tempo**, and **Grafana Loki** under full **Dev-Ops-12** policy and network governance.

> **Security & Sanitization Design:** All manifests and documentation are production-ready and free of private RFC1918 IPs, internal hostnames, and private DNS zones. Environment-specific endpoints resolve at runtime via Kubernetes DNS, Downward API variables (`status.hostIP`), and out-of-band `Secret` / `ConfigMap` injection (`otel-gateway-secrets`), enforced by a local `pre-commit` leak-prevention hook.

### Architectural Design Principles
* **Out-of-Band Push Egress (Zero Circular Dependencies):** Collectors push telemetry outbound to an external monitoring host (`prometheusremotewrite`, OTLP) so telemetry ingestion does not depend on inbound cluster scraping.
* **Unified `k8sattributes` Correlation:** Workloads, NGINX Ingress, and host collectors share standardized Kubernetes metadata (`service.name`, `k8s.pod.name`, `k8s.namespace.name`, `deployment.environment`), enabling seamless pivoting across metrics, Tempo traces, and Loki logs into `Dev-Ops-14` RAG-assisted root-cause triage.

---

## 2. Architecture & Control Flow

### Phase 1–2 Live Metrics Pipeline (Currently Deployed)

~~~text
  KUBERNETES CLUSTER (3 Nodes)                                 EXTERNAL MONITORING HOST
┌───────────────────────────────────────────────────────┐      ┌──────────────────────────────────┐
│                                                       │      │                                  │
│  [control-01] ──┐                                     │      │                                  │
│  [worker-01]  ──┼─► [ Node Agents ]                   │      │                                  │
│  [worker-02]  ──┘   (DaemonSet: 3/3)                  │      │                                  │
│                      • hostmetrics (/hostfs)          │      │                                  │
│                      • kubeletstats (:10250)          │      │                                  │
│                             │                         │      │                                  │
│                        OTLP gRPC (:4317)              │      │                                  │
│                             ▼                         │      │                                  │
│                   [ Cluster Gateway ]                 │ OTLP │         [ Prometheus ]           │
│                   (StatefulSet: 1/1)                  ├─────►│  (:9090/api/v1/write Receiver)   │
│                    • k8sattributes                    │ Push │                │                 │
│                    • memory_limiter / batch           │      │                ▼                 │
│                    • Reads K8s Secret                 │      │          [ Grafana ]             │
│                                                       │      │   (10-Panel Unified Dashboard)   │
│  [ ArgoCD ] ◄── Watches Public GitHub Repo (main)     │      │                                  │
│   └─ Reconciles: otel-foundation, otel-operator,      │      │                                  │
│                  otel-collectors                      │      │                                  │
└───────────────────────────────────────────────────────┘      └──────────────────────────────────┘
~~~

### Target Full-Stack Two-Tier Layered Collector Topology (Phases 1–5)

~~~text
[ Kubernetes Nodes (kubeadm) ]                    [ Central Gateway & Backends ]
+-----------------------------------+             +--------------------------------------+
| Node Agent (DaemonSet)            |  OTLP gRPC  | Tier-1 Load-Balancing Collector      |
| - Scrapes /var/log/pods & kubelet |------------>| - Routes spans by TraceID            |
| - Injects k8sattributes metadata  |   (:4317)   |   (Headless Service DNS hashing)     |
+-----------------------------------+             +------------------+-------------------+
                                                                     |
+-----------------------------------+             +------------------v-------------------+
| Cluster Collector (Deployment x1) |  OTLP gRPC  | Tier-2 Gateway Collector (StatefulSet|
| - Single-writer for K8s Events    |------------>|   otelcol-contrib + Tail Sampling)   |
| - Scrapes K8s API / cluster state |   (:4317)   | - 100% ERROR/slow; 10% healthy 200s  |
+-----------------------------------+             | - Generates spanmetrics RED metrics  |
                                                  +------+---------------+----------+----+
+-----------------------------------+                    |               |          |
| App Pods (Python, NGINX, etc.)    |                    v               v          v
| - OTel Operator Auto-Injected SDK |             +-------------+ +----------+ +--------+
+-----------------------------------+             | Prometheus  | |  Tempo   | |  Loki  |
                                                  +-------------+ +----------+ +--------+
~~~

---

## 3. Technology Stack & Infrastructure Inventory

| Layer | Technologies & Standards | Live / Target Specification |
| :--- | :--- | :--- |
| **Orchestration & GitOps** | `kubeadm` bare-VM cluster (`control-01`, `worker-01`, `worker-02`), ArgoCD | Reconciles `00-observability-namespace`, `00-otel-foundation`, `01-otel-operator`, `02-otel-collectors` from GitHub `main`. |
| **Telemetry Control Plane** | OpenTelemetry Operator (`opentelemetry.io/v1beta1`), `otelcol-contrib` | Watches `OpenTelemetryCollector` CRs and generates DaemonSets, StatefulSets, Services, and ConfigMaps. |
| **Edge & Gateway Collectors** | `otel-node-agent` (`DaemonSet`), `otel-cluster-gateway` (`StatefulSet`) | Edge scrapes `/hostfs` and `https://${env:K8S_NODE_IP}:10250`; Gateway enriches `k8sattributes` and exports metrics/traces/logs. |
| **Auto-Instrumentation** | Zero-code Python OTel SDK injection (`parentbased_always_on`), NGINX Ingress OTLP | Mutating webhook injects `OTEL_*` variables; NGINX propagates `traceparent` headers (Phase 5). |
| **Storage & Visualization** | Prometheus (`:9090`), Grafana (`:3000`), Grafana Tempo, Grafana Loki | External monitoring host with `--web.enable-remote-write-receiver` and 10-panel unified dashboard (`devops-13-5-k8s`). |
| **Governance & Security** | Kyverno policies (`Dev-Ops-12`), `cert-manager` PKI, `NetworkPolicy`, `pre-commit` hook | Admission webhook TLS, namespace-scoped `NetworkPolicy` (`:4317`/`:4318`), and out-of-band `otel-gateway-secrets`. |

---

## 4. Key Capabilities & Engineering Standards

1. **Exclusive `opentelemetry.io/v1beta1` CRDs:** Legacy `v1alpha1` retired; `spec.python.image` explicitly pinned.
2. **TraceID-Consistent Headless Load Balancing:** Tier-1 `loadbalancing` exporter (`routing_key: traceID`) targets a Headless Service (`clusterIP: None`) via `dns`/`k8s` resolution.
3. **Zero SDK Head-Sampling (`parentbased_always_on`):** 100% of spans reach the Tier-2 Gateway before tail sampling.
4. **Memory-Safe Gateway Pipeline Ordering:** `memory_limiter` (first) -> `k8sattributes` / `tail_sampling` -> `batch` (last), sized to pod memory limits.
5. **Unified `k8sattributes` Correlation:** Consistent `service.name`, `k8s.pod.name`, `k8s.namespace.name`, and `deployment.environment` across metrics, traces, and logs.
6. **Full `Dev-Ops-12` Governance & Leak Prevention:** Resource requests/limits, standard labels, `cert-manager` webhook PKI, namespace-scoped `NetworkPolicy` (`:4317`/`:4318`), and local `.git/hooks/pre-commit` RFC1918 IP scanning.

---

## 5. Live Pipeline Configuration Details (Phases 1 & 2)

### A. RBAC (`manifests/collectors/00-rbac.yaml`)
Grants the `otel-collector` ServiceAccount cluster-wide read permissions required by both collector tiers:
* **`nodes/stats`, `nodes/proxy`, `nodes/metrics`:** Enables `otel-node-agent` to authenticate against the Kubelet `/stats/summary` endpoint on port `10250` using its ServiceAccount token.
* **`pods`, `namespaces`, `nodes`, `replicasets`, `deployments` (`get`, `list`, `watch`):** Enables `otel-cluster-gateway`'s `k8sattributes` processor to resolve pod IPs into human-readable Kubernetes metadata.

### B. Edge Node Agent (`manifests/collectors/02-node-agent.yaml`)
* **Deployment Mode:** `daemonset` across all cluster nodes (`control-01`, `worker-01`, `worker-02`).
* **Downward API Injection:**
  ```yaml
  env:
    - name: K8S_NODE_IP
      valueFrom:
        fieldRef:
          fieldPath: status.hostIP
  ```
* **Receivers (`collection_interval: 30s`):**
  * **`hostmetrics`:** Mounts `/` as `/hostfs` (`readOnly: true`, `HostToContainer`) and collects `cpu` (with `system.cpu.utilization` enabled), `memory`, `disk`, `filesystem`, and `network`.
  * **`kubeletstats`:** Scrapes `https://${env:K8S_NODE_IP}:10250` (`auth_type: serviceAccount`, `insecure_skip_verify: true`) for node, pod, and container resource metrics.
* **Processors & Exporter:** `memory_limiter` (`96 MiB` limit / `24 MiB` spike), `resourcedetection` (`[env, system]`), `batch` (`send_batch_size: 500`, `timeout: 10s`), exporting via `otlp` gRPC to `otel-cluster-gateway-collector.observability.svc.cluster.local:4317`.

### C. Cluster Gateway (`manifests/collectors/01-cluster-gateway.yaml`)
* **Deployment Mode:** `statefulset` (`1` replica) in `observability`.
* **Secret Injection:** Loads `PROMETHEUS_REMOTE_WRITE_URL` from Kubernetes Secret `otel-gateway-secrets` via `envFrom`.
* **Pipeline:** `otlp` receiver (`:4317` gRPC, `:4318` HTTP) -> `memory_limiter` -> `k8sattributes` (`k8s.pod.name`, `k8s.pod.uid`, `k8s.deployment.name`, `k8s.namespace.name`, `k8s.node.name`) -> `batch` -> `prometheusremotewrite` (`${env:PROMETHEUS_REMOTE_WRITE_URL}`).

---

## 6. Grafana Dashboard Specification (`dashboards/kubernetes-unified-telemetry.json`)

* **Dashboard Title:** `DevOps 13.5 - Kubernetes Unified Telemetry`
* **UID:** `devops-13-5-k8s` | **Auto-Refresh:** `30s`
* **Verified Live Cluster Baseline:** `3` active monitored nodes, `72` active monitored pods, `~7.32 GiB` cluster memory working set, and `~12.5%` average CPU utilization.

![Grafana Unified Telemetry Dashboard](docs/images/grafana-unified-telemetry.jpg)

| Panel # | Title | Type | PromQL Query |
| :---: | :--- | :--- | :--- |
| **1** | Active Monitored Nodes | Stat | `count(k8s_node_memory_working_set_bytes)` |
| **2** | Active Monitored Pods | Stat | `count(k8s_pod_memory_working_set_bytes)` |
| **3** | Cluster Memory Working Set | Stat (bytes) | `sum(k8s_node_memory_working_set_bytes)` |
| **4** | Cluster Avg CPU Utilization | Stat (percentunit) | `avg(system_cpu_utilization_ratio)` |
| **5** | Node CPU Utilization (%) | Time Series | `avg by (host_name) (system_cpu_utilization_ratio)` |
| **6** | Node Memory Working Set | Time Series | `k8s_node_memory_working_set_bytes` |
| **7** | Pod Memory Working Set by Namespace | Time Series | `sum by (k8s_namespace_name) (k8s_pod_memory_working_set_bytes)` |
| **8** | Top 10 Pods by CPU Utilization | Time Series | `topk(10, sum by (k8s_namespace_name, k8s_pod_name) (k8s_pod_cpu_utilization_ratio))` |
| **9** | Node Network Receive/Transmit (Bytes/sec) | Time Series | `sum by (host_name, direction) (rate(system_network_io_bytes_total[2m]))` |
| **10** | Node Filesystem Usage (%) | Time Series | `sum by (k8s_node_name) (k8s_node_filesystem_usage_bytes) / sum by (k8s_node_name) (k8s_node_filesystem_capacity_bytes)` |

---

## 7. Validation & Behavioral Proof

![ArgoCD OpenTelemetry Collectors Synced](docs/images/otel-collectors-synced.jpg)


* **[Phase 1 — Webhook & Admission Control (Verified)]:** `cert-manager` self-signed and webhook PKI certificates issued (`Ready=True`) and `opentelemetry.io/v1beta1` CRDs reconciled cleanly in `observability`.
* **[Phase 2 — Edge & Gateway Metrics Pipeline (Verified)]:** `otel-node-agent` DaemonSet running `3/3` across `control-01`, `worker-01`, and `worker-02`; `otel-cluster-gateway` StatefulSet running `1/1` and exporting `k8s_*` and `system_*` metrics to Prometheus (`3` nodes, `72` pods live in Grafana).
* **[Phase 3 — Headless DNS Routing & Tail Sampling (Planned)]:** Verify `otel-gateway-headless` resolves individual StatefulSet pod endpoints, 100% of injected HTTP 500/latency spans are retained in Tempo, and healthy HTTP 200 traces sample at 10%.
* **[Phase 4 — Storage Persistence & RED Metrics (Planned)]:** Validate Tempo/Loki storage persistence across pod restarts and confirm `traces_spanmetrics_calls_total` populates in Prometheus.
* **[Phase 5 — End-to-End Trace Propagation & Network Isolation (Planned)]:** Verify mutating webhook injects `OTEL_*` variables into instrumented pods, NGINX edge `traceparent` headers propagate end-to-end, and unauthorized cross-namespace traffic on `:4317`/`:4318` is blocked by `NetworkPolicy`.

![Kubernetes Observability Namespace Pods](docs/images/kubectl-observability-pods.jpg)

### Live Verification Commands
```bash
# 1. Verify ArgoCD Sync & Health Status (Expected: Synced / Healthy)
kubectl get applications -n argocd | grep otel

# 2. Verify Collector Workloads (Expected: operator 2/2, gateway 1/1, node-agent 3/3)
kubectl get pods,daemonset,statefulset -n observability

# 3. Verify Live Kubernetes Metrics in Prometheus
curl -s 'http://<PROMETHEUS_HOST>:9090/api/v1/label/__name__/values' | grep -o '"k8s_[^"]*"' | head -n 15
```

---

## 8. Lessons Learned & Engineering Resolutions

* **Why `ClusterIP` Breaks Tail Sampling:** Standard Kubernetes `ClusterIP` services load-balance at the L4 TCP/gRPC connection level, scattering spans belonging to the same `TraceID` across different Gateway pods and corrupting tail-sampling decisions. Enforcing a Headless Service (`clusterIP: None`) with Tier-1 `loadbalancing` exporter resolves endpoints directly per `TraceID`.
* **Runtime Secret Injection for Public GitOps:** Decoupling external metrics/storage endpoints into cluster-local `Secret` objects (`otel-gateway-secrets`) keeps public manifests 100% free of private IPs while remaining directly deployable by ArgoCD.
* **`kubeletstats` DNS Lookup Resolution (`status.hostIP`):** `kubeletstats` defaulted to scraping node hostnames (`spec.nodeName`), which were not registered in CoreDNS (`lookup <worker-node> on 10.96.0.10:53: no such host`). Injecting `K8S_NODE_IP` via the Kubernetes Downward API and targeting `https://${env:K8S_NODE_IP}:10250` resolved scraping across all 3 nodes.
* **ArgoCD Custom Lua Health Check for `OpenTelemetryCollector` CRDs:** ArgoCD lacked a built-in health check for `opentelemetry.io/v1beta1/OpenTelemetryCollector`, leaving `otel-collectors` stuck in `Progressing`. Patching `argocd-cm` with `resource.customizations.health.opentelemetry.io_OpenTelemetryCollector` accurately reflects `Healthy` status upon reconciliation.
* **Programmatic YAML Generation Over Raw SSH Pastes:** Large raw heredoc pastes over SSH truncated trailing lines and altered list indentation, causing ArgoCD YAML unmarshal failures. Generating and validating manifests via Python (`yaml.safe_dump` / `yaml.safe_load`) eliminated syntax drift.

---

## 9. Repository Structure & 5-Phase Roadmap

~~~text
dev-ops-13.5-unified-telemetry-observability-platform/
├── argocd/
│   ├── root-app.yaml                          # App-of-Apps root controller (Phases 1–5)
│   ├── apps/                                  # Active Phase 1–2 ArgoCD Applications (Synced / Healthy)
│   │   ├── 00-observability-namespace.yaml    # Target observability namespace sync
│   │   ├── 00-otel-foundation.yaml            # cert-manager & self-signed PKI issuers
│   │   ├── 01-otel-operator.yaml              # OpenTelemetry Operator deployment
│   │   └── 02-otel-collectors.yaml            # Collector RBAC, CRDs & ingress reconciliation
│   └── applications/                          # Staged Full-Stack ArgoCD Applications (Phases 1–5)
│       ├── 00-observability-namespace.yaml
│       ├── 01-otel-operator.yaml
│       ├── 02-otel-collectors.yaml
│       ├── 03-telemetry-backends.yaml
│       └── 04-instrumentation-governance.yaml
├── manifests/                                 # Active Phase 1–2 Live Cluster Manifests
│   ├── foundation/
│   │   ├── 00-namespace.yaml                  # observability namespace definition
│   │   └── 01-selfsigned-issuer.yaml          # cert-manager ClusterIssuer / Issuer
│   ├── operator/
│   │   ├── kustomization.yaml                 # Operator Kustomize overlay
│   │   ├── upstream-operator.yaml             # OpenTelemetry Operator manifests
│   │   ├── values.yaml                        # Operator configuration values
│   │   └── webhook-issuer.yaml                # Admission webhook PKI certificate
│   └── collectors/
│       ├── 00-rbac.yaml                       # ServiceAccount, ClusterRole & ClusterRoleBinding
│       ├── 01-cluster-gateway.yaml            # OpenTelemetryCollector (mode: statefulset)
│       ├── 02-node-agent.yaml                 # OpenTelemetryCollector (mode: daemonset)
│       └── otlp-ingress.yaml                  # OTLP ingestion routing
├── gitops/                                    # Staged Phase 3–5 Full-Stack Manifests
│   ├── operator/
│   │   ├── certificate.yaml                   # Private CA webhook TLS certificate
│   │   └── values.yaml                        # Operator values
│   ├── collectors/
│   │   ├── node-agent-daemonset.yaml          # Edge DaemonSet collector
│   │   ├── cluster-collector.yaml             # Single-writer K8s event collector
│   │   ├── lb-tier-deployment.yaml            # Tier-1 TraceID load-balancing collector
│   │   ├── gateway-headless-svc.yaml          # Headless Service (clusterIP: None) for TraceID hashing
│   │   └── gateway-statefulset.yaml           # Tier-2 tail-sampling StatefulSet gateway
│   ├── backends/
│   │   ├── tempo.yaml                         # Grafana Tempo distributed tracing backend
│   │   ├── loki.yaml                          # Grafana Loki log aggregation backend
│   │   └── grafana-datasources.yaml           # Correlated Prometheus/Tempo/Loki datasources
│   ├── instrumentation/
│   │   ├── python-instrumentation.yaml        # Zero-code Python OTel SDK auto-instrumentation
│   │   └── nginx-otel-config.yaml             # NGINX Ingress OTLP trace propagation
│   └── governance/
│       ├── network-policies.yaml              # Namespace-scoped NetworkPolicy (:4317 / :4318)
│       └── otel-ingress.yaml                  # External OTLP ingress routing
├── dashboards/
│   └── kubernetes-unified-telemetry.json      # 10-panel Grafana dashboard JSON (UID: devops-13-5-k8s)
├── docs/
│   ├── build-plan.md                          # Phased architecture & rollout specification
│   ├── telemetry-attribute-catalog.md         # Standardized k8sattributes & resource schema
│   ├── discovery/                             # Cluster & telemetry discovery notes
│   └── runbooks/                              # Operational & troubleshooting runbooks
└── README.md
~~

| Phase | Milestone | Repository Manifests | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Operator & PKI Foundation | `argocd/apps/00-*`, `01-*`, `manifests/foundation/*`, `manifests/operator/*` | **Completed & Verified** |
| **Phase 2** | Edge Node Agent, Gateway & Unified Metrics | `argocd/apps/02-*`, `manifests/collectors/*`, `dashboards/kubernetes-unified-telemetry.json` | **Completed & Verified** |
| **Phase 3** | Tier-1 LB & Tier-2 Tail-Sampling Gateway | `gitops/collectors/lb-tier-deployment.yaml`, `gateway-headless-svc.yaml`, `gateway-statefulset.yaml` | Staged (Activation Pending) |
| **Phase 4** | Tempo, Loki, & `spanmetrics` RED Integration | `argocd/applications/03-telemetry-backends.yaml`, `gitops/backends/*` | Staged (Activation Pending) |
| **Phase 5** | Auto-Instrumentation, Edge Tracing, & Governance | `argocd/applications/04-instrumentation-governance.yaml`, `gitops/instrumentation/*`, `gitops/governance/*` | Staged (Activation Pending) |
