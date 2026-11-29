# Dev-Ops-13.5: Unified Telemetry & OpenTelemetry Observability Platform

**GitOps-managed OpenTelemetry observability control plane for bare-VM Kubernetes (`kubeadm`), bridging deterministic readiness detection (`Dev-Ops-13`) and AIOps root-cause remediation (`Dev-Ops-14`).**

---

## 1. Overview & Executive Summary

Modern platform engineering requires deterministic correlation between infrastructure health, distributed request traces, and structured logs without introducing circular failure modes.

`Dev-Ops-13.5` solves telemetry fragmentation across a multi-node bare-VM `kubeadm` cluster (`Dev-Ops-10`) using the **OpenTelemetry Operator (`opentelemetry.io/v1beta1`)** and a **Two-Tier Layered Collector Architecture**. It decouples node scraping, single-writer cluster collection, TraceID-consistent routing, and stateful tail sampling—feeding **Prometheus**, **Grafana Tempo**, and **Grafana Loki** under full **Dev-Ops-12** policy and network governance.

> **Security & Sanitization Design:** All manifests are production-ready and free of private RFC1918 IPs, internal hostnames, and private DNS zones. Environment-specific endpoints resolve at runtime via Kubernetes DNS, Downward API variables, and out-of-band `Secret` / `ConfigMap` injection.

### Ecosystem Progression
* **Dev-Ops-13 (Resilience & Readiness):** Out-of-band SSH probes from a dedicated bastion evaluate Data (`Dev-Ops-08`), Policy/PKI (`Dev-Ops-12`), Identity/SSO (`Dev-Ops-15`), and Application Health—emitting readiness stages to ArgoCD and gauges to Prometheus.
* **Dev-Ops-13.5 (This Platform):** In-cluster distributed tracing, metrics, and log aggregation built on `opentelemetry.io/v1beta1` CRDs with zero-code Python auto-instrumentation and tail-based error capture.
* **Dev-Ops-14 (AIOps & Remediation):** Consumes readiness drift alerts from `Dev-Ops-13` alongside correlated traces, logs, and RED metrics from `Dev-Ops-13.5` for RAG-assisted root-cause triage.

---

## 2. Architecture & Control Flow

### Dual-Path Integration (Zero Circular Dependencies)
* **Path A — Out-of-Band Readiness (`Dev-Ops-13` -> ArgoCD & Grafana):** Read-only probes execute from an external bastion outside Kubernetes so recovery detection survives a total cluster or CNI outage.
* **Path B — In-Cluster Telemetry (`Dev-Ops-13.5` -> Grafana & `Dev-Ops-14`):** Workloads and NGINX Ingress emit OTLP telemetry into `Dev-Ops-13.5`. Operators and `Dev-Ops-14` pivot via shared `k8sattributes` (`service.name`, `k8s.pod.name`, `k8s.namespace.name`) into Tempo traces and Loki logs.

### Two-Tier Layered Collector Topology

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

## 3. Technology Stack

| Layer | Technologies & Standards |
| :--- | :--- |
| **Orchestration & GitOps** | `kubeadm` bare-VM cluster, ArgoCD App-of-Apps (`https://kubernetes.default.svc`) |
| **Telemetry Control Plane** | OpenTelemetry Operator (`opentelemetry.io/v1beta1`), `otelcol-contrib` |
| **Auto-Instrumentation** | Zero-code Python OTel SDK injection (`parentbased_always_on`), NGINX Ingress OTLP module |
| **Storage & Visualization** | Grafana Tempo (traces), Grafana Loki (logs), Prometheus (RED metrics), Grafana, SMB CSI Volumes |
| **Governance & Security** | Kyverno admission policies (`Dev-Ops-12`), `cert-manager` private CA webhook TLS, Kubernetes `NetworkPolicy` (`:4317` / `:4318`) |

---

## 4. Key Capabilities & Engineering Standards

1. **Exclusive `opentelemetry.io/v1beta1` CRDs:** Legacy `v1alpha1` retired; `spec.python.image` explicitly pinned.
2. **TraceID-Consistent Headless Load Balancing:** Tier-1 `loadbalancing` exporter (`routing_key: traceID`) targets a Headless Service (`clusterIP: None`) via `dns`/`k8s` resolution.
3. **Zero SDK Head-Sampling (`parentbased_always_on`):** 100% of spans reach the Tier-2 Gateway before tail sampling.
4. **Memory-Safe Gateway Pipeline Ordering:** `memory_limiter` (first) -> `tail_sampling` -> `batch` (last), sized to pod memory limits.
5. **Unified `k8sattributes` Correlation:** Consistent `service.name`, `k8s.pod.name`, `k8s.namespace.name`, and `deployment.environment` across metrics, traces, and logs.
6. **Full `Dev-Ops-12` Governance:** Resource requests/limits, standard labels, `cert-manager` webhook PKI, SMB CSI PVCs, and namespace-scoped `NetworkPolicy` (`:4317` / `:4318`).

---

## 5. Validation & Behavioral Proof

*(Populated incrementally as Phases 1–5 are deployed and verified against live cluster workloads)*

* **[Phase 1 — Webhook & Admission Control]:** Verify `cert-manager` private CA certificate issuance (`Ready=True`) and Kyverno policy acceptance across all `observability` manifests.
* **[Phase 2 — Single-Writer Cluster State]:** Confirm `node-agent` DaemonSet schedules across all cluster nodes while `cluster-collector` runs strictly at `replicas: 1` without duplicate Kubernetes event ingestion.
* **[Phase 3 — Headless DNS Routing & Tail Sampling]:** Verify `otel-gateway-headless` resolves individual StatefulSet pod endpoints, 100% of injected HTTP 500/latency spans are retained in Tempo, and healthy HTTP 200 traces sample at 10%.
* **[Phase 4 — Storage Persistence & RED Metrics]:** Validate Tempo/Loki SMB CSI PVCs remain `Bound` across pod restarts and `traces_spanmetrics_calls_total` populates in Prometheus.
* **[Phase 5 — End-to-End Trace Propagation & Network Isolation]:** Verify mutating webhook injects `OTEL_*` variables into instrumented pods, NGINX edge `traceparent` headers propagate end-to-end, and unauthorized cross-namespace traffic on `:4317`/`:4318` is blocked by `NetworkPolicy`.

---

## 6. Lessons Learned & Root Causes

*(Documented as real cluster integration challenges and root causes are resolved during build phases)*

* **Why ClusterIP Breaks Tail Sampling:** Standard Kubernetes `ClusterIP` services load-balance at the L4 TCP/gRPC connection level, scattering spans belonging to the same `TraceID` across different Gateway pods and corrupting tail-sampling decisions. Enforcing a Headless Service (`clusterIP: None`) with Tier-1 `loadbalancing` exporter resolves endpoints directly per `TraceID`.
* **Runtime Secret Injection for Public GitOps:** Decoupling external metrics/storage endpoints into cluster-local `Secret` objects keeps public manifests 100% free of private IPs while remaining directly deployable by ArgoCD.

---

## 7. Repository Structure & 5-Phase Roadmap

* `argocd/applications/` — ArgoCD Application definitions driving automated sync across Phases 1–5.
* `gitops/` — Declarative `opentelemetry.io/v1beta1` CRDs, Tempo/Loki backends, auto-instrumentation configs, and `NetworkPolicy` rules.
* `docs/` — Build plan (`build-plan.md`), attribute catalog (`telemetry-attribute-catalog.md`), discovery notes, and operational runbooks.

| Phase | Milestone | Target Manifests | Status |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Operator & PKI Foundation | `argocd/applications/00-*`, `01-*`, `gitops/operator/*` | Planned |
| **Phase 2** | Node Agent & Cluster Collector | `gitops/collectors/node-agent-*`, `cluster-collector.yaml` | Planned |
| **Phase 3** | Tier-1 LB & Tier-2 Tail-Sampling Gateway | `gitops/collectors/lb-tier-*`, `gateway-*` | Planned |
| **Phase 4** | Tempo, Loki, & Prometheus Integration | `gitops/backends/*` | Planned |
| **Phase 5** | Auto-Instrumentation, Edge Tracing, & Governance | `gitops/instrumentation/*`, `gitops/governance/*` | Planned |
